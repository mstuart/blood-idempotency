# Get started

Guard HTTP writes against duplicate requests with bounded, expiring idempotency records in Blood.

<!-- download -->

## Verify your checkout

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a supported C compiler. Extract the source archive and run these commands in the library directory.

```sh
blood pkg fetch
blood check --frozen
blood test --engine native --frozen
bash scripts/check-examples.sh
```

The script uses a temporary application and a fresh package cache. Allow Git access to fetch any dependencies. The examples use local fixtures.

## Install in an application

Use a Git checkout of the library. If you extracted a source archive, first create a Git repository in that directory.

```sh
git init -b main
git add -- src package.blood package.lock LICENSE
git commit -m "Import blood-idempotency 0.1.0"
```

From the application root, point `lib` at the checkout. Use an absolute path without spaces.

```sh
lib=/absolute/path/to/blood-idempotency
blood pkg add "file://$lib" --name=idempotency --rev="$(git -C "$lib" rev-parse HEAD)"
blood check --frozen
```

For a shared application, replace the file URL with a Git URL accessible to each contributor and CI runner. The remote must contain the pinned commit. Commit the manifest and `package.lock` together.

## Replay a completed request

Save this test as `replay_tests.blood` in the source directory of an `examples` package. Adjust the namespace for another package. Run `blood test --engine native --frozen`.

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

Create one ledger for the lifetime of the application or service. Reuse it across requests. Close each handle with `defer ledger.close()`. A new ledger starts empty and does not share reservations with other ledger instances.

Read the [guide](guide.md) for more examples and the [API reference](api.md) for signatures.
