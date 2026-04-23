# UID & UUID

Symfony's **UID** component provides utilities for generating and validating **UUIDs** (Universally Unique Identifiers) and **ULIDs** (Universally Unique Lexicographically Sortable Identifiers). These are useful for primary keys, public-facing IDs, and distributed systems where you need globally unique identifiers without a central authority.

## What You Will Learn

- How to generate UUIDs and ULIDs in Symfony
- How to validate and parse UIDs
- When to use UUID vs ULID

## Prerequisites

You should understand primary keys and why you might want non-sequential IDs. Basic knowledge of databases is assumed.

---

## Concept: UUIDs and ULIDs

A **UUID** (e.g. `550e8400-e29b-41d4-a716-446655440000`) is a 128-bit value that is virtually unique across space and time. A **ULID** is similar but lexicographically sortable: newer ULIDs sort after older ones when compared as strings. Both can be generated without coordination between servers.

---

## Context: Why UIDs

Sequential integer IDs are simple but have drawbacks: they reveal growth rate, can be guessed, and require a central source (database) for generation. UUIDs and ULIDs can be generated anywhere, are hard to guess, and work well in distributed systems. Symfony's UID component provides a consistent API and validation.

---

## Installing the UID Component

```bash
composer require symfony/uid
```

---

## Generating UUIDs

=== "The Code"

    ```php
    <?php

    use Symfony\Component\Uid\Uuid;

    $uuid = Uuid::v4();
    echo $uuid->toRfc4122();
    // e.g. "9d8e7f6a-5b4c-3d2e-1f0a-b9c8d7e6f5a4"

    $uuid = Uuid::v7();
    echo $uuid->toRfc4122();
    // UUIDv7: time-ordered, sortable like ULID
    ```

=== "The Explanation"

    - **Uuid::v4()**: Random UUID. Most common. No time or MAC address information.
    - **Uuid::v7()**: Time-ordered UUID. Sortable by creation time. Prefer for new applications when you want ordering.
    - **toRfc4122()**: Standard string representation with hyphens.

=== "The Terminal Output"

    ```bash
    php -r "echo \Symfony\Component\Uid\Uuid::v4()->toRfc4122();"
    # 9d8e7f6a-5b4c-3d2e-1f0a-b9c8d7e6f5a4
    ```

---

## Generating ULIDs

```php
use Symfony\Component\Uid\Ulid;

$ulid = new Ulid();
echo $ulid->toBase32();
// e.g. "01ARZ3NDEKTSV4RRFFQ69G5FAV"
```

ULIDs are 26 characters in Crockford's Base32. The first 10 characters encode the timestamp (milliseconds); the rest are random. Sorting by string order gives chronological order.

---

## Using UIDs as Doctrine Identifiers

Use UUIDs or ULIDs as primary keys:

```php
#[ORM\Entity]
class Order
{
    #[ORM\Id]
    #[ORM\Column(type: 'uuid', unique: true)]
    private Uuid $id;

    public function __construct()
    {
        $this->id = Uuid::v7();
    }
}
```

Configure the column type in Doctrine. For UUID: `type: 'uuid'`. For ULID: use a custom type or store as string.

---

## Validating UIDs

```php
use Symfony\Component\Uid\Uuid;
use Symfony\Component\Uid\Ulid;

$input = $_GET['id'] ?? '';

if (Uuid::isValid($input)) {
    $uuid = Uuid::fromString($input);
}

if (Ulid::isValid($input)) {
    $ulid = Ulid::fromString($input);
}
```

`isValid()` checks format. `fromString()` parses and returns an object; throws on invalid input.

---

## UUID vs ULID

| Feature | UUID v4 | UUID v7 | ULID |
|---------|---------|---------|------|
| Randomness | Full | Time + random | Time + random |
| Sortable | No | Yes | Yes |
| Length | 36 chars | 36 chars | 26 chars |
| Standard | RFC 4122 | Draft | Community |

Prefer **UUID v7** or **ULID** when you want sortable IDs (e.g. for database indexing or API pagination). Use **UUID v4** when you need maximum randomness and don't care about order.

---

## Nil and Max UUIDs

```php
$nil = Uuid::nil();   // 00000000-0000-0000-0000-000000000000
$max = Uuid::max();   // ffffffff-ffff-ffff-ffff-ffffffffffff
```

---

## Binary and Base58

```php
$uuid = Uuid::v4();
$binary = $uuid->toBinary();   // 16-byte binary string
$base58 = $uuid->toBase58();   // Base58-encoded (URL-safe)

$fromBinary = Uuid::fromString($binary);
$fromBase58 = Uuid::fromString($base58);
```

---

## ULID Timestamp Extraction

```php
$ulid = new Ulid();
$timestamp = $ulid->getDateTime();  // \DateTimeImmutable
```

---

## Nil ULID

```php
$nil = Ulid::fromString('00000000000000000000000000');
```

---

## Production Notes

- **UUID v7** is preferred for new applications: sortable and widely supported.
- Store as `uuid` or `ulid` column type in Doctrine for efficient indexing.
- Use `isValid()` before `fromString()` when accepting user input.
