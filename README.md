# yaml

YAML 1.2 for avin: reading and writing YAML text, as a document tree and to a program's own types.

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
