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
- **No free-form JSON, no "any"**: every field of a concrete type. A
  value whose type is not in the structure names it: a record its
  value's by URI ("Data in motion is fully self-contained", below; not
  built), an attachment its content's by its `type`. (The first build's
  declared `json` type, `mycelium-value-avro/json`, is not used by what
  is brought to the request.)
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
  value of the type its position's variant registers (below), named in
  the record itself ("Data in motion is fully self-contained").
- **Variants register structure on topics** (the human, 2026-11-29:
  "Variants are used to register structure on topics, needed for
  reflection into structure"; "internal code 'knows' its own topics, so
  doesn't need to check. Internally AVRO type and variants cover a
  'need', when the code doesn't know"): what a topic holds, said in the
  `avro` layer, so code that does not know a topic can reflect on its
  structure; code that writes its own topics writes by the types it
  knows.
- **A variant, for now, a type's use at a position** (the human:
  "variants are mainly use of types, but will include local schema as
  well. Currently use of types is sufficient"):
  `avro/variants/<position>`, the position as it is addressed, its
  plane's prefix with it (the human, 2026-11-29: "variants would live
  at avro/variants/haicc/inbox and outbox. These register the use of a
  type"; `avro/variants/haicc/inbox`, `/haicc/outbox`,
  `/request/done`; first written `<type>/<position>`), its data the type in use by its URI, `{ "type":
  "haiccing/base-package-runtime/request" }`, the value's type (the
  envelope the same everywhere); no fingerprint (the human:
  "fingerprint are not important, they are important between installs,
  so only need to be on the type definition"). A local schema is not
  written there: an amended schema is declared as a type first (next
  but one, "Every schema a type, every use a variant"). Structure a package's setup lays comes with its variants (the
  human: "Where structure is part of the package setup it will be
  accompanied by variants in the avro layer"). The registry does not
  gather variants (the human: "not in scope at the moment").
- **Every schema a type, every use a variant** (the human, 2026-11-29,
  "ok", of: "all variants that define an amended schema are registered
  as type first and their use registered afterwards"): an amended
  schema is a type, in `avro/types/` at its URI ("Names": a variant
  named from its base), held as any type is; its use is the entry at
  its position in `avro/variants/`, naming it by URI, never a schema. A
  variant with its base's schema is not declared: its use names the
  base.
- **A position's variant the type every record there is** (the human,
  2026-11-29: "the variant 'is' the base type for inbox. It has to be a
  request"; of a request's inner types, "agree" to: resolved, not
  registered): the inbox's is the base `request` (above). Types named inside the data (an attachment's `type`) are
  resolved where they are used and held as types, no variant of their
  own; a position bound to one inner type names the composed type
  ("Names").
- **Internal is trusted** (the human, 2026-11-29: "This is allowed
  because we are in a trusted environment"; "Writers into the inbox are
  trusted"): within an install every writer is trusted, so nothing
  written there is checked again where it is read; correctness comes
  from the writer (next, "Reading and writing"). A check belongs only at a boundary where
  an untrusted writer comes in: anything external, no assumption made
  of it even of the same family, through an RPC server later. Not built yet: the inbox still checks a record by its types
  (`mrepo-base-request`, `wrong`), removed when variants are laid in (next).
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
  Not built: today `avro-registry/get` types it `avro/string`.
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
  ("Variants register structure on topics"). Not built: today's JSON
  records (the boxes, `request/done`) carry no type; how a record
  carries its type comes after variants are laid in.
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
  record; the rule, `base-docs-vision`, "Mycelium". Not built.
- **Built so far**: the link's type, `haiccing/base-package-runtime/link`
  (the base, the human: "shouldn't the base type be link, and registry a
  variant?"). Not yet: the records written today in the envelope and
  under contract (`main`'s data, a layer's `.layer.json`, the
  shortcuts, the `links` layer's records, the packages manifest, the
  link), their variants laid in: next.
- **A time is ISO 8601 text in JSON**, milliseconds in AVRO
  (`timestamp-millis`): a record's `timestamp`, a log entry's `time`.
- **Bytes are base64 text in JSON and in memory**, bytes in AVRO, a
  logical type of the engine's (`base64`): an attachment's `content`.
  Strict: text that does not decode and encode back to itself is
  refused.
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
- **A core type is unique in the family** (the human, 2026-11-25: "We
  will enforce that within a package family (base for the current)"):
  its name without a namespace is declared once, by one package; the
  package's namespace is its base variant's. A rule for what is
  written; its check is not built.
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
  wherever it is made; told from a declared type by its length (more
  than `<org>/<package>/<name>`). A base with two open parts filled at
  once is not named by this yet: nothing needs it.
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
  name, its own URI (the human, 2026-11-29: "New version in family=new type name";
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
  fully self-contained"; not built). The plain form, the value's bytes
  alone, is `mycelium-value`'s.

## The cascade

Schemas cascade (the human, 2026-11-21: "there is the kafka record, the
request (plus response), and then within potentially many other schemas
optional depending on the context"): each level a schema of its own,
self-contained, knowing nothing of the one around it. As built, the
runtime package's types (`haiccing/base-package-runtime`, `types/`):

1. **The record**, the transport's envelope, Kafka's: `topic`, `key`,
   `offset`, `timestamp`, `headers`. Its base holds no value: a
   stream's record with its value is a variant of it, its value the
   stream's type. Read by what carries records.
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
   where its value is when it is not carried (`at`). Today the one
   place a value names its type (a record to name its value's: "Data
   shapes", not built). Written and read under the hood: an action
   hands over a value and is handed a value; an mrepo that passes an
   answer on carries the bytes and needs nothing of their type.

Knowledge stays with its concern; each level versions on its own. A
request sent on to another mrepo is a request of its own there: linked,
not copied.

## In a package

A package carries its types; where it is deployed they are known.

- **`types/`, its core types**: `types/<name>.avsc`, the base schema of
  each core type the package declares, a `doc` on it and on every field;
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
  install's sources declare, loaded strictly into its `main`, a file a
  type at its URI; a changed type under a URI it holds refused; the
  sources, the folders its packages manifest records. Variants not in
  it yet.
- **Held by an mrepo**: what it is given by the registry, kept in its
  `avro` layer, the runtime's preload its own from its deploy
  (`base-docs-package`, `mrepo/avro`, "Its types").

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
- **Named by its type**: `request-summary`, never a generic word
  ("log"); whose it is, is where it is (a peer mrepo's
  `request-summary` topic).

## What stays JSON

- **Documents in git**: plain JSON, written by their type, read as
  they are ("Internal is trusted", "Reading and writing").
- **The request layers, the inbox and the outbox** (`haicc/inbox`,
  `haicc/outbox`): JSON documents, a
  record around a request, written by their types; today still checked
  at the inbox by them, strict, until it is removed, when variants are laid in. The same structure in JS,
  JSON and AVRO. An attachment's content inside them is AVRO's binary,
  as base64 text.

## What is next

Built since: the registry as a component, its type data in its `main`;
the `avro` layer in every mrepo, the runtime's preload in it (today the
three); an attachment carrying its content, converted under the hood; a
runtime requesting a type it needs and does not hold of the registry,
through the link in its `avro` layer, where a value is written; the
boxes moved to the `haicc` plane, `haicc/inbox` and `haicc/outbox`
(`base-docs-vision`, "Request realms"), where the variants will be laid
in.

Agreed and not built:

- **Variants**: variants laid in at `avro/variants/<position>`
  ("Data shapes"); the inbox check (`wrong`) removed ("Internal is
  trusted"); the registry declaring the type of the schema it attaches,
  `haiccing/base-component-avro-registry/schema`, and the runtime
  preloading it ("The platform gives correct contract information";
  `base-docs-package`, `mrepo/avro`, "Its types"); its second step, a
  record naming its type by URI ("Data in motion is fully
  self-contained"); the records written today brought into the envelope
  and under contract ("Built so far").
- **Records first everywhere, documents as views** (`base-docs-vision`,
  "Mycelium").
- **Reading a value of a type not held.**
- **The `avro` package**; `mycelium-value-avro` retired into
  `mycelium-value` as the parked packages are brought over.

Not in scope: a record crossing out of the install with its schema
whole. The vision, `base-docs-vision`, "Type system" and "Solutions".
