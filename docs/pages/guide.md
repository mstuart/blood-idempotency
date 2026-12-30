# Replay guide

Start work only when `begin` returns `.Reserved`. Each other decision tells you how to handle a repeat request. Use the [starter project](start.md) to run an individual example or run `bash scripts/check-examples.sh` from the library root to test them together.

## Identify the operation

Authenticate and authorize each attempt before looking up a reply. Supply three strings to `begin(scope, key, fingerprint, now)`.

| Argument      | What to provide                                                                                                                                |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `scope`       | A trusted identity for the caller and operation, such as an account and endpoint. Include all boundaries that govern who may see the response. |
| `key`         | A client request identifier that stays stable across retries. Parse and validate any incoming HTTP field before calling the ledger.            |
| `fingerprint` | A stable, application-defined description of the operation. Include every input that could change the effect or response.                      |

The ledger compares each string exactly. It keeps scope and key separate and treats case differences as significant. Choose an unambiguous representation for composite inputs. Keep secrets and unnecessary personal data out of these values.

## Handle each decision

| Decision           | What to do                                                                                                                          |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| `.Reserved(owner)` | Start the work. Keep the reservation until you finish or abandon the operation.                                                     |
| `.Busy(remaining)` | An attempt is pending. Delay the retry. The number gives the remaining lease in caller-defined ticks. The owner can finish earlier. |
| `.Conflict`        | Reject reuse of the same scoped key with a different fingerprint.                                                                   |
| `.Replay(reply)`   | Return a copy of the saved reply without repeating the operation.                                                                   |

```blood
namespace examples

test "reject key reuse for a different request" {
    let ledger = idempotency.Ledger.new()?
    defer ledger.close()
    let assert .Reserved(owner) = ledger.begin("shop-7", "key-1", "book=5", 1)?
    ledger.finish(owner, idempotency.Reply.text(201, "created"), 2)?
    assert ledger.begin("shop-7", "key-1", "book=9", 3)? == .Conflict
    assert ledger.begin("shop-8", "key-1", "book=9", 3)? is .Reserved(_)
}
```

`finish(owner, reply, now)` stores a copy of the status, body bytes, and optional content type. Adjusting a returned replay cannot alter the saved reply. Use `Reply.text(status, body)` for UTF-8 text. Supply a `Reply` record directly for binary data. Decide which errors are safe to replay in your application.

## Coordinate workers

Each method synchronizes access with a mutex. You can borrow the ledger in a scoped task or use `share()` to create another handle to the same state. Closing the last handle discards all entries.

```blood
namespace examples

test "recognize a request already in progress" {
    let ledger = idempotency.Ledger.new(lease: 10)?
    defer ledger.close()
    let worker = ledger.share()
    defer worker.close()
    let assert .Reserved(owner) = ledger.begin("shop-7", "key-1", "book=5", 1)?
    assert worker.begin("shop-7", "key-1", "book=5", 4)? == .Busy(7)
    ledger.finish(owner, idempotency.Reply.text(201, "ok"), 6)?
    assert worker.begin("shop-7", "key-1", "book=5", 7)? is .Replay(_)
}
```

Application work occurs between ledger calls, outside the mutex. The ledger enforces a nondecreasing clock across all handles. When simultaneous calls acquire the mutex in a different order from their timestamps, a stale timestamp fails with `ClockReversed`. Refresh the timestamp before retrying the ledger call.

## Choose expiration times

Supply `now` as a monotonic `u64` in the same units as `lease` and `ttl`. The ledger never reads the system clock. A pending reservation expires at age `lease`. A saved reply expires at age `ttl` measured from completion. A lookup never extends either lifetime.

`begin`, `finish`, and `abandon` check expiry during normal operation. `sweep(now)?` advances time and returns the number of removed entries. `len()` counts the entries at the latest observed time.

```blood
namespace examples

test "expire a saved reply ten ticks after completion" {
    let ledger = idempotency.Ledger.new(ttl: 10)?
    defer ledger.close()
    let assert .Reserved(owner) = ledger.begin("shop-7", "key-1", "book=5", 1)?
    ledger.finish(owner, idempotency.Reply.text(201, "created"), 3)?
    assert ledger.begin("shop-7", "key-1", "book=5", 12)? is .Replay(_)
    assert ledger.sweep(13)? == 1u64
    assert ledger.len() == 0u64
}
```

## Handle a late completion

Choose a lease longer than the longest permitted work. At the exact expiry tick, a second request can reserve the same key. The original token can no longer change the ledger.

```blood
namespace examples

test "a late result cannot replace a new reservation" {
    let ledger = idempotency.Ledger.new(lease: 10)?
    defer ledger.close()
    let assert .Reserved(first) = ledger.begin("shop-7", "key-1", "book=5", 1)?
    let assert .Reserved(second) = ledger.begin("shop-7", "key-1", "book=5", 11)?
    let late = idempotency.Reply.text(201, "old")
    assert (try ledger.finish(first, late, 12)) is .Err(.StaleReservation)
    let current = idempotency.Reply.text(201, "new")
    ledger.finish(second, current, 13)?
    assert ledger.begin("shop-7", "key-1", "book=5", 14)? == .Replay(current)
}
```

The ledger cannot cancel external work. If a write completed after its lease expired, check the external result before deciding whether another attempt is safe.

## Release a canceled request

Call `abandon` only when you know another attempt is safe. A timeout after sending a write can leave its outcome uncertain. Reconcile that operation before allowing a retry.

```blood
namespace examples

test "release an operation canceled before work started" {
    let ledger = idempotency.Ledger.new()?
    defer ledger.close()
    let assert .Reserved(first) = ledger.begin("shop-7", "key-1", "book=5", 1)?
    ledger.abandon(first, 2)?
    let assert .Reserved(second) = ledger.begin("shop-7", "key-1", "book=5", 3)?
    assert (try ledger.abandon(first, 3)) is .Err(.StaleReservation)
    ledger.finish(second, idempotency.Reply.text(201, "ok"), 4)?
}
```

An expired, abandoned, completed, or foreign reservation fails with `StaleReservation`. The failure leaves any replacement owner in control.

## Set bounds

Pass a `Config` to `Ledger.new` to override the defaults. For example, if `now` counts milliseconds, set `lease: 30000` for a 30-second lease and `ttl: 3600000` for an hour of replay.

| Setting          | Default | Allowed values                    |
| ---------------- | ------- | --------------------------------- |
| `max_entries`    | 256     | 1 through 4,096 across all scopes |
| `lease`          | 30      | Positive tick count               |
| `ttl`            | 3,600   | Positive tick count               |
| `max_body_bytes` | 65,536  | 0 through 1,048,576 per response  |

The configured entry count times the maximum body size cannot exceed 64 MiB. This bounds retained body bytes. Metadata and caller-owned copies require additional memory. Each operation scans at most the configured entry count.

Scope, key, fingerprint, and content type allow 128, 255, 512, and 256 UTF-8 bytes respectively. They must be nonempty, with no leading or trailing ASCII spaces or control characters. The content type check covers length and controls. Supply a valid media type.

Final statuses must be 200 through 599. Statuses 204, 205, and 304 require an empty body. A rejected response leaves the original unexpired reservation pending. Correct the reply and retry `finish` with the original token. Never repeat an external write solely because saving its response failed. If the ledger is full, new requests fail with `Full`. Existing keys can still replay or complete. Live entries stay in place.

## Understand the guarantees

The ledger is local to one runtime. State disappears on restart, when the last handle closes, or when an entry expires. Separate processes make independent decisions. A crash between an external write and `finish` can leave that write without a receipt. Use durable transactional storage when you need crash recovery or coordination across processes.

See the [API reference](api.md) for the complete list of declarations.
