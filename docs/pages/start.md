# Get started

Save an order receipt in a local ledger and replay it on retry. Use the same ledger for every attempt within the process. Its entries disappear on restart.

## Install in an application

Use [Blood 0.0.27](https://github.com/anomalyco/blood/releases/tag/v0.0.27), Git, and a C compiler supported by Blood. The first install needs access to GitHub. The ledger uses a native mutex and requests no application capabilities.

For a new project, run these commands in a directory outside any existing Blood workspace.

```sh
blood new examples --lib
cd examples
git init -q
```

Run the following commands from the directory containing `package.blood`. Commit the updated manifest and `package.lock` together.

```sh
blood pkg add https://github.com/mstuart/blood-idempotency.git --name=idempotency --rev=b0a9da5989bee8d04570a31588dd4eb0672ea6ed
blood check --frozen
```

## Replay a completed request

Save this test as `replay_tests.blood` next to `lib.blood`. In an existing project, put it in the package source directory and change `namespace examples` to your package name.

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

Run the tests from the project root.

```sh
blood test --engine native --frozen
```

At tick 100 the first request gets a reservation. At tick 102 the owner saves status 201 and the receipt. At tick 110 the same shop, key, and fingerprint return that reply. Changing the book while keeping the same shop and key gives [a conflict](guide.md#handle-each-decision).

In a service, authenticate and authorize each attempt before lookup. Create the ledger at startup, [share it across workers](guide.md#coordinate-workers), and close each handle when its owner stops. The last close discards all entries.

## Run all examples

You can run the [example project](https://github.com/mstuart/blood-idempotency/tree/main/examples) with its own `package.blood`. Extract the example ZIP into an empty directory and run these commands there. Git needs access to GitHub for the first install.

<!-- examples -->

```sh
git init -q
blood pkg lock
blood check --frozen
blood test --engine native --frozen
```

Expect `passed=6` and `failed=0`. Once the dependencies are cached, rerun the tests with `blood test --engine native --frozen --offline`.

## Verify your checkout

To run the full suite, extract the library archive and run these commands in its root directory.

<!-- download -->

```sh
blood check --frozen --offline
blood test --engine native --frozen --offline
bash scripts/check-examples.sh
```

The script runs the examples in a fresh application against a temporary Git snapshot of the working source. Only the library's concurrent worker test requests the scheduler capability.

Review [expiration rules](guide.md#choose-expiration-times) and [limits](api.md#limits) before using the ledger in an application.
