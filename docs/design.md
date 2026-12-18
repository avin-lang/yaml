# The yaml package: design

`dev.avinlang.yaml` reads and writes YAML 1.2 (revision 1.2.2). It is written in plain avin. The
goal is to be correct against the specification and the official yaml-test-suite, not to read a
convenient subset.

## Architecture

```
text ─► reader ─► scanner ─► tokens ─► parser ─► events ─► composer ─► node tree ─► schema ─► typed decoding
                                                     ▲                                        │
                                                     └──────────── emitter ◄──────────────────┘
```

- **Reader** (inside `Scanner`): the text is decoded once into an `Array[char]` of code points, so
  the scanner looks ahead by index and columns count characters. Line breaks are LF, CR, or CR LF,
  and each reads as LF. A byte-order mark at the start of the stream, or at the start of a line
  between documents, is passed over.
- **Scanner** (`scanner.avin`, `token.avin`): turns characters into tokens (`TokenKind`): stream,
  directive, document markers, block and flow collection starts and ends, `-`, `,`, `?`, `:`,
  anchors, aliases, tags, and scalars with their style and their content already folded, chomped and
  unescaped. Block structure comes from indentation: the scanner keeps a stack of indentations and
  emits a `BlockSequenceStart` or `BlockMappingStart` when a line goes deeper and a `BlockEnd` for
  each level a line leaves. An implicit key (`key: value` with no `?`) is only known to be a key
  once its `:` is seen, so the scanner remembers where each one could have begun (a "simple key")
  and inserts the `Key` token, and the mapping's start where one opens, before it when the `:`
  comes. A token is handed out only once no key can still be inserted in front of it.
- **Parser** (`parser.avin`): a state machine over the tokens, with a stack of states to return to,
  producing events. It resolves tags against the document's `%TAG` directives, supplies empty
  scalars where the syntax leaves a node out (`key:` with no value, `- ` with no entry, `? a` with
  no `:`), and checks the document-level rules: one `%YAML` per document, no handle declared twice,
  directives only after a document that ended with `...`.
- **Composer** (`composer.avin`, `node.avin`): builds a node tree from the events, resolving aliases
  into shared nodes, every tag through the schema, and checking that keys are unique. See
  [The node tree](#the-node-tree).
- **Schema** (`schema.avin`): the failsafe, JSON and core schemas of chapter 10.
- **Emitter, typed decoding**: later stages. The emitter writes events back to text; typed decoding
  reads a program's own types from a node tree as the json package does.

### Hand-written, not combinators

**The user's decision (2026-12-18):** the scanner and parser are written by hand. The parser
combinator library (avin-lang/parsing) is not used: it is too slow for this, and an earlier attempt
to implement YAML with combinators failed. The exact behaviour is taken from the specification's
productions as the reference implementation (YAMLReference, generated from those productions)
implements them: the indentation `n`, the contexts (block-in, block-out, flow-in, flow-out,
block-key, flow-key), chomping, and the lookahead rules.

The scanner and parser follow the well-known token/event architecture of the C reference parser
for YAML, corrected wherever it departs from 1.2.2; each such correction is listed under
[Departures](#where-the-token-architecture-needed-correcting) below.

## The event model

```
data Event(kind: EventKind, start: Mark, end: Mark)

data EventKind
  StreamStart
  StreamEnd
  DocumentStart(explicit: bool, version: Option[string], tags: Vector[TagDirective])
  DocumentEnd(explicit: bool)
  Alias(name: string)
  Scalar(anchor: Option[string], tag: Option[string], value: string, style: ScalarStyle)
  SequenceStart(anchor: Option[string], tag: Option[string], style: CollectionStyle)
  SequenceEnd
  MappingStart(anchor: Option[string], tag: Option[string], style: CollectionStyle)
  MappingEnd
```

- `DocumentStart.explicit` is whether the document began with `---`; `version` is its `%YAML`
  directive's version (`"1.2"`); `tags` are its `%TAG` directives. `DocumentEnd.explicit` is
  whether it ended with `...`.
- `ScalarStyle` is `Plain`, `SingleQuoted`, `DoubleQuoted`, `Literal` or `Folded`;
  `CollectionStyle` is `Block` or `Flow`.
- An anchor is the name without `&`, an alias the name without `*`.
- A tag is resolved to the full tag: `!!str` is `tag:yaml.org,2002:str`, `!local` is `!local`, a
  `%TAG`-declared handle is replaced by its prefix, `%`-escapes are decoded, a verbatim `!<…>` tag
  is taken as written, and the non-specific `!` is `"!"`. A node with no tag written has `None`.
  Choosing a tag for an untagged node is the schema's job, not the parser's.
- A node left out by the syntax is an empty plain scalar, `Scalar(None, None, "", Plain)`.

The API:

- `events(text) -> Result[Vector[Event], YamlError]`: the whole stream, or its first error.
- `Parser(text)` with `next() -> Result[Option[Event], YamlError]`: pull one event at a time;
  `None` after `StreamEnd`. After an error every later call returns the same error.
- `lazyEvents(text) -> LazyList[Result[Event, YamlError]]`: the stream as a lazy list.

### Lazy lists

The library's `LazyList` (`library/avin/lazy_list.avin`) fits the event stream: `LazyList.unfold`
over a `Parser` gives a list whose events are read from the text only when the list is walked that
far, and memoized, so the list can be walked more than once. Because a stream can fail part-way,
its elements are `Result[Event, YamlError]` and an error is the last element. The parser itself is a
pull parser, since the composer and a streaming decoder want to pull one event at a time without
allocating list cells; `lazyEvents` is the lazy view over it, and `events` the strict one.

## The node tree

```
data Node(kind: NodeKind, tag: string, anchor: Option[string], start: Mark, end: Mark)

data NodeKind
  Scalar(value: string, style: ScalarStyle)
  Sequence(items: Vector[Node], style: CollectionStyle)
  Mapping(entries: Vector[(Node, Node)], style: CollectionStyle)

data Document(root: Node, version: Option[string], tags: Vector[TagDirective],
              explicitStart: bool, explicitEnd: bool, start: Mark, end: Mark)

data Schema
  Failsafe
  Json
  Core

data LoadOptions(schema: Schema = Core, maxAliasNodes: int = 1000000)
```

A `Node` has the shape of an `Event`: what it is (`kind`), and what every node has beside it. Every
node's `tag` is resolved in full, so a program never meets a node without one. A scalar keeps its
content as text and is read by its tag; a mapping keeps its entries in the order written.

The API:

- `load(text, options) -> Result[Node, YamlError]`: the root of a stream of at most one document;
  a second document is an error at its start, and a stream with no document is an empty plain
  scalar (`!!null` under the core and JSON schemas, `!!str` under failsafe).
- `loadAll(text, options) -> Result[Vector[Node], YamlError]`: every document's root.
- `documents(text, options) -> Result[Vector[Document], YamlError]`: every document with its
  directives and markers.
- `Composer(text, options)` with `next() -> Result[Option[Document], YamlError]`: one document at a
  time; `None` after the last; after an error every later call returns the same error.
- On a `Node`: `isNull`, `asBool`, `asLong`, `asInt`, `asBigInt`, `asReal` (each `None` where the
  tag is not that type's), `asString` (a `!!str`'s content), `text` (any scalar's content),
  `asVector`, `asEntries`, `get(key: string)` (the entry whose key is that `!!str`), `get(key:
  Node)` (the entry whose key is equivalent), `get(index)`, `apply` for each (a trap where there is
  none), `has`, `keys`, `size`, `isScalar`/`isSequence`/`isMapping`, and `equivalent(other)`.
- The tags as constants: `strTag`, `seqTag`, `mapTag`, `nullTag`, `boolTag`, `intTag`, `floatTag`.

### Resolving tags

- A node tagged with the non-specific `!` is `!!str`, `!!seq` or `!!map` by its kind; so is an
  untagged quoted or block scalar, or an untagged collection, in every schema.
- An untagged plain scalar: under **failsafe** it is `!!str`. Under **JSON** it must be `null`,
  `true`, `false`, `-?(0|[1-9][0-9]*)` (`!!int`) or that with a fraction or exponent (`!!float`);
  anything else, the empty scalar included, is an error. Under **core** it is `!!null` for `null`,
  `Null`, `NULL`, `~` and the empty scalar; `!!bool` for `true`/`false` in their three cases; `!!int`
  for `[-+]?[0-9]+`, `0o[0-7]+` and `0x[0-9a-fA-F]+`; `!!float` for `[-+]?(\.[0-9]+|[0-9]+(\.[0-9]*)?)
  ([eE][-+]?[0-9]+)?`, `[-+]?\.(inf|Inf|INF)` and `\.(nan|NaN|NAN)`; anything else is `!!str`.
- A written tag is kept. Under the core and JSON schemas a scalar tagged `!!null`, `!!bool`,
  `!!int` or `!!float` must have one of that type's forms in the schema (`!!float` also takes an
  integer's), or it is an error at the node; other tags (`!point`, `!!set`, a `%TAG` prefix's) are
  not checked. In every schema `!!seq` and `!!map` on a scalar, and a scalar's tag or the other
  collection's on a collection, are errors.
- `asLong` reads an `!!int` in any core form (`0o17` is 15); a value beyond a `long` is `None` there
  and whole in `asBigInt`. `asReal` reads `.inf` and `.nan`, and a decimal too large to be finite is
  an infinity.

YAML 1.1's other words (`yes`, `on`, `0b1`, `1_000`, sexagesimals) and the `<<` merge key are not
part of 1.2's schemas and read as strings.

### Anchors and aliases

An alias is the node its anchor names: the same `Node` value, anchor and marks included, so a tree
is no larger than its text. An anchor names the latest node written with it before the alias
(`&a [&a x, *a]` is `[x, x]`); anchors do not carry into the next document. An alias with no anchor
before it is an error at the alias. An alias inside the node it names (`&a [*a]`) is an error: a
node tree of immutable values cannot hold a cycle, and a cyclic document has no JSON-like reading.

**The alias limit.** A program that walks, converts or writes out a tree visits every node an alias
stands for, so a few lines (the "billion laughs" document, nine levels of nine aliases) can stand
for a billion nodes. Each alias counts the nodes of what it names, counting through the aliases
inside it, and a document whose aliases together stand for more than `maxAliasNodes` (default one
million) is an error at the alias that passes it. Nodes written out count for nothing, so a large
document with no aliases is never refused; the count starts again in each document.

### Unique keys

Two equal keys in one mapping are an error at the second, where an alias key is reported at the
alias. Keys are equal as YAML compares nodes (`Node.equivalent`): the same tag, and for scalars the
same value of it (`1` and `0x1` are one `!!int`, `~` and the empty scalar one `!!null`, `1.0` and
`1.` one `!!float`, `.nan` equal to itself), sequences equal item by item, mappings equal entries in
any order; style, anchors and marks do not count. Each mapping keeps a set of its keys' canonical
texts, so the check costs one hash lookup per key.

## Positions and errors

`Mark(offset, line, column)`: the offset in characters from the start of the text, counted from
0; the line and column counted from 1, the column in characters. Every event carries the marks
where what it stands for begins and ends; an empty scalar the syntax supplies has both at the place
it was inferred.

`YamlError(message, mark)` names what is wrong and where; it displays as `<message> at line L,
column C`. The scanner and parser never trap on bad input: every failure is a `YamlError` value.
The test suite checks this by parsing every prefix of every case in the yaml-test-suite.

Characters outside YAML's printable set (c-printable) are an error at the character, in content and
in comments alike.

## Where the token architecture needed correcting

These are the places the classic scanner/parser departs from YAML 1.2.2, and what this one does:

- **Implicit keys in flow mappings** may span lines, and their `:` may come on a later line
  (`{"a"\n: b}`); in a flow sequence's single-pair mapping and in block context an implicit key is
  one line and at most 1024 characters. A key dropped for spanning lines in a flow sequence makes
  its `:` an error rather than an empty key.
- **JSON-like keys** (a quoted scalar or a flow collection) may be followed by `:` with no space
  in a flow collection, even after a line break (`{"a"\n:b}`).
- **Empty keys** in flow collections (`{: b}`, `[: b]`) are read.
- **Tabs**: a tab may separate tokens but never indent. A tab in a block's indentation before
  content is an error; so is a tab between `-`, `?` or `:` and a block collection that starts on
  the same line (`-\t- a`); a tab where a block scalar's or a quoted scalar's continuation line
  needs indentation spaces is an error.
- **Flow content lines** must be indented more than the enclosing block, counting spaces only.
- **Block scalars**: a top-level block scalar's content may start in column 1; a last line of only
  spaces is an empty line ended by the end of the text; a leading empty line with more spaces than
  the first content line is an error; `|0` is an error.
- **Anchors** take every non-space character but the flow indicators, so `&a:` names `a:`.
- **`-` alone in a flow collection** (`[-]`) is an error, since a plain scalar may begin with `-`
  only before a safe character.
- **Documents**: directives must follow a document that ended with `...`; content may not follow
  `...` on its line; `--- a: b` is an error since a block collection may not start on the `---`
  line; a bare document may follow `...`.
- **Reserved directives** (`%FOO`) are passed over.

## The yaml-test-suite

The official suite (github.com/yaml/yaml-test-suite, data release `data-2022-01-17`, MIT licence) is
vendored under `tests/suite/` with its `LICENSE`: for each case only `in.yaml`, `test.event`, `in.json`, the
`error` marker and the `===` name. `tests/suite.avin` writes our events in the suite's notation
(`+STR`, `+DOC ---`, `+MAP {} &a <tag>`, `=VAL :plain`, `=ALI *a`, …) and compares them with
`test.event`; a case with `error` must fail.

**All 402 cases pass** (307 that must parse, 95 that must fail). There are no pinned failures.

Each case's `in.json`, where the suite gives one, is vendored too. `tests/compose_suite.avin` loads
every case that must parse and compares each document's tree, read as JSON (null, booleans, numbers
by value, strings, arrays, objects by key), with it: all 279 such cases match. Every case that must
parse also composes, but two: `2JQS` (two empty keys) and `X38W` (the alias key `*a` is the first key
again) are valid event streams whose mappings repeat a key, which 1.2 forbids of a node tree, and
the test requires their duplicate-key error. Every prefix of every case composes or fails without a
trap.
