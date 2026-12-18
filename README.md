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
