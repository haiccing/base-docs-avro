# base-docs-avro

The base family's type system in AVRO: core types and their variants, named by URI, their schemas, the registries.

Every value the family keeps has an AVRO schema. A type is named by a
URI, unique in the family; its AVRO full name is derived from it
behind the scenes; a fingerprint names a schema across families. A
core type is declared once in the family; its variants carry more or
less detail, by use, and AVRO reads one as another. The modules:
`mycelium-avro`, the schemas; `mycelium-value`, a value's bytes; how a
URI and a data name are written: `base-docs-uri`.

## Links

- [test](test/)
- [test-reports](test-reports/)
- [modules](modules/)

## Why AVRO

Brought forward, to develop with from the ground up, for the size, the
data contracts in place and the RPC server; it is the data contracts,
not containers only.

- **Smaller**: measured on records shaped like ours, AVRO's binary is
  about 2 to 2.7 times smaller than JSON per record, the single-object
  header included (279 B to 133 B; 225 B to 84 B with small fields
  only); 1.2 times once deflated together, random GUIDs not compressing.
- **Namespaced, without a registry's limits**: without the limiting
  rules of the AVRO schema registry as often encountered; "The
  registry".
- **One schema, every form**: a document in git stays JSON, a record in a
  topic is AVRO's binary, both typed by the same schema.

## Our AVRO profile

The subset of AVRO the family uses (AVRO is in a way too sophisticated
for mainstream use, so what is often labelled AVRO is a very restricted
subset, especially with a schema registry):

- **Used**: named records; enums; arrays; maps; `["null", T]` unions;
  `timestamp-millis`; our logical types, `base64` and `json`, on named
  records (`json`) and bytes (`base64`); resolution by core name ("Is and
  is-like"); one level of composition ("Data shapes").
- **Not used until decided**: a new logical type on a primitive (its
  name is lost on it), beyond `timestamp-millis` (on `long`) and
  `base64` (on `bytes`); unions of several named types; aliases but a rename;
  deeper composition; AVRO's JSON encoding for documents ("Documents
  stay plain JSON").

## The family

The scope of consistency across the whole, `base` at the moment; a new
family means import and export across a boundary.

- **The core types are a family's**: within it, a schema's URI is
  unique ("Fingerprints"); variants read as AVRO reads them, is-like
  where asked. A new version of a type in the family is a new type
  name ("Fingerprints").

## Data shapes

The shapes JSON data keeps, so that every value has an AVRO schema.
Rules for what is written from now on; checked once the schemas are
there.

- **An object is a record or a map, never both**: a record has known
  fields; a map has data keys only, its values one type. Fixed fields
  with open keys beside them become a field holding a map
  (`{"size":3,"nodes":{...}}`).
- **An array holds one type**: no tuples, no mixed items; a record with
  named fields instead.
- **A field has one shape**: one of a value or a record is fine; never
  sometimes one array or map and sometimes another.
- **Absent and `null` mean the same**: a missing field takes its
  default; nothing hangs on the difference.
- **Integers up to 2^53**; ids and counters beyond, strings.
- **No free-form JSON, no "any"**, but as an encapsulated type: every
  field of a concrete type; JSON only as a JSON encapsulated type (below),
  its content of a declared type. A value whose type is not in the
  structure names it: a record its value's by URI, in its headers ("Data
  in motion is fully self-contained"), an attachment its content's by
  its `type`.
- **All data within an mrepo is under schema contract**: whatever its
  form (JSON, JS, AVRO or anything else), data on record needs a
  schema, a file in a layer as much as a record in a stream. The schema
  is how the data is worked with, read and written by its type, not a
  check (we fail on an inability to function, never on a check inside);
  the `avro` layer is its entry point.
- **Every data record a data change record, in the record envelope**,
  all the data records written now, as they are streaming data, since
  no higher-level data structures are defined yet: the base `record`,
  its value of the type named in the record itself, its headers ("Data
  in motion is fully self-contained"). **Within an mrepo**: the rule is
  an mrepo's; a package, a higher-level data structure, external and
  trusted, is not under it. Once there are higher-level data structures
  there will be more of a mixture, the Kafka record still the preferred
  mode of transport.
- **`base` runs on data change records**: inside an mrepo every datum is
  a topic of data change records; nothing is kept there as a file. A
  package's files (its hooks, its types, its pages) are converted to
  records as they cross in (`lay`, the registry's `load`). The
  constraint of the platform's build and boot, its data in motion layer
  (`base-docs-haicc`, `boot`). Built: the `runtime` layer's identity and
  service state; and (the second part) the hooks, the manifest of the
  packages placed, the active protocols, the links' index, the registry
  link, the types held (an mrepo's `avro/types`, the registry's `main`),
  each one topic read by its latest record, its variant laid in. Not
  yet: the `info` layer.
- **The record a data container naming its content's type**, a data
  container, not a data structure (a type of JSON container), subtyped
  against a container type because that is what handlers recognise and
  how it is physically stored: where it is (`topic`, `offset`), when it
  was made (`timestamp`), its payload (`key`, `value`) described by its
  `headers`. Its base holds no value: a reader with the base reads the
  container, its headers among it, the value then by its type; a record
  with its value of a known type is a composition, named by the rule
  (`haiccing/base-package-runtime/request/record`, "Names"). Built:
  every record written names its value's type,
  `"headers": { "valueType": "haiccing/base-package-runtime/request" }`.
- **The headers, a map of `json`, keyed by a subtype's variant name**: a
  header's value a JSON value, of the declared subtype of `json` its key
  names; the key a type name, which lets a handler be mapped: the
  subtype's variant name (the part of its URI before its core name
  `json`) in data-name form, unique among the family's `json` subtypes
  (within the family's scope, one namespace for external use; inside, a
  type's internal URI keeps its package). Today one: `valueType`, of
  `haiccing/base-package-runtime/value-type/json`, a declared type's
  internal URI. The key's uniqueness check is not built ("Core types").
- **JSON encapsulated types**: `json`
  (`haiccing/base-package-runtime/json`) a base type, physically JSON,
  its content typed by a declared subtype (`<variant>/json`), which says
  what its value is and is what its handler is mapped by; the mechanism
  attachments of JSON will use. In the record form: a named record of
  one string, `text`, its logical type `json` (`mycelium-avro`): in JSON
  and in memory the value itself, in AVRO's binary its JSON text, byte
  for byte a string's. The record form keeps a subtype's name, so its
  fingerprint is its own (a logical type on a primitive loses its name
  in `avsc`); a subtype's `of` (`value-type/json`: `avro/string`) says
  what its content reads as, outside the contract form and the
  fingerprint, read by the declaring package's test.
- **A type logical, a physical form the storage's or a container's**: a
  declared type is logical, what the data means; a physical form is the
  storage's (an encoding per storage) or a container's description of
  its payload, written when it can vary. Built: the value's logical
  type; a record's storage by a declared variant of the record:
  `stream/record`, a record of a stream, kept in folders by its offset's
  digits, what a topic's variant names (`request/stream/record`) so that
  code that does not know the topic reads it by its storage
  (`base-docs-xpath`, "Structure at a medium transition"); any other
  record, a flat topic. A key's physical type not yet.
- **One level of composition**: a contract one data structure with its
  metadata, `request/record`; variants within a structure by an AVRO
  union, future: a union lets a handler determine the exact type and
  invoke a specific handler if needed.
- **A delete, a tombstone**, a general mechanism, not just protocol or
  link: a record with no value says its topic's datum is gone; so a
  composed `<type>/record`'s `value` is `["null", T]`. Built: the
  composer in the runtime package's `types` test, the packages' tests
  composing the same; every reader of a topic's latest treats a
  tombstone as none.
- **A document topic, updated by an array of changes**: a topic whose
  value is a document keyed by name (the active protocols, the hooks,
  the types held) is changed by an array of `{ key, value }`: its latest
  record's value parsed, each key set, a `value: null` deleted from the
  document, the result written as a new record. Its value's type a
  named record of one field holding the map (or, for the links' index,
  the array): AVRO names neither maps nor arrays, and an object with the
  array as its one property is like the array; declared by the package
  whose concern its content is (`hooks` and `link-index` the runtime
  package's, `active-protocols` the protocol package's, `held-types` the
  registry's). Built: `mycelium-topic-folder`'s `update(reader, topic,
  valueType, field, changes)`, the new record returned for the caller to
  write by its own writer, reading what is committed: the active
  protocols and the types held changed so (by their actions, `updateOf`:
  `merged` on the latest read through `exec.xpath`); the hooks a
  document replaced whole as they are laid. The links' index is not
  changed so: it is to be generated from all the links; until that
  selection is built, its helper adds and removes a link by its mount
  point (`base-docs-package`, `mrepo/links`).
- **Offsets independent of commits**: a record's offset is given where
  it is written, `max(now, last + 1)` (under the folder's lock on disk,
  the writing process's clock in a layer), so any number of records go
  between commits (config changes one commit per consistent change,
  requests depending on activity; the tuning out of scope here, so no
  design constrained by it); a repeat appends, identical records
  allowed, a few doing no harm. Built: `mycelium-topic-folder`'s `next`,
  by `tick`, the writing process's clock.
- **A topic is a folder**, and will remain one for `base`, the vehicle for
  exchange on a swarm member and between a member and its host: records
  named by their offset in a folder, on disk or in a layer; its code a
  module of its own, `mycelium-topic-folder`. Built: the streaming
  folder, its lock and buckets, and the record helpers (`record`,
  `pathOf`, `next`, `latest`, `update`, and `merged`, the change apart
  from its read) there; `mycelium-container-document` keeps its folder
  of documents. An action reads a topic's latest through `exec.xpath`
  (`mrepo-base-request`'s `latestOf`, `updateOf`: `base-docs-xpath`,
  "XPath everywhere, logically", "Where it holds"); the runtime's own
  code through `latest` and `update`, hardcoded.
- **Variants register structure on topics**, needed for reflection into
  structure: what a topic holds, said in the `avro` layer, so code that
  does not know a topic can reflect on its structure; internal code
  knows its own topics, so does not need to check; code that writes its
  own topics writes by the types it knows. "Internal code" here the
  runtime's own: an action reads even its own topics through
  `exec.xpath`, so a topic an action reads has its variant laid; the
  runtime's own code reads no variant.
- **A variant names what is at its position** (variants are mainly use
  of types, but will include local schema as well; use of types is
  sufficient now): `avro/variants/<position>`, the position as it is
  addressed, its plane's prefix with it, its data the type of what is
  there by its URI,
  `{ "type": "haiccing/base-package-runtime/request/record" }`: a
  topic's records, a folder's files; no fingerprint: fingerprints matter
  between installs, so they are only on the type definition. A local
  schema is not written there: an amended schema is declared as a type
  first ("Every schema a type, every use a variant"). Structure a
  package's setup lays comes with its variants. The registry does not
  gather variants, not in scope at the moment. A topic is declared by
  its variant; a folder with none is a folder, no declared constraints
  (pending and execute).
- **Every schema a type, every use a variant**: an amended schema is a
  type, in `avro/types/` at its URI ("Names": a variant named from its
  base), held as any type is; its use is the entry at its position in
  `avro/variants/`, naming it by URI, never a schema. A declared variant
  where it has a meaning of its own (`hook/script`, a hook, not any
  script), its own name and fingerprint; a composition (`request/record`)
  by the rule, not declared.
- **Built, the variants** (the second part):
  the variant's type, `haiccing/base-package-runtime/variant` (`{ type }`,
  a type's URI); the runtime package's setup lays, in every mrepo it is
  in, the three request topics' (`avro/variants/haicc/inbox`,
  `/haicc/outbox`, `/request/done`, each `{ "type":
  "haiccing/base-package-runtime/request/stream/record" }`: a stream's
  record carrying a request, `stream/record` a declared variant of the
  record by its storage) and the runtime
  layer's (`runtime/identity`, `.../identity/record`;
  `runtime/service-state`,
  `haiccing/base-package-service/service-state/record`;
  `runtime/hooks`, now `.../hooks/record`); none for
  `request/pending/default` nor `request/execute`, folders. Read at
  runtime by XPath, for code that does not know a topic (a topic
  recognised by its variant, `base-docs-xpath`, "Structure
  at a medium transition"), and so by every action that reads a topic
  (`base-docs-xpath`, "Where it holds"); the runtime's own code knows
  its own and does not read them. With the second part, the runtime
  package's also at `protocols`, `packages/manifest`, `links`,
  `avro/types` and `avro/registry/link`, each the composed record of
  its value's type (`.../active-protocols/record`,
  `.../package-manifest/record`, `.../link-index/record`,
  `.../held-types/record`, `.../link/record`); with the runtime
  ring's first step, at `xpath/log`,
  `.../xpath-request/stream/record`, an `XPathRequest` completed; the registry
  component's at its `main` (`.../held-types/record`); a link's at its
  mount point (`main/host`, `.../link`), written by the runtime's
  internal handler as a deploy makes it; beside it (built), the shortcut
  at that position,
  `avro/shortcuts/main/host`, `{ "mrepo": <its unique URI> }` (the
  runtime package's type `shortcut`): the structure that says where the
  position's data comes from, written with the variant in one commit by
  one handler (`exec.runtime.link`); a node's kind at its position in
  `main` (built: `haiccing/base-package-swarm/swarm`,
  `haiccing/base-package-howto/howtos`, a namespace's). A package lays the variants
  of the layers it brings, one rule (`base-docs-package`, `mrepo`,
  "Deploying an mrepo").
- **A position's variant the type of what is there**: a topic's
  is its records' type, the composed record (the inbox's, a stream's
  record carrying a request, `request/stream/record`). Types named inside the data (an attachment's
  `type`, a header's subtype) are resolved where they are used and held
  as types, no variant of their own.
- **Internal is trusted**: within an install every writer is trusted,
  so nothing written there is checked again where it is read;
  correctness comes from the writer (next, "Reading and writing"). A
  check belongs only at a boundary where an untrusted writer comes in:
  anything external, no assumption made of it even of the same family,
  through an RPC server later. Built: the inbox checks no type; a
  record that cannot be taken in at all, one that does not read or
  holds no request, is completed failed with the error inside
  (`base-docs-hdlc`, "Single concern").
- **A value given, resolved to its type where it is kept** (built):
  data given in a command, not yet of a type (`crud/create`'s value), is
  resolved to the type that keeps it, its topic's (`mycelium-avro`'s
  `resolved`, AVRO's own resolution): what the type does not name
  dropped, what is missing given its default. What is kept is that
  value, of the type named in its record's headers.
- **Reading and writing**: JSON or JS that is compatible read as it
  is, without the schema, AVRO's binary by its type; every write by its
  type, so what is stored is right, narrowed
  by the next rule: by the schema only where the data names the type, a
  hardcoded known type written without it. The `avro` layer's types and
  variants are read by code that does not know ("Variants register
  structure on topics").
- **Code checked by tests writes without the schema**: a value whose
  type the code knows (the record, the request, an attachment's
  wrapper) is written as the code makes it; that it is its type's is
  checked in the tests, against the declaring package's types
  (`base-docs-hdlc`, "Validation"). The schema is used to write only
  where the code cannot be checked so: a value whose type the data
  names (an attachment's content, AVRO's binary by its type).
- **Build time and runtime apart**: a fixed structure in code (the
  record, the request, an attachment's wrapper, the registry's answer as
  the runtime reads it) is read and written by code made for it, checked
  against its declared type at build time, in the tests; no schema held
  for it at runtime, hardcoding avoiding the need (need only; we work in
  a trusted environment). At runtime, the types in the `avro` layer are
  for what the code does not know: a value whose type its data names.
  So nothing is preloaded (`base-docs-package`, `mrepo/avro`, "Its
  types"). Built: no types laid in at deploy; the record, the request
  and an attachment's wrapper checked in the runtime package's `types`
  test, the registry's answer, its fixed writer and reader, in the
  registry component's. **A build-time check is compatibility, not
  strictness**: the code's structure passes where it reads as its
  declared type by AVRO's resolution ("Is and is-like": a field it does
  not name skipped, one missing from its default), as AVRO and we work,
  not by a strict match: one function, `mycelium-avro`'s `compatible(type, value)`,
  `valid` its strict twin.
- **The platform gives correct contract information**: what the
  platform says of a value's type is that value's type, exact, whether
  or not the code that receives it reads it; giving it is the
  platform's concern, using it the receiver's. So the registry declares
  the type of the schema it attaches,
  `haiccing/base-component-avro-registry/schema`, not `avro/string`.
  Built: a record of one field, `text`, the schema's JSON text (a
  schema's own form, no any); `avro-registry/get` attaches by it, its
  wrapper built by a fixed writer, the bootstrapping exception to an
  action handing over a value; a runtime reads it by a fixed reader.
- **Data in motion is fully self-contained**: a record, in a topic or
  crossing between mrepos or installs, carries what it takes to read
  it, its type with it; never only its position. Internally by name,
  externally with the schema: inside an install a record names its type
  by its URI; crossing out of it, it carries the schema whole (not in
  scope now). The variant still registers the topic's structure
  ("Variants register structure on topics"). Built: a record names its
  value's type in its headers, `valueType`, a declared type's internal
  URI.
- **Within a family the URI, across families the fingerprint**: within
  a family (`base`, "The family") a schema's URI is unique and names one
  schema, so no fingerprint is carried there; a fingerprint is for what
  crosses between families. Internal, the scope now: what one `haicc`
  plane install manages, everything under its control, its swarm
  however large; within a single install manager, schema URIs are
  unique; everything we are doing now is internal. The fingerprint is
  on the type; nothing external, of the same family or not, is assumed
  ("Make no assumptions about external even if same family").
- **Metadata apart from the data at rest**: the types and variants kept
  in the `avro` layer, the data at its positions; during transport both
  are united.
- **Records first everywhere, documents as views**: every datum a topic
  of data change records, a document a view of its latest record; the
  rule, `base-docs-vision`, "Mycelium". Built: the `runtime` layer's
  topics (the identity, the service state, the hooks), the active
  protocols, the packages manifest, the links' index, the registry
  link, the types held, a setting its topic's latest record; the `info`
  layer not yet ("`base` runs on data change records").
- **Built so far**: the `XPathRequest`'s,
  `haiccing/base-package-runtime/xpath-request`, the XPath log's
  records; the link's type, `haiccing/base-package-runtime/link`
  (the base type, the registry link a variant), with what a mount point
  needs beside its URI, and the
  links' index, `link-index`; the variant's type and the variants
  (above); the record naming its value's type, a composed record's
  value `["null", T]`; `json` and `value-type/json`; the runtime layer's
  topics, `runtime/identity` (`identity`, written at deploy),
  `runtime/service-state` (`haiccing/base-package-service/service-state`,
  its first record laid by the package that defines the mrepo, the last
  of its list, stamped as it is laid) and `runtime/hooks` (`hooks`, the
  document of `hook/script` by transition); the active protocols
  (`haiccing/base-package-protocol/active-protocols`, each a
  `protocol-config`); the packages manifest
  (`haiccing/base-package-boot/package-manifest`); the registry link;
  the types held (`haiccing/base-component-avro-registry/held-types`).
  Not yet: `main`'s data (its kinds, the shortcuts), a layer's
  `.layer.json`, the `info` layer, brought to records.
- **A time is ISO 8601 text in JSON**, milliseconds in AVRO
  (`timestamp-millis`): a record's `timestamp`, a log entry's `time`.
- **Bytes are base64 text in JSON and in memory**, bytes in AVRO, a
  logical type of the engine's (`base64`): an attachment's `content`.
  Strict: text that does not decode and encode back to itself is
  refused.
- **JSON is the value itself in JSON and in memory**, its text in AVRO,
  a logical type of the engine's (`json`, on a named record): a header's
  value; "JSON encapsulated types", above.
- **Values that are names stay strings**: kinds, positions, URI parts
  (they have hyphens; an AVRO enum's symbols cannot).
- **Documents stay plain JSON**, validated as values against their
  schema; not AVRO's JSON encoding, which wraps unions.

## Structure or language

What is structured and what is said: the criteria of the vision's
"Natural language first, structure where it is operationally
necessary" (`base-docs-vision`), applied to data. Its judge is the AI,
as the main user of the data.

- **Structured, where something acts on it exactly**, and it can be
  named what does:
  - passed on as it is to another command: an identifier (a URI, an
    offset, a fingerprint, a key);
  - branched on by code: an outcome, a state;
  - an address: where it is, where it goes;
  - aggregated or compared: a number, a time;
  - answered for: who asked, and for whom.
- **Said, in natural language, what is read**: what was asked, what
  happened, why it failed, what to do next, what a thing is.
- **Where in doubt, said**: structure is added when what acts on it is
  there, not before.
- **A fact once**: never as a field and in the text beside it.
- **Written so it parses**: the outcome first, a fact a line, a name
  exact and in its canonical form, a fixed place for each kind of
  statement.
- **Data that is the product**, a document read, a set to go through:
  attached, typed by its own type, not spread into the answer, and not
  also said; large, pointed to.

## Core types

A core type and its variants: a design principle. The same thing with
more or less detail, the detail depending on the context it is used
in; it allows all sorts of extensions while a base type can travel
broadly; a dual namespace from a single string: the core type in the
name, the variant in the namespace context.

- **One string, two parts**: a type's full name is
  `<namespace>.<name>`; the name is the core type, the namespace the
  context of its variant. `haiccing.basePackageRuntime.record` and
  `haiccing.basePackageRuntime.request.record` are one core type,
  `record`, in two variants; how a variant's namespace is made:
  "Names", "A variant named from its base".
- **One concept: a data structure of a functional context**: the Kafka
  record is one, the request another, an action's answer another.
- **No one-to-one with protocols**: a package declares the core types of
  the contexts it holds, several or none.
- **Types are a package's, never a module's**: a contract is on what a
  package offers, its actions and its data; a module is code under it
  and declares none. The schemas the first build put in modules
  (`record`, `json`, `request`, `data`) are that build's, to be declared
  by packages.
- **A type is the package's whose concern its content is**: not the
  package of the code that executes or reads it. A protocol's config is
  the protocol package's, the manifest of the packages placed the boot
  package's, though the runtime reads both; commissioning likewise, a
  runtime concern only for its execution, not its contents.
- **A core type is unique in the family**: its name without a namespace
  is declared once, by one package; the package's namespace is its base
  variant's. A rule for what is written; its check is not built.
- **Every type and subtype unique by its name, without a namespace**:
  within the family a type's name and each of its subtypes' names is
  declared once, so a name alone says which it is; the package
  namespace inside the family (a type's internal URI keeps its
  package), one namespace for the family outside it. A URI's levels
  are the sequence its variants were made in: the base, then its
  variant, then a variant of that (`script`, `hook/script`,
  `boot/hook/script`), the newest outermost, the core name last; not a
  structure, and not limited in depth. How the `base` family is
  implemented; how well it serves, evaluated once it is.
- **A variant keeps the core type's name**, the last segment of its full
  name, whether its schema is the base's, derived from it, or its own:
  the namespace alone says which variant it is ("Names").
- **A base type travels broadly**: a reader holding the base reads every
  variant, their extra detail skipped; a variant reads the base, its own
  detail from its defaults. AVRO resolves a record by its name without
  the namespace, the core type, so this holds as AVRO is.
- **More or less detail, by context**: a variant extends its core type
  within AVRO's rules (fields added with defaults, fields left out,
  numbers widened, unions extended); where it is read decides how much
  detail is read.

## Names

A type's name is its URI, where it comes from; AVRO's name is derived
from it, behind the scenes.

- **Named by its URI**: `<org>/<package>/<name>`, its package's, never
  a module's ("Core types"): `haiccing/base-package-runtime/xpath-request`.
  Each part a data name's URI form (`base-docs-uri`, "Data names").
- **Its AVRO full name by the data-name mapping**, exact both ways, each
  part its data name: `/` becomes `.`, each part its data name,
  `haiccing.basePackageRuntime.xpathRequest`; the name the core type, the
  namespace its variant. A schema whose name does not map is still a
  schema, known by its fingerprint only.
- **AVRO's own types by a URI too**, `avro/<name>` (`avro/string`,
  `avro/long`, `avro/bytes`, the eight primitives): no schema file, held
  by every mrepo without asking; so a type is always named by a URI.
  `avro` is reserved as a URI's first part: no organisation by that
  name; an `avro/` URI that is none of the eight is refused.
- **A variant named from its base, the core name last** (as types are
  combined at runtime, where packages do not exist): a combination, the
  innermost type's URI followed by each outer core name, the outermost
  last (`haiccing/base-package-runtime/request/record`, a `record`
  carrying a `request`: `haiccing.basePackageRuntime.request.record`); a
  variant amending its base's own schema, the base's namespace, the
  variant's name, then the core name
  (`haiccing/base-package-runtime/<variant>/record`).
  The plain mapping, no special case; the core name last, so AVRO reads
  the variant as its base; the same name, schema and fingerprint
  wherever it is made; told from a declared type by where it is
  declared: a URI declared in a package's `types/` is a type, any other
  is composed by this rule (below). A composed name and a declared
  variant can have the same shape (`<pkg>/identity/record`,
  `<pkg>/<variant>/record`); the declared one is the type. A declared
  variant as the outer type gives its declared path, its base's core
  name last: a request in a stream's record,
  `haiccing/base-package-runtime/request/stream/record`. A base with two open parts filled at
  once is not named by this yet: nothing needs it.
- **A URI declared in a package's `types/` is a type, any other is
  composed**: a declared type at `types/<name>.avsc`, a declared variant
  below its base's folder (`types/hook/script.avsc`,
  `haiccing/base-package-runtime/hook/script`,
  `haiccing.basePackageRuntime.hook.script`); a URI declared nowhere is
  composed by the rule above (`request/record`), one level.
- **Named once, where it is declared**: the record and the request are
  used by every package and declared by one, the runtime package
  (`haiccing/base-package-runtime/record`). A type is a package's,
  never a module's ("Core types"); the first build's module names
  (`pear-full-square/mycelium-value-avro/record`) are not used.

## Fingerprints

- **A schema's fingerprint, its identity across families**: within a
  family its URI identifies it ("Data shapes", "Within a family the
  URI, across families the fingerprint"). The AVRO specification's
  CRC-64-AVRO (Rabin), 16 hex digits, of the schema's contract form:
  the schema whole, self-contained, without its descriptions. Not of
  AVRO's Parsing Canonical Form: that form also leaves out defaults,
  aliases and logical types, which change how data is read; here they
  are part of the identity, only the descriptions are not. A schema
  never changes; a new version in the family is a new type name, its
  own URI, a rule of runtime (while `base` is developed a type changed
  keeps its URI; "new version, new type name" is between installs;
  "New version in family=new type name"; "Fingerprint on type"; "Make
  no assumptions about external even if same family"; "Everything we
  are doing now is internal"); the registry refuses another
  fingerprint under a URI it holds. The form includes the full name: a variant has its own
  fingerprint even where its fields are the base's.
- **What a fingerprint is for**: it is on the type, its identity
  ("Fingerprint on type"), computed from its schema and kept with it;
  data inside carries none. Within a family a type's URI names one
  schema, so bytes there are read by the type their URI names: an
  attachment's content, a record. What is external carries its schema
  whole, and nothing is assumed of it, of the same family or not (not
  in scope: everything now is internal).
- **The first build's single-object encoding**: each value carrying its
  writer's fingerprint (two marker bytes, `C3 01`, the fingerprint's 8
  bytes, the value), a topic not bound to one schema
  (`mycelium-value-avro`). Superseded within the family: a record names
  its type by URI, no fingerprint ("Data shapes", "Data in motion is
  fully self-contained"). The plain form, the value's bytes
  alone, is `mycelium-value`'s.

## The cascade

Schemas cascade: the record, the request (with its response), then
within it potentially many other schemas, optional by context; each
level a schema of its own, self-contained, knowing nothing of the one
around it. As built, the runtime package's types
(`haiccing/base-package-runtime`, `types/`):

1. **The record**, a data container, Kafka's: `topic`, `key`, `offset`,
   `timestamp`, `headers`, a map of `json` naming its value's type
   (`valueType`). Its base holds no value: a record with its value of a
   known type is a composition, its value that type. Read by what
   carries records.
2. **The request**, self-contained: its `command`, the line as typed;
   who asked and where its answer goes (`from`, `to`, `reply`); its
   `number`, given as it is admitted; a subrequest's `parent`
   (`{ mrepo, number }`); `sent`, where its subrequest went and its
   confirmation, a link (`{ at, mrepo, folder, offset }`); its `form`,
   the command as understood, its flags a record, a field a flag; its
   `processing` (log, metrics, what it changed, how it waits, `{ resume }`);
   what is `returned`: `done` or `failed`, a message in natural
   language, its attachments.
3. **An attachment**, data that is the product, a wrapper, one fixed
   type: its `name`, its `type` (a type's URI, always), its `content`
   (AVRO's binary of the value by that type; base64 text in JSON), or
   where its value is when it is not carried (`at`). A value naming its
   type, as a record names its value's in its headers ("Data shapes"). Written and read under the hood: an action
   hands over a value and is handed a value; an mrepo that passes an
   answer on carries the bytes and needs nothing of their type.

Knowledge stays with its concern; each level versions on its own. A
request sent on to another mrepo is a request of its own there: linked,
not copied.

## In a package

A package carries its types; where it is deployed they are known.

- **`types/`, its core types**: `types/<name>.avsc`, the base schema of
  each core type the package declares, a declared variant below its base's folder, a folder
  for each variant in the sequence it was made (`types/hook/script.avsc`; any
  depth: "Every type and subtype unique by its name"), a `doc` on it and on every field;
  a `README.md` beside them, a line each
  (`haiccing/base-package-rns/types/lookup-entry.avsc`,
  `haiccing.basePackageRns.lookupEntry`). Declared once, here;
  gathered by the schema registry from the install's sources ("The
  registry").
- **`schemas/`, the first build's form**: `schemas/<name>.json`, one
  schema a file; a module's in its own `schemas/`. No longer registered
  at deploy; still carried by the packages not yet brought to `types/`.
  The pattern's how-to: `base-docs-package`, `schemas`.
- **Listed by the registry**: `avro-registry/types`, every type of the
  install, by URI; `avro-registry/get <URI>`, one, its schema attached.
  The info layer's `schemas` page, the first build's list, is retired.

## The registry

Types and variants are declared by the packages; the registry gathers
them. The component, `base-component-avro-registry`:
`base-docs-vision`, "Type system".

- **Declared by the packages**: a type once, in its package's
  `types/`; each package self-contained, an install on its own with all
  it depends on, its list holding the packages whose types it uses.
- **Gathered by the registry**: every type the packages in the
  install's sources declare, their `types/` at any depth, loaded
  strictly into its `main`, one topic, the types held by URI
  (`held-types`); a changed type under a URI it holds refused; the
  sources, the folders its packages manifest records. Variants not in
  it yet.
- **Held by an mrepo**: what it is given by the registry, kept in its
  `avro` layer, one topic, `avro/types` (`held-types`); nothing
  preloaded ("Build time and runtime apart").

## Is and is-like

Compatibility is the reader's question, at read time: AVRO's
resolution, the writer's schema (by its URI within the family, its
fingerprint across) against the reader's; fields by
name, the writer's extra skipped, the reader's missing from their
defaults, numbers widened, unions resolved.

- **Is**: one core type, its versions and variants, read as AVRO reads
  it, a record matched by its name without the namespace, as the
  specification says; or a declared alias, a type renamed or moved
  keeping its old name.
- **Is-like**: a different core type read as another, only when the
  reader asks: aliases generated for that read, at the same positions
  (a record's fields by name, an array's items, a map's values, a
  union's branch by structure, the first that fits), then the same
  resolution. The aliases applied are part of the answer.
- **Aliases only between core types**: never needed within one.

## Typed topics

Typed topics keep structure: every log's structure the same at the
record level, its type the value's, the data payload.

- **A Kafka record's structure**: every topic's records are the record
  ("The cascade"); what a topic holds is its value's core type.
- **Named by its type, by an algorithm**: `request-summary`, never a
  generic word ("log"); the runtime layer's `runtime/identity` (of
  `identity`), `runtime/service-state` (of `service-state`); whose it
  is, is where it is (a peer mrepo's `request-summary` topic).
- **Single partition, offset indexing**, for `base` to start with: a
  topic's records by offset only, a file each under its offset, 13
  digits; a setting the latest record of its topic.

## What stays JSON

- **Documents in git**: plain JSON, written by their type, read as
  they are ("Internal is trusted", "Reading and writing").
- **The request layers, the inbox and the outbox** (`haicc/inbox`,
  `haicc/outbox`): JSON documents, a
  record around a request, written by code made for their types,
  checked against them at build time; not checked where they are read
  ("Internal is trusted"). The same structure in JS,
  JSON and AVRO. An attachment's content inside them is AVRO's binary,
  as base64 text.

## What is next

Built since: the registry as a component, its type data in its `main`;
the `avro` layer in every mrepo; an attachment carrying its content,
converted under the hood; a runtime requesting a type it needs and does
not hold of the registry, through the link in its `avro` layer, where a
value is written; the boxes moved to the `haicc` plane, `haicc/inbox`
and `haicc/outbox` (`base-docs-vision`, "Request realms"); the variants'
first step: the request layers' variants laid in at
`avro/variants/<position>` ("Data shapes"), the inbox check removed
("Internal is trusted"), the registry declaring the type of the schema
it attaches ("The platform gives correct contract information"),
nothing preloaded, the written records checked at build time by
compatibility ("Build time and runtime apart"); the variants' second
step's first part: the record a data container naming its
value's type in its headers, `json` and its subtypes, the runtime layer
as records (its identity and service state topics, the hooks typed),
the registry gathering `types/` at any depth; the variants' second
step's second part: the hooks, the active protocols, the
packages manifest, the links' index, the registry link and the types
held as records, their variants laid in; a tombstone; a document topic
updated by its helper; offsets from the writing process's clock; a
topic a folder, `mycelium-topic-folder`.

Agreed and not built:

- **Variants, the second step, the rest**: the `info` layer's data,
  `main` with its kinds and shortcuts, the `.layer.json` declarations
  brought to records; the offset the arrival time with a digit added;
  the logical layer reading variants and the mapping of types to
  handlers, the registry's; the links' index generated from all the
  links.
- **Records first everywhere, documents as views** (`base-docs-vision`,
  "Mycelium").
- **Reading a value of a type not held.**
- **The `avro` package**; `mycelium-value-avro` removed, its last
  active user gone with SPLectral's stage 1 (not built: its build
  parked after the dev tooling).

Not in scope: a record crossing out of the install with its schema
whole. The vision, `base-docs-vision`, "Type system"; the boot's
layers and stages, `base-docs-haicc`, `boot`.
