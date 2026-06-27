# `@Id` Collections

A collection of entities, each carrying an [[@Id|Annotations]] field, can be stored as a **section keyed by the
id** instead of a positional array. The id becomes the key and is omitted from each entry's body; on read the
section key is the sole authority for the id.

## Write & read

```java
class Account {
    @Id public String name;
    public int balance;

    public Account() {}
    public Account(String name, int balance) { this.name = name; this.balance = balance; }
}

cfg.writeIdCollection("accounts", Arrays.asList(
        new Account("alice", 100),
        new Account("bob", 50)), codec);

cfg.save();
```

```yaml
accounts:
  alice:
    balance: 100
  bob:
    balance: 50
```

```java
List<Account> back = cfg.readIdCollection("accounts", Account.class, codec);
// back = [Account(alice, 100), Account(bob, 50)]
```

## Why a keyed section

- **Stable identity.** Entries are addressed by id, not position — reordering the file or hand-editing one
  entry doesn't disturb the others.
- **Readable & diffable.** `accounts.alice.balance` is a real path you can read with the dynamic API.
- **The key wins.** On read, the section key is the id; a stray `name` inside a body is ignored.

## Id types

`@Id` may be `String`, a boxed/primitive numeric (`int`, `long`, …), `boolean`, or `UUID`. The id is rendered
as the key token and cast back on read.

```java
class Node { @Id public UUID id; public String label; }
cfg.writeIdCollection("nodes", Arrays.asList(new Node(uuid, "n1")), codec);
List<Node> nodes = cfg.readIdCollection("nodes", Node.class, codec);   // uuid restored from the key
```

## Issues & validation

- A collection of entities with **no `@Id`**, **two `@Id`** fields, or an **unsupported `@Id` type** is
  rejected with a `BindException` when you call `writeIdCollection`.
- On a lenient read, any per-entry problems (e.g. a body id disagreeing with its key) are recorded and exposed
  via `cfg.lastIdCollectionIssues()`.

```java
List<LoadIssue> issues = cfg.lastIdCollectionIssues();   // from the most recent readIdCollection
```

`readIdCollectionResult` returns the list and its issues together in a `BindResult<List<T>>`, so the issues
travel with the value instead of living in a getter a later read could overwrite.

```java
BindResult<List<Account>> result = cfg.readIdCollectionResult("accounts", Account.class, codec);
List<Account> back = result.value();
if (result.hasIssues()) {
    for (LoadIssue issue : result.issues()) { /* report or log */ }
}
```

> `result.issues()` is an unmodifiable snapshot taken for that read; the stateful `lastIdCollectionIssues()`
> still works and returns the same issues.

→ See also [[Entity Binding|Entity-Binding]] · [[Annotations]]
