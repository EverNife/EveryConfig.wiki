# API Cheat Sheet

A one-page reference. See the linked pages for detail.

## Open / lifecycle — [[Lifecycle, Reload & Watching|Lifecycle-and-Reload]]

```java
Config cfg = Config.open(path, codec);   // ABSENT / EMPTY / PARSE_FAILED_BACKED_UP / OK
Config cfg = Config.open("settings.yml");             // codec from the extension (String|File|Path)
Config cfg = Config.open(path, codec, BackStore.Durability.FSYNC);  // OS_CACHE (default) | FSYNC
cfg.save();  cfg.saveIfDirty();  cfg.saveAsync();
cfg.reload();                            // OK / ABSENT / PARSE_FAILED_KEPT
cfg.onReload(runnable).withAutoReload(Duration.ofSeconds(2));  cfg.stopAutoReload();
cfg.withAutoReload(Duration.ofSeconds(2), true);      // also hash content (catch same-size edits)
cfg.close();                             // AutoCloseable
cfg.lastLoadStatus();  cfg.isDivergedFromDisk();  cfg.getLastModified();  cfg.hasBeenModified();
```

> `open(String|File|Path)` derives the codec from the file-name extension and throws `CodecException`
> on a missing/unknown one — it never guesses. Pass a codec to override.

## In-memory & cross-format

```java
Config mem = Config.inMemory();          // full typed/POJO API, no file; save() throws
Config raw = new Config();               // no codec at all — native values only (scalar/Map/list/JsonNode)

Config cfg = Config.open("server.yml");
cfg.save(new JsonCodec());               // one-shot persist as JSON; live codec stays YAML
cfg.changeCodec(new TomlCodec());        // switch the format for every subsequent save()
```

> `inMemory()` binds `InMemoryCodec`, so `setValue(path, pojo)`, `mergeValue(path, pojo)`,
> `getValue(path, type)` and the annotations all work — but there is no text format, so `save()` throws.
> `save(Codec)` writes the
> tree once in another format to the same file without touching the file name (a later
> extension-inferred `open` would pick the name's codec, not the one you saved with).

## Set / remove — [[The Dynamic API|Dynamic-API]]

```java
cfg.setValue(path, value);               // null value deletes; auto-vivifies objects
cfg.setValue(path, value, comment);
cfg.removeValue(path);               // boolean
```

## Typed getters

```java
getString  getInt  getLong  getDouble  getBoolean  getStringList  getList  getUUID   // + (path, default) forms
getValue(path)        // unwrapped scalar / node
getNode(path)         // raw JsonNode or null
```

> `getString` on an object node returns the default (never the raw JSON); on an array it joins the
> elements with newlines. `getUUID(path)` and `getUUID(path, def)` are both tolerant — a malformed or
> absent value yields `null`/the default, never throws (like the numeric getters).

## Keys / sections

```java
cfg.contains(path);
cfg.getKeys();  cfg.getKeys(path);  cfg.getKeys(path, true /*deep*/);
cfg.getConfigSection(path);          // always a view; use cfg.contains(path) for existence
cfg.getRoot();                       // live ObjectNode escape hatch

cfg.pinFirst(path);  cfg.pinLast(path);  cfg.unpin(path);   // float/sink a key within its level on save
cfg.pin(path, KeyOrder.Zone.LAST);   // explicit form (FIRST | NORMAL | LAST)

// ConfigSection: sub-path forms + SELF forms (operate on the section's own path — no getConfig()/getPath())
ConfigSection sec = cfg.getConfigSection("a.b");
sec.getValue(Type.class);  sec.getList(Type.class);  sec.getNode();  sec.exists();  // self reads (Class / no-arg)
sec.setValue(pojo);  sec.mergeValue(pojo);  sec.setComment("…");                    // self writes (single-arg)
```

> `pinLast`/`pinFirst` keep a key at the bottom/top of its level (`unpin` clears it) — an in-memory policy,
> re-assert it per run; best-effort per codec (YAML/JSONC full; TOML never moves a scalar past a table; JSON
> keeps live-tree order). A `ConfigSection` self write is one-arg (`setValue(Object)`) and targets the section
> itself; pass a sub-path (two args) for a child.

> The path separator is fixed at `.`. A key that itself contains a dot is escaped with a backslash, so
> `rates.usd\.brl` addresses the single key `"usd.brl"` under `rates`; `\\` is a literal backslash. The
> escape is a no-op for ordinary keys.
>
> ```java
> cfg.getDouble("rates.usd\\.brl");    // reads the key "usd.brl" under "rates" (Java string: \\ → \)
> ```

## Defaults & comments — [[Default Values & Comments|Default-Values-and-Comments]]

```java
cfg.getOrSetValueIfAbsent(path, def);
cfg.getOrSetValueIfAbsent(path, def, comment);   // seeds comment if absent
cfg.getOrMergeValue(path, def);                  // field-level get-or-seed: each missing field of def is added, the file wins for fields it has
cfg.getOrMergeValue(path, def, target);          // ... reading the result into target
cfg.setComment(path, text);                     // authoritative (CommentType.BLOCK default)
cfg.setDefaultComment(path, text);              // set-if-absent
cfg.getComment(path);  cfg.getComment(path, CommentType.SIDE);
cfg.setHeader("line1", "line2");  cfg.setDefaultHeader(...);  cfg.getHeader();  cfg.clearHeader();  // file header
cfg.setFooter(...);  cfg.setDefaultFooter(...);  cfg.getFooter();  cfg.clearFooter();               // file footer
cfg.setValueIfAbsent(path, value);  cfg.setValueIfAbsent(path, value, comment);  // void seed
MigrationResult r = cfg.migrateKey(oldPath, newPath);  // moves data + the key's whole comment subtree
// r: MOVED | SAME_PATH | INVALID_ROOT | ALREADY_MIGRATED | SOURCE_ABSENT   (r.moved() for the only mutating case)
```

Vertical spacing (blank lines above an entry) — a rendering policy plus a per-path directive:

```java
cfg.withBlankLineBeforeComments(1);       // 1 blank above every COMMENTED root key (off by default)
cfg.withBlankLineBeforeComments(1, 2);    // ... reaching down to depth 2
cfg.withCommentStyle(CommentStyle.of(2, 1));  cfg.getCommentStyle();
cfg.setComment(path, "\n\ntext");         // directive: 2 blank lines above THIS path, at any depth
cfg.setBlankLinesBefore(path, 3);  cfg.setBlankLinesBefore(path, 0);  cfg.getBlankLinesBefore(path);
```

> The policy floors only a **commented** entry, never the first one emitted in its block, never a list
> element, and never tightens what the file already had (`max(stored, policy)`). Like a pin it is in-memory:
> re-assert it at startup, it survives `reload()`, nothing is written to mark it. Once emitted, though, the
> blank lines ARE file data — lowering the policy will not remove them, `setBlankLinesBefore(path, 0)` will.

> `migrateKey` is safe to run unconditionally on every startup: the returned `MigrationResult` tells a
> real move (`MOVED`) from a benign re-run (`ALREADY_MIGRATED`, source already moved) and from a likely
> typo (`SOURCE_ABSENT`, neither side exists). When both paths exist the source overwrites the target
> (`MOVED`).

## Binding — [[Entity Binding|Entity-Binding]]

```java
T pojo = cfg.loadAs(Type.class, codec);                 // bind whole tree + @PostLoad
T sub  = cfg.getValue("a.b", Type.class);            // bind a subtree (codec from open())
T sub  = cfg.getValue("a.b", Type.class, codec);    // ... or an explicit codec
EntityBinder<T> b = cfg.bind(Type.class[, codec][, opts]); // b.read(""); b.write("", pojo); b.lastLoadIssues();
cfg.setValue(path, pojo);                               // a POJO setValue REPLACES the subtree at the path
cfg.mergeValue(path, pojo);                             // merge instead — unknown keys under the path survive
cfg.mergeValue(path, pojo, comment);                    // ... and seed the path's comment if absent

BindResult<T> r = cfg.loadAsResult(Type.class, codec);  // also: b.readResult("")
r.value();  r.issues();  r.hasIssues();                 // issues travel with the value

BindOptions.defaults()
    .withCoercion(BindOptions.Coercion.STRICT)          // or LENIENT (default)
    .withObsoletePolicy(BindOptions.ObsoletePolicy.COMMENT_OUT);  // PRESERVE (default) | REMOVE | COMMENT_OUT
```

> `getValue`'s 2-arg form needs a codec from `open()` (else `IllegalStateException`); an absent path
> binds a POJO's defaults (and reads `null` for a scalar, container or custom-deserialized type), a root path (`""`/`null`) binds the whole tree.
> `COMMENT_OUT` keeps the obsolete key but stamps a deprecation block comment — LOSSLESS codecs only
> (degrades to `PRESERVE` on a NONE/LOSSY codec).

## Self-describing types — [[Self-Describing Types|Self-Describing-Types]]

```java
class Coord { @JsonValue String enc(){…} @JsonCreator static Coord of(String s){…} } // Jackson-native, zero registration
// @JsonValue returning a Map<String,Object> (+ @JsonCreator taking a Map) = a structured/object form
mapper.addMixIn(Foreign.class, Mixin.class);           // same @JsonValue/@JsonCreator on a mixin for a type you can't edit
// needs a codec-backed Config; getValue(path) without a type token still returns the raw string/map
```

## `@KeyIndex` collections & compact element form — [[@KeyIndex Collections|KeyIndex-Collections]]

```java
cfg.setValue(path, collection);                       // auto key-major when the element type has @KeyIndex
List<T> back = cfg.getList(path, Type.class);          // detects the indexed section by node shape
BindResult<List<T>> r = cfg.getListResult(path, Type.class);  // the list + read issues

// a distinct compact form for a list element (rich solo, compact in a list):
//   @EveryConfigCompactValue String toLine()  +  @EveryConfigCompactCreator static T fromLine(String)
cfg.setValue(path, listOfT);                          // auto-writes one compact string per element (like @KeyIndex)
List<T> back2 = cfg.getList(path, Type.class);         // tolerant: reads a string OR an object element

// a type you cannot annotate: attach a resolver to the codec (per-codec, no global registry)
new YamlCodec(mapper, resolver);                       // CompactElementResolver -> CompactElementCodec<T> (encode/decode), or null
```

## Annotations — [[Annotations]]

```
@Key(value, transformCase)   @Comment(value, mode)   @Section("a.b")   @KeyIndex   @PostLoad
KeyTransformCase.{NONE, KEBAB_CASE, SNAKE_CASE, CAMEL_CASE, UPPER_CAMEL_CASE}
CommentMode.{OVERRIDE, SET_IF_ABSENT}

@JsonNaming(KeyCaseStrategy.Kebab.class)   // class-wide case (or .Snake); a field @Key overrides it
@JsonNaming(KeyCaseStrategy.Snake.class)
```

## Semantic rules — [[Semantic Rules|Semantic-Rules]]

```java
config.withRuleEngine(StandardRules.engine());   // jakarta + @Explicit/@OneOf/@Unique; NONE switches all off
config.withRulePolicy(RulePolicy.defaults()
        .withSeverity(RulePolicy.Severity.LOG)              // FILE data; null = follow the bind's Coercion
        .withDefaultViolations(RulePolicy.Severity.REPORT)  // the entity breaking its own rule; THROW by default
        .withCorrections(true));                            // let a handler rewrite what it rejected
config.withRuleComments(true);                   // fold each rule's own text into the field's comment

config.hasRuleFixes();   config.clearRuleFixes();           // "the load repaired something" -> save() to keep it
```

```
jakarta   @NotNull @Null @NotBlank @NotEmpty @Size @Digits @Min @Max @DecimalMin @DecimalMax
          @Positive @PositiveOrZero @Negative @NegativeOrZero @Pattern @Email @AssertTrue @AssertFalse
          @Past @PastOrPresent @Future @FutureOrPresent
own       @Explicit   @OneOf(value, provider, ignoreCase)   @Unique
yours     @ConfigRule(MyHandler.class) on your own annotation - fires with no setup line
review    @RuleReview method / RuleReviewer -> accept | override | correct | report | fail
```

```java
// introspection: no Config, no ObjectMapper, no file
for (RuleSite site : RuleModel.of(MyConfig.class, StandardRules.JAKARTA)) {
    site.path();   site.rule();   site.valueType();   site.comment();   site.defaultValue();
}

// judging outside a bind: you say where the value lives and where it came from
RuleEvaluation outcome = RuleEvaluator.of(StandardRules.engine()).withPolicy(policy)
        .evaluate(site, config.getConfigSection(key), value, ValueSource.FILE, owner);
outcome.findings();   // RuleFinding: violation() severity() message()
outcome.value();      // corrected value, or the value as judged
```

## Codecs — [[Codecs & Formats|Codecs-and-Formats]]

```java
new YamlCodec()   // LOSSLESS   yml, yaml
new JsonCodec()   // NONE       json
new TomlCodec()   // LOSSLESS   toml   (no null)
new JsoncCodec()  // LOSSY      jsonc

CodecRegistry.defaults().forFile("a.toml");   // resolve by extension
```
