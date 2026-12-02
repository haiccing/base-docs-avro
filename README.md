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

Brought forward, to develop with from the ground up (the human,
2026-11-21: "I think the size, plus the data contracts in place plus the
rpc server - I think there is a case for bringing avro forward and
develop with it from the ground up"); it is the data contracts, not
containers only (the human, 2026-11-25: "the task for avro is far
greater than just containers, it has to do all data schema
contracts").

- **Smaller**: measured on records shaped like ours, AVRO's binary is
  about 2 to 2.7 times smaller than JSON per record, the single-object
  header included (279 B to 133 B; 225 B to 84 B with small fields
  only); 1.2 times once deflated together, random GUIDs not compressing.
- **Namespaced, without a registry's limits** (the human: "We need
  namespacing, but I don't want the limiting rules that are on the avro
  schema registry as often encountered"): "The registry".
- **One schema, every form**: a document in git stays JSON, a record in a
  topic is AVRO's binary, both typed by the same schema.

## Our AVRO profile

The subset of AVRO the family uses (the human, 2026-11-30: "AVRO in a
way is too sophisticated for 'mainsteam' use, so what often is labeled
as AVRO is a very restricted subset (specially when using schema
registry)"):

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

The scope of consistency (the human, 2026-11-21: "We develop within a
'family' scope (base at the moment), and that is where we provide
consistency across the whole. A new family would mean import/export
across a boundary.").

- **The core types are a family's**: within it, a schema's URI is
  unique ("Fingerprints"); variants read as AVRO reads them, is-like
  where asked. A new version of a type in the family is a new type
  name ("Fingerprints").

## Data shapes

The shapes JSON data keeps, so that every value has an AVRO schema (the
team, 2026-11-21: "That will give us a natural flow into AVRO"). Rules
for what is written from now on; checked once the schemas are there.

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
- **All data within an mrepo is under schema contract** (the human,
  2026-11-28: "the documentation needs to state the rule: all data
  within an mrepo is under schema contract"; "It doesn't matter if it
  is JSON, JS or AVRO or anything else data 'on record' needs a
  schema"): whatever its form, a file in a layer as much as a record in
  a stream. The schema is how the data is worked with, read and written
  by its type, not a check (we fail on an inability to function, never
  on a check inside); the `avro` layer is its entry point (the human:
  "For data in the repo the schema entry point will be the avro
  layer").
- **Every data record a data change record, in the record envelope**
  (the human: "All the data records we currently write should be kafka
  record wrapped as they are streaming data and data change records";
  "literally: all data records currently written since we haven't
  defined any higher level data structures yet"): the base `record`, its
  value of the type named in the record itself, its headers
  ("Data in motion is fully self-contained"). **Within an mrepo** (the human, 2026-11-30: "the data change record
  rule applies to mrepos only"; "At this moment all data internally is
  'data in motion', change records. Once we have higher level data
  structures there will be more of a mixture although the kafka record
  will be the preferred 'mode of transport'. For the documentation, keep
  it simple: data change record rule is confined to mrepo"): the rule is
  an mrepo's; a package, a higher-level data structure, external and
  trusted, is not under it.
- **`base` runs on data change records** (the human, 2026-11-30: "the
  reviewer proposes in conflict with the rules: base runs on data change
  records. This is a constraint we have introduced as part of the build
  boot process"): inside an mrepo every datum is a topic of data change
  records; nothing is kept there as a file. A package's files (its
  hooks, its types, its pages) are converted to records as they cross
  in (`lay`, the registry's `load`). The constraint of the platform's
  build and boot, its data in motion layer (`base-docs-haicc`, `boot`).
  Built: the `runtime` layer's identity and service state; and
  (2026-11-30, the second part) the hooks, the manifest of the packages
  placed, the active protocols, the links' index, the registry link,
  the types held (an mrepo's `avro/types`, the registry's `main`), each
  one topic read by its latest record, its variant laid in. Not yet:
  the `info` layer.
- **The record a data container naming its content's type** (the human,
  2026-11-30: "So Kafka record is defined as a data container, not a
  data structure"; "We subtype against a container type because that is
  what it handlers recognise and how it is physically stored. Kafka
  record is type of JSON container"): where it is (`topic`, `offset`),
  when it was made (`timestamp`), its payload (`key`, `value`) described
  by its `headers`. Its base holds no value (the human: "why the
  constraint of a fixed field?"): a reader with the base reads the
  container, its headers among it, the value then by its type; a record
  with its value of a known type is a composition, named by the rule
  (`haiccing/base-package-runtime/request/record`, "Names"). Built
  (2026-11-30): every record written names its value's type,
  `"headers": { "valueType": "haiccing/base-package-runtime/request" }`.
- **The headers, a map of `json`, keyed by a subtype's variant name**
  (the human: "Header: map of string to JSON? I think that should do
  it"; "the key is a type name and that allows us to map a handler"; of
  `"valueType": "<URI>"`, it stays so): a header's value a JSON value,
  of the declared subtype of `json` its key names; the key the subtype's
  variant name (the part of its URI before its core name `json`) in
  data-name form, unique among the family's `json` subtypes (the human:
  "since this is within family scope we can uniquely namespace them with
  one namespace for external use"; inside, a type's internal URI keeps
  its package). Today one: `valueType`, of
  `haiccing/base-package-runtime/value-type/json`, a declared type's
  internal URI. The key's uniqueness check is not built ("Core types").
- **JSON encapsulated types** (the human: "valueType is JSON base type,
  but also subtyped for schema and handler"; "Does that mean that we
  have defined JSON encapsulated types?"): `json`
  (`haiccing/base-package-runtime/json`) a base type, physically JSON,
  its content typed by a declared subtype (`<variant>/json`), which says
  what its value is and is what its handler is mapped by; the mechanism
  attachments of JSON will use. In the record form (the human: "I agree
  with the record form"): a named record of one string, `text`, its
  logical type `json` (`mycelium-avro`): in JSON and in memory the value
  itself, in AVRO's binary its JSON text, byte for byte a string's. The
  record form keeps a subtype's name, so its fingerprint is its own (a
  logical type on a primitive loses its name in `avsc`); a subtype's
  `of` (`value-type/json`: `avro/string`) says what its content reads
  as, outside the contract form and the fingerprint, read by the
  declaring package's test.
- **A type logical, a physical form the storage's or a container's**
  (the human: "do we need to amend our types and split between storage
  that is physical and data type that is logical"; "Ok"): a declared
  type is logical, what the data means; a physical form is the
  storage's (an encoding per storage) or a container's description of
  its payload, written when it can vary. Built: the value's logical type;
  a record's storage by a declared variant of the record (the human,
  2026-12-01: "I expect a type that does so"): `stream/record`, a
  record of a stream, kept in folders by its offset's digits, what a
  topic's variant names (`request/stream/record`) so that code that does
  not know the topic reads it by its storage (`base-docs-xpath`,
  "Structure at a medium transition"); any other record, a flat topic.
  A key's physical type not yet.
- **One level of composition** (the human: "an avro schema contract
  deals with one data structure accompanied by metadata. I don't think
  there is a need to keep subtyping: request.container is sufficient and
  variants within request can be dealt with at request level"): a
  contract one data structure with its metadata, `request/record`;
  variants within a structure by an AVRO union, future (the human: "the
  union is future ... A union allows a handler to determine the exact
  type and invoke a specific handler if needed").
- **A delete, a tombstone** (the human, 2026-11-30: "yes, we need a
  'delete' mechanism, as a general mechanism - not just protocol or
  link"): a record with no value says its topic's datum is gone; so a
  composed `<type>/record`'s `value` is `["null", T]`. Built
  (2026-11-30): the composer in the runtime package's `types` test, the
  packages' tests composing the same; every reader of a topic's latest
  treats a tombstone as none.
- **A document topic, updated by an array of changes** (the human,
  2026-11-30: "why not keep links in one document and apply changes,
  then post it as a new data change record?"; "You can do a helper that
  updates with one or more links (always accept array). Read current,
  remove or add, update offset and save as new record"; "It is JSON that
  is parsed, object is amended and stringified again. with key
  value:null it is a delete from document"): a topic whose value is a
  document keyed by name (the active protocols, the hooks, the types
  held) is changed by an array of `{ key, value }`: its latest
  record's value parsed, each key set, a `value: null` deleted from the
  document, the result written as a new record. Its value's type a
  named record of one field holding the map (or, for the links' index,
  the array): AVRO names neither maps nor arrays, and an object with the
  array as its one property is like the array (the human, 2026-11-30, of the review's wrapper record: "it is another on of those 'is' versus 'is like' situations. A document that is an object and contains an array of links as a property satisfies the requirement?"); declared by
  the package whose concern its content is (`hooks` and `link-index` the
  runtime package's, `active-protocols` the protocol package's,
  `held-types` the registry's). Built (2026-11-30):
  `mycelium-topic-folder`'s `update(reader, topic, valueType, field,
  changes)`, the new record returned for the caller to write by its own
  writer, reading what is committed: the active protocols and the types
  held changed so (by their actions, 2026-12-01, `updateOf`: `merged` on
  the latest read through `exec.xpath`); the hooks a document replaced whole as they are
  laid. The links' index is not changed so: it is to be generated from
  all the links; until that selection is built, its helper adds and
  removes a link by its mount point (`base-docs-package`,
  `mrepo/links`).
- **Offsets independent of commits** (the human, 2026-11-30: "why one
  record per topic per commit? git with a slow heartbeat results in
  checkpointing and committing folding into one but that does not mean
  it is a general rule. For config changes - one commit per consistent
  change, for request - will depend on activity. The tuning of this is
  out of scope here, so any design with constraints around this is
  unhelpful"; "a few identical records don't do any harm"): a record's
  offset is given where it is written, `max(now, last + 1)` (under the
  folder's lock on disk, the writing process's clock in a layer), so
  any number of records go between commits; a repeat appends, identical
  records allowed. Built (2026-11-30): `mycelium-topic-folder`'s `next`,
  by `tick`, the writing process's clock.
- **A topic is a folder** (the human, 2026-11-30: "I think the topics
  you are dealing with are folders (and will remain for base) as they
  are the vehicle for exchange on a swarm member and between swarm
  member and host"; "mycelium-topic-folder tells us it is a topic
  implemented on a folder"): records named by their offset in a folder,
  on disk or in a layer; its code a module of its own,
  `mycelium-topic-folder`. Built (2026-11-30): the streaming folder, its
  lock and buckets, and the record helpers (`record`, `pathOf`, `next`,
  `latest`, `update`, and `merged`, the change apart from its read)
  there; `mycelium-container-document` keeps its folder of documents. An
  action reads a topic's latest through `exec.xpath` (2026-12-01,
  `mrepo-base-request`'s `latestOf`, `updateOf`: `base-docs-xpath`,
  "XPath everywhere, logically", "Where it holds"); the runtime's own
  code through `latest` and `update`, hardcoded.
- **Variants register structure on topics** (the human, 2026-11-29:
  "Variants are used to register structure on topics, needed for
  reflection into structure"; "internal code 'knows' its own topics, so
  doesn't need to check. Internally AVRO type and variants cover a
  'need', when the code doesn't know"): what a topic holds, said in the
  `avro` layer, so code that does not know a topic can reflect on its
  structure; code that writes its own topics writes by the types it
  knows. "Internal code" here the runtime's own (the human, 2026-12-01: "Internal code may or may not use xpath"): an
  action reads even its own topics through `exec.xpath`, so a topic an
  action reads has its variant laid; the runtime's own code reads no
  variant.
- **A variant names what is at its position** (the human: "variants
  are mainly use of types, but will include local schema as well.
  Currently use of types is sufficient"; "A variant names the
  structure"): `avro/variants/<position>`, the position as it is
  addressed, its plane's prefix with it (the human, 2026-11-29:
  "variants would live at avro/variants/haicc/inbox and outbox. These
  register the use of a type"), its data the type of what is there by its
  URI, `{ "type": "haiccing/base-package-runtime/request/record" }`: a
  topic's records, a folder's files; no fingerprint (the human:
  "fingerprint are not important, they are important between installs,
  so only need to be on the type definition"). A local schema is not
  written there: an amended schema is declared as a type first ("Every
  schema a type, every use a variant"). Structure a package's setup
  lays comes with its variants (the human: "Where structure is part of
  the package setup it will be accompanied by variants in the avro
  layer"). The registry does not gather variants (the human: "not in
  scope at the moment"). A topic is declared by its variant; a folder
  with none is a folder, no declared constraints (the human, of pending
  and execute: "Treat them as folders without declared constraints").
- **Every schema a type, every use a variant** (the human, 2026-11-29,
  "ok", of: "all variants that define an amended schema are registered
  as type first and their use registered afterwards"): an amended
  schema is a type, in `avro/types/` at its URI ("Names": a variant
  named from its base), held as any type is; its use is the entry at
  its position in `avro/variants/`, naming it by URI, never a schema. A
  declared variant where it has a meaning of its own (`hook/script`, a
  hook, not any script), its own name and fingerprint; a composition
  (`request/record`) by the rule, not declared.
- **Built, the variants** (2026-11-30; the second part, the same day):
  the variant's type, `haiccing/base-package-runtime/variant` (`{ type }`,
  a type's URI); the runtime package's setup lays, in every mrepo it is
  in, the three request topics' (`avro/variants/haicc/inbox`,
  `/haicc/outbox`, `/request/done`, each `{ "type":
  "haiccing/base-package-runtime/request/stream/record" }`: a stream's
  record carrying a request, `stream/record` a declared variant of the
  record by its storage, 2026-12-01) and the runtime
  layer's (`runtime/identity`, `.../identity/record`;
  `runtime/service-state`,
  `haiccing/base-package-service/service-state/record`;
  `runtime/hooks`, now `.../hooks/record`); none for
  `request/pending/default` nor `request/execute`, folders. Read at
  runtime by XPath, for code that does not know a topic (a topic
  recognised by its variant, 2026-12-01, `base-docs-xpath`, "Structure
  at a medium transition"), and so by every action that reads a topic
  (`base-docs-xpath`, "Where it holds"); the runtime's own code knows
  its own and does not read them. With the second part (2026-11-30), the runtime
  package's also at `protocols`, `packages/manifest`, `links`,
  `avro/types` and `avro/registry/link`, each the composed record of
  its value's type (`.../active-protocols/record`,
  `.../package-manifest/record`, `.../link-index/record`,
  `.../held-types/record`, `.../link/record`); with the runtime
  ring's first step (2026-12-01), at `xpath/log`,
  `.../xpath-request/stream/record`, an `XPathRequest` completed; the registry
  component's at its `main` (`.../held-types/record`); a link's at its
  mount point (`main/host`, `.../link`), written by the runtime's
  internal handler as a deploy makes it; beside it (2026-12-01, the
  human: "It is structure data and needs transferring to the avro
  layer"; built 2026-12-02), the shortcut at that position,
  `avro/shortcuts/main/host`, `{ "mrepo": <its unique URI> }` (the
  runtime package's type `shortcut`): the structure that says where the
  position's data comes from, written with the variant in one commit by
  one handler (`exec.runtime.link`); a node's kind at its position in
  `main` (built 2026-12-02: `haiccing/base-package-swarm/swarm`,
  `haiccing/base-package-howto/howtos`, a namespace's; the variant
  `.../swarm` where a document said `{"kind":"swarm"}`). A package lays the variants
  of the layers it brings, one rule (`base-docs-package`, `mrepo`,
  "Deploying an mrepo").
- **A position's variant the type of what is there** (the human,
  2026-11-29, of a request's inner types, "agree" to: resolved, not
  registered; 2026-11-30: "A variant names the structure"): a topic's
  is its records' type, the composed record (the inbox's, a stream's
  record carrying a request, `request/stream/record`). Types named inside the data (an attachment's
  `type`, a header's subtype) are resolved where they are used and held
  as types, no variant of their own.
- **Internal is trusted** (the human, 2026-11-29: "This is allowed
  because we are in a trusted environment"; "Writers into the inbox are
  trusted"): within an install every writer is trusted, so nothing
  written there is checked again where it is read; correctness comes
  from the writer (next, "Reading and writing"). A check belongs only at a boundary where
  an untrusted writer comes in: anything external, no assumption made
  of it even of the same family, through an RPC server later. Built
  (2026-11-30): the inbox checks no type (its check removed as the
  variants were laid in); a record that cannot be taken in at all, one
  that does not read or holds no request, is completed failed with the
  error inside (`base-docs-hdlc`, "Single concern").
- **A value given, resolved to its type where it is kept** (the human,
  2026-12-02, of `crud/create`: "avro checks if that data is compatble
  with the required schema (additional data dropped, defaults given,
  ...)"; built 2026-12-02): data given in a command, not yet of a type
  (`crud/create`'s value), is resolved to the type that keeps it, its
  topic's (`mycelium-avro`'s `resolved`, AVRO's own resolution): what
  the type does not name dropped, what is missing given its default.
  What is kept is that value, of the type named in its record's
  headers.
- **Reading and writing** (the human, 2026-11-29: "You can read JSON or
  js that is compatible without the schema, but not AVRO containers.
  When writing you always need the schema. This is allowed because we
  are in a trusted environment. And writing with a schema ensures
  correct schema"; "Writers into the inbox are trusted"): JSON read as
  it is, AVRO's binary by its type; every write by its type, so what
  is stored is right, narrowed by the next rule: by the schema only
  where the data names the type, a hardcoded known type written without
  it. The `avro` layer's types and variants are read by code that does
  not know ("Variants register structure on topics").
- **Code checked by tests writes without the schema** (the human,
  2026-11-29: "internal code that writes a 'hardcoded' known type does
  not need the AVRO type. That logic can be checked 'at compile time',
  when implemented"; the rule: "code that can be type checked by tests
  after implementation does not need the use of AVRO schema to write"):
  a value whose type the code knows (the record, the request, an
  attachment's wrapper) is written as the code makes it; that it is its
  type's is checked in the tests, against the declaring package's types
  (`base-docs-hdlc`, "Validation"). The schema is used to write only
  where the code cannot be checked so: a value whose type the data
  names (an attachment's content, AVRO's binary by its type).
- **Build time and runtime apart** (the human, 2026-11-30: "schemas
  that are implemented in code - fixed - are checked at build time, not
  runtime. So if we have 'rigid' code for the 'bootstrapping' schemas
  then none need preloading. This follows from our rule: need only, we
  work in a trusted environment. Hardcoding avoids the need. And the
  platform has a clear separation between build time and runtime type
  checking"): a fixed structure in code (the record, the request, an
  attachment's wrapper, the registry's answer as the runtime reads it)
  is read and written by code made for it, checked against its declared
  type at build time, in the tests; no schema held for it at runtime.
  At runtime, the types in the `avro` layer are for what the code does
  not know: a value whose type its data names. So nothing is preloaded
  (`base-docs-package`, `mrepo/avro`, "Its types"). Built
  (2026-11-30): no types laid in at deploy; the record, the request and
  an attachment's wrapper checked in the runtime package's `types`
  test, the registry's answer, its fixed writer and reader, in the
  registry component's. **A build-time check
  is compatibility, not strictness** (the human, 2026-11-30: "build time
  type checking will end up that is passes as a 'compatible' schema,
  not strict. And this is fine, that is the way AVRO and we work"):
  the code's structure passes where it reads as its declared type by
  AVRO's resolution ("Is and is-like": a field it does not name
  skipped, one missing from its default), not by a strict match: one
  function, `mycelium-avro`'s `compatible(type, value)`, `valid` its
  strict twin.
- **The platform gives correct contract information** (the human,
  2026-11-29, of the registry's answer typed `avro/string`: "But the
  schema of an AVRO schema is not string, isn't it?"; "The platform
  must give correct AVRO contract information, irrespective of the
  receiving code using it or not. Separation of concerns"): what the
  platform says of a value's type is that value's type, exact, whether
  or not the code that receives it reads it; giving it is the
  platform's concern, using it the receiver's. So the registry declares
  the type of the schema it attaches,
  `haiccing/base-component-avro-registry/schema`, not `avro/string`.
  Built (2026-11-30): a record of one field, `text`, the schema's JSON
  text (a schema's own form, no any); `avro-registry/get` attaches by
  it, its wrapper built by a fixed writer, the bootstrapping exception
  to an action handing over a value; a runtime reads it by a fixed
  reader.
- **Data in motion is fully self-contained** (the human, 2026-11-29:
  "All data in motion must be fully self contained, that is a rule.
  Kafka records are data in motion, even when stored in topics"): a
  record, in a topic or crossing between mrepos or installs, carries
  what it takes to read it, its type with it; never only its position.
  Internally by name, externally with the schema (the human,
  2026-11-29: "Internally the type by name, externally with the schema
  (not in scope ATM)"): inside an install a record names its type by
  its URI; crossing out of it, it carries the schema whole (not in
  scope now). The variant still registers the topic's structure
  ("Variants register structure on topics"). Built (2026-11-30): a
  record names its value's type in its headers, `valueType`, a declared
  type's internal URI.
- **Within a family the URI, across families the fingerprint** (the
  human, 2026-11-29: "No fingerprint internally. Only internal is in
  scope, but this can be a large swarm with many members. Internal
  means everything under control of one haicc plane install. That is
  the constraint we are working under for internal. And within a single
  install manager, schema URI's are unique"; then "My unique Uri
  statement holds for a family of packages (here base). Fingerprints
  are used across families"): within a family (`base`, "The family") a
  schema's URI is unique and names one schema, so no fingerprint is
  carried there; a fingerprint is for what crosses between families.
  Internal, the scope now: what one `haicc` plane install manages, its
  swarm however large; everything we are doing now is internal (the
  human, 2026-11-29: "Everything we are doing now is internal"). The
  fingerprint is on the type; nothing external, of the same family or
  not, is assumed ("Make no assumptions about external even if same
  family").
- **Metadata apart from the data at rest** (the human, 2026-11-29: "By
  setting up this structure we store metadata separate from data.
  During transport, both are united"): the types and variants kept in
  the `avro` layer, the data at its positions.
- **Records first everywhere, documents as views** (the human,
  2026-11-29: "records first everywhere, documents as views"): every
  datum a topic of data change records, a document a view of its latest
  record; the rule, `base-docs-vision`, "Mycelium". Built
  (2026-11-30): the `runtime` layer's topics (the identity, the service
  state, the hooks), the active protocols, the packages manifest, the
  links' index, the registry link, the types held, a setting its
  topic's latest record; the `info` layer not yet ("`base` runs on data
  change records").
- **Built so far**: the `XPathRequest`'s,
  `haiccing/base-package-runtime/xpath-request`, the XPath log's
  records; the link's type, `haiccing/base-package-runtime/link`
  (the base, the human: "shouldn't the base type be link, and registry a
  variant?"), with what a mount point needs beside its URI, and the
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

What is structured and what is said, a rule (the human, 2026-11-26:
"Structured data is necessary but don't push for it, use it where
operationally necessary, and where natural language is appropriate";
"Natural language doesn't mean it isn't easily parsed"). Its judge is
the AI, as the main user of the data (the human: "you are the judge of
it").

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

A core type and its variants: a design principle (the human,
2026-11-21): "we mean the same thing with more or less detail and the
detail depends on the context it is being used in"; "it will allow us
to deal with all sorts of extensions while at the same type have a base
type that can travel broadly. This constraint creates a dual namespace
from a single string: core type in the name, variant in the namespace
context."

- **One string, two parts**: a type's full name is
  `<namespace>.<name>`; the name is the core type, the namespace the
  context of its variant. `haiccing.basePackageRuntime.record` and
  `haiccing.basePackageRuntime.request.record` are one core type,
  `record`, in two variants; how a variant's namespace is made:
  "Names", "A variant named from its base".
- **One concept: a data structure of a functional context** (the human,
  2026-11-21: "I think there is only one core type: a data structure
  associated with a functional context"): the Kafka record is one, the
  request another, an action's answer another.
- **No one-to-one with protocols**: a package declares the core types of
  the contexts it holds, several or none (the human: "we don't have to
  enforce a one to one. We just add a type registry folder to a package
  and declare.").
- **Types are a package's, never a module's** (the human, 2026-11-26:
  "types are created once at package level, not module. schema
  contracts operate at package level and dock onto protocol actions and
  data structure but not the underlying code."): a contract is on what a
  package offers, its actions and its data; a module is code under it
  and declares none. The schemas the first build put in modules
  (`record`, `json`, `request`, `data`) are that build's, to be declared
  by packages.
- **A type is the package's whose concern its content is** (the human,
  2026-11-30: "The fact that the runtime deals with it doesn't mean it
  should be in the runtime. The same for commisioning - it is a runtime
  concern, but only for the execution not the contents"): not the
  package of the code that executes or reads it. A protocol's config is
  the protocol package's, the manifest of the packages placed the boot
  package's, though the runtime reads both.
- **A core type is unique in the family** (the human, 2026-11-25: "We
  will enforce that within a package family (base for the current)"):
  its name without a namespace is declared once, by one package; the
  package's namespace is its base variant's. A rule for what is
  written; its check is not built.
- **Every type and subtype unique by its name, without a namespace**
  (the human, 2026-11-30: "condition 2: I think the reviewer didn't realise that type and subtypes are all unique without namespace. The levels are in the sequence of creating variants. Is the documentation not clear on this?"; "so we need to make that clear, because that is how we are going to operate for the implementation of the base family. We can evaluate how successful it is when that is done"): within the family a type's name and each of its
  subtypes' names is declared once, so a name alone says which it is;
  the package namespace inside the family (a type's internal URI keeps
  its package), one namespace for the family outside it. A URI's levels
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
from it, behind the scenes (the human, 2026-11-25: "we can use URIs
within our system and carry a compatible AVRO name 'under the hood'").

- **Named by its URI**: `<org>/<package>/<name>`, a module's
  `<org>/<module>/<name>`: `haiccing/base-package-help/annotate-answer`.
  Each part a data name's URI form (`base-docs-uri`, "Data names").
- **Its AVRO full name by the data-name mapping**, exact both ways, each
  part its data name: `/` becomes `.`, each part its data name,
  `haiccing.basePackageHelp.annotateAnswer`; the name the core type, the
  namespace its variant. A schema whose name does not map is still a
  schema, known by its fingerprint only.
- **AVRO's own types by a URI too**, `avro/<name>` (`avro/string`,
  `avro/long`, `avro/bytes`, the eight primitives): no schema file, held
  by every mrepo without asking; so a type is always named by a URI.
  `avro` is reserved as a URI's first part (the human, 2026-11-27: "yes"):
  no organisation by that name; an `avro/` URI that is none of the
  eight is refused.
- **A variant named from its base, the core name last** (the human,
  2026-11-29, as types are combined at runtime, where packages do not
  exist: "declare the type under the same fully qualified name as the
  base type but use suffixes to uniquely name the variant"; "use the
  'inner type' fully qualified name and suffix it with the base type";
  "The namespace comes from the most inner. If none then use base type
  namespace with variant name"): a combination, the innermost type's
  URI followed by each outer core name, the outermost last
  (`haiccing/base-package-runtime/request/record`, a `record` carrying a
  `request`: `haiccing.basePackageRuntime.request.record`); a variant
  amending its base's own schema, the base's namespace, the variant's
  name, then the core name (`haiccing/base-package-runtime/<variant>/record`).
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
  composed** (the human, 2026-11-30, of `hook/script`: "I agree"): a
  declared type at `types/<name>.avsc`, a declared variant below its
  base's folder (`types/hook/script.avsc`,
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
  AVRO's Parsing Canonical Form (the human, 2026-11-27: "can't you
  amend how the fingerprint is created?"): that form also leaves out
  defaults, aliases and logical types, which change how data is read;
  here they are part of the identity, only the descriptions are not. A
  schema never changes; a new version in the family is a new type
  name, its own URI, a rule of runtime (the human, 2026-11-30: "that rule
  is runtime. During development of base, where we are refactoring code
  the type is updated, URI remains": while `base` is developed a type
  changed keeps its URI; "new version, new type name" is between
  installs) (the human, 2026-11-29: "New version in family=new type name";
  "Fingerprint on type"; "Make no assumptions about external even if
  same family"; "Everything we are doing now is internal"); the registry refuses another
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

Schemas cascade (the human, 2026-11-21: "there is the kafka record, the
request (plus response), and then within potentially many other schemas
optional depending on the context"): each level a schema of its own,
self-contained, knowing nothing of the one around it. As built, the
runtime package's types (`haiccing/base-package-runtime`, `types/`):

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
  at deploy (removed with the request's new structure, 2026-11-26);
  still carried by the packages not yet brought to `types/`. The
  pattern's how-to: `base-docs-package`, `schemas`.
- **Listed by the registry**: `avro-registry/types`, every type of the
  install, by URI; `avro-registry/get <URI>`, one, its schema attached.
  The info layer's `schemas` page, the first build's list, is retired.

## The registry

Types and variants are declared by the packages; the registry gathers
them (the human, 2026-11-28: "types and variants are declared by the
packages, and packages are self-contained. A package always is an
install on its own that includes all its dependencies"). The component,
`base-component-avro-registry`: `base-docs-vision`, "Type system".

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

Compatibility is the reader's question, at read time (the human,
2026-11-21: "does this schema allow me to read it in 'this schema
way'? The is-like question, rather than is."): AVRO's resolution, the
writer's schema (by its URI within the family, its fingerprint across)
against the reader's; fields by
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

The human, 2026-11-21: "Better to work in typed topics to keep
structure. The structure of every log is the same at the kafka level,
but the type is the value type - that is the data payload".

- **A Kafka record's structure**: every topic's records are the record
  ("The cascade"); what a topic holds is its value's core type.
- **Named by its type, by an algorithm** (the human, 2026-11-30: "I
  think that constraint is unnecessary, you can use it as a naming
  algorithm"): `request-summary`, never a generic word ("log"); the
  runtime layer's `runtime/identity` (of `identity`),
  `runtime/service-state` (of `service-state`); whose it is, is where it
  is (a peer mrepo's `request-summary` topic).
- **Single partition, offset indexing** (the human: "For base we start
  with single partition topic with offset indexing"): a topic's records
  by offset only, a file each under its offset, 13 digits; a setting the
  latest record of its topic.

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
first step (2026-11-30): the request layers' variants laid in at
`avro/variants/<position>` ("Data shapes"), the inbox check removed
("Internal is trusted"), the registry declaring the type of the schema
it attaches ("The platform gives correct contract information"),
nothing preloaded, the written records checked at build time by
compatibility ("Build time and runtime apart"); the variants' second
step's first part (2026-11-30): the record a data container naming its
value's type in its headers, `json` and its subtypes, the runtime layer
as records (its identity and service state topics, the hooks typed),
the registry gathering `types/` at any depth; the variants' second
step's second part (2026-11-30): the hooks, the active protocols, the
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
- **The `avro` package**; `mycelium-value-avro` retired into
  `mycelium-value` as the parked packages are brought over.

Not in scope: a record crossing out of the install with its schema
whole. The vision, `base-docs-vision`, "Type system"; the boot's
layers and stages, `base-docs-haicc`, `boot`.
