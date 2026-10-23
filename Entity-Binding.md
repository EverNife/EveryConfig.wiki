# Entity Binding

Binding is a **derived view** over the canonical tree. You read the tree into a POJO when you want types, and
write a POJO back into the tree when you want to persist — but the tree stays the source of truth. A write can
either **replace** the target subtree (`setValue`) or **merge** into it (`mergeValue`); see the write section.

## Read: `loadAs` / `bind`

```java
DbConfig db = cfg.loadAs(DbConfig.class, codec);   // bind the whole tree + run @PostLoad
```

`loadAs` binds the whole tree to a fresh instance and runs [[@PostLoad|Annotations]]. For control over
options, get an `EntityBinder`:

```java
EntityBinder<DbConfig> binder = cfg.bind(DbConfig.class, codec, options);
DbConfig db = binder.read("");
List<LoadIssue> issues = binder.lastLoadIssues();
```

## Read a subtree: `getValue`

`getValue(path, type)` is the **path-scoped `loadAs`** — it binds the subtree at a dotted path to a
fresh POJO. An absent path binds a POJO's defaults; for a
type the mapper does not read as a bean (a scalar, a container, a type with its own deserializer) it reads
`null`, and that deserializer is never called. A root path (`""` or `null`) binds the whole tree.

```java
PoolConfig pool = cfg.getValue("database.pool", PoolConfig.class);   // bind just database.pool
```

The 2-arg form uses the codec the config was opened with (it throws `IllegalStateException` if the config
was opened without one, e.g. `new Config()`); pass a codec explicitly to override:

```java
PoolConfig pool = cfg.getValue("database.pool", PoolConfig.class, codec);
```

> **Binding needs a codec — even with no file.** The codec supplies the mapper that drives the
> POJO ⇄ tree conversion. `Config.open(...)` carries one; a bare `new Config()` does not (and accepts only
> native values). For a file-less config that still wants the full typed/POJO API, use `Config.inMemory()` —
> it binds an in-memory codec, so `getValue(path, type)`, a POJO `setValue`/`mergeValue`,
> `@Key`/`@Section`/`@Comment`, enums-by-name and `java.time` all work; only `save()` throws (there is no
> file). See [[The Dynamic API|Dynamic-API]].

## Value + issues together: `BindResult`

`loadAs`/`getList` discard the issues collected for the call. The `*Result` variants return a
`BindResult<T>` — the value and the issue list (an unmodifiable snapshot) **travel together**, so a later
bind can't overwrite them out from under you:

```java
import br.com.finalcraft.everyconfig.binding.BindResult;

BindResult<DbConfig> r = cfg.loadAsResult(DbConfig.class, codec);
DbConfig db = r.value();
if (r.hasIssues()) log.warn("{} bind issue(s): {}", r.issues().size(), r.issues());

BindResult<List<Server>> servers = cfg.getListResult("servers", Server.class);
```

The same `BindResult` comes off an `EntityBinder` via `binder.readResult("")`, and the stateful
`EntityBinder.lastLoadIssues()` still works unchanged.

## Write a POJO: `setValue` (override) vs `mergeValue` (merge)

Both project the POJO annotation-aware — `@Key`/`@Section`/`@Comment` honored, enum-by-name, `java.time`,
`Optional`, and [[@Comment|Annotations]] seeded — and both leave sibling keys **outside** the target path
untouched. They differ in what happens to the subtree **at** the path:

```java
db.maxPool = 25;
cfg.setValue("", db);     // OVERRIDE: the subtree at the path becomes exactly what the POJO declares
cfg.mergeValue("", db);   // MERGE: the POJO wins for its keys; unknown keys under the path survive
```

- **`setValue(path, pojo)` REPLACES the subtree at `path`.** Only the keys the POJO declares remain; a key
  (and its comment) that the POJO does not declare does **not** survive. Sibling keys outside `path` are
  untouched.
- **`mergeValue(path, pojo)` MERGES into the subtree at `path`.** The POJO is the source of truth only for
  the keys it declares; a key a user added by hand that the POJO doesn't declare **stays** (the tree wins).
  The POJO value wins for declared keys, and its `@Comment`s are seeded (never over a user-edited comment).
  A `mergeValue(path, pojo, comment)` overload seeds the path's own comment when absent.

```java
cfg.setValue("legacy.extra", "kept");
cfg.mergeValue("", new DbConfig());
cfg.contains("legacy.extra");   // still true — mergeValue keeps unknown keys (setValue would drop them)
```

> **The typed binder still merges.** `mergeValue` is the façade over the binder's merge; the underlying
> `EntityBinder.write` has always merged and still does (see the next sections). `setValue` is the
> override façade — it projects the POJO the same way, then replaces the node at the path.

## Lenient vs strict

`BindOptions` controls how a value that can't be coerced to its field type is handled.

```java
import br.com.finalcraft.everyconfig.binding.BindOptions;

// LENIENT (default): a bad value is recorded as a LoadIssue and the field keeps its real default
EntityBinder<DbConfig> b = cfg.bind(DbConfig.class, codec);
DbConfig db = b.read("");
b.lastLoadIssues();   // e.g. ['port' = 'NaN' (expected int): ...]

// STRICT: the first mismatch throws BindException
cfg.bind(DbConfig.class, codec, BindOptions.defaults()
                .withCoercion(BindOptions.Coercion.STRICT))
   .read("");
```

A `LoadIssue` carries the `key`, the `rawValue`, the `targetType` and a `message`. A `@PostLoad` method may
take a `List<LoadIssue>` to inspect them and decide whether to reject the config.

> **Lenient keeps the real default.** The bad node is removed from a working copy of the tree and the bind is
> retried, so the field keeps the POJO's actual default value — not a zeroed placeholder.

> **`getOrMergeValue` keeps the unreadable value in the file.** It reads the bean and then writes it back to
> seed missing keys; the write-back leaves every path that produced a coercion `LoadIssue` as the file had it,
> so `yMax: abc` stays `abc` on save while the bean holds the default and the issue reaches
> `LoadIssueAware`/`@PostLoad`. The admin fixes the text; nothing is lost silently. A value a rule corrected is
> written as usual.

## Obsolete keys

`BindOptions.ObsoletePolicy` decides what happens to a file key the bound schema no longer declares:

- **`PRESERVE`** (default) — keep it untouched (the tree always wins).
- **`REMOVE`** — strip it from the tree during the merge (opt-in; destroys data the schema dropped).
- **`COMMENT_OUT`** — keep the key (its data survives, like `PRESERVE`) but stamp an authoritative
  deprecation block comment on it, overwriting any stale comment it carried.

```java
cfg.bind(Cfg.class, codec, BindOptions.defaults().withObsoletePolicy(BindOptions.ObsoletePolicy.REMOVE));
```

> **`COMMENT_OUT` is LOSSLESS-codecs only.** On a codec that can't round-trip a comment losslessly
> (a `NONE`/`LOSSY` codec, e.g. JSON/JSONC) it degrades to `PRESERVE` — the key is kept, no marker written.

## Sectioned fields and `@Section`

[[@Section|Annotations]] relocates a field under a dotted path. It applies to a field of a **nested POJO**
too — there the path is relative to that POJO's own location, not the document root:

```java
class Server {
    @Section("network") int port = 25565;   // under <server-location>.network.port
}
```

> A `@Section` field inside a `List`/`Map` element is unsupported (a collection element has no stable path).
> A sectioned type now **honors `ObsoletePolicy.REMOVE`** — its obsolete keys are stripped like any other,
> no longer forced to `PRESERVE`.

## Native Jackson annotations

Because the mapper is plain Jackson, native annotations work alongside EveryConfig's:
`@JsonProperty`, `@JsonIgnore`, `@JsonAlias`, `@JsonTypeInfo`/`@JsonSubTypes` (polymorphism), etc.

```java
class Holder {
    @JsonProperty("max-pool") int maxPool = 10;
    @JsonTypeInfo(use = JsonTypeInfo.Id.NAME, property = "type")
    @JsonSubTypes({@JsonSubTypes.Type(value = Circle.class, name = "circle")})
    Shape shape;
}
```

> Polymorphic round-trips work and the type tag survives a merge — including under
> `ObsoletePolicy.REMOVE`: the `@JsonTypeInfo` discriminator is treated as a declared key, not an obsolete
> one, so it is never stripped.

## Custom scalar types via Jackson modules

A type whose stored form is a **single value** — a reference resolved against a registry, an id, a platform
type — is taught to EveryConfig the way it is taught to Jackson: register a module on the mapper you hand the
codec. Nothing is registered on the EveryConfig side.

```java
ObjectMapper mapper = new YamlCodec().getObjectMapper()
        .copy()                                     // the codec's default mapper is SHARED - copy before adding to it
        .registerModule(new HandleModule(registry));  // Handle <-> its bare key

Codec codec = new YamlCodec(mapper);                // build the codec ONCE and share it
Config config = Config.open(path, codec);
config.setValue("data", owner);
```

```yaml
data:
  name: owner
  handles:
    - alpha        # each Handle is one token, not an embedded object
    - beta
```

A value stored as one token has **no sub-paths**, and the binder treats it as a leaf accordingly:

- the lifecycle walk does not descend into it, so whatever it holds internally — a registry, a cache, a live
  entity owned by something else — is never visited, and never fired at a path the file does not have;
- the same fact makes the walk *cheaper*: a config type holding nothing but such values has no reachable
  hook, so it skips the walk entirely.

> **Hooks declared inside such a type never fire.** There is no sub-path for their `ConfigSection` to point
> at, so the walk skips them and logs a warning once per type — put the hooks on the type that OWNS the
> value. See [[Annotations]].

> **The skip-the-walk shortcut needs a `final` type.** A non-final one could be substituted at runtime by a
> subtype the mapper writes as an object of fields after all, so its owner still gets its walk: no hook is
> ever skipped on a guess. (At runtime the walk judges each value by its real class, so a non-final scalar
> value is still stopped at — the `final` requirement only gates the static shortcut.)

> `Map`/`List`/array values are always walked structurally — a *container* type replaced wholesale by a
> custom serializer is outside this rule and is still descended.

→ See also [[Annotations]] · [[@KeyIndex Collections|KeyIndex-Collections]] · [[Codecs and Formats|Codecs-and-Formats]]
