# blood-idempotency

[![Blood checks](https://github.com/mstuart/blood-idempotency/actions/workflows/check.yml/badge.svg?branch=main)](https://github.com/mstuart/blood-idempotency/actions/workflows/check.yml)

Recognize retries inside one running Blood application. Reserve a key before doing the work, then return the original response when the same request arrives again.

[Install](#install-in-an-application) · [Get started](docs/pages/start.md) · [Replay guide](docs/pages/guide.md) · [API reference](docs/pages/api.md) · [Examples](#run-all-examples)

```blood
namespace examples

test "return the original result on a retry" {
    let ledger = idempotency.Ledger.new()?
    defer ledger.close()
    let first = ledger.begin("shop-7", "order-42", "book=5", 100)?
    let assert .Reserved(owner) = first
    let reply = idempotency.Reply.text(201, "receipt-17")
    ledger.finish(owner, reply, 102)?

    let retry = ledger.begin("shop-7", "order-42", "book=5", 110)?
    let assert .Replay(saved) = retry
    assert saved == reply
}
```

The ledger lives in memory. Use durable transactional storage if retries can reach another process or must survive a restart. A crash after an external write and before `finish` can leave the write without a recorded result.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The shared mutex requires native execution. The package requests no application capabilities and has no dependencies.

From the directory containing your application's `package.blood`, run these commands.

```sh
blood pkg add https://github.com/mstuart/blood-idempotency.git --name=idempotency --rev=b0a9da5989bee8d04570a31588dd4eb0672ea6ed
blood check --frozen
```

Save [`replay_tests.blood`](examples/replay_tests.blood) in your package's source directory. Change `namespace examples` to match your package name, then run `blood test --engine native --frozen`. Commit `package.blood` and `package.lock` together.

## Identify the operation

Authenticate and authorize each attempt before calling `begin(scope, key, fingerprint, now)`. Derive `scope` from trusted information such as the account and endpoint. Use a stable request identifier for `key`. Include every input that changes the effect or response in `fingerprint`. The ledger compares all three strings exactly.

Keep one ledger for the service and [share it across workers](examples/busy_tests.blood). Close each handle when its owner stops. A fresh ledger starts empty.

## Handle each decision

| Result | What to do |
| --- | --- |
| `.Reserved(owner)` | Start the work. Call `finish` with the saved status, body, and optional media type. [Abandon](examples/abandon_tests.blood) only when a retry is safe. |
| `.Busy(remaining)` | Another attempt holds the lease. Delay the retry. The number gives the ticks left on the lease. |
| `.Conflict` | Reject [key reuse for different inputs](examples/conflict_tests.blood). |
| `.Replay(reply)` | Return the saved response after authorization. A replay contains an independent copy. |

## Choose expiration times

Supply nondecreasing `u64` timestamps in the same units across workers. The default lease lasts 30 ticks from reservation. A [saved reply expires](examples/expiry_tests.blood) 3,600 ticks after completion. Lookups extend neither lifetime.

Choose a lease longer than the maximum permitted work. After expiry, another worker may start while the first is still running. The [late completion](examples/lease_tests.blood) fails with `.StaleReservation`. Reconcile any external effects before retrying.

## Set bounds

The default ledger holds 256 entries and up to 65,536 body bytes per reply. When `begin` fails with `.Full`, delay or reject new work. Live entries remain available. A rejected reply leaves its unexpired reservation pending, so correct the reply and retry `finish` with the same owner.

See [configuration limits](docs/pages/api.md#limits) and [error recovery](docs/pages/api.md#error).

## Run all examples

From the repository root, run the [example project](examples/) with its [pinned dependencies](examples/package.blood). The first run needs GitHub access.

```sh
cd examples
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=6` and `failed=0`. To test local changes, return to the repository root and run `bash scripts/check-examples.sh`.

## Verify the package

Run these checks from the library root.

```sh
blood check --frozen --offline
blood lint --frozen
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the examples in a fresh application against a temporary Git snapshot of the working source. Only the library's concurrent worker test requests the scheduler capability.

## Build the documentation

Use Node.js 24 or later, npm, and Info-ZIP's `zip` command. From the repository root, run these commands and open `http://127.0.0.1:4186`.

```sh
cd docs
npm ci --ignore-scripts
npm run check
npx playwright install chromium
npm test
npm start
```

If you have Chromium installed, set `CHROMIUM_PATH` to its executable and skip the browser installation. `npm run check` runs Ultracite with Biome. `npm run build` writes the static site and source archive to `docs/dist/`.

## License

[MIT](LICENSE) © 2026 mstuart.
