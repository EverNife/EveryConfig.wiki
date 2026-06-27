# The Dynamic API

The dynamic API operates directly on the canonical `ObjectNode` using dot-separated paths. Typed getters route
through a single coercion seam (`NodeCoercion`), so "what does `getInt` do to a string node" is defined in one
place.

## Set & remove

```java
cfg.setValue("a.b.c", 42);          // auto-vivifies intermediate objects (only objects, never arrays)
cfg.setValue("a.b.c", null);        // a Java null DELETES the entry
cfg.setValue("", someObjectNode);   // replaces the whole root (must be an object)
cfg.setValue("note", "hi", "a comment");   // value + comment in one call

boolean removed = cfg.removeValue("a.b");  // returns true if it existed; drops the subtree's comments
cfg.clear("a.b");                          // alias for removeValue
```

Replacing a container subtree drops the comments of its descendants (they no longer apply).

## Typed getters

Each getter has a zero-default form and a `(path, default)` form:

```java
cfg.getString("name");          cfg.getString("name", "fallback");
cfg.getInt("port");             cfg.getInt("port", 25565);
cfg.getLong("ts");              cfg.getLong("ts", 0L);
cfg.getDouble("ratio");         cfg.getDouble("ratio", 1.0);
cfg.getBoolean("pvp");          cfg.getBoolean("pvp", true);
cfg.getStringList("tags");      cfg.getStringList("tags", defaultList);
cfg.getList("items");           cfg.getList("items", defaultList);
cfg.getUUID("id");              cfg.getUUID("id", fallbackUuid);
```

- `getString` on a **list** joins elements with `\n`; on an object it returns `toString()`.
- `getStringList(path)` returns an **empty list** when absent; `getStringList(path, def)` returns `def` only
  when the path is absent.

> **Legacy long-as-string tolerance.** The numeric getters parse a number stored as a quoted string:
> `getLong("1700000000000")` → the long, `getLong("1.0")` → `1`, `getInt("25565")` → `25565`. An empty string
> reads as the default.

## The absent / null / value trichotomy

These three states are distinct:

```java
cfg.setValue("present", 5);
cfg.getRoot().putNull("explicitNull");   // present, but null

cfg.contains("missing");        // false   — absent
cfg.getValue("missing");        // null
cfg.getInt("missing", 9);       // 9

cfg.contains("explicitNull");   // true    — present but null
cfg.getValue("explicitNull");   // null
cfg.getInt("explicitNull", 9);  // 9       (a null flattens to the default)

cfg.contains("present");        // true    — a real value
cfg.getInt("present");          // 5
```

## Keys, containment & sections

```java
cfg.contains("a.b");                 // does the path resolve?
cfg.getKeys();                       // direct child keys of the root
cfg.getKeys("server");               // direct child keys of "server"
cfg.getKeys("", true);              // DEEP — dotted descendant paths

cfg.getConfigurationSection("a");    // a view, or null if absent / not an object
cfg.getConfigSection("a");           // ALWAYS a (possibly empty) view
```

A `ConfigSection` is a scoped cursor: every method delegates to the owning `Config` with the section's path
prefixed.

```java
ConfigSection db = cfg.getConfigSection("database");
db.setValue("url", "jdbc:...");      // writes "database.url"
db.getInt("pool.size");              // reads "database.pool.size"
db.getSectionKey();                  // "database"
```

## The escape hatch

`getRoot()` exposes the live `ObjectNode` — the single source of truth. Mutate it directly when you need raw
Jackson; the dynamic API and binding both see the change, and unknown keys you add survive every save.

```java
cfg.getRoot().put("rawKey", "set outside the API");
```

→ See also [[Default Values & Comments|Default-Values-and-Comments]] · [[Entity Binding|Entity-Binding]]
