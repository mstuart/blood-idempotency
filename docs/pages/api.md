# API reference

Use the `idempotency` namespace with Blood 0.0.27. The [guide](guide.md) shows how to combine these calls. The signatures below show public members only.

## Limits

A ledger holds 256 records by default, with a 30-tick lease and 3,600-tick replay lifetime. The hard maximum is 4,096 entries and 1 MiB per body. The configured body budget cannot exceed 64 MiB in total. Close every shared handle. The ledger lives in one process and loses state on restart.

## Functions and methods

### Ledger.abandon

Release a pending reservation immediately. Use only when the application knows that retrying the operation is safe.

```text
pub fn Ledger.abandon(ledger: Ledger, token: Reservation, now: u64) fails { Error }
```

### Ledger.begin

Atomically inspect or reserve (scope, key). Supply a fingerprint of the logical operation. Repeated lookups never refresh a lease or a reply TTL.

```text
pub fn Ledger.begin( ledger: Ledger, scope: str, key: str, fingerprint: str, now: u64, ) -> Decision fails { Error }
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

Number of entries at the latest observed time. Use sweep to advance time when no requests are arriving.

```text
pub fn Ledger.len(ledger: Ledger) -> u64
```

### Ledger.new

Create an empty ledger with a distinct identity for stale-owner checks.

```text
pub fn Ledger.new(config: Config = Config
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

Copy a UTF-8 response with a text/plain content type.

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

No errors contain a key, fingerprint or response payload.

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

An opaque admission token. Only the issuing ledger can use it, and only until the original pending lease expires, completes or is abandoned.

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
