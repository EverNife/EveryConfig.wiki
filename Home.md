# EveryConfig

**One config API. Every format. Comments included.**

EveryConfig is a Jackson-backed configuration library for the JVM. The canonical state of a config is a Jackson
`ObjectNode` tree; a pluggable [[Codec|Codecs-and-Formats]] turns text ⇄ tree, a format-agnostic comment
overlay preserves comments, and typed entity binding is a *derived view* that merges into the tree rather than
replacing it.

- **Group / artifact:** `br.com.finalcraft:EveryConfig` · **Version:** `1.0.1`
- **Root package:** `br.com.finalcraft.everyconfig`
- Pure Java — no Bukkit/Spigot API, no EverNifeCore.

## What can it do?

| Need | Page |
|---|---|
| Add the dependency | [Installation](Installation) |
| Read & write config by path | [The Dynamic API](Dynamic-API) |
| Seed defaults + document them | [Default Values & Comments](Default-Values-and-Comments) |
| Pick a format (YAML/JSON/TOML/JSONC) | [Codecs & Formats](Codecs-and-Formats) |
| Map config to typed objects | [Entity Binding](Entity-Binding) |
| Use `@Key` / `@Comment` / `@Section` / `@Id` / `@PostInject` | [Annotations](Annotations) |
| Store a keyed collection | [@Id Collections](Id-Collections) |
| Save / reload / watch a file | [Lifecycle, Reload & Watching](Lifecycle-and-Reload) |
| How it fits together | [Architecture Overview](Architecture-Overview) |
| Quick reference | [API Cheat Sheet](API-Cheat-Sheet) |
| Surprises to avoid | [FAQ & Gotchas](FAQ) |

## Hello, EveryConfig

```java
Config cfg = Config.open(Paths.get("server.yml"), new YamlCodec());

cfg.setValue("server.host", "localhost");
int port = cfg.getOrSetDefaultValue("server.port", 25565, "the listen port"); // seeds value + comment if absent

cfg.save(); // atomic write; comments + key order preserved
```

Switch the codec and the same code writes TOML, JSON or JSONC:

```java
Config cfg = Config.open(Paths.get("server.toml"), new TomlCodec());
```

> New here? Start with [[Installation]] then [[Quick Start]].
