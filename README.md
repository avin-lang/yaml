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
