# yaml

YAML 1.2 for avin: reading and writing YAML text, as a document tree and to a program's own types.

## Loading

`yaml.load(text)` reads a document into a tree of nodes, each with its tag resolved by YAML 1.2's
core schema; `yaml.loadAll(text)` reads every document of a stream:

```
import dev.avinlang.yaml

val config = yaml.load("name: app\nport: 0x1F90\nhosts: [a, b]").ok.get
println(config("name").asString.get)
println(config("port").asLong.get)
println(config("hosts").size)
```

prints `app`, `8080` and `2`. Aliases share the node their anchor names, a key written twice in a
mapping is an error, and `yaml.load(text, LoadOptions(schema = Schema.Json))` or `Schema.Failsafe`
(both imported from `dev.avinlang.yaml`) choose the other schemas.

## Writing

`yaml.dump(node)` writes a tree back to YAML text, `yaml.dumpAll(nodes)` a stream of documents, and
`yaml.emitEvents(events)` an event stream:

```
import dev.avinlang.yaml

val doc = yaml.load("a: &x [1, 'true', \"two\\nlines\"]\nb: *x").ok.get
println(yaml.dump(doc).ok.get)
```

prints the same tree, each scalar in its own style where it can be, the shared list once with its
anchor and then as an alias:

```
a: &x [1, 'true', "two\nlines"]
b: *x
```

A string that would read back as another type is quoted, text of several lines in block context
becomes a literal block, and `DumpOptions` (imported from `dev.avinlang.yaml`) sets the indentation,
the width long scalars fold at, a block or flow style for every collection, and document markers.

## A program's own types

A type that says `derives YamlEncoder, YamlDecoder` is read from a document and written back as one,
a mapping of its fields by name:

```
import dev.avinlang.yaml
import dev.avinlang.yaml.{YamlDecoder, YamlEncoder}

data Server(host: string, port: int, tls: bool = false) derives YamlEncoder, YamlDecoder

data Config(name: string, servers: Vector[Server], owner: Option[string]) derives YamlEncoder, YamlDecoder

val text = "name: app\nbase: &b {host: a.example, port: 80}\nservers:\n  - *b\n  - host: b.example\n    port: 443\n    tls: true\n"
val config = yaml.decode[Config](text).ok.get
println(config.servers(1).port)
print(yaml.encode(config).ok.get)
println(yaml.decode[Config]("name: app\nservers:\n  - {host: a, port: eighty}\n").err.get)
```

prints `443`, then the value written back, its aliases spelled out:

```
name: app
servers:
  - host: a.example
    port: 80
    tls: false
  - host: b.example
    port: 443
    tls: true
owner: null
```

and then the error, with its path and the line and column of the node at fault:

```
servers[0].port: expected an int, found a string at line 3, column 21
```

- **Reading** takes the fields in any order and skips a key no field has. A field absent from the
  document takes its default, or `None` for an `Option`, or its type's `Missable.whenMissing`;
  any other is the error *missing field*, at the mapping. `null` (`~`, or `key:` with nothing
  after it) is `None`.
- **A scalar is read by the tag the schema gave it**: an `int` field takes an `!!int` in any core
  form (`0x1F`, `0o17`), a `real` a `!!float` or an `!!int`, and a `string` only a `!!str`, so
  `version: 1.10` is refused with a hint to quote it. Under `Schema.Failsafe` every scalar is a
  string. An alias reads as the node its anchor names.
- **The types**: `bool`, `int`, `long`, `real`, `string`, `BigInt`, `BigDecimal`, `Option`, `Vector`,
  `List`, `Set`, `HashSet`, `TreeSet` (a sequence, or a `!!set`), `Map`, `HashMap`, `TreeMap` (a
  mapping, whose keys may be any of these types, collections included), `Node` (the node as it is),
  and every type deriving them, generic and recursive ones included. A type of several variants
  writes its variant's name under `type` first.
- `@YamlKey(name)` renames a field or a variant, `@YamlTag(key)` names a type's discriminator key,
  `@YamlOmit` leaves a field unwritten and unread, and `@YamlOmitNone` leaves a field out where it
  is `None`; `yaml.encode(value, omitNone = true)` does so for every field.
- `yaml.encode(value, options)` writes through `dump` with its `DumpOptions`, `yaml.encodeAll` one
  document per value, `yaml.toTree(value)` the node tree; `yaml.decode[A](text, options)` reads
  with `LoadOptions`, `yaml.decodeAll[A]` every document, and `yaml.decode[A](node)` a tree or a
  part of one. An error's `path` (`pathText()`, `servers[0].port`) runs from the value decoded.

## Events

`yaml.events(text)` reads a YAML stream into its events, or the first thing wrong with it, with
its line and column:

```
import dev.avinlang.yaml

yaml.events("a: [1, 2]") match
  Ok(events) -> println(s"${events.length} events")
  Err(e) -> println(e)
```

`yaml.Parser(text).next()` pulls one event at a time, and `yaml.lazyEvents(text)` is the stream as
a lazy list. The parser passes every case of the official yaml-test-suite. The design is in
`docs/design.md`.
