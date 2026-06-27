# Annotations

EveryConfig's binding annotations live in `br.com.finalcraft.everyconfig.annotation`. They layer on top of
plain Jackson, so native `@Json*` annotations keep working too (see [[Entity Binding|Entity-Binding]]).

## `@Key` — rename + case transform

Renames a field's key and/or applies a case transform. Resolution order: `@Key` → `@JsonProperty` → field name.

```java
@Key(transformCase = KeyTransformCase.KEBAB_CASE)
public int maxPoolSize;          // -> "max-pool-size"

@Key("custom-host")
public String host;              // -> "custom-host"

@Key(transformCase = KeyTransformCase.SNAKE_CASE)
public int ttlSeconds;           // -> "ttl_seconds"
```

`KeyTransformCase`: `NONE`, `KEBAB_CASE`, `SNAKE_CASE`, `CAMEL_CASE`, `UPPER_CAMEL_CASE`.

### Class-wide naming via `@JsonNaming`

Apply one case to **every** property of a class instead of annotating each field. Use Jackson's `@JsonNaming`
with the ready-made `KeyCaseStrategy.Kebab` / `KeyCaseStrategy.Snake` (in
`br.com.finalcraft.everyconfig.binding.introspect`):

```java
@JsonNaming(KeyCaseStrategy.Kebab.class)
class PoolConfig {
    public int maxPoolSize = 10;     // -> "max-pool-size"
    public String serverHost = "h";  // -> "server-host"

    @Key("HOST")                     // a field-level @Key overrides the strategy
    public String legacy = "x";      // -> "HOST" (verbatim)
}
```

It is opt-in per class (not installed globally), so only annotated classes are affected. A field-level `@Key`
always wins — `@Key("literal")` keeps its name verbatim and `@Key(transformCase = ...)` applies its own case.

## `@Comment` — documentation, two modes

On a field it seeds a block comment; on a type it seeds the file header. `String[]` value = multi-line.

```java
@Comment({"First line", "second line"})        // OVERRIDE (default): re-seeded every save
public int timeout = 30;

@Comment(value = "tune me", mode = CommentMode.SET_IF_ABSENT)   // written only if absent
public int retries = 3;
```

- `CommentMode.OVERRIDE` (default) — a doc fix in code propagates to existing files.
- `CommentMode.SET_IF_ABSENT` — a user-edited comment wins.
- A class-level `@Comment` becomes the file header (use `SET_IF_ABSENT` to preserve a user's header).
- On a `NONE`-fidelity codec the seed is a no-op (no comment emitted). See
  [[Default Values & Comments|Default-Values-and-Comments]].

## `@Section` — place a field under a nested path

```java
@Section("database.pool")
@Key(transformCase = KeyTransformCase.KEBAB_CASE)
public int maxSize = 50;          // written at database.pool.max-size, surfaced back on read
```

A flat field is relocated to the nested path on write and brought back on read. The path is **relative to the
field's owner**, so a `@Section` field of a nested POJO is relocated under that POJO's own location too.

```java
class Server {
    @Section("network.tuning")
    public int backlog = 128;     // a Server at "server" -> server.network.tuning.backlog
}
```

> **Not inside a `List`/`Map` element.** A `@Section` on a field of a collection element is unsupported — a
> collection element has no stable path. A sectioned type honors `ObsoletePolicy.REMOVE` (it is no longer
> forced to `PRESERVE`).

## `@Id` — collection indexing

Marks the field whose value becomes the section key for `writeIdCollection` / `readIdCollection`.

```java
class Account {
    @Id public String name;
    public int balance;
}
```

Exactly one `@Id` per class; valid types are `String`, the boxed/primitive numerics, `boolean`, and `UUID`. See
[[@Id Collections|Id-Collections]].

## `@PostInject` — run after binding

A method (no args, or a single `List<LoadIssue>`) invoked once after a bind completes. Use it to validate or
derive state.

```java
class Cfg {
    public int port = 25565;

    @PostInject
    void validate() {
        if (port < 1 || port > 65535) throw new IllegalStateException("bad port");
    }

    @PostInject
    void check(List<LoadIssue> issues) {   // receives the lenient-bind issues
        if (!issues.isEmpty()) log.warn("config had {} issues", issues.size());
    }
}
```

- Inherited `@PostInject` methods (super + sub) all run, de-duplicated by method name.
- An exception thrown inside is wrapped in a `BindException` (a `BindException` thrown inside propagates as-is).

→ See also [[Entity Binding|Entity-Binding]] · [[@Id Collections|Id-Collections]]
