# API reference

Use the `idempotency` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

A ledger holds 256 records by default, with a 30-tick lease and 3,600-tick replay lifetime. The default reply limit is 65,536 bytes. Set `max_entries` from 1 to 4,096 and `max_body_bytes` from 0 to 1,048,576. Their product cannot exceed 64 MiB. Allow additional memory for metadata and copies of replies.

| Input                       | Maximum UTF-8 bytes |
| --------------------------- | ------------------- |
| `scope`                     | 128                 |
| `key`                       | 255                 |
| `fingerprint`               | 512                 |
| `content_type` when present | 256                 |

Each string must be nonempty and free of control characters and leading or trailing ASCII spaces. Supply a valid media type because the ledger checks only its length and characters.

## Functions and methods

### Preflight checks

Call `config.validate()?` before allocation, `validate_identity(scope, key, fingerprint)?` before admission, or `config.check_reply(reply)?` before attempting completion. The last call checks the configuration first. These checks never touch ledger state. Only a successful `finish` records the reply.

### Ledger.lookup

`ledger.lookup(scope, key, fingerprint)?` validates the identity and returns a `Lookup` at the last observed tick. Results are `.Missing`, `.Conflict`, `.Pending(remaining)` or `.Completed(remaining)`. No payload is copied. A missing key can still face capacity limits or concurrent admission. Always use `begin` to obtain permission to start work.

### Ledger.stats

`ledger.stats()` returns a consistent snapshot of `clock`, `pending`, `completed`, `available` slots and stored `body_bytes`. Schedule cleanup using `next_expiry_in`, a delay in ticks or `.None` for an empty ledger. Both snapshot methods use the ledger clock. Call `sweep(now)?` first to expire idle entries.

### Ledger.remaining and Ledger.renew

`ledger.remaining(token, now)?` checks ownership and returns remaining lease ticks. Use `ledger.renew(token, now)?` to restart a live lease for its full duration. Both calls advance time like `finish`. At the exact expiry tick the token is already stale. Bound renewals in the application so abandoned work cannot block retries indefinitely.

### Ledger.abandon

Release a pending reservation immediately. Use only when the application knows that retrying the operation is safe.

```text
pub fn Ledger.abandon(ledger: Ledger, token: Reservation, now: u64) fails { Error }
```

### Ledger.begin

Atomically inspect or reserve `(scope, key)`. A different fingerprint returns `.Conflict` for both pending and completed entries. Repeated lookups never refresh a lease or a reply lifetime.

Use a single nondecreasing clock for `begin`, `finish`, `abandon`, `renew`, `remaining`, and `sweep` across all handles. The caller supplies `now` in the same units as `lease` and `ttl`.

```text
pub fn Ledger.begin(
    ledger: Ledger, scope: str, key: str, fingerprint: str, now: u64,
) -> Decision fails { Error }
```

### Ledger.close

Release one handle. The last release discards all in-memory entries.

```text
pub fn Ledger.close(move ledger: Ledger)
```

### Ledger.finish

Record a copy of a completed response. Expiration starts at finish time. A rejected response leaves the original lease available until it expires.

```text
pub fn Ledger.finish(ledger: Ledger, token: Reservation, reply: Reply, now: u64) fails { Error }
```

### Ledger.len

Count entries at the latest observed time. Use `sweep` to advance time when no requests are arriving.

```text
pub fn Ledger.len(ledger: Ledger) -> u64
```

### Ledger.new

Create an empty ledger with a distinct identity for stale-owner checks.

```text
pub fn Ledger.new(config: Config = Config {}) -> Ledger fails { Error }
```

### Ledger.share

Create another handle to the same synchronized state.

```text
pub fn Ledger.share(ledger: Ledger) -> Ledger
```

### Ledger.sweep

Remove all expired leases and saved replies. Return the number removed.

```text
pub fn Ledger.sweep(ledger: Ledger, now: u64) -> u64 fails { Error }
```

### Reply.text

Copy a UTF-8 response with `text/plain; charset=utf-8`. `finish` validates the reply before storing it.

```text
pub fn Reply.text(status: u16, body: str) -> Reply
```

## Types and errors

### Config

Time values are in caller-defined ticks. Both durations must be positive. The body budget reserves room for every entry to complete at maximum size.

```text
pub struct Config {
    pub max_entries: u64 = 256,
    pub lease: u64 = 30,
    pub ttl: u64 = 3600,
    pub max_body_bytes: u64 = 65536,
}
```

### Decision

Only Reserved permits starting new work. Busy reports remaining lease ticks. Replay contains an independent copy of the completed reply.

```text
pub enum Decision {
    Reserved(Reservation),
    Busy(u64),
    Conflict,
    Replay(Reply),
}
```

### Error

The errors omit keys, fingerprints, and response payloads.

| Error                                              | Recovery                                                                                                                                   |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `InvalidConfig`                                    | Check the [limits](#limits) and use positive durations.                                                                                    |
| `InvalidScope`, `InvalidKey`, `InvalidFingerprint` | Check input lengths and controls. Reject invalid values without truncating identifiers.                                                    |
| `ClockReversed`                                    | Read the current monotonic timestamp and retry the ledger call.                                                                            |
| `Full`                                             | Delay new work. Existing keys still replay or complete.                                                                                    |
| `StaleReservation`                                 | Stop using the token. Check for expiry, prior completion, abandonment, or a different issuing ledger.                                      |
| `SequenceExhausted`                                | Stop admitting new work. Replacing the ledger discards its history, so coordinate a restart after outstanding work and replay windows end. |
| `InvalidStatus`                                    | Supply a status from 200 through 599. Leave the body empty for 204, 205, and 304.                                                          |
| `InvalidContentType`, `BodyTooLarge`               | Correct the reply and retry `finish` while the original reservation remains valid.                                                         |

```text
pub enum Error {
    InvalidConfig,
    InvalidScope,
    InvalidKey,
    InvalidFingerprint,
    ClockReversed,
    Full,
    StaleReservation,
    SequenceExhausted,
    InvalidStatus,
    InvalidContentType,
    BodyTooLarge,
}
```

### Ledger

Bounded, in-memory ledger. Call share() to give another worker a handle. Individual calls hold a mutex. Application work runs outside that mutex.

```text
pub struct Ledger  // opaque
```

### Reply

A replayable final response. Store only data safe to disclose to another authorized request in the same scope. Body bytes may contain zeros.

```text
pub struct Reply {
    pub status: u16,
    pub body: Vec<u8> = [],
    pub content_type: Option<str> = .None,
}
```

### Reservation

An opaque admission token. Only the issuing ledger can use it, and only until the current pending lease expires, completes or is abandoned.

```text
pub struct Reservation  // opaque
```

## Constants

### MAX_BODY_BYTES

```text
pub const MAX_BODY_BYTES: u64 = 1048576
```

### MAX_CONTENT_TYPE_BYTES

```text
pub const MAX_CONTENT_TYPE_BYTES: u64 = 256
```

### MAX_ENTRIES

```text
pub const MAX_ENTRIES: u64 = 4096
```

### MAX_FINGERPRINT_BYTES

```text
pub const MAX_FINGERPRINT_BYTES: u64 = 512
```

### MAX_KEY_BYTES

```text
pub const MAX_KEY_BYTES: u64 = 255
```

### MAX_SCOPE_BYTES

```text
pub const MAX_SCOPE_BYTES: u64 = 128
```

### MAX_TOTAL_BODY_BYTES

```text
pub const MAX_TOTAL_BODY_BYTES: u64 = 67108864
```
