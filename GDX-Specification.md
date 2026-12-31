# GDX — Graph Data eXchange Specification

- **Status:** Draft v0.43.0 (working draft, pre-1.0)
- **Date:** 2026-12-31
- **Editors:** 
- **Authors:** Julian Mussi


## Abstract
This document defines the GDX abstract data model, the GDX prefix vocabulary and composition rules, the canonical text form, and the schema and validation mechanism. It is independent of any particular wire format. Companion specifications cover the Compact and Binary Forms.


## Status of This Document

This is a pre-1.0 working draft. The specification is under active refinement; revisions may include breaking changes until v1.0.

### Revision History

| Version | Date       |
|---------|------------|
| v0.43.0 | 2026-12-31 |
| v0.42.0 | 2026-12-31 |
| v0.41.0 | 2026-12-29 |
| v0.40.0 | 2026-12-27 |
| v0.39.0 | 2026-12-25 |
| v0.38.0 | 2026-12-24 |
| v0.37.0 | 2026-12-24 |
| v0.36.0 | 2026-12-23 |
| v0.35.0 | 2026-12-20 |
| v0.34.0 | 2026-11-30 |
| v0.33.0 | 2026-11-02 |
| v0.32.0 | 2026-10-20 |
| v0.31.0 | 2026-10-19 |
| v0.30.0 | 2026-10-19 |
| v0.29.0 | 2026-10-12 |
| v0.28.0 | 2026-10-06 |
| v0.27.0 | 2026-07-19 |
| v0.26.0 | 2026-07-17 |
| v0.25.0 | 2026-07-16 |
| v0.24.0 | 2026-07-11 |
| v0.23.0 | 2026-07-07 |
| v0.22.0 | 2026-07-07 |
| v0.21.0 | 2026-06-09 |
| v0.20.0 | 2026-06-09 |
| v0.19.0 | 2026-06-09 |
| v0.18.0 | 2026-05-25 |
| v0.17.0 | 2026-05-25 |
| v0.16.0 | 2026-05-25 |
| v0.15.0 | 2026-05-25 |
| v0.14.0 | 2026-05-25 |
| v0.13.0 | 2026-05-25 |
| v0.12.0 | 2026-05-25 |
| v0.11.0 | 2026-05-20 |
| v0.10.0 | —          |
| v0.9.10 | —          |
| v0.9.9  | —          |
| v0.9.8  | —          |
| v0.9.7  | —          |

Detailed change descriptions for each revision are collected in **Appendix B — Detailed Revision History** at the end of this document.


## Table of Contents

1. [Introduction](#1-introduction)
2. [Conventions and Terminology](#2-conventions-and-terminology)
3. [The GDX Abstract Data Model](#3-the-gdx-abstract-data-model)
4. [Canonical Text Form](#4-canonical-text-form)
5. [Prefix Vocabulary](#5-prefix-vocabulary)
6. [Element Roles](#6-element-roles)
7. [Composition Axioms](#7-composition-axioms)
8. [Schemas and Validation (Templates)](#8-schemas-and-validation-templates)
9. [Transport Semantics](#9-transport-semantics)
10. [Data Persistence](#10-data-persistence)
11. [Open Issues](#11-open-issues)
- [Appendix A — Conformance](#appendix-a--conformance)
- [Appendix B — Detailed Revision History](#appendix-b--detailed-revision-history)

---

## 1. Introduction

### 1.1 What GDX Is

GDX (Graph Data eXchange) is a typed graph data model with a closed structural schema. The model is the primary thing: an abstract content of elements, each with a prefix declaring its role and value-kind, optional identity fields, an optional typed value, an optional schema-type claim, and optional children that compose into trees with graph links. Everything else — the text you write, the bytes on a wire, the objects in a running program — is a *realization* of that model: a concrete form the same abstract content takes for human reading, machine exchange, or in-memory processing. Standard Form (§4), the Compact and Binary Forms (companion specifications), and a runtime's in-memory form are alternative realizations; a GDX document conveys the same model regardless of which one carries it.

This distinction governs how the specification is organized. The model (§3) is authoritative; the canonical text form (§4) and the other realizations are defined as faithful renderings of it, and conversions between realizations transform surface syntax without changing the model content. What this document specifies, then, is the model together with the rules a realization must satisfy to carry that model without loss — most fully for Standard Form, the canonical realization defined here; the Compact and Binary Forms are defined in companion specifications. Conformance is defined in Appendix A and is layered: it ranges from representation conformance (a document is well-formed against the structural and encoding rules) up through schema conformance. The orienting point for a reader new to the document is that GDX is not, at bottom, "a file format" — it is a model, and a realization conforms by carrying that model faithfully.

A short example in Standard Form:

```
<OBJ Alice
    <STR firstName : "Alice">
    <INT age : 24>
    <BOOL active : true>
    <@OBJ #knows : @Bob>
>
```

This declares an Object `Alice` with three typed properties and an @-edge expressing a `knows` relationship to `Bob`. Every element states its role, value-kind, and content explicitly; no external schema is needed to know that `age` is an integer or that the @-edge points to another entity.

This specification is the **normative** definition of GDX: the data model (§3), the canonical text form (§4), the prefix vocabulary and roles (§5–§6), the composition rules (§7), the schema mechanism (§8), transport (§9), and conformance (Appendix A). It is written for implementers and for adjudicating conformance.

A reader new to GDX — wanting to understand what it is, why it is shaped this way, and how to think in it — should start with the **GDX Primer** (companion, non-normative), which introduces the model by example, states the design goals, and compares GDX against JSON, YAML, XML, RDF/OWL, and binary protocols. The Primer teaches; this document specifies. The two are cross-referenced: the Primer cites the specification sections that define each concept normatively.


### 1.2 Scope of This Document

This specification defines the GDX core: the data model, the prefix vocabulary, composition rules, the canonical text form, the identifier and literal grammars, and the Template-based schema mechanism. It does not define standardized predicate vocabularies, semantic types, validation extension catalogs, or the binary wire format. These are the subject of companion specifications and the *GDX Common Vocabulary*.

The core specification is intentionally minimal. Concerns that are likely to evolve over time — predicate semantics, domain-specific types, validation extensions, mapping conventions — live outside the core in versioned vocabularies that may evolve without revising the structural specification.

This document specifies:

- The element model and field semantics (§3); the conceptual introduction is in the GDX Primer.
- The abstract structure of a GDX element (§3).
- The canonical text form (§4).
- The closed prefix vocabulary, structural roles, and modifiers (§5).
- The composition rules that govern legal nesting (§7).
- The Template-based schema and validation mechanism (§8).
- Transport-layer semantics for exchange between systems (§9).
- Persistence and interchange considerations (§10).
- Conformance requirements (Appendix A).
- Comparison with other data formats (the Format Comparison companion specification).


---

## 2. Conventions and Terminology

This section defines the terms used throughout the specification. The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are interpreted in the sense established by RFC 2119.

### 2.1 Core Terms

- **element** — a single GDX node. The unit of structure; every element has a prefix and may have identity fields, a resource, and children. The term is generic and applies to any role.

- **Prefix** — the leading token that declares an element's role. Belongs to the closed vocabulary defined in §5.

- **Role** — the structural position an element occupies in the data model *and* the conceptual interpretation that position carries. A role names both the structural shape (what fields and children are admitted) and the meaning (how the element is to be interpreted in relation to its parent and the wider document). The closed enumeration of roles — Object, Record, Block, Property, Set, Node, VAL, HEAD, @-Edge family (`@OBJ`, `@REL`, `@HEAD`), Reference family, Qualifier, Extension, Template, Relation Declaration, Annotation, Package, Group — covers both axes; each role's detail is in §6. Obtained from a prefix by stripping any modifier.

- **Modifier** — a sigil or letter prefix-fragment that adapts a base role: `*`(Set), `.`(Qualifier), `_`(Extension), `N`(Node), `DEF`(Template). `N` is also a base in its own right: the bare `N` is the Node element with no value (§6.12). A Node element composes by the Node row whatever its value-kind (§7.1).

- **Node element** — an element of the Node role (`N`, `NSTR`, `NINT`, `NFLOAT`, `NBOOL`, `NBYTE`, §6.12): a semi-structured element whose `Name` says what kind of element it is, whose Node-element children may share a `Name`, and whose children no Template aligns on.

- **Resource** — the typed scalar value carried by an element, when present. Resource value-kinds are `string`, `int`, `float`, `bool`, `bytes`, and `target` (§3.3).

- **Value-Kind** — the type category of a Resource. Distinct from Role (which describes structural position). A Property of prefix `STR` carries a Resource of value-kind `string`.

- **Identifier** — any of the three identity fields (`Name`, `Id`, `Predicate`) that name or link an element. Some roles require at least one (§3.2).

- **Document** — a single rooted GDX tree, or a sequence of root-eligible elements treated as a unit of serialization. Which roles may root a document is fixed normatively by the root rule (§7.2); informally, the root(s) are Objects, HEADs, Templates, REL declarations, or Packages.

- **Data layer** — the set of GDX roles representing persistent, addressable, schema-validatable content: Objects, HEADs, Records, Blocks, Properties, Sets, Nodes, Edges, Qualifiers, Extensions, Templates, Relation Declarations, and Annotations.

- **Transport layer** — the set of GDX roles representing transient organizational and exchange constructs: Package and Group (§9). Transport-layer constructs are unpacked by receivers and are not persisted as such.

- **Core** — the structural and semantic content normatively defined by this specification: the prefix vocabulary, the element model, the identifier and literal grammars, the composition axioms, the Template structure and instance-alignment mechanism, the universal claim rule, and the primitive value-kind axioms. The core is what GDX *is*; it is fixed by this specification and does not change when extensions are added. (Distinguish "the core" — the concept — from "the Core Specification" — the document name. The latter is this document.)

- **Extension** — vocabulary-defined material that rides on top of the core through GDX's extension-point mechanisms. Extensions include: predicate identifiers in the `Predicate` field, Template Ids in the `Type` field (the durable identity a `--type` token resolves to, §8.5.2), and Constraint Extension elements (§8.4) carrying constraint identifiers from external vocabularies. The core records extensions structurally and validates their well-formedness; their *semantic content* is interpreted externally by consumers that understand the vocabulary in question. The core/extension distinction is the **interpretation** boundary between what GDX knows and what GDX merely carries.

- **Core layer / Extension layer** — when a discussion needs to distinguish what GDX understands from what GDX hosts, the terms *core layer* and *extension layer* refer to those two sides of the interpretation boundary. The core layer is owned by this specification; the extension layer is owned by external vocabularies and their consumers.

### 2.2 Conformance Layers

GDX defines a layered conformance model: each layer is independent, evaluated by a different agent, and reports its own kind of error. This subsection introduces the model conceptually and records the decision behind its shape; the full normative statement of the layers — what each covers and what conforming implementations MUST do — is **Appendix A.1**, which is authoritative. (A future revision may relocate the normative layer model to a standalone early section; until then A.1 is its home and this subsection defers to it.)

In outline, there are three rungs with three owners:

- **Layer 1 — Representation Conformance** — how a value is encoded (prefix-to-value-kind matching, literal grammar, representation tags, round-trip text equivalence). Owned by GDX; evaluable at parse time; errors are *malformed document* errors and are absolute.
- **Layer 2 — Structural Conformance** — whether targets resolve and instances align to declared shapes: @-Edge and REF target resolution (§6.4.1, §6.16), `--type`/`#predicate` resolution to a Template/REL by **Id** (§8.5.2), and whether an instance's children align to a claimed Template's declared slots by **Name**, and then by `Predicate` (§8.1–§8.3). Owned by GDX; evaluable by any consumer that can resolve Templates and targets, without external vocabulary knowledge.
- **Layer 3 — Constraint Conformance** — whether values satisfy a particular constraint vocabulary's constraints (`xsd:`, `json:`, a domain vocabulary). Owned by the constraint vocabulary, not GDX; evaluable only by a consumer that understands that vocabulary. GDX records Constraint Extension elements (§8.4) but renders no verdict on them.

The layers are independent and the verdicts are vocabulary-relative above the primitive floor; Appendix A.1 states the conformance combinations and the reporting requirement normatively.

**Why decompose this way (decision).** The decomposition reflects the core/extension boundary (§2.1): Layer 1 and Layer 2 are the **core layer** — what GDX itself defines, owns, and evaluates — while Layer 3 is the **extension layer**, owned by external constraint vocabularies and evaluated by their consumers. The three rungs are named and numbered flatly (1, 2, 3), each independently, rather than as "Layer 1" alongside a "Layer 2a/2b" pair — the earlier sub-lettered form read as though Layer 2a and Layer 2b were minor variants of one thing, when the more consequential split is by owner: Layer 2 is GDX's own procedural check, decidable without loading any vocabulary, while Layer 3 hands the verdict entirely to a vocabulary GDX does not interpret. Flattening the numbering keeps that distinction visible instead of burying it in a shared parent label. The alternative considered was a single, monolithic valid/invalid verdict in the manner of XSD, JSON Schema, and OWL, each of which conflates these rungs into one answer. That was rejected: separating the layers by *owner* is what lets multiple constraint vocabularies coexist on the same data without GDX taking a side (§8.4), and what lets a document be core-valid yet constraint-invalid for one vocabulary and constraint-valid for another. A monolithic verdict cannot express that independence.

### 2.3 Vocabulary Terms

- **Vocabulary** — a versioned collection of standardized identifiers, Templates, and Extensions defining shared semantics for a domain. Vocabularies are layered on top of the core specification through the existing extension and template mechanisms.

- **Common Vocabulary** — the GDX Common Vocabulary, a companion specification shipping with the core. Defines standardized representation-tag suffixes, common Templates (numeric width, hash types, semantic types), and common predicate refinement extensions.

- **Representation Tag** — a literal-level annotation declaring how a value is encoded. Drawn from a closed vocabulary defined in §4.2 and referenced by suffix (e.g., `i8`, `f64`, `d`) or prefix (e.g., `0x`, `0b`).

### 2.4 Identifier Schemes

- **Local Identifier** — an identifier whose meaning is scoped to the document containing it. Property and Record names are local identifiers.

- **Resource Identifier** — an identifier whose meaning extends beyond the document. Object identifiers are resource identifiers. The specification does not constrain the identifier scheme; CURIEs, paths, GUIDs, and other forms are all valid.

- **CURIE** — a Compact URI, of the form `prefix:local`, where `prefix` is a vocabulary alias and `local` is the local identifier within that vocabulary. Example: `gdx:Person`.

The grammar for identifiers is uniform across all identifier-bearing positions (§4.4). The semantic interpretation differs by context but the lexical form does not.

---

## 3. The GDX Abstract Data Model

This section defines GDX at runtime: the abstract structure an implementation must represent, the rules an implementation must enforce, and the semantic states an implementation must distinguish. The conceptual introduction is in the GDX Primer; the text form is in §4.

The data model defined here is the single authoritative content that every concrete GDX representation faithfully realizes (§1.1). Standard Form (§4), Compact Form (companion specification), Binary Form (planned companion), and the programmatic in-memory form a runtime exposes are alternative realizations of the same model: each preserves the same elements, the same prefixes, the same field semantics, the same composition relationships. Conversions between representations transform the surface syntax without changing the model content; a round-trip through any combination of representations yields the same abstract document.

A GDX element is the tuple

```
(Prefix, Id?, Predicate?, Name?, Resource?, Type?, Children*, Metadata?)
```

All fields except Prefix are optional at the data-model level. Whether a given role requires a particular field is governed by §6 (Element Roles) and §7 (Composition Axioms). `Metadata` is set apart from the other fields: it is realization-layer carriage annotation, explicitly **not** part of the model content, and is defined in §4.8.

### 3.1 Element Fields

An element has six model fields plus an out-of-model metadata channel. The Prefix is required; the other model fields are optional at the data-model level. The metadata channel (§4.8) is not a model field — it carries realization-layer annotation and does not participate in model content, equality, or conformance. Whether a particular field is required for an element depends on the element's role (§5) and its position relative to its parent (§3.2).

| Field      | Purpose |
|------------|---------|
| `Prefix`   | Declares the element's role. Required. Drawn from the closed vocabulary in §5. |
| `Id`      | The element's **durable machine identity** — a position-independent token, scoped per §4.4.5, that persistence and every link and reference bind to. A root element's Id is what an `@Base` target literal resolves to, whether an @-edge or a REF carries it (§4.2.6, §6.4); any element's Id is what an `&Id` target literal resolves to within its document. Changing an element's Id **re-identifies** it. |
| `Predicate`      | Names the relationship between the element's parent and its value: `#P` states `P(parent, value)` (§3.1.1). |
| `Name`       | The element's **descriptive name** — a local or resource name used for Template slot alignment (§8.2), for path segments (`GDX-Path.md`), and for display. A Name is a label, not an address: no target literal resolves by Name except through a path (§4.2.6). Names are **not durable**: renaming an element does not change its machine identity. |
| `Resource` | The element's typed scalar value. |
| `Type`     | A Type claim: the Id of a Template the element claims to satisfy. The `--type` token resolves to the Template by the Template's **Id** (§8.5.2), not its descriptive Name. On a Set the claim types the Set's members, not the Set (§6.13.2); on a REF it types the target (§6.16 R7); on a Template it names the Template's supertype (§8.2.5). |
| `Metadata` | *(Out-of-model.)* Realization-layer carriage annotation — flat key/value pairs about how the element is stored or transmitted, not about what it means. Not model content; see §4.8. |

All identity fields (`Name`, `Id`, `Predicate`) use case-sensitive ordinal comparison.

An identity field or `Type` is either **absent** or a non-empty identifier (§4.4). There is no empty value: an empty string in one of these fields is the field being absent, and every realization and runtime treats it so. (A string *Resource* is different: the empty string is a value, §3.3.3.)

On an @-Edge element (§6.4), an existence/specification split applies to the `Predicate` field: the *role* asserts that a relationship exists (an @-edge is, by its role, a relationship), while the `Predicate` field specifies *what* the relationship is — and MAY be empty. An empty Predicate parses to null and means the relationship is **undefined as to nature**: it exists (the role settled that), but its form is not yet specified (§6.4.2). The empty Predicate is the field's ordinary null/absent state — no special syntax and no distinct construct are involved.

Implementations MUST represent these fields as distinct elements of an element's runtime structure. The order in which fields are stored or accessed is implementation-defined; only the children list has a normative order (§3.4).

**Decision: every element divides into an identity portion and a value portion.** The six fields partition into identity (`Prefix`, `Id`, `Predicate`, `Name`) and value (`Resource`, `Type`), with the `:` separator marking the boundary in the text form (§4). *Alternatives considered:* JSON-style bare key-value pairs (identity and content on one syntactic level, with no way to distinguish "this element claims to be of type X" from "this element has value X"); XML-style attribute-versus-element placement (where either can carry identity or content by convention); RDF-style separate triples that must be reassembled to recover an element's full meaning. *Rejected because:* collapsing identity and value forces every richer claim — type, predicate alignment, stable id — to be bolted on by external convention rather than stated on the element itself. The explicit split is what makes an element self-describing (the self-describing-element concept; see the GDX Primer): a consumer can read the identity portion and know the element's role, type, and alignment, then read the value portion for its content, with no external schema. This is the structural basis for the typed-elements and inline-semantic-alignment goals (§1.2). The split is introduced conceptually in the GDX Primer; this is its authoritative basis in the data model.

#### 3.1.1 What Each Field States

An element makes several statements at once, one for each field it fills. Take a parent `p` that holds an element `e` whose value is `v`:

| Level     | Written as          | States                                   |
|-----------|---------------------|------------------------------------------|
| Value     | Prefix and Resource | `p` holds `e`, and `e` has the value `v` |
| Structure | `Name`              | `e` is the field of `p` with this name   |
| Meaning   | `#Predicate`        | `P(p, v)`: `p` stands in relation `P` to `v` |
| Identity  | `&Id`               | `e` is the element with this Id          |
| Type      | `--Type`            | `e` satisfies this Template; on a REF, the target does (§6.16 R7) |

**The statements are independent.** Filling a field adds one statement and changes none of the others, so a reader can work at one level and ignore the rest:

```
<STR home : "Iowa">                      ← on Bob's Object: Bob has a field home, and it holds "Iowa"
<STR #ex:livesIn home : "Iowa">          ← the same, and livesIn(bob, "Iowa")
<STR &h1 #ex:livesIn home : "Iowa">      ← the same, and the element can be found as h1
```

It follows that a `Name` cannot soften a `Predicate`. On an Object that represents a statement, `<STR #ex:livesIn claim : "Iowa">` says that the *statement* lives in Iowa, whatever the field is called.

**`#P` states `P(parent, value)` on every element.** Only what counts as the value depends on the role:

| Element                        | Value                             |
|--------------------------------|-----------------------------------|
| Property, Qualifier, Extension | the scalar; for a `_%KIND` Extension, the target (§6.10) |
| Record                         | the Record                        |
| Set                            | the collection, not each member (§6.13.3) |
| VAL                            | its content, as one value (§6.11) |
| REF                            | the target (§6.16)                |
| @-edge                         | the target (§6.4)                 |

An element with no value (§3.3.3) makes no such statement. An @-edge states one thing more than the others: that a relationship exists, which can be described and identified in its own right. Core records what is stated. Whether it is true, and what follows from it, is for the vocabulary that defines the predicate.

**A child speaks about what its parent stands for.** The element that holds a child is its *holder*; what the child is about is its *subject*. They are the same except in the last three rows:

| Holder                          | Subject of its children                                                 |
|---------------------------------|-------------------------------------------------------------------------|
| Object, Record, Set, Property, REL and any role not named below | the holder itself                       |
| @-edge                          | the relationship that the edge records (§6.4 E3)                          |
| REF                             | the target, as an outside claim (§6.16 R3)                                |
| Block                           | the nearest holder that is not a Block (§6.5)                             |

So one question decides whether a child belongs where it stands: *does it make sense said of the subject?*

Three things are not statements. The content of a VAL is recorded, not stated (§6.11 axiom 7). A slot of a Template says what an instance is to state (§8.1). And the Node-element children of a Node element are its content, arranged by kind: a `#predicate` on one says what that content means and leaves its subject open to the format that defines the kind (§6.12).

### 3.2 Identifier Requirements

Identifier requirements apply to elements in *named-attribute positions* — positions where the element represents a distinct named property of its parent.

The following roles, when in named-attribute position, MUST carry at least one of `Name`, `Id`, or `Predicate`:

- Object (`OBJ`/`O`, `DEFOBJ`)
- Record (`REC`/`R`, `DEFREC`) when not in Set member position
- Property (`STR`/`S`, `INT`/`I`, `FLOAT`/`F`, `BOOL`/`L`, `BYTE`/`B`, and their template variants) when not in Set member position
- Template (any `DEF…`)
- VAL (`VAL`/`V`) when not in Set member position (rare; VAL is typically a named slot)

A REF (§6.16), when in named-attribute position, MUST carry a `Name` or a `Predicate`. With neither, nothing says which field its target fills.

A **Node element** (§6.12) MUST carry a `Name`, wherever it appears; an `Id` or `Predicate` alone does not satisfy this. Under a Node parent the `Name` says what kind of element the child is (`section`, `para`), so a Node element without one has no kind.

A **Template (`DEF…`) and a REL**, wherever it stands (the document root, a Package or Group payload, the content of a VAL, or, for a REL, a HEAD's Body, §6.17), MUST additionally carry an `Id` (not merely a Name or Predicate): the `Id` is the token that `--type` and predicate tokens resolve to (§8.5.2), so a Template or REL without one cannot be a resolution target. A descriptive `Name` MAY accompany the `Id` but does not satisfy the resolvability requirement: a Template or REL with a Name and no `Id` is malformed, and is never read as though its Name were its `Id`.

Elements appearing as members of a Set (§6.13) are in *positional* rather than named-attribute position. They are not required to carry identifiers; they identify themselves by position and value within the Set. Identifiers on Set members are valid and MAY be used when meaningful (for example, to identify individual Records within a Record Set).

An element appearing as the **occupant of a VAL slot** (§6.11) is similarly in a positional rather than named-attribute position with respect to the VAL: the slot is the named-attribute position, and the occupant fills it. The occupant MAY carry its own `Name`, `Id`, or `Predicate` for its own purposes (occupant-level identity, which is part of the value and is not addressable from outside the VAL, §6.11 axiom 7), but it is NOT required to carry an identifier merely because its role would otherwise require one in a named-attribute position. A role whose identifier is required everywhere keeps the requirement in a VAL: a Block's identifier, a Node element's `Name`, the `Id` of a Template or a REL. The two identity levels (slot-level on the VAL, occupant-level on the child) are independent; this separation is what distinguishes VAL from a plain Property whose Resource is the value.

A Prefix is REQUIRED on every element regardless of position. Set members MUST carry their prefix even when their identifier is omitted, because the prefix distinguishes Set members from Qualifiers, Annotations, Extensions, and other elements that may appear within a Set's children. In a Set of Qualifiers or of Extensions, a child with the member prefix is always a member (§6.13.5).

A Property, Record, Edge, or other Resource-bearing element MAY appear with an identifier but no Resource section. The element is well-formed in this state. The semantic interpretation depends on context: in Template context, the form declares a slot without a default value; in instance context, the form represents a null value (§3.3.3).

The lexical grammar for identifiers is uniform across all identifier-bearing positions; see §4.4. The semantic interpretation of an identifier depends on the role that carries it:

- Identifiers on Property and Record elements name a relationship within the document — a slot within the parent's shape. They are functionally equivalent to a field name, label, or variable name in a programming language, and are the key an instance child aligns to a Template slot by (§8.2.1). The relevant field for this role is `Name`.

- Identifiers on Object, HEAD, Template (`DEF…`), and REL elements **identify an entity** and are what links to it resolve to. An Object identifier resolves `@OBJ` edges and `%`-REFs; a Template's identifier resolves `--type` claims; a REL's identifier resolves predicate tokens and `@REL` edges; a HEAD's identifier resolves `@HEAD` edges. Because these identifiers are durable resolution targets, the field that carries the resolvable identity is the `Id` (§3.1, §4.4.5), and resolution keys on the Id, never on the descriptive Name (§8.5.2). The specification places no constraint on the identifier scheme; paths (`/people/alice`), CURIEs (`gdx:Person`), GUIDs, and IRIs (`https://acme.com/people/alice`) are all valid Id forms, and a namespace-qualified form (`ns:localname`) is idiomatic for published, cross-document entities.

This semantic distinction is not reflected in the grammar. A property identifier and an entity identifier draw from the same lexical production (§4.4); they differ only in which field carries them and how consumers interpret them. In particular, a Template or REL MAY carry a descriptive `Name` in addition to its `Id` — the `Id` is what `--type`/`#predicate` resolve on; the `Name`, if present, is a human-facing label free to change without breaking a Type claim or predicate token (§8.5.2).

### 3.3 Resource Value Kinds

A Resource, when present, MUST be one of:

| Value-Kind  | Description                                                                |
|-------------|----------------------------------------------------------------------------|
| `string`    | Sequence of Unicode scalar values (no unpaired surrogates); quoted in text. |
| `int`       | Mathematical integer (any whole number).                                   |
| `float`     | Real number. Representation is determined by suffix (§4.2).                |
| `bool`      | `true` or `false`.                                                         |
| `bytes`     | Opaque sequence of octets.                                                 |
| `target`    | Another element, addressed by its Id or by a structural path (§4.2.6).     |

The Resource value-kind MUST be consistent with the element's prefix family (string-family prefixes carry strings, int-family prefixes carry ints, etc.). Coercion between value-kinds is implementation-defined and SHOULD be avoided.

#### 3.3.1 Numeric Value-Kinds

The `int` value-kind represents any whole number. The `float` value-kind represents any real number. Neither value-kind constrains the numeric range or precision at the model layer. Constraints on range, width, or representation are expressed at the representation layer through suffix tags (§4.2) or at the schema layer through Templates (§8).

A conforming implementation MUST round-trip every representation-conforming numeric literal through serialization (Appendix A). An implementation that cannot represent a particular literal in its internal numeric type MUST reject the literal at parse time as a representation-conformance failure; it MUST NOT silently truncate, round, or coerce.

#### 3.3.2 Target Value-Kind

A `target` resource is a directional pointer to another addressable element by its Id, or by a structural path, written as a target literal (§4.2.6). Targets are interpreted by a resolver, not by the GDX parser; the parser validates only that the literal is well-formed (§4.2.6). The kind of element a target may point at is determined by the prefix of the bearing element — `@OBJ`, `@REL` and `@HEAD` are the @-Edge family whose resource targets an Object, a REL declaration or a HEAD respectively (§6.4); `%KIND` is the REF family whose resource targets an element of role KIND (§6.16). Two constructs carry a target, an @-edge and a %-reference; the word *reference* names only the second. An Extension may carry a REF as its value (`_%KIND`, §6.10), and its target is read as that REF's.

The literal says how far a target reaches: an `&Id` or `$path` stays within the current document, and an `@Base` crosses to a root element, in this document or another (§4.2.6). The order in which a resolver searches for a root is normative (§6.4.1); which documents are loaded alongside, and whether a resolver reaches the network for a globally-resolvable Id, is system-defined.

For the special case of @-Edge elements (`@OBJ`, `@REL`, `@HEAD`, §6.4), the Resource is always of the `target` value-kind, addressing a root element by its Id (`@Base`), and the `#predicate` field names the edge type.

#### 3.3.3 Absence and Null Values

A Property element exhibits one of three distinct states with respect to its value:

- **Absent**: the element does not appear in the document. Whether absence is permitted is a schema concern (§8).

- **Null**: the element is present but carries no Resource value. The Property exists structurally but has no value. In Template context, this form declares a slot without a default value; in instance context, this form represents a null value (analogous to SQL `NULL` or JSON `null`).

- **Present with value**: the element appears with an explicit Resource. The Property carries the indicated value.

These three states are structurally and semantically distinct. Implementations MUST represent them as distinct values at runtime; consumers MUST NOT conflate null with present-with-value, and SHOULD NOT conflate either with absent.

For string-typed Properties, the present-with-value state includes the empty string. The empty string is a legitimate string value, distinct from null — an explicit empty string is a value the Property carries, while a null Property carries no value at all. For other value-kinds, there is no "empty value" analogue — the integer zero is a value, not an "empty integer"; the boolean false is a value, not an "empty bool". The distinction between empty and null applies only to strings.

The following table summarizes the states and their typical use:

| State                | Semantic                                                  | When to use                                         |
|----------------------|-----------------------------------------------------------|-----------------------------------------------------|
| Absent               | The attribute does not apply or has not been determined   | The schema declares the field as optional; the value is genuinely unknown or inapplicable |
| Null                 | The attribute applies but has no value                    | The value is known to be missing (e.g., a person with no middle name) |
| Present with value   | The attribute has the indicated value                     | The value is known and is the indicated content     |
| Empty string (strings only) | The attribute has the empty-string value           | The value is known to be the empty string (rare in practice; usually indicates a default or placeholder value rather than a true absence) |

Distinguishing absent from null matters most when consumers act on the difference. Absent typically means "no information"; null typically means "information that the value is missing"; present-with-value means "this is the value." A schema designer who treats all three as equivalent is generally creating bugs that surface in transit between systems with different default behaviors.

The textual representation of these states — the bare-versus-empty-value forms a null element may take in serialization — is defined in §4.1.

### 3.4 Children

Children form an ordered list. Order is preserved through serialization and is significant for round-trip equivalence (Appendix A). The semantic significance of order is determined by the parent role and any Template the element claims to satisfy.

Set elements (§6.13) carry their members in document order. Set membership does not imply unordered semantics in the data-structure sense; the term refers to the multi-valued nature of the collection rather than to any ordering property.

Every child has exactly one parent. A node detached from its parent and not reattached is no longer part of the document.

---

## 4. Canonical Text Form

This section defines how GDX elements are represented as text: the syntax for writing an element, the textual markers (sigils and separators) that introduce its fields, the whitespace rules, and the literal grammars for each value-kind. The conceptual introduction is in the GDX Primer; the data-model rules an implementation enforces are in §3.

Other text forms (compact, binary, alternative tab-indented) MAY be defined elsewhere and remain conforming so long as they preserve the fields, ordering, and values defined in §3.

### 4.1 Element Syntax

An element is written as a bracketed token sequence between `<` and `>`. The general form is:

```
<Prefix [&Id] [#Predicate] [Name] [: Resource] [--Type] [{Metadata}]>
    [child elements ...]
>
```

Field write order is **Prefix · Id · Predicate · Name · Resource · Type · Metadata**. The Prefix is required; all other fields are optional. The metadata block, when present, is written last — after the Type — so that a reader (or a stripping tool) consumes the element's entire model content before reaching the out-of-model annotation; see §4.8.

A leaf element MAY be written on a single line:

```
<STR name : "Alice">
```

A non-leaf element places its children between its open and close brackets. The closing `>` matches the most recently opened unclosed `<`. Implementations MAY indent children for readability:

```
<REC address
    <STR street : "Main St">
    <INT number : 100>
>
```

#### 4.1.1 Sigils and Separators

A *sigil* is a single non-alphabetic character (or short character sequence) that introduces a field. The sigils used in field positions are:

| Sigil | Purpose |
|-------|---------|
| `&`   | Introduces the Id field |
| `#`   | Introduces the Predicate field |
| `--`  | Introduces the Type field |
| `{ }` | Delimit the metadata block (§4.8) — out-of-model carriage annotation |
| `@`   | Introduces the root form of a target literal: a root element, by its Id (§4.2.6). In prefix position it marks the @-Edge family (§5.3.2); both uses mean "another root" |
| `$`   | Introduces a path-mode target literal (§4.2.6); grammar specified in `GDX-Path.md` |

The character `:` is a *separator*, not a sigil. It divides an element into an identity portion (Prefix, Id, Predicate, Name) and a value portion (Resource, Type). The Resource itself has no sigil; it is identified by appearing on the value side of `:`.

The sigils `&`, `#`, and `--` MUST be immediately followed by their field content with no intervening whitespace. **Whitespace MUST separate each field from the token that precedes it**, and **whitespace MUST precede the `:` separator**. A bare sigil — `&`, `#`, or `--` followed by anything other than its field content — is malformed; an empty field is expressed by omitting the sigil entirely (for the significance of an omitted `#predicate` on an @-Edge element, see §6.4.2).

**Why whitespace before `:` is mandatory.** The `:` character has two roles in the grammar: it separates the identity portion from the value portion (this section), *and* it is a `NameContChar` (§4.4.1), because CURIE and IRI identifiers carry interior colons (`gdx:Person`, `https://acme.com/x`). Those two roles are distinguished by the whitespace alone: a `:` **preceded by whitespace** is the separator; a `:` **not preceded by whitespace** continues the identifier it is part of. Without this rule the two are ambiguous — `<STR gdx:Person:"x">` could read as the Name `gdx:Person` with resource `"x"`, or as the malformed Name `gdx:Person:` with no separator — so the tight form is rejected and the separator is written ` : `. This is why the canonical form (Appendix A.5) already emits a single space on each side of `:`. The companion rule — whitespace before every field — makes the whole identity portion uniformly whitespace-delimited, so a field boundary never depends on a character being a sigil rather than an identifier character; field order is unconstrained (§4.1), and `NAME &id`, `&id NAME`, and `NAME &id #pred` are read the same way regardless of order.

> **Revision note (whitespace-delimited fields).** Earlier revisions stated "Whitespace MAY appear on either side of `:`", which — combined with `:` being a `NameContChar` — left the tight `name:value` form ambiguous whenever the name contained a colon. The rule is tightened to MUST-precede. Documents that used the tight form on the value separator (`<STR age:30>`) must insert the space (`<STR age : 30>`); canonical output already used the spaced form, so any document that had been through canonicalization is unaffected.

When the `:` separator appears with no identity field on the left in a context where an identifier is required, the element is malformed; conforming parsers MUST reject it. When the `--` sigil appears without a type identifier following, the element is malformed.

**Prefix-position characters** (`.`, `_`, `N`, `DEF`, `@`) and the **suffix-position character** (`*`) are not field sigils — they are part of the prefix token itself and are defined in §5.

#### 4.1.2 Whitespace Rules

Tokens within an element are separated by whitespace. The following rules apply:

- Whitespace MUST separate the Prefix from a following Name when no sigil-introduced field intervenes (so `<REC address>` not `<Raddress>`).
- Whitespace MUST precede the `:` separator (§4.1.1). Whitespace after it is optional: `<STR name : "Alice">` and `<STR name :"Alice">` are valid and equivalent. In `<STR name:"Alice">` and `<STR name: "Alice">` the `:` continues the identifier (§4.4.1), so neither is the element named `name` with the value `"Alice"`.
- Whitespace MAY appear immediately after `<` and immediately before `>`.
- Whitespace within an element is otherwise not significant.

The canonical form used in this specification's examples places a single space between adjacent fields and around the `:` separator. Implementations producing GDX text MAY omit the space after `:` (e.g., `<STR name :"Alice">`) where appropriate to context; the space before it is never optional.

#### 4.1.3 Null Forms

The null state of a Property element (§3.3.3) has two equivalent textual forms:

- **Bare form** (canonical): `<STR middleName>`, `<INT age>`, `<FLOAT weight>`. The Resource section is omitted entirely.
- **Empty-value form**: `<STR middleName : >`, `<INT age : >`, `<FLOAT weight : >`. The `:` separator is present but no Resource value follows.

Both forms denote the same null state. The bare form is canonical for serialization (Appendix A.5); a conforming parser MUST accept either input form, but a conforming serializer SHOULD output the bare form. The empty-value form exists primarily to support natural human editing — when a user removes a value from a present element by deleting the literal but not the separator, the element remains valid rather than becoming malformed.

The same equivalence applies when a Type claim is present with no Resource value: `<STR name --gdx:string>` and `<STR name : --gdx:string>` are equivalent. The bare form (no `:`) is canonical.

### 4.2 Resource Literals

The Resource of an element, when present, is one of six value-kinds. Each value-kind has a defined literal form in the canonical text representation.

| Value-Kind  | Literal Form                                                             | Example                          |
|-------------|--------------------------------------------------------------------------|----------------------------------|
| `string`    | Double-quoted string with backslash escapes                              | `"Alice"`                        |
| `int`       | Decimal digits with optional sign and optional width suffix; alternative bases via `0b`/`0o` prefix | `42`, `25i8`, `0b1010`, `0o17` |
| `float`     | Decimal with point, optional width/representation suffix; or keyword     | `3.14`, `25.50d`, `1.5708f32`    |
| `bool`      | `true` or `false`                                                        | `true`                           |
| `bytes`     | Hex prefix form (canonical) or alternative encoding prefix               | `0x4a3f8c`                       |
| `target`    | Target literal: `@` root, `&` Id or `$` path, or a root composed with either (§4.2.6) | `@people/bob`, `$/people/[1]`    |

#### 4.2.1 String Literals

A string literal is a sequence of characters enclosed in double quotes. The following escape sequences are recognized:

| Escape | Meaning           |
|--------|-------------------|
| `\"`   | Literal `"`       |
| `\\`   | Literal `\`       |
| `\n`   | Newline           |
| `\t`   | Tab               |
| `\r`   | Carriage return   |
| `\u{X}` | Unicode codepoint, where `X` is one or more hex digits |

All other characters appear literally. The string content is a sequence of Unicode scalar values: a `\u{X}` escape naming a surrogate code point (U+D800 to U+DFFF) is malformed, and so is a string whose encoding holds an unpaired surrogate.

```
<STR greeting : "Hello, world">
<STR path : "C:\\Users\\alice">
<STR quoted : "She said \"hello\"">
```

#### 4.2.2 Integer Literals

An integer literal is a sequence of decimal digits, optionally preceded by `-` or `+`, optionally followed by a width suffix.

The width suffix, when present, declares a representation-layer commitment to a specific integer width. The closed suffix vocabulary is:

| Suffix    | Representation                          |
|-----------|-----------------------------------------|
| `i8`      | 8-bit signed integer, range -128 to 127 |
| `i16`     | 16-bit signed integer                   |
| `i32`     | 32-bit signed integer                   |
| `i64`     | 64-bit signed integer                   |
| `u8`      | 8-bit unsigned integer, range 0 to 255  |
| `u16`     | 16-bit unsigned integer                 |
| `u32`     | 32-bit unsigned integer                 |
| `u64`     | 64-bit unsigned integer                 |
| `bigint`  | Arbitrary-precision integer             |

Suffix tokens MUST be immediately adjacent to the numeric portion with no intervening whitespace. A literal whose value exceeds the suffix's range MUST be rejected at parse time as a representation-conformance failure.

Untagged integer literals carry no representation commitment; the implementation chooses an internal representation sufficient to round-trip the literal (Appendix A).

```
<INT count : 42>
<INT temperature : 25i8>
<INT packetSize : 1500u16>
<INT balance : 9999999999999999999bigint>
```

Alternative bases are supported through prefix forms:

| Prefix | Base    | Example      |
|--------|---------|--------------|
| `0b`   | Binary  | `0b1010`     |
| `0o`   | Octal   | `0o17`       |

Width suffixes MAY follow base-prefix literals: `0b11111111u8` is a valid representation of 255 as an unsigned 8-bit integer.

#### 4.2.3 Float Literals

A float literal represents a real number. Three forms are defined:

**Numeric form:** decimal digits with a decimal point, optional sign, optional exponent (`e` or `E` followed by signed digits), and optional representation suffix.

**Integer-form:** decimal digits with optional sign and required representation suffix, or decimal digits with optional sign and optional exponent. An integer-form literal in a float context represents the corresponding real-valued number (`5` represents the real number 5).

**Keyword form:** the keywords `nan`, `inf`, and `-inf` representing IEEE 754 special values.

The closed representation suffix vocabulary for floats is:

| Suffix  | Representation                                    |
|---------|---------------------------------------------------|
| `f32`   | IEEE 754 binary32 (single-precision binary float) |
| `f64`   | IEEE 754 binary64 (double-precision binary float) |
| `d`     | Arbitrary-precision decimal                       |
| `d32`   | IEEE 754-2008 decimal32                           |
| `d64`   | IEEE 754-2008 decimal64                           |
| `d128`  | IEEE 754-2008 decimal128                          |

The suffix commits the literal to a specific representation:

- Untagged literals (e.g., `3.14`) carry no representation commitment. The implementation chooses a representation sufficient to satisfy round-trip text equivalence.
- Binary float suffixes (`f32`, `f64`) commit the value to IEEE 754 binary floating-point at the indicated width.
- Decimal suffixes (`d`, `d32`, `d64`, `d128`) commit the value to a decimal representation, exact for any finite decimal literal.

The choice of representation has consequences for arithmetic exactness, round-trip precision, and inter-system interchange. Applications carrying values where decimal precision matters (currency, exact-precision measurement) SHOULD use a decimal suffix or bind the property to a Template-defined semantic type that constrains representation.

```
<FLOAT temperature : 21.5>
<FLOAT angle : 1.5708f32>
<FLOAT price : 25.50d>
<FLOAT precise : 9.999999999999999d128>
<FLOAT infinity : inf>
<FLOAT undefined : nan>
<FLOAT count : 5>
<FLOAT angleAtRight : 90f32>
<FLOAT balance : 1000d>
```

The integer-form examples (`5`, `90f32`, `1000d`) are valid in float-prefix positions because integers are real numbers; the prefix declares the value-kind and the literal value is representable as a real.

A literal whose precision exceeds the representable precision of the suffix MUST be rejected at parse time as a representation-conformance failure.

Numeric literals are culture-invariant. `.` is the decimal separator. `e` or `E` introduces a base-10 exponent.

**Asymmetry with integer literals.** Float literals (literals containing a decimal point, an exponent, a float suffix, or a float keyword) are NOT valid in integer-prefix positions. A literal with a decimal point implies a real-valued representation regardless of whether the value is integer-valued: `<INT count : 5.0>` is malformed even though 5.0 represents the integer 5. The asymmetry is intentional — integers are a subset of reals, but reals are not a subset of integers, and the literal form signals the intended representation domain.

#### 4.2.4 Boolean Literals

A boolean literal is one of the following forms:

| Form        | Value |
|-------------|-------|
| `true`      | true  |
| `false`     | false |
| `t`         | true  |
| `f`         | false |

Boolean literals are case-insensitive on read. The forms `TRUE`, `True`, `T`, `FALSE`, `False`, and `F` are all valid input. Conforming implementations write boolean values in the lowercase spelled-out form (`true`, `false`); the single-letter forms exist to support input from systems that use abbreviated boolean conventions (PostgreSQL `t`/`f`, certain command-line tools) and to accommodate compact human entry.

```
<BOOL active : true>
<BOOL deleted : false>
<BOOL verified : t>
<BOOL hidden : F>
```

The single-letter forms are unambiguous in Resource position because the prefix declares the value-kind. `<BOOL flag : t>` parses `t` as the boolean true; the same input outside a bool-prefix position would parse as the identifier `t`.

#### 4.2.5 Bytes Literals

A bytes literal is an opaque sequence of octets. Two encoding forms are defined:

| Prefix | Encoding | Example                          |
|--------|----------|----------------------------------|
| `0x`   | Hex (canonical)        | `0x4a3f8c`         |
| `0z`   | Base64 (alternative)   | `0zSj+M`           |

The hex form is the canonical representation. The base64 form is provided as an alternative for cases where compactness matters.

Hex digits are case-insensitive on read; conforming implementations write hex bytes in lowercase. The total number of hex digits MUST be even.

Base64 uses the standard alphabet (RFC 4648). Padding (`=` characters) is required to align the encoded length to a multiple of four characters.

```
<BYTE contentHash : 0xe3b0c44298fc1c149afbf4c8996fb92427ae41e4>
<BYTE publicKey : 0x4a3f8c2b>
<BYTE compactBlob : 0zSGVsbG8sIHdvcmxkIQ==>
```

A bytes literal with no following digits (`0x` alone) is malformed. A hex literal with an odd number of digits is malformed. A base64 literal with invalid padding is malformed.

#### 4.2.6 Target Literals

A **target literal** designates another addressable element, its *target*. It is the Resource of the two link constructs, the @-edge (§6.4) and the %-reference (REF, §6.16), and of an Extension that carries a REF (`_%KIND`, §6.10); the word *reference* names only the second construct. The productions `RootRef`, `PathRef`, `IdRef`, `RootPathRef` and `RootIdRef` name the forms a target literal takes. Five forms are recognized, combining the three operations of root lookup (`@`), id lookup within a scope (`&`), and structural traversal (`$`):

```ebnf
TargetLiteral    ::= RootRef | PathRef | IdRef | RootPathRef | RootIdRef
RootRef          ::= "@" Base
PathRef          ::= "$" PathExpression
IdRef            ::= "&" IdToken
RootPathRef      ::= "@" Base "$" PathExpression
RootIdRef        ::= "@" Base "&" IdToken

Base             ::= (BaseRole ":")? IdToken
BaseRole         ::= "OBJ"  | "REL"  | "PKG"  | "GRP"  | "HEAD"
                   | "DEFOBJ" | "DEFREC" | "DEFSTR"
                   | "DEFINT" | "DEFFLOAT" | "DEFBOOL" | "DEFBYTE" | "DEFHEAD" | "DEFREL"
```

**Every link and reference binds to an Id.** A target literal never resolves by an element's `Name`: a Name is a descriptive label (§3.1), and labels change. The only place a Name takes part in addressing is a path segment (`GDX-Path.md`), where it locates an element by position in the tree rather than identifying it. The two bare-token fields resolve the same way: the token after `--` or `#` is a bare Id token, resolved by the target Template's or REL's Id (§4.4.2, §8.5.2).

**Each sigil has one meaning, in every position.**

- **`@` means "another root".** In prefix position it marks an @-edge, which joins its source to a root element (§5.3.2, §6.4). In the Resource it introduces the `Base`: a root element, addressed by its Id. A root element is one at root-level position (§4.4.5, §7.2): the root of this document, a sibling root carried in the same Package or Group, or the root of another document. `@bob` is the root whose Id is `bob`.
- **`&` means "an Id inside a scope".** A bare `&Id` is looked up within the current document, searching outward from the reference (§4.4.5); it never leaves the document. After a `Base` (`@bob&addr`), it is looked up within that root's scope.
- **`$` means "a structural path"**, from the current document's root or, after a `Base`, from that root.
- **`%` means "a reference"** in prefix position (§6.16); it does not appear in a Resource.

So the literal itself says how far a target reaches. `&addr` and `$/a/b` stay within the current document; anything beginning with `@` crosses to a root, in this document or another. An @-edge and a REF read the same literal the same way: what differs is what each may address (§6.4 E5, §6.16 R5), not what the literal means.

The `Base` production carries an optional role marker — a closed-vocabulary keyword drawn from §5.2 followed by `:` — that disambiguates the role of the resolved root. The marker is most useful in composed forms where the root's role differs from the terminal target's role; in a plain `RootRef` the prefix of the bearing element already declares the role, and the marker is optional. An unmarked `Base` matches a root of any root-eligible role that carries the Id; root Ids are unique within their document (§4.4.5), so the Id alone picks the root, and the role is checked against the bearing element's prefix (for a `RootRef`) or left to the terminal target's role check (for a composed form). A marker, when present, is checked: the resolved root MUST have the named role.

The `PathExpression` grammar and the resolution algorithms are specified in the companion GDX Path Expressions Specification (`GDX-Path.md`); the `IdToken` grammar is defined in §4.4.3 of this document. Implementations MUST conform to `GDX-Path.md` for the contents of any `$`-introduced literal and for the resolution semantics of role markers.

**Root form** (`RootRef`) is an `@` sigil followed by the Id of a root element:

```
@people/bob
@gdx:Person
@7f3a2b9c-4e21-4f88-91d5-abcdef012345
@https://acme.com/people/alice
```

The token following `@` is an Id token (§4.4.3), so a root Id that begins with a digit, such as a GUID, is written directly. The literal resolves to the root element carrying that Id, searched in the order of §6.4.1: this document's roots, then loaded document context, then, for a globally-resolvable Id (an IRI, or a CURIE expanding to one), global resolution. There is no fallback to Names: a root that carries `bob` only as its `Name` (`<OBJ bob>`) does not satisfy `@bob`; only a root whose Id is `bob` (`<OBJ &bob>`) does. The parser validates only that the literal is well-formed. The `@` sigil MUST be immediately followed by the Id token with no intervening whitespace.

**Path-mode** (`PathRef`) is a `$` sigil followed by a path expression. The path traverses the structural tree of the current document, starting at the document root, addressing an element by its location:

```
$/people/alice/mailing
$/orders/[3]/#gdx:postalAddress
```

The `$` sigil MUST be immediately followed by the path expression with no intervening whitespace.

**Id form** (`IdRef`) is an `&` sigil followed by an Id token. The Id is looked up within the current document, starting from the element that carries it and widening outward to the document root (§4.4.5); a bare `IdRef` never reaches another document:

```
&entry-12345
&shippingAddress
&7f3a2b9c-4e21-4f88-91d5-abcdef012345
```

The `&` sigil MUST be immediately followed by the Id token with no intervening whitespace.

**Composed root + path** (`RootPathRef`) concatenates a root form with a path. The `@Base` portion resolves to a root element as a `RootRef` does; the `$PathExpression` portion is then evaluated rooted at that element:

```
@gdx:bob$/contacts/[1]
@https://acme.com/people/alice$/address/[2]
```

**Composed root + id** (`RootIdRef`) concatenates a root form with an Id form. The `@Base` portion resolves to a root element; the `&Id` portion is then looked up within that root's scope. The `Base` may carry a role marker, which is then checked:

```
@gdx:bob&shippingAddress                 ← root gdx:bob, any role
@system/audit-log&entry-12345            ← root system/audit-log, any role
@REL:gdx:knows&annotation-3              ← root gdx:knows, checked to be a REL
@DEFOBJ:com.acme.Customer&firstName-doc  ← root com.acme.Customer, checked to be a Template
```

The two composed forms are the canonical mechanisms for reaching inside another root, in this document or another. The `$` and `&` operators do not combine within a single target literal; pick `RootPathRef` for structural traversal or `RootIdRef` for id-based addressing.

Because `$` and `&` are not members of `NameContChar`, the boundary between the `Base` and the path or id portion is lexically unambiguous. The optional `BaseRole` keyword before `:` is distinguished from a CURIE prefix (`gdx:`, `schema:`) by lookup against the closed `BaseRole` set: only `OBJ`, `REL`, `PKG`, `GRP`, `HEAD`, `DEFOBJ`, `DEFREC`, `DEFSTR`, `DEFINT`, `DEFFLOAT`, `DEFBOOL`, `DEFBYTE`, `DEFHEAD`, `DEFREL` are recognized as role markers. The keyword wins: when the part of a `Base` before its first `:` is one of these keywords, that `:` is the role separator, never part of a CURIE. A root whose Id begins with a role keyword followed by `:` (an Id such as `REL:x`) can therefore be addressed only with an explicit marker in front of it (`@REL:REL:x`).

**Parse-time vs. resolution-time validation of role markers.** At parse time, a `BaseRole` keyword before the first `:` MUST be followed by an Id token; a parser MUST reject a marker with nothing after its `:` (`@OBJ:`). A bareword before `:` that is not a `BaseRole` keyword is not a role keyword of any kind: it is a CURIE prefix and part of the Id, whether or not the prefix is declared, so `@FOO:bar` is the root whose Id is `FOO:bar`. At resolution time, the resolver MUST verify that the resolved root actually has the claimed role; mismatch leaves the target unresolved.

Target literals are the Resource of @-Edge elements (`@OBJ`, `@REL`, `@HEAD`, §6.4) and of REF elements (§6.16). An @-edge takes only a `RootRef`; a REF may take any form:

```
<OBJ &alice
    <@OBJ #knows : @people/bob>           ← @-edge: alice — knows → the root with Id people/bob
    <%REC mailing : $/addresses/[1]>      ← REF: handle to a Record via path
    <%REC home    : &homeAddress>         ← REF: handle to a Record via its Id, in this document
    <%REC work    : @com.acme&hq>         ← REF: handle to the Record with Id hq inside the root com.acme
>
```

**A root form must be able to reach the declared role.** A plain `RootRef` resolves only to a root element, so it is meaningful only under a prefix whose role can stand at root level: `@OBJ`, `@REL`, `@HEAD`, and `%OBJ`, `%REL`, `%HEAD`, `%DEF…`, `%PKG`, `%GRP`. Under any other prefix — `%REC`, `%BLK`, `%STR` and the other value primitives, `%VAL`, the modifier forms (`%.STR`, `%_INT`, `%NSTR`), the REFs to a Set (`%[STR*]`, `%[%OBJ*]`), and `%@OBJ`/`%@REL`/`%@HEAD` — a bare `@Base` can never resolve, and the element is malformed (Layer 1), exactly as an @-edge with a local part is (§6.4). Such a target is reached by a form with a local part: `&id`, `$path`, `@root&id` or `@root$path`. A `_%KIND` Extension (§6.10) follows the rule of its `%KIND`.

**No target literal reaches into a VAL.** An element in the content of a VAL (§6.11 axiom 7) is a target only for a literal written in that same content. For any other literal, of whatever form, it is unresolved. The VAL itself is an ordinary target (`%VAL`).

**Address-mode singularity.** Every target literal resolves to a single element. The target is resolved if and only if evaluation yields exactly one element whose role matches the enclosing prefix; zero matches, multiple matches, and a single match of non-matching role all leave the target unresolved. Resolvers MUST NOT silently select a first match in the multi-match case. For a `RootRef`, the first resolution tier of §6.4.1 in which the Id occurs decides, exactly as the first region does for an `IdRef` (§4.4.5). See `GDX-Path.md` §7 for the normative definition.

The five forms of a target literal serve different addressing strategies. The root form addresses a whole root element by its Id. The Id form addresses any id-bearing element of the current document. A path traverses the structure to reach an element that has no Id. The composed forms reach inside a root, by Id or by path. The choice among them follows from what the target is and where it lives; the reach of each is fixed by its form. When both an Id and a path could address the target, prefer the Id form — Ids are location-stable, paths break under restructuring. An element that must be linked to durably needs an Id: a Name alone makes it reachable only by path.

### 4.3 Type Claims

A Type claim attaches to an element via the `--` sigil and follows the Resource (or the Name, if no Resource is present):

```
<REC address : --com.acme.Address
    <STR street : "Main St">
    <INT number : 100>
>

<DEFOBJ &MyAddress --schema:address
    <STR street : "Broadway">
    <STR city : "Oakland">
>
```

In the first element, `--com.acme.Address` resolves to the Template whose Id is `com.acme.Address`. In the second, the declaring Template's Id `&MyAddress` is the token by which instances will claim it, and its own Type claim declares a supertype: every `MyAddress` is a `schema:address` (§8.2.5). A Template or REL declaration carries its Id in the `&` field like any other element; a bare identifier on it is its Name, which nothing resolves (§3.1, §4.2.6).

The `--` sigil MUST be preceded by whitespace separating it from the previous token, and MUST be immediately followed by a Type identifier with no intervening whitespace. The Type identifier follows the lexical rules in §4.4.

A Type claim asserts that the element's contents satisfy the named Template; on a Set it asserts this of each member instead (§6.13.2), and on a REF of the target (§6.16 R7). On a Template it declares that every instance of the Template is also an instance of the named one (§8.2.5). The identifier after `--` is resolved to a Template by matching the Template's **Id** (§8.5.2) — not its descriptive Name. Resolution locates the Template entity; the subsequent structural check (does the instance's children align to the located Template's slots) is a distinct operation keyed on `Name` (§8.2.1). These are two steps — *resolve the token by Id, then align by Name* — described together in §8.

### 4.4 Identifier Lexical Rules

A single identifier grammar applies to all identifier-bearing positions: the `Name` field, the contents of the `Id` field (which additionally permits a leading digit — §4.4.3), the contents of the `Predicate` field, and the contents of the `Type` field.

#### 4.4.1 Identifier Grammar

```
Name              ::= NameStartChar NameContChar*

NameStartChar     ::= ALPHA | "_"
NameContChar      ::= ALPHA | DIGIT | "_" | "-" | "." | "/" | ":"

ALPHA           ::= "A".."Z" | "a".."z"
DIGIT           ::= "0".."9"
```

An identifier MUST begin with a letter or an underscore. It MAY continue with any combination of letters, digits, underscores, hyphens, periods, forward slashes, and colons. The colon and forward slash are what make CURIE, path, and IRI forms (`gdx:Person`, `people/alice`, `https://acme.com/x`) valid identifiers in **any** identifier position, the `Name` field included — not only the `&`-introduced `Id` field. A vocabulary-qualified `Name` — an Extension or Qualifier whose descriptive name is a CURIE such as `porthol:ns` — is therefore well-formed, which is what lets an application carry the authority that owns a slot in the slot's own name (see §6.10, §6.9).

**The colon is dual-role, and whitespace disambiguates it.** `:` is a `NameContChar` *and* the value separator (§3.1). A `:` preceded by whitespace is the separator; a `:` not preceded by whitespace continues the identifier. This is why §3.1 requires whitespace before the `:` separator: without it, a colon-bearing Name and a tight `name:value` form cannot be told apart. A consequence worth stating: because a bare Name may end in a colon grammatically (`NS:`), `<STR NS:>` is the Name `NS:` (no separator — nothing preceded the colon with whitespace), whereas `<STR NS :>` is the Name `NS` with an empty Resource. Authors relying on colon-bearing Names should keep the separator spaced, which the canonical form does unconditionally.

The forward slash (`/`) is admitted as a continuation character so that IRIs (e.g., `https://acme.com/people/alice`) remain valid identifiers. The forward slash is **not** admitted as a start character: identifiers may not begin with `/`. This narrowing (introduced in v0.11.0) reserves the leading-slash syntactic slot for path-mode target literals (§4.2.6 and the companion GDX Path Expressions Specification). Documents conforming to v0.10.0 or earlier that use leading-slash identifiers MUST be migrated; see `GDX-Path.md` Appendix C for migration patterns.

**Decision: identifiers begin with a letter or underscore.** Restricting `NameStartChar` to `ALPHA | "_"` (and the broader restriction of identifiers to ASCII letters, digits, and a small punctuation set). *Alternatives considered:* permitting a leading digit, leading sigil characters, or Unicode identifier characters. *Rejected because:* a leading digit is lexically ambiguous with numeric literals, and a leading `/` is reserved for path-mode target literals — but beyond those mechanical reasons, the restriction is a deliberate human-factors commitment. Identifiers are read, typed, searched, and grepped by people; keeping them in keyboard-reachable ASCII means an identifier can always be produced from muscle memory and located by a plain text search, with no character-picker and no encoding surprises. This serves the human-authorability and round-trip-readability goals (§1.2) directly. A format that admitted arbitrary Unicode in identifier-start position would trade that everyday ergonomics for a generality GDX's target domain does not need.

Identifiers MUST NOT begin with a digit (which would be lexically ambiguous with numeric literals). Identifiers MUST NOT contain whitespace, brackets, sigil characters (other than as listed above), or other punctuation.

Single-letter identifiers are valid. Position parsing disambiguates them from prefix tokens: the first non-whitespace token after `<` (and any modifier sigil) is always the prefix; subsequent unsigiled tokens in identifier position are identifiers.

#### 4.4.2 Identifier Forms

The grammar is uniform but admits several conventional forms. The following are all valid and serve common purposes:

| Form               | Example                                | Common use                                  |
|--------------------|----------------------------------------|---------------------------------------------|
| Local name         | `name`, `firstName`, `customer_id`     | Property and Record identifiers             |
| Single letter      | `r`, `g`, `b`, `x`, `y`                | Mathematical or abbreviated conventions     |
| Hierarchical local | `people/alice`, `orders/123`           | Object identifiers within a hierarchy (no leading `/`) |
| CURIE              | `gdx:Person`, `schema:givenName`       | Entity Ids, Type refs, Predicate refs             |
| Dotted CURIE local | `gdx:com.acme.Person`                  | Namespace-qualified types                   |
| GUID / opaque      | `7f3a2b9c-4e21-4f88-91d5-abcdef012345` | System-generated identifiers                |
| IRI                | `https://acme.com/people/alice`        | Globally resolvable identifiers             |

All forms work in any identifier position because the grammar accepts the union of their characters. An identifier `gdx:Person` may appear as a Property identifier (unusual but valid), an entity Id, a Type claim, or a predicate token. Consumers interpret the identifier in context. A Type claim (`--gdx:Person`) and a predicate token (`#gdx:knows`) resolve to the target's **Id** (§8.5.2), not its descriptive Name; the CURIE the author writes after `--` or `#` is read as an Id token. Target literals bind by Id too (`@` a root by its Id, `&` an Id within a scope, `$` a structural path); the two mechanisms and their relationship are stated in §4.2.6.

CURIEs are typically expanded to full IRIs by the resolver. The choice between IRI and CURIE is a tradeoff between explicitness (IRI) and compactness (CURIE):

- IRI form: `<OBJ https://acme.com/people/alice ...>`
- CURIE form: `<OBJ acme:people/alice ...>` (where `acme:` resolves to `https://acme.com/`)

This identity model parallels RDF's: globally resolvable identifiers are the canonical scheme; CURIEs and other syntactic forms (paths, local names, GUIDs) are conveniences for specific use cases. The schemes in this section describe the lexical space a `Name` may occupy for descriptive naming; the same schemes are available to the `Id` field (§4.4.3), which carries the element's **durable** machine identity. When an element must be identified — for persistence, or to be the target of any link or reference — the identity belongs on its Id, not on its Name; a Name is never resolved as an address (§4.2.6).

When an IRI appears in `Predicate` position, the lexer recognizes it by the `://` scheme separator and parses it as a URI reference following RFC 3986 syntax. In other identifier positions, the same input is parsed as a maximal identifier (which incidentally captures the URI-like form because all its characters are valid NameContChars). Either way, the value carried is the same identifier; the distinction is lexical.

#### 4.4.3 Id Field Values

The `Id` field carries an **Id token**: the element's durable machine identity (§3.1). An Id token is an identifier token whose grammar additionally permits a leading digit, and whose continuation set (`NameContChar`) admits the identifier-form schemes of §4.4.2 — hierarchical locals, CURIEs, GUIDs, and clean path-style IRIs — so a durable identity MAY be written in any of those forms. The IRIs it admits are the identifier-form ones: those expressible in the identifier character set. An IRI that requires reserved characters (`?`, `#`, `&`, `=`) cannot be carried by the bare token and is out of scope for the `Id` field. This mirrors Turtle's split between the bare `PN_LOCAL` local name and the bracketed `IRIREF`: identifier-form identities are written directly, while a full RFC 3986 IRI carrying query or fragment syntax would need a delimited form — none is defined here, and one is deferred unless a concrete query/fragment-IRI use case arises. The only identifier form an Id MUST NOT take is the leading-`/` path form, which is reserved for path-mode references (§4.4.1).

```ebnf
IdToken     ::= IdStartChar NameContChar*
IdStartChar ::= ALPHA | DIGIT | "_"
```

All of the following are valid id values:

```
<STR &1 : "Broadway">
<REC &shippingAddress
    <STR street : "Main St">
>
<REC &7f3a2b9c-4e21-4f88-91d5-abcdef012345 #log:event ...>
```

The leading-digit relaxation is unambiguous because an Id token never appears in an open lexical position: it is always introduced by the `&` sigil, whether in field position (§4.1) or in a target literal (§4.2.6) — after `&`, or after the `@` of a `Base`, so the digit-start ambiguity with numeric literals that motivates the `NameStartChar` restriction (§4.4.1) cannot arise. Id tokens are opaque: they carry NO numeric interpretation and are compared by case-sensitive ordinal equality like every other identity field (§3.2). An all-digit Id is a token, not a number — `&01` and `&1` are distinct Ids.

The digit-permissive start admits the two id idioms that plain identifiers exclude: sequential tokens (`&1`, `&2`, … for log entries and append-only records) and digit-leading GUID/UUID tokens (`&7f3a2b9c-…`). Named Ids serve semantic identities (named addresses, designated child records), and IRI/CURIE Ids serve globally-resolvable durable identities. The Id is the element's durable machine identity and its location-stable target (§3.1, §4.2.6, §4.4.5): it is what persistence and every link and reference bind to, and — for a root element (§4.4.5) — what an `@Base` target literal resolves to, on an @-edge or a REF (§4.2.6, §6.4). Because Id is durable identity and `Name` is descriptive, the two are independent registers: changing a `Name` renames an element without changing its identity, while changing an Id re-identifies it. Once an Id has been externally referenced or persisted, it SHOULD NOT be changed. Ids are NOT slot positions for Template-instance alignment, and the `Id` field is excluded from the universal claim rule (§8.2.3): alignment uses the `Name` field. An Id on a Template's slot identifies that slot within the Template; it is never offered to the slot's instances (§8.2.3).

#### 4.4.4 Identifier Length and Collisions

The identifier grammar imposes no maximum length. In practice, identifiers should be long enough to be meaningful and short enough to keep documents readable.

Practical guidance:

- Local identifiers (Property names, Record fields) typically fit comfortably in 1-50 characters. Longer names accumulate visual weight without adding clarity.
- Hierarchical local identifiers (`orders/2026/04/29/customer-12345`) may run longer when they encode hierarchy; readability remains the constraint. Such identifiers do not begin with `/` (see §4.4.1); the leading-slash form is the path-mode target syntax (§4.2.6).
- IRI-form identifiers may run to several hundred characters when full URIs are used. This is acceptable but compact identifiers (CURIEs, GUIDs) are preferred for documents that are read or edited by humans.
- Implementations SHOULD impose an upper limit on identifier length (a reasonable default is 1024 characters) to bound memory use and prevent denial-of-service via pathologically long identifiers in untrusted documents.

Identifier collisions across documents are an application concern, not a parser concern. Two documents using `gdx:Person` are referencing the same conceptual identifier; whether they refer to the same Template depends on the resolver's vocabulary mapping (§8.5.2). Within a single document, Ids in the same scope MUST be unique (§4.4.5), because Ids are what target literals resolve to (e.g., two top-level Objects with the same Id is malformed); Ids in different scopes are independent.

**Sibling names.** Whether two siblings may share a `Name` is decided by their parent and by what they are, looking only at the children of one element:

- Under a **Node parent** (§6.12), two Node-element children MAY share a `Name`. There the `Name` says what kind of element a child is, and kinds repeat (`para`, `para`, `para`). A path that steps through a shared Name matches every such sibling and is unresolved in address mode; `name[n]` picks one (`GDX-Path.md`).
- Every other child in named-attribute position (§3.2) MUST carry a `Name` that no sibling carries: every named child of a structured parent (Node elements included, so `<N body>` names one slot of its Object), and every named Qualifier, Set of Qualifiers, REF or @-edge under a Node parent. A field name that repeats leaves a path and a Template slot (§8.2.1) without one answer.
- Extensions, Sets of Extensions and Annotations are not compared, with each other or with anything else. They are adjunct statements, not slots: nothing aligns to them by `Name`, and one term may be stated more than once (a closed set is one `<_STR enum : "…">` per permitted value, §8.4). An Annotation may share a `Name` with the slot it remarks on.
- Children in positional position — Set members (§6.13), the occupant of a VAL (§6.11) and the payload of a Package or Group (§9) — are not compared, with each other or with anything else. The parent's other named children (a Set's Qualifiers, a Package's metadata Properties) are compared with each other. Children without a `Name` (an @-edge or REF identified only by its `#predicate`) are not compared here; in a Template, slots without a `Name` are told apart by prefix and `Predicate` (§8.2.1).

A **structured parent** is any parent that is not a Node element; a Set, Package or Group is structured for its non-member, non-payload children.

A document in which two siblings break this rule is malformed (§7.5). The rule depends on nothing but the siblings themselves, so it is checked without a vocabulary.

#### 4.4.5 Id Uniqueness and Scope

When an element carries an `Id` field, the Id value participates in a scope-local namespace used for `IdRef` and `RootIdRef` target resolution (§4.2.6). A root element's Id is also what a `RootRef` (`@Base`) resolves to.

Id scope is determined by the element's position in the document:

- **Object-scoped.** An element whose nearest enclosing addressable container is an Object has its Id scoped within that Object. Two elements inside the same Object MUST NOT share an Id value.
- **Declaration-scoped.** An element whose nearest enclosing addressable container is a Template, a REL or a HEAD has its Id scoped within that element, as an element inside an Object is within the Object: a Template's slots (and any Annotation or Extension inside it), a REL's metadata, a HEAD's interior (§6.17 H6). Two elements inside the same Template, REL or HEAD MUST NOT share an Id value; two of them MAY each hold an element with the same Id.
- **Content-scoped.** An element whose nearest enclosing addressable container is the content of a VAL (§6.11 axiom 7) has its Id scoped within that content. Two elements in the same content MUST NOT share an Id value; an Id there is never compared with one outside it, so two VALs of one Object MAY hold copies that carry the same Ids.
- **Document-scoped.** An element at transport-layer position — a direct child of a Package, Group, or document root — has its Id scoped within the document. Two elements at this level MUST NOT share an Id value.

**Root ids and interior ids.** An Id on a **root-level element** (a document-root Object, REL, HEAD, or Template — §7.2) is a **root id**: it is document-scoped and identifies the element durably, independent of its position or any structural rename, and it is what an `@Base` target literal resolves to from any document (§4.2.6, §6.4.1). An Id on any non-root element (a Property, Record, Block-internal element, edge attribute, or an element nested inside an Object) is an **interior id** (equivalently, a child id): it identifies an interior element within its enclosing scope.

Root-id status alone does not determine @-edge targetability. The @-Edge family is closed to three members by axiom E5 (§6.4) and Rule 14 (§7.2) — `@OBJ`, `@REL`, `@HEAD` — because only Object, REL, and HEAD are **independent graph-entities** in the E5 sense. A root id on one of these three roles MAY be the target of an @-edge. A Template's root id does not carry this property: Templates are vocabulary-layer artifacts, not independent graph-entities, and are categorically excluded from the @-edge family by E5/Rule 14 regardless of whether they carry an id. A Template — like any non-@-edge-eligible role, and like any interior id on any element — is addressable only through a REF (`%DEFOBJ`, `%DEFREC`, etc. — §6.16), never an @-edge. It does not otherwise change how the Id is written or compared.

The enclosing-Object rule means that two different Objects MAY each contain an element with the same Id (`&entry-12345` in two different log Objects is permitted), because Id resolution within each Object is independent. The composed `RootIdRef` form (`@root&id`) pins the scope explicitly to one root.

**The content of a VAL is an Id scope of its own.** The occupant's own Id, if it carries one, belongs to the content, not to the host. An Object, a HEAD, a REL or a Template in the content is a container for the elements inside it, as anywhere else: they are Id-scoped to it, and its own Id to the content that holds it. The VAL's own Id, and the Ids of the VAL's own Qualifiers, Extensions and Annotations, belong to the host's scope.

**Lookup widens outward to the document root.** A bare `IdRef` is resolved by searching successively wider regions of the document, starting from the referencing element:

1. the nearest enclosing Object, Template, REL, HEAD or VAL content of the referencing element, including every element nested inside it;
2. then the next such element outward, again including everything nested inside it, and so on;
3. finally the whole root that holds the reference.

No region includes the content of a VAL that the reference is not itself inside (§6.11 axiom 7). A reference in a VAL's content therefore sees that content first and then its host; a reference in the host never sees into the content.

In a plain document that root is the document root. In a Package or Group, each payload is a root of its own, so the search from inside a payload stops at that payload's root and never reaches another payload's interior; a sibling payload is reached with `@` (`@sibling` or `@sibling&id`). A reference carried directly by the Package or Group, outside any payload, searches the whole Package or Group.

The first region in which the Id occurs decides the result. If it occurs once in that region, the reference resolves to that element; if it occurs more than once there, the reference is ambiguous and a resolver MUST NOT pick one of the matches (the author pins the scope with `RootIdRef`). Because the nearest region decides, an Id inside an inner Object shadows the same Id further out. The search never leaves the document root: a bare `IdRef` cannot reach an element in another document. Reaching another document is what `@` is for: a `RootRef` for a whole root, a `RootIdRef` for an element inside one.

The outward search is what makes a bare `&id` useful: it reaches any id-bearing element of its document outside the content of a VAL, not only the referencing element's own descendants, without the author naming where that element sits. The scope rules above govern where an Id must be unique; they do not limit how far a reference can see.

**Globally-resolvable ids.** A root Id written in a globally-resolvable form — an IRI, or a CURIE that expands to one (§4.4.2) — additionally participates in global resolution. When a `Base` names such an Id and neither this document nor the loaded document context holds a root carrying it, a resolver MAY resolve it against globally-resolvable IRIs, in the order defined in §6.4.1. This is the mechanism by which a durable root Id identifies the same entity across documents: `@https://acme.com/people/alice` needs no declaration in the referring document to resolve. At no tier does a root's `Name` stand in for its Id. The global tier belongs to `@` only; a bare `IdRef` stays within its document whatever form its Id takes.

**Role of an unmarked root in composed forms.** In a composed form (`RootPathRef`, `RootIdRef`), a `@Base` with no role marker matches the root carrying that Id whatever its root-eligible role (Object, REL, HEAD, Template, Package or Group); root Ids are unique within a document, so the Id alone picks the root. A role marker, when present, is checked, and a mismatch leaves the target unresolved (§4.2.6).

Id collisions within the same scope make the document malformed; conforming parsers SHOULD emit a diagnostic, and conforming resolvers MUST NOT silently pick one matching element over another.

All Id tokens — named, all-digit, and GUID-form alike (§4.4.3) — participate in the same scope rules and compare by ordinal equality; `&01` and `&1` are distinct Ids.

Ids are OPTIONAL at the data-model level. An element MAY omit the Id field entirely; in that case the element has no durable machine identity and is addressable only by structural path (a path may step through its `Name`). The decision to carry an Id is the author's, based on whether the element needs a durable identity or to be the target of an edge or a reference. An element MUST carry an Id before it can be the target of an `IdRef` or `RootIdRef`, and a root element MUST carry one before it can be the target of a `RootRef` or an @-edge. A persistence profile MAY require an Id on every stored independent graph entity (§10); the core model does not.

### 4.5 Whitespace Between Elements

§4.1.2 covers whitespace within an element. This section covers whitespace between elements.

The canonical form for single-line elements uses a single space between adjacent tokens and around the `:` separator. Multi-line elements indent children for readability. The amount of indentation is implementation choice; conforming implementations preserve element structure but MAY normalize whitespace during round-trip.

Newlines, carriage returns, and tabs are equivalent to spaces for the purpose of token separation. A line break does not terminate an element; element termination is signaled exclusively by the matching `>` bracket.

### 4.6 Comments

GDX has no comment syntax in the canonical text form. Documentation that should travel with the data is expressed through Annotation elements (`REM`, §6.6). Documentation that should not travel with the data is expressed in surrounding application or build context, not in the GDX document itself.

### 4.7 Use-Case Adaptability

The same text form scales from typed key-value data to full graph-and-schema use without changing format or parser: applications engage only the features they need. This is a property of the form, not a maturity progression. The worked simple-to-rich progression that illustrates it is introductory rather than normative and is presented in the introductory material and the GDX Cookbook (companion specification) rather than here.

### 4.8 Metadata

An element MAY carry a **metadata block** — a brace-delimited sequence of flat key/value pairs written last in the element, after the Type. The block records *realization-layer* information about how the element is stored or carried — a persistence identifier, a stream instance identifier, delta-handling state, and the like — as distinct from the element's model content, which is what the element *means*.

```
<STR name : "Bob" {sid = 455, pid = 6, porthol:rev = "12:34.54"}>
```

#### 4.8.1 Out-of-Model Status

The metadata block is **not model content**. This is the defining property of the channel, and it is a Layer 1 structural fact — decidable by the parser, requiring no vocabulary knowledge (contrast Extensions, §6.10, which are model content). Concretely:

- Metadata MUST NOT participate in model equality or canonical comparison (§A.5). Two documents that differ only in their metadata blocks carry the **same model** and are model-equal.
- A processor MAY add, modify, or strip metadata pairs at any point without affecting any conformance verdict (§A.1) the document earns. Stripping every metadata block yields a document with identical model content.
- Metadata is realization-layer annotation in the sense of §1.1: it belongs to a particular carriage of the element (a database row, a stream frame), not to the abstract element that survives across realizations. The database field table of §10.2 is the same information at rest; the metadata block is its serialization when the element travels.

This out-of-model status is *why* the channel is deliberately impoverished (§4.8.3): anything rich enough to need structure, references, or semantic typing is model content and belongs in an Extension (§6.10), a Record, or — for carriage of the whole package — transport-layer metadata on a Package or Group (§7.1).

#### 4.8.2 Grammar

```ebnf
Metadata    ::= "{" ( MetaPair ( "," MetaPair )* )? "}"
MetaPair    ::= MetaKey "=" MetaLiteral
MetaKey     ::= Identifier
MetaLiteral ::= StringLiteral | IntLiteral | FloatLiteral
              | BoolLiteral   | BytesLiteral
```

- **Ids** are identifiers (§4.4.1); the CURIE form (`porthol:sid`) is admitted for namespacing and lexes by the same rule that admits `gdx:name` in element positions (`:` is an `NameContChar`; the pair separator `=` is not, so the key/value boundary is unambiguous even without surrounding whitespace).
- **Values** are Resource literals (§4.2) of the five value-kinds — string, integer, float, boolean, bytes. Target literals are NOT admitted (metadata addresses nothing). A value MUST be a literal: a bare unquoted token that is not a recognized literal keyword is malformed, not an implicit string. Strings are quoted or they do not appear — this is what keeps the channel free of implicit-typing ambiguity.
- **Separators.** `=` separates a key from its value; `,` separates pairs. Whitespace MAY appear around either. The `=`/`,` pairing (rather than `:`/whitespace) is deliberate: it visually marks the block as annotation rather than element structure, and avoids adjacency between the CURIE `:` and a separator `:`.
- **Value-kind** is carried by the literal form exactly as in Resource position (§4.2): quoted → string, bare digits → integer, decimal-point/exponent/suffix/keyword → float, `true`/`false` → boolean, `0x`/`0z` → bytes. No prefix token is written; the pair is not an element and takes no role.

An empty block `{}` is permitted and is equivalent to no block. Duplicate keys within one block are malformed; conforming parsers SHOULD emit a diagnostic. Id comparison is case-sensitive ordinal, as for all identifiers (§3.2).

#### 4.8.3 What Metadata Is Not

The channel carries **representational** typing (the literal form) and explicitly no **semantic** typing. A metadata value has no `--type`, satisfies no Template, and participates in no vocabulary: `porthol:rev = "12:34.54"` travels as a string, and the consumer that owns the `rev` key supplies its interpretation — exactly the contract of an HTTP header value. The block admits no nesting, no elements, no target literals, and no Sets. These are not omissions to be filled by a later revision; they are the boundary that makes “this is not data” credible. A need for any of them is the signal that the information is model content and belongs in the model.

#### 4.8.4 Positions and Persistence

A metadata block MAY appear on any element in any position, including leaf Properties, Records, Objects, @-edges, and REFs. It is written after the Type field and, on a non-leaf element, before the opening of the child list.

```
<REC address {sid = 9021}
    <STR street : "Main St">
    <INT number : 100 {pid = 6}>
>
```

Because metadata is out-of-model, a realization is not required to carry it in order to be model-faithful (§1.1): a conversion that drops the block still preserves the model. Realizations SHOULD carry the channel and conversions SHOULD preserve it, but neither is required for model conformance. A pipeline that depends on metadata surviving — delta streaming, for instance — selects realizations that carry it; it does not rely on the model-conformance contract to guarantee preservation. The signing consequence follows directly: the canonical form (§A.5) excludes metadata, so a signature over canonical content covers model content only. An application that must sign carriage information signs the realization octets (the stored row, the stream frame), not the canonical form.

---

## 5. Prefix Vocabulary

An element's **role** is its position and interpretation in the data model. The role declares both what the element is structurally (what fields it carries, what children it admits) and how it is to be read conceptually (an attribute of its parent, a thing with identity, a graph statement, a refinement, and so on). Two roles may share a structural shape and still differ as roles because their conceptual interpretation differs — Object and Record are the load-bearing example (§6.1, §6.2). The role is declared by the element's prefix; the closed set of roles is enumerated by the closed set of prefixes. This section introduces the prefix vocabulary in three layers — the base roles (§5.2), the special operators (§5.3), and the refinement modifiers (§5.4) — and closes with the rule for reading a composed prefix (§5.5). Detailed per-role treatment is in §6 (Element Roles), where the structural and conceptual aspects of each role are both stated.

The prefix vocabulary is **closed** and committed against future change. Implementations MUST NOT introduce new prefixes; extensibility is provided through Templates (§8), Extensions, and the predicate vocabulary mechanism. New primitive types, new structural roles, or new domain concerns are expressed by composing existing prefixes with Templates, Extensions, and vocabulary identifiers — never by adding a new prefix.

The "closed" guarantee binds implementations, not the specification: while GDX is pre-1.0 (see Status of This Document), a revision of this specification MAY add a prefix when a genuinely new structural role is warranted, re-committing the enlarged set. The `HEAD` role and its `@HEAD` edge (§6.17, §6.4) were added this way. Such additions are deliberate, recorded in the revision history, and expected to cease at 1.0, after which the set is fixed. Between revisions the set is closed exactly as stated: a consumer structurally validates against the prefix set of the specification version it implements.

**Decision: the prefix vocabulary is closed.** The set of prefixes is fixed by this specification; extensibility is pushed out to Templates, Extensions, and vocabulary identifiers. *Alternative considered:* an open or extensible prefix set, letting applications or vocabularies mint new prefixes for new roles or types. *Rejected because:* a closed prefix set is what lets any conforming consumer parse and structurally validate any GDX document without first loading a vocabulary — the structural schema is fully known from the specification alone (§1.2, structural-schema-with-pluggable-constraints). An open prefix set would make structural validity vocabulary-dependent: a parser could not know whether an unrecognized prefix was malformed or merely from a vocabulary it had not loaded, collapsing the clean Layer 1 / Layer 3 boundary (Appendix A.1). Domain extension is real and necessary, but it belongs in the extension layer (Templates and vocabulary identifiers GDX records but does not interpret), not in the structural core that every consumer must agree on.

A prefix in GDX is composed in three layers, each optional after the first:

```
[@?] [refinement-modifier?] [base]                 (layer 1: role-prefix — one element)
[_?] % + [role-prefix]    or    [_?] % + "[" [Set prefix] "]"   (layer 2: REF wrapper — one handle)
[layer-1 or layer-2 prefix] + *                    (layer 3: Set suffix — many of these)
```

Where (layer 1, the role-prefix):
- **base** is one of the core role prefixes (§5.2)
- **`@` prefix** marks the element as a member of the @-Edge family (§5.3.2); restricted to three members (`@OBJ`, `@REL`, `@HEAD`)
- **refinement-modifier** is one of `.`, `_`, `N` (§5.4) or the `DEF` declaration-construct (§6.14)

The Node family has its own production, because its no-value member is the bare letter `N` (§6.12):

```
NodePrefix ::= "N" ( "STR" | "INT" | "FLOAT" | "BOOL" | "BYTE" )?     (canonical)
             | "N" ( "S" | "I" | "F" | "L" | "B" )?                   (minified)
```

A Node prefix takes no other slot of layer 1 — no `@` and no second modifier — and no `*` of its own (there are no Node Sets). `NN`, `.N`, `_N` and `DEFN` are malformed (§7.2 rule 12), `N*` and the other Node Set forms (rule 13), `@N` (rule 14). In the general pattern above, the `N` refinement-modifier slot is filled only by `NodePrefix`: `N` composes with the value primitives and with nothing else, so `NREC`, `NR`, `NOBJ`, `NBLK` and `NVAL` are not prefixes. `%` wraps it as it wraps any layer-1 prefix: `%N`, `%NSTR`; those are REFs, and a Set of them is `%N*`, `%NSTR*`.

And (layer 2, the REF wrapper):
- **`%` prefix** wraps any layer-1 role-prefix except `REM` to produce a `%KIND` REF — a slot-filler whose Resource is a typed handle to a KIND-element (§5.3.3, §6.16).
- **`%[…]`** wraps a Set prefix to produce a REF to that Set: `%[STR*]`. Brackets hold a Set prefix and nothing else, and do not nest.
- **`_` before the `%`** makes an Extension that carries the REF as its value: `_%DEFOBJ`, `_%[STR*]` (§6.10). It is an Extension, not a REF, and nothing but `*` and brackets composes with it.

And (layer 3, the Set suffix):
- **`*` suffix** marks the element as a Set of whatever the prefix before it names (§5.3.1): `STR*`, `@OBJ*`, `%OBJ*`.

The base is required; everything else is optional. The `*` suffix always applies last, to the whole prefix before it. Day-to-day GDX use involves the base prefixes plus the `*` suffix when a collection is needed. The `@` sigil constructs @-edges; the `%` sigil constructs REFs; the refinement modifiers construct Qualifiers, Extensions, Node elements, and Templates. Four sigil compositions are malformed: `@@KIND` (§5.3.2), `%%KIND`, `%_%KIND` and `@%KIND` (§5.3.3). §5.5 gives the rule for reading a composed prefix aloud.

### 5.1 Canonical and Minified Forms

GDX prefix tokens are textual renderings of underlying type tags. The same data model is expressible in two equivalent textual forms:

- **Canonical form** uses three-letter (or longer where natural) prefix names. Canonical is the default for authoring, storage, content addressing, and inter-system exchange where readability matters.
- **Minified form** uses single-letter prefix names. Minified is for transport-efficiency contexts (high-frequency machine-to-machine traffic, embedded systems, size-constrained storage) where every byte matters.

Both forms are equivalent at the data-model level. Conversion is deterministic; round-tripping a document through canonical and minified forms preserves the data exactly.

**Recognition rules:**

- Implementations MUST recognize both canonical and minified forms on input.
- Prefix tokens are case-insensitive. `STR`, `Str`, `str`, and `sTR` are all recognized; the canonical case for output is uppercase.
- Mixed forms within a document are accepted on input. The serializer normalizes to the configured output style.
- Identifiers (Name, Id, Predicate) remain case-sensitive (§4.4). The case-insensitive rule applies only to prefix tokens at prefix position.

**Form is style, not data.** Round-trip preserves data and configured output style, not authorial form choices. Tools serializing in canonical form produce uppercase three-letter prefixes regardless of input case or form.

**Strict canonical for content addressing.** The strict canonical form (Appendix A.5), used for content addressing and signing, uses canonical prefix names. Minified output is valid GDX but does not produce strict canonical bytes.

**Prefixes without minified forms.** Some prefixes are canonical-only — they are already three or more letters and represent infrequent declarative items where minification would save little: `REL`, `REM`, `PKG`, `BLK`, `GRP`, and all `DEF…` Template prefixes. These are identity-mapped between canonical and minified output: a minified document still contains `<REL &gdx:knows>` and `<DEFREC &Customer>`.

### 5.2 Base Vocabulary

The base prefixes are the core role vocabulary. They group into four categories:

**Value primitives** — typed scalar values:

| Canonical | Minified | Role     | Resource value-kind | Detail   |
|-----------|----------|----------|---------------------|----------|
| `STR`     | `S`      | Property | `string`            | §6.3   |
| `INT`     | `I`      | Property | `int`               | §6.3   |
| `FLOAT`   | `F`      | Property | `float`             | §6.3   |
| `BOOL`    | `L`      | Property | `bool`              | §6.3   |
| `BYTE`    | `B`      | Property | `bytes`             | §6.3   |

**Structural roles** — composite entities and organization:

| Canonical | Minified | Role   | Resource value-kind | Detail   |
|-----------|----------|--------|---------------------|----------|
| `OBJ`     | `O`      | Object | —                   | §6.1   |
| `REC`     | `R`      | Record | —                   | §6.2   |
| `BLK`     | —        | Block  | —                   | §6.5   |
| `N`       | `N`      | Node   | —                   | §6.12  |
| `VAL`     | `V`      | VAL (GDX-as-value slot) | — (occupant is a child) | §6.11 |
| `HEAD`    | —        | HEAD (persistent aggregate head) | — (at most one Body child + slots) | §6.17 |

**Graph-statement roles** — first-class directed relationships (the `@` sigil):

| Canonical | Minified | Role            | Resource value-kind | Detail |
|-----------|----------|-----------------|---------------------|--------|
| `@OBJ`    | —        | @-Edge (Object-targeted)  | `target` (Object)    | §6.4 |
| `@REL`    | —        | @-Edge (REL-targeted)     | `target` (REL)       | §6.4 |
| `@HEAD`   | —        | @-Edge (HEAD-targeted)    | `target` (HEAD)      | §6.4 |

The @-Edge family has exactly three members (§6.4 axiom E5): `@OBJ`, `@REL`, and `@HEAD`. Each targets an independent graph-entity — an Object, a REL declaration, or a HEAD aggregate — which is the principle that fixes the family (E5). `@HEAD` was added when the HEAD role (§6.17) was introduced; the addition is a deliberate reopening of the prefix vocabulary, admissible while the specification is pre-1.0 (see §5, and the revision history). The `EDGE` and `E` prefixes used through v0.11.0 were removed in v0.12.0; the `E` minified slot is currently unassigned. The Set forms `@OBJ*`, `@REL*`, and `@HEAD*` hold @-edges as members; each member is still a single graph statement (§6.13.3).

**Slot-filling reference role** — typed handles to independently-existing elements (the `%` sigil):

| Canonical | Minified | Role | Resource value-kind | Detail |
|-----------|----------|------|---------------------|--------|
| `%KIND`   | —        | %-Reference (REF) | `target` (to KIND)    | §6.16 |
| `%[KIND*]` | —       | %-Reference (REF) to a Set | `target` (to the Set) | §6.16 |

The REF family is generated by a single composition rule: `%` wraps any layer-1 role-prefix, or a bracketed Set prefix, to produce a REF-to-that-role. The closed family covers every role that can be a reference target — `%OBJ`, `%REC`, `%BLK`, value-Property forms (`%STR`, `%INT`, etc.), refinement-modifier forms (`%.STR`, `%_INT`, `%NSTR`), Templates (`%DEFOBJ`, `%DEFSTR`, etc.), `%VAL`, the reification forms (`%@OBJ`, `%@REL`, `%@HEAD`), the transport wrappers (`%PKG`, `%GRP`), and Sets (`%[KIND*]`, wherever the Set prefix `KIND*` exists — see §5.3.3). A `%KIND*` prefix is not a REF but a Set of REFs (§6.13.3). The compositions `%%KIND`, `%_%KIND`, `@%KIND`, `@@KIND` and `%REM` are malformed. An Extension may carry any member of the family as its value (`_%KIND`, §6.10). See §5.3.3 and §6.16.

**Declaration roles** — vocabulary and schema declarations:

| Canonical | Minified | Role                 | Detail   |
|-----------|----------|----------------------|----------|
| `REL`     | —        | Relation Declaration | §6.15  |
| `DEF…`    | —        | Template (see §6.14) | §6.14 |

**Transport roles** — exchange-layer wrappers:

| Canonical | Minified | Role    | Detail   |
|-----------|----------|---------|----------|
| `REM`     | —        | Annotation | §6.6 |
| `PKG`     | —        | Package | §6.7   |
| `GRP`     | —        | Group   | §6.8   |

### 5.3 Special Operators

Two operators compose with the base vocabulary to produce new roles. They are structurally distinct from the refinement modifiers (§5.4) because they change what value-kind the resulting element carries.

#### 5.3.1 The Set Suffix `*`

The `*` suffix marks an element as a Set: a multi-valued collection whose members each carry the prefix before the `*`. Set composition reads naturally as "base, plural":

```
<STR* tags
    <STR : "data">
    <STR : "format">
>

<REC* contacts
    <REC alice <STR email : "a@example.com">>
    <REC bob   <STR email : "b@example.com">>
>
```

The Set's value-kind is "collection of base-instances," distinct from the base's single-valued instance form. A `STR*` element holds multiple strings; an individual `STR` element holds one string.

The `*` suffix composes with value primitives (`STR*`, `INT*`, `FLOAT*`, `BOOL*`, `BYTE*`), with the Record structural role (`REC*`), and with VAL (`VAL*`, a Set whose members may hold values of different kinds, §6.13.4). It does not compose with Object or HEAD: a data element does not nest them (§7.2 rules 2 and 2a), so there is no place for a Set of them to stand. Several Objects or HEADs stand side by side at the document root or as the payload of a Package or Group (§9); a data element that needs a list of them holds a Set of REFs (`%OBJ*`, `%HEAD*`) or a Set of @-edges (`@OBJ*`, `@HEAD*`), and one that records copies of them holds a `VAL*`, one copy to each VAL (§6.13.4).

It also composes with both sigil families: `@OBJ*`, `@REL*` and `@HEAD*` are Sets of @-edges, and `%KIND*` is a Set of REFs for every REF prefix `%KIND`, bracketed ones included (`%[STR*]*`). The `*` applies last, so its members are the edges or the REFs themselves:

```
<@OBJ* #ex:actionsNotTaken notTaken
    <@OBJ #ex:empties does : @ex:hopper>
    <@OBJ #ex:changes does : @ex:binder>
>

<%OBJ* reviewers
    <%OBJ : @alice>
    <%OBJ : @bob>
>
```

The `*` suffix MAY combine with the Qualifier and Extension modifiers: `.STR*` is a Set of string Qualifiers, `_INT*` is a Set of integer Extensions, `_%DEFOBJ*` is a Set of Extensions that each carry a REF to a Template, and so on. Such a Set stands where a single Qualifier or Extension may (§6.13.5). The suffix does not compose with the Node family: a Node element's children may share a `Name` (§4.4.4), so repetition needs no Set, and `N*`, `NSTR*` and the other Node Set forms are malformed. See §5.4.

Detailed treatment of Sets, including empty-vs-absent semantics, is in §6.13; Sets of @-edges and of REFs are in §6.13.3, and Sets of Qualifiers and of Extensions in §6.13.5.

#### 5.3.2 The Sigil `@` — @-Edge Family

The `@` prefix marks an element as a member of the **@-Edge family** (§6.4) — a first-class graph-statement element whose Resource is the root form of a target literal (`@Base`, §4.2.6) to an independent graph-entity, addressed by its root Id, and whose `#predicate` field asserts a relationship the parent has to that target. The `@` means the same thing in the prefix as in the Resource: a crossing to another root. The family has exactly three members:

- `@OBJ` — @-edge to an Object (data-Objects, including concept-Objects per §6.15)
- `@REL` — @-edge to a REL declaration (predicate-to-predicate or REL-to-concept-Object)
- `@HEAD` — @-edge to a HEAD (a persistent aggregate head, §6.17)

@-edges carry a `#predicate` specifying the relationship's nature — the field MAY be empty, leaving the relationship undefined pending refinement (§6.4 axiom E4, §6.4.2) — and MAY carry attribute children, identity (`Name`/`Id`), Qualifiers, Extensions, and Annotations.

```
<@OBJ #knows : @bob>                  ← @-edge: alice knows the root with Id bob
<@OBJ &edge-1 #knows : @bob           ← @-edge with identity and attributes
    <STR since : "2024-01-15">
>
<@REL #gdx:inverse : @gdx:knownBy>    ← @-edge: predicate-to-predicate
```

**Decision: the `@` sigil marks the @-Edge family.** When the v0.12–v0.13 revisions split the link constructs, the `@` sigil — previously the reference operator — was reallocated to edges, and the leaf-like reference family moved to `%`. *Alternative considered:* keeping `@` on references and minting a new sigil for edges. *Rejected because:* three independent grounds point the same way. **Origin** — GDX began with the edge as its only link construct; the reference family was a later accretion, added to handle REL-to-REL linking before role-explicit edges existed, and the prime symbol belongs to the original primitive. **Frequency** — the primary GDX use cases are edge-shaped: REL-to-REL ontology axioms (inverse, subproperty, equivalence) and Object-to-Object labeled property graphs; value-resolution is the minority specialist. **Centrality** — edges are central to what GDX is (a property graph with a light ontology layer); references are a supporting tool. The reallocation restores `@` to the primary construct after a period in which the reference family had been stretched to do edge-shaped work; recording the grounds here is what keeps the reallocation from reading as arbitrary churn.

Two compositions are malformed:

- **`@@KIND`** — no @-edge-to-@-edge directly. To reify a specific @-edge from outside, use a `%@OBJ`, `%@REL` or `%@HEAD` REF with the edge's Id (see §5.3.3 and §6.16).
- **`@%KIND`** — no @-edge-to-REF. @-edges target only independent graph-entities (§6.4 axiom E5); a REF is a field of its parent, not a graph-entity.

The Set suffix composes with all three members: `@OBJ*`, `@REL*` and `@HEAD*` are Sets whose members are @-edges (§6.13.3).

Detailed treatment of the @-Edge family is in §6.4.

#### 5.3.3 The Sigil `%` — REF Family

The `%` prefix marks an element as a member of the **%-Reference family** (§6.16) — a field whose value is another element, given by its address. The `%` sigil wraps any layer-1 role-prefix, or a Set prefix in brackets, to produce a REF-to-that-role:

```
% [layer-1 role-prefix]
% + "[" [Set prefix] "]"
```

where the layer-1 role-prefix follows the established pattern `[@?][refinement-modifier?][base]`, and the Set prefix is any valid prefix ending in `*` that does not itself contain brackets. The closed REF family is generated by this single composition rule:

- `%OBJ`, `%REC`, `%BLK` — REF to an Object, Record, Block
- `%STR`, `%INT`, `%FLOAT`, `%BOOL`, `%BYTE` — REF to a value Property
- `%.STR`, `%_INT` — REF to a Qualifier, Extension
- `%N`, `%NSTR`, etc. — REF to a Node element
- `%DEFOBJ`, `%DEFSTR`, etc. — REF to a Template
- `%VAL` — REF to a VAL slot
- `%@OBJ`, `%@REL`, `%@HEAD` — REF to an @-edge (reification)
- `%REL`, `%HEAD` — REF to a REL declaration, a HEAD
- `%PKG`, `%GRP` — REF to a transport wrapper (meaningful within the transport context that carries it; see §6.16)
- `%[STR*]`, `%[REC*]`, `%[VAL*]`, `%[.STR*]`, `%[@OBJ*]`, `%[%OBJ*]`, `%[_%OBJ*]` — REF to a Set element. Valid wherever the Set prefix inside the brackets is itself valid (rule 13). `%[OBJ*]`, `%[BLK*]`, `%[HEAD*]`, `%[REL*]`, `%[DEF…*]`, `%[N*]`, `%[NSTR*]`, `%[PKG*]` and `%[GRP*]` are malformed because no such Set exists to point at

A prefix that ends in `*` is never a REF: `%STR*` is a Set whose members are `%STR` REFs (§6.13.3), and `%[STR*]` is one REF to a Set of strings.

A REF MUST carry a `Name` or a `#predicate`, or both, unless it is a member of a Set or the occupant of a VAL (§7.3). It admits the children that an element of the wrapped role admits, root-level elements excepted, and they are claims about its target (§6.16 R3).

```
<%OBJ database : @primary-db>                ← REF: handle to a root Object, by its Id
<%DEFOBJ #conformsTo : @ServerConfigV2>      ← REF: handle to a Template (a root), by its Id
<%REC mailing : @alice$/addresses/[1]>       ← REF: handle to an interior Record, by path
<%@OBJ source : @alice&knows-bob-2024>       ← REF: handle to an @-edge by its Id (reification)
```

Five compositions are malformed:

- **`%%KIND`** — no REF-to-REF. A REF is not a reference target (§6.16 axiom R6); to point at what a REF points at, write the address of the target directly.
- **`%_%KIND`** — no REF to an Extension that carries a REF, for the same reason.
- **`@%KIND`** — no @-edge-to-REF, as noted in §5.3.2.
- **`%REM`** — no REF to an Annotation. An Annotation carries no semantic weight and data interpretation does not depend on it (§6.6), so it is not a value a slot can take its content from.
- **Nested brackets** (`%[%[STR*]*]`) — brackets hold a Set prefix that has no brackets of its own. The limit keeps the prefix vocabulary finite.

The `@` and `%` sigils are never synonyms. Both state `P(parent, target)` when they carry a `#predicate`. An `@` element also records a relationship, which its children describe; a `%` element fills a field of its parent, and its children are about the target. §6.16 has a guide to choosing between them.

Detailed treatment of the REF family is in §6.16.

### 5.4 Refinement Modifiers

Three refinement modifiers compose with value primitives to produce elements that carry the base's value-kind but function in a refined contextual role. They do not change what value an element carries; they change what the element *does* with that value.

| Modifier | Name      | Role                                                  | Composes with               |
|----------|-----------|-------------------------------------------------------|-----------------------------|
| `.`      | Qualifier | Refines how the parent element is read                | value primitives            |
| `_`      | Extension | Carries a vocabulary-defined adjunct assertion        | value primitives, or any REF prefix (`_%KIND`) |
| `N`      | Node      | A semi-structured element; its `Name` is its kind     | value primitives, or alone (`N`) |

Examples:

```
<FLOAT temperature : 21.5
    <.STR unit : "celsius">             ← Qualifier refining what 21.5 means
>

<DEFSTR &Email
    <_STR pattern : "^[^@]+@[^@]+$">    ← Extension carrying a constraint
>

<N audit                                ← Node element with no value, holding Node children
    <NSTR source : "import">
>
```

**Embedded values use the VAL role**, not a refinement modifier. To place a fully first-class element in value position, wrap the occupant in a VAL slot (§6.11). This is a base role rather than a modifier because the embedded value is itself an element with its own role; VAL provides the slot, the occupant carries its own prefix.

**Refinement modifiers do not stack with each other.** `*.STR`, `.NSTR`, `N.STR`, `_NSTR`, `NN`, `.N`, `_N`, `DEFN` and similar combinations are all malformed. Each element carries at most one refinement modifier. A modifier behind a `%` belongs to the target, not to the element, so `_%.STR` (an Extension that carries a REF to a Qualifier) does not stack.

**An Extension MAY carry a REF.** `_` composes with a value primitive or with any REF prefix: `_%DEFOBJ` is an Extension whose value is a REF to a Template (§6.10). The order matters: `%_INT` is a REF to an integer Extension, and `_%INT` is an Extension that carries a REF to an integer. The other modifiers do not compose with a REF: `.%KIND`, `N%KIND` and `DEF%KIND` are malformed.

**The Qualifier and Extension modifiers MAY combine with `*`; every refinement modifier MAY combine with `%`.** `.STR*` is a Set of Qualifiers; `_STR*` and `_%OBJ*` are Sets of Extensions. There are no Node Sets: a Node element's children may already repeat a `Name` (§4.4.4), so `N*`, `NSTR*` and the other Node Set forms are malformed. (`%N*` is a Set of REFs, not of Node elements, and is well-formed.) The REF sigil `%` may wrap any modifier-base composition: `%.STR`, `%_BOOL`, `%N`, `%NSTR` (§5.3.3). The `@` sigil does NOT combine with refinement modifiers — the @-Edge family is closed at `@OBJ`, `@REL` and `@HEAD` (§5.3.2, rule 14). The three-layer pattern at the head of §5 governs which combinations are well-formed, subject to the family restrictions of §5.3.

**The `DEF` declaration construct** (§6.14) shares the prefix-position slot with the refinement modifiers but is structurally different — it declares a Template rather than refining an element's contextual role. See §6.14 for details.

### 5.5 Reading a Composed Prefix

Every prefix has exactly one reading, and it can be spoken from the token alone:

1. **If the prefix ends in `*`, begin with "a Set of".** The `*` applies to everything before it.
2. **Read the rest from left to right.** `%` is "REF to", `@` is "@-edge to", `.` is "Qualifier", `_` is "Extension", `N` is "Node", `DEF` is "Template for"; the base names the role. `VAL` is "value": it does not say of what kind.
3. **Brackets hold a Set prefix, read by the same rules.** They occur only directly after `%`.

| Prefix      | Reading                                 | Resource            | Children                   |
|-------------|-----------------------------------------|---------------------|----------------------------|
| `STR`       | a string                                | a string            | —                          |
| `STR*`      | a Set of strings                        | none                | `STR` members              |
| `VAL*`      | a Set of values of any kind             | none                | `VAL` members              |
| `.STR*`     | a Set of string Qualifiers              | none                | `.STR` members             |
| `@OBJ`      | an @-edge to an Object                  | the Object's address | the edge's attributes     |
| `@OBJ*`     | a Set of @-edges to Objects             | none                | `@OBJ` members             |
| `%OBJ`      | a REF to an Object                      | the Object's address | —                         |
| `%OBJ*`     | a Set of REFs to Objects                | none                | `%OBJ` members             |
| `%@OBJ`     | a REF to an @-edge to an Object         | the edge's address  | —                          |
| `%@OBJ*`    | a Set of REFs to @-edges to Objects     | none                | `%@OBJ` members            |
| `%[STR*]`   | a REF to a Set of strings               | the Set's address   | —                          |
| `%[@OBJ*]`  | a REF to a Set of @-edges to Objects    | the Set's address   | —                          |
| `%[%STR*]`  | a REF to a Set of REFs to strings       | the Set's address   | —                          |
| `%[STR*]*`  | a Set of REFs to Sets of strings        | none                | `%[STR*]` members          |
| `%_INT`     | a REF to an integer Extension           | the Extension's address | —                      |
| `_%DEFOBJ`  | an Extension, REF to a Template for an Object | the Template's address | —               |
| `_%DEFOBJ*` | a Set of Extensions, REF to a Template for an Object | none   | `_%DEFOBJ` members         |

The Children column omits Qualifiers, Extensions and Annotations, which most roles admit (§7.1).

Three rules decide which compositions of `%`, `*` and a leading `_` exist, given the prefixes that exist without them:

- **`%KIND*` is valid wherever `%KIND` is.** Its members are the REFs, so nothing is asked of KIND beyond being a reference target. `%OBJ*`, `%DEFOBJ*` and `%N*` are valid although `OBJ*`, `DEFOBJ*` and `N*` are not.
- **`%[KIND*]` is valid wherever `KIND*` is**, brackets excepted. The REF needs a Set to point at.
- **`_%KIND` is valid wherever `%KIND` is**, bracketed REFs included, and `_%KIND*` with it.

**Decision: `*` applies last, and a REF to a Set is bracketed.** `%STR*` could mean a Set of REFs or a REF to a Set, and both are useful. *Alternative considered:* one spelling for both, told apart by content — a REF to a Set has a Resource, a Set of REFs has members. *Rejected because:* an empty Set of REFs and a REF with no Resource are then the same text, and a Template slot is always written in that form. *Alternative considered:* `*` binding inside `%`, so that `%STR*` is the REF to a Set. *Rejected because:* the suffix would then mean "many of these" after `@` and "points at a Set" after `%`, and the common case, a list of handles, would need the longer spelling.

---

## 6. Element Roles

This section is the authoritative reference for GDX's closed role vocabulary. Each subsection covers one role, its prefix(es), composition rules, identifier requirements, structural and conceptual identity, and worked examples. Roles are introduced syntactically in §5 (Prefix Vocabulary); this section defines what each role *means* and how it behaves.

The closed enumeration of roles is: Object, Record, Property, Block, Annotation, Package, Group, Qualifier, Extension, VAL, Node, Set, Template, Relation Declaration, the @-Edge family (`@OBJ`, `@REL`, `@HEAD`), and the REF family (every `%KIND` form). Composition rules between roles — what each may contain and what may contain it — are defined in §7 (Composition Axioms).

### 6.1 Object — `OBJ`

| Canonical | Minified | Resource? | Identifier |
|-----------|----------|-----------|------------|
| `OBJ`     | `O`      | —         | required (resource identifier) |

An Object is a **thing with identity** — an independently-identified entity that stands on its own and may be referenced from other elements. Conceptually, an Object is the kind of element that *other* elements refer to: a Person, an Order, a Server, a Document. It is the unit of persistence and exchange, and its `Id` (a path, CURIE, GUID, IRI, or other globally meaningful identifier) is what makes that referenceability possible: links and references bind to the Id, never to the Object's descriptive `Name` (§4.2.6). The specification places no constraint on the identifier scheme.

Structurally, an Object is a container of named children. The root of a GDX document MUST be one or more Objects, HEADs, Templates, REL declarations, or Packages. Objects may not contain other Objects except as the occupant of a VAL slot (§6.11), as the Body of a HEAD (§6.17), or as transport-layer payload (§6.7, §9).

```
<OBJ people/alice
    <STR firstName : "Alice">
    <INT age : 24>
>
```

### 6.2 Record — `REC`

| Canonical | Minified | Resource? | Identifier |
|-----------|----------|-----------|------------|
| `REC`     | `R`      | —         | required (local) when in named-attribute position |

A Record is a **compound property** — a named composite that belongs to its parent's structure rather than standing on its own. Conceptually, a Record is to its parent what a struct or nested object is to a programming-language container: it represents "the parent has an X of shape Y," where Y is a collection of named properties. A Record contributes to its parent's identity rather than carrying its own.

Structurally, a Record is a container of named children, admitting Properties, Sets, Edges, nested Records, Qualifiers, Nodes, and Annotations. A Record's identifier is a local identifier, meaningful within its containing scope — it names the slot the Record fills in its parent, not a globally addressable resource. A Record *contains* its children, in contrast to a Block which merely *labels* a region of children (§6.5). Records may not contain Objects (except as the occupant of a VAL slot, §6.11) or Groups.

**Records and Objects share structural shape** (both are composites of named children) but differ conceptually: an Object stands as an identified thing; a Record belongs to its parent as a compound property. The distinction matters for addressability (a root Object is referenceable from anywhere by its Id; a Record is reached by an Id or a path inside its root — see §4.2.6), for persistence (Objects are the unit of storage; Records are stored as part of their containing Object), and for what may root a document (Objects may root; Records may not).

```
<REC address
    <STR street : "Main St">
    <INT number : 100>
>
```

### 6.3 Property — `STR`, `INT`, `FLOAT`, `BOOL`, `BYTE`

A Property is an **attribute of its parent** — a single typed value that participates in the parent's structure. Conceptually, the Property's Name names the attribute; the Resource carries its value; the parent owns the Property as part of its content. Properties do not stand on their own — like Records, they belong to their containing element rather than being addressable as independent entities. Properties are GDX's leaves: the smallest carriers of typed information.

Structurally, value primitives carry typed scalar values as their Resource. The Resource value-kind MUST match the prefix family.

| Canonical | Minified | Resource value-kind |
|-----------|----------|---------------------|
| `STR`     | `S`      | `string`            |
| `INT`     | `I`      | `int`               |
| `FLOAT`   | `F`      | `float`             |
| `BOOL`    | `L`      | `bool`              |
| `BYTE`    | `B`      | `bytes`             |

Properties require an identifier when in named-attribute position and may carry Annotations, Qualifiers, Extensions (and Sets of either, §6.13.5), and Nodes — but not other structural children. The three-state semantics (Absent, Null, Present-with-value) are defined in §3.3.3.

```
<STR name : "Alice">
<INT age : 24>
<FLOAT weight : 5.7>
<BOOL active : true>
<BYTE contentHash : 0xe3b0c44298fc1c14>
```

### 6.4 The @-Edge Family — `@OBJ`, `@REL`, `@HEAD`

| Canonical | Minified | Resource value-kind | Identifier |
|-----------|----------|---------------------|------------|
| `@OBJ`    | —        | `target` (Object)            | `#predicate` OPTIONAL (empty = undefined nature, §6.4.2); `Name`/`Id` OPTIONAL |
| `@REL`    | —        | `target` (REL)               | `#predicate` OPTIONAL (empty = undefined nature, §6.4.2); `Name`/`Id` OPTIONAL |
| `@HEAD`   | —        | `target` (HEAD)              | `#predicate` OPTIONAL (empty = undefined nature, §6.4.2); `Name`/`Id` OPTIONAL |

An **@-edge** is a **first-class but dependent relationship** — a persistent entity owned by and serialized within its source element, asserting a directed link to an independent graph-entity that exists elsewhere. The prefix asserts the *target's role*; the Resource asserts the *target's identity*; the `#predicate` field, when specified, asserts what the relationship currently means (an empty predicate leaves the relationship undefined as to nature — §6.4.2); an optional `Name` or `Id` makes the relationship itself a trackable, reference-able substance; optional attribute children describe that substance.

@-edges are GDX's labeled-property-graph mechanism. They are how a document carries the assertion that its source element stands in some named relation to a graph-entity, optionally with attributes refining the relation (E7).

**Family enumeration.** The @-Edge family has exactly three members: `@OBJ` (target is a data-Object, including concept-Objects), `@REL` (target is a predicate, i.e., a REL declaration), and `@HEAD` (target is a persistent aggregate head, §6.17). The membership is restricted to *independent graph-entities* — Objects, REL declarations, and HEADs are the roles that stand as independent entities. Targets that are not independent graph-entities — Templates (vocabulary-layer artifacts), value Properties (interior to their parent), Qualifiers/Extensions/Annotations (refinement-only), VAL slots (a container, not an entity), Records/Blocks (composite parts of an Object), or any element addressed by path or Id into another element's interior — are not @-edges; pointing at such targets is the job of the Reference family (§6.16).

**Both endpoints are role-explicit.** The *source* endpoint of an @-edge is its containing element, whose role is self-declared by its own prefix; the *target* endpoint's role is declared by the @-edge prefix and verified at resolution (E1). No endpoint's role is ever discovered by resolution — the declared-not-discovered discipline holds at both ends, and any source/target role combination admitted by the composition matrix (§7.1) is expressible (Object-to-Object data graphs, REL-to-REL predicate axioms, REL-to-concept-Object domain/range statements, and so on). This is also why @-edges connect whole, self-declaring elements only: a `$path`- or `&id`-addressed interior has no role-declaring definition of its own for the endpoint claim to verify against, so interior addressing is value-resolution territory (REF, §6.16), never edge territory.

```
<OBJ &alice
    <@OBJ #knows : @bob>                              ← simple edge: alice — knows → the root with Id bob
    <@OBJ &employment-1 #worksFor : @com.acme         ← edge with identity and attributes
        <STR startDate : "2024-01-15">
        <FLOAT confidence : 0.95>
    >
>

<REL &gdx:knows
    <@REL #gdx:inverse  : @gdx:knownBy>               ← predicate-to-predicate edge
    <@OBJ #gdx:domain   : @gdx:Person>                ← predicate-to-concept-Object edge
    <@OBJ #gdx:range    : @gdx:Person>
>
```

#### Axioms (E1–E7)

**E1 — Prefix asserts target role; Resource asserts target identity.** The `@KIND` prefix declares the role the resolved target MUST occupy: `@OBJ` declares an Object target; `@REL` declares a REL target; `@HEAD` declares a HEAD target. The Resource is a target literal of the root form (`RootRef`, `@Base` per §4.2.6) addressing the target by its root Id (E5, §4.4.5). Resolution checks both — the addressed target MUST exist AND MUST be of the declared role. The prefix asserts the target-role even when the Resource is empty: `<@OBJ #knows : >` in Template context declares "a slot for an Object-edge predicated `knows` belongs here"; in instance context, the empty Resource represents a null edge (per §3.3.3). The prefix is the type assertion; it stands whether or not a Resource is present.

**E2′ — First-class but dependent.** An @-edge is its own entity in the data model — it can carry identity, predicate, and attribute children — but it does not exist independently of its source: it is owned by and serialized within the source element. The edge *relates* its source to its target; it does NOT contain either. An edge dies with its source (delete the source and the edge is gone; relational projections SHOULD model this with `ON DELETE CASCADE` on the source side). An edge dangles if its target is removed (the edge persists as a structurally well-formed element with an unresolved target; the consumer decides how to handle dangling). This distinguishes @-edges from VAL: VAL *contains* its value as an occupant; an @-edge *points at* its target.

**E3 — Attribute children describe the relationship-entity.** Think of the edge as an Object that stands for the link itself, such as "Alice's job at Acme": a child belongs on the edge if that Object would have it. (This is only a way to decide; an edge is held by its source and is no edge's target.) Children of an @-edge — Properties (`STR`, `INT`, …), Qualifiers, and other adjunct elements — describe the edge itself: when it started, its confidence, who recorded it, and so on. When the edge carries identity (per E6), those attributes belong to the persistent edge-entity, not to any single predication; an edge whose `#predicate` is rewritten retains its attribute children unless those attributes are also rewritten. Attributes are properties of the edge-as-substance, not of the current predication. An ordinary attribute of the link, such as its start date, is a Property. A Qualifier on an edge does what it does on an Object: it refines how the whole is read (§6.9).

**E4 — The role asserts existence; the `#predicate` field specifies nature and MAY be empty.** An @-edge is, by its role, the assertion that a relationship *exists* between its source and its target. The `#predicate` field specifies *what* that relationship is; when present, it states `P(source, target)` (§3.1.1), and it MAY be empty. An edge with no `#predicate` parses to a null Predicate, is well-formed, and denotes a relationship **undefined as to nature** — to be refined later by filling the field on the same edge (§6.4.2). An empty predicate is therefore never ambiguous about whether a relationship exists; the role settled that. Since the v0.13 sigil partition, the construct discrimination this field once carried lives in the sigil itself: `@`-prefixed elements are @-edges and `%`-prefixed elements are REFs, with or without a `#predicate`. The empty predicate is not an idiom for *permanent* type-free adjacency — empty means "not yet specified," and a relationship whose intended meaning is bare adjacency is expressed with a designated predicate value (e.g., `<@OBJ #gdx:adjacent : @target>`).

**E5 — Family is enumerated by target role and restricted to independent graph-entities.** The family consists of exactly `@OBJ`, `@REL`, and `@HEAD`. The restriction is principled: only Objects (including concept-Objects, since GDX uses concept-as-Object for ontology layering — see §6.15), REL declarations, and HEAD aggregates (§6.17) are independent graph-entities. An @-edge resolves only to such an entity at **root-level position** (a document-root element, or an element promoted to root — §7.2); it never resolves to an interior element. A target is addressed by its root Id (`@id`), so a root that is to be an edge target MUST carry an Id; interior ids and structural paths are Reference territory, never edge targets (see Resolution, below). Source role is orthogonal to membership: any role admitted as a parent of an @-edge by the composition matrix (§7.1) may carry @-edges; the family enumeration is over targets only. The Set forms `@OBJ*`, `@REL*`, and `@HEAD*` add no member to the family: they are Sets (§6.13.3), and each member is one @-edge and one graph statement (per E2′).

**E6 — Identity is optional and orthogonal to predicate; the Id is the substance, the Name names it.** An @-edge MAY carry an `Id` (its durable machine identity) and/or a `Name` (a descriptive name). The **Id** is the edge's *substance* — the persistent entity (per E2′) that endures across changes to predicate, attributes, target, or Name, and that disambiguates multiple edges between the same endpoints. The substance/predication distinction is the spine of the model: the `Id` is what the edge *is* (the enduring thing); the `#predicate` is what it currently *asserts*; the `Name` is a descriptive label for alignment and display; attribute children ride on the substance. Changing an edge's predicate, target, or Name does not change its identity; changing its Id does. An id-bearing edge with an empty predicate is well-formed and is the canonical capture-first pattern (§6.4.2 — the substance exists, the predication is pending); predicate-without-identity is the common case (most edges are content with anonymous substance). Two @-edges that share the same source, predicate, and target ARE distinct edges if they carry different Ids; uniqueness is by identity, not by the (source, predicate, target) triple.

**E7 — The source is the subject; the root is the context.** An @-edge states `predicate(source, target)`: its source, the element that holds it, is the **subject** of the statement, with two exceptions that hold for every child (§3.1.1). An edge held by a Block has as its subject the nearest holder that is not a Block (§6.5). An edge held by a REF has the REF's target as its subject, and is a claim made about it from outside (§6.16 R3). In both cases the source, which owns the edge and with which it is deleted (E2′), is still the element that holds it. The root that holds the source (§7.2 rule 1; in a Package or Group, the payload root; for a HEAD, the HEAD itself) is the statement's **context**: where it is stated, not what it is about. A source need not be a graph-entity: E5 limits targets, not sources. A source at root level is addressed as `@id`; an interior source is addressed as `@root&id` when it carries an Id (§4.4.5), and otherwise only by its position within its root. An edge under another @-edge has that edge as its source, so it describes the edge (E3). An @-edge anywhere in the content of a VAL (§6.11 axiom 7) is recorded, not stated: it is part of a value, and neither the VAL's parent nor the document asserts it. A member of an `@OBJ*`, `@REL*` or `@HEAD*` has the Set as its source, so the Set, not the Set's parent, is the subject (§6.13.3). An @-edge in a Template (`DEF…`) declares an edge slot for instances and is not itself a statement.

```
<OBJ &doc:review-7
    <N body
        <NSTR &a text : "The trial was too small to show this."
            <@OBJ #refutes : @ex:claim-12>
        >
        <NSTR &b text : "Two later studies agree with it."
            <@OBJ #supports : @ex:claim-12>
        >
    >
>
```

The two edges are two statements with two subjects, `@doc:review-7&a` refutes `ex:claim-12` and `@doc:review-7&b` supports it, both in the context `doc:review-7`. The document asserts neither. The same reading applies wherever an edge sits: `<REC employment <@OBJ #employer : @com.acme>>` says the employment's employer is `com.acme`, within its Object. A statement about the root as a whole is an edge held by the root itself; a question about a whole document ("which documents mention X") is answered by querying edges and reporting their context, not by a stored statement.

**Resolution.** An @-edge's Resource is a `RootRef` (`@id`, §4.2.6): it addresses a single root-level entity of the declared role by its root Id (§4.4.5, E5), in this document or another, resolved in the order of §6.4.1. Every other form of target literal is Reference territory, never an edge target: an `IdRef` (`&id`), a `PathRef` (`$path`), and the composed `RootIdRef` (`@Base&Id`) and `RootPathRef` (`@Base$PathExpression`) forms all address elements by their place inside a root, and are handled by the Reference family (§6.16). An @-edge whose Resource is any of these forms is malformed; the form is visible in the literal, so a parser can refuse it without resolving anything. An @-edge resolves to a single whole entity; interior-reaching is by definition not an @-edge concern.

**Predicate-to-predicate and concept-Object edges.** @-edges from a REL to another REL (vocabulary metadata: inverse, subPropertyOf, equivalentProperty) and from a REL to a concept-Object (domain, range) are first-class edges. They are how a vocabulary document expresses the predicate-axiom layer (§6.15) without leaving the same element form used for everyday data. The substance/predication split applies uniformly: a `<@REL &eid #gdx:inverse : @gdx:reportsTo>` edge with identity `eid` is a trackable assertion about predicate relationships, addressable from other documents and editable independently of the predication it currently carries.

**Composition.** Per §7.1, @-edges are admitted as children of Object, Record, Block, REF (where the wrapped role admits them, §6.16 R3), Node (a statement made by part of a semi-structured element, §6.12), Edge (recursion: an edge's attribute children may themselves be edges), Set (as the members of an `@OBJ*`, `@REL*` or `@HEAD*`, §6.13.3), VAL (when the slot's value records a relationship, which the document does not assert, E7), Template (declaring an edge slot), and REL (carrying vocabulary metadata about the predicate). Sources of @-edges are determined by where they are admitted; targets are determined by the prefix.

**The substance/predication split as the spine.** Identity is the substance; `#predicate` is the predication; attributes ride on the substance. This pattern keeps GDX out of RDF-style reification machinery (no `rdf:Statement` indirection, no quadruple-form rewriting) while delivering everything reification provides: named edges, predicate mutation over stable identity, attribute attachment to the edge rather than to the predication, and multi-edge disambiguation between the same endpoints. All of this follows from E2′ (first-class but dependent) with no new structural machinery.

#### 6.4.1 @-Edge Target Resolution

An @-edge's Resource is a target literal naming a target entity (Object for `@OBJ`, REL for `@REL`, HEAD for `@HEAD`), addressed by its root Id (`@id`, E5). Target resolution determines whether the target exists and what entity it identifies. The same order resolves the `@Base` of every target literal, whether it is the Resource of an @-edge, of a REF (§6.16), or the first part of a composed form (§4.2.6).

The default resolution order is normative. At each tier, a root matches when its Id equals the `Base` by ordinal comparison; a root's `Name` is never consulted:

1. **Local document.** The root elements of the same document as the literal are checked first: the document root, and the roots carried alongside it in the same Package or Group (§7.2). An `@bob` target on an `@OBJ` edge is satisfied by an `<OBJ &bob>` root in the same document if one exists.
2. **Loaded document context.** When the literal appears in a document being processed alongside other documents (e.g., in a batch import, registry or store context), the roots of those documents are checked in the order they were loaded.
3. **Globally-resolvable Ids.** A `Base` that is an IRI, or a CURIE expanding to one (e.g., `@https://acme.com/people/alice`), MAY be resolved by a network-aware resolver if the implementation supports it. Implementations are not required to perform network resolution.
4. **Resolution failure.** If no tier yields a target, the target is unresolved.

The first tier in which a root carries the Id decides. If more than one root at that tier carries it, the target is ambiguous and the resolver MUST NOT pick one (§4.4.5).

The resolver MUST verify that the resolved entity's role matches the @-edge prefix: an `@OBJ` edge whose target resolves to a REL is a role mismatch and leaves the target unresolved; an `@REL` edge whose target resolves to an Object is similarly malformed.

**An edge binds to its target's Id, never its Name.** The target's `Name` is a descriptive label and is non-durable (§3.1); binding an edge to it would let a relabel break the edge. Because the `@Base` is always an Id, an edge survives any rename of its target, and an edge to a root whose Id is globally resolvable (an IRI, or a CURIE expanding to one) resolves the same way from any document.

When an @-edge's target cannot be resolved:

- The @-edge is reported as structurally non-conforming (Layer 2). The @-edge itself is representation-conforming (Layer 1); it is the structural claim that the target is an existing entity of the matching role that fails.
- The error MUST identify the unresolved target and the @-edge that carries it.
- Validation of the rest of the document continues; unresolved targets do not halt validation.

**In the content of a VAL, a target need not resolve.** The content of a VAL (§6.11 axiom 7) may be an Object from another system, or an archived copy that refers to something since removed. Its form is still valid; it just does not resolve here. So an @-edge or a REF in the content whose target cannot be resolved, or resolves to an element of another role, is unresolved as it would be anywhere, but is not a non-conformance; a validator MAY note it. It must still be well-formed (Layer 1). §8.5.3 says the same of a Type claim.

**The target of an Extension need not resolve.** A `_%KIND` (§6.10) is adjunct, and a reader may ignore it, so a target of one that is unresolved, of another role or of another type (§6.16 R7) is not a non-conformance; a validator MAY note it. It must still be well-formed (Layer 1).

A resolution failure means the named target does not exist in any resolvable scope. The unresolved target does not become a placeholder, virtual entity, or tombstone — the data is exactly what was authored, and the validator's report indicates that the target does not resolve. Applications that want placeholder behavior must construct it at the application layer.

Implementations MAY support modes where unresolved targets are treated as warnings rather than errors, useful for ingesting partial data sets or for documents that intentionally point at targets in other systems. When such modes are supported, the strict mode (errors on unresolved targets) SHOULD remain the default.

#### 6.4.2 Undefined Relationships — the Empty Predicate

An @-edge's `#predicate` field MAY be empty. An edge with no `#predicate` parses to a null Predicate and round-trips as absent — no special syntax, no distinct construct. The interpretation follows from the **existence/specification split**:

- **Role** (`@OBJ`, `@REL`, `@HEAD`) — asserts that a relationship *exists*. An @-edge is, by its role, a relationship (E1, E2′); its presence in the document is the existence assertion.
- **Predicate field** — specifies *what* the relationship is. It MAY be empty, in which case the relationship is **undefined as to nature**.

An empty predicate is therefore never ambiguous about whether a relationship exists — the role settled that. Emptiness speaks only to the relationship's nature, which is not yet specified.

**Motivation.** Sometimes an edge must be created before the form of the relationship is known — real-time capture, pending classification, a connection observed before its nature is determined. Forcing a fully-specified predicate at creation time would mean either inventing a placeholder predicate or failing to capture the connection; both are worse than recording "connected, nature to be determined."

**Position in the model.** The empty predicate is the natural limit of the identity-present / meaning-deferred principle that runs through GDX — not merely "meaning needs the schema" but "meaning not yet assigned at all." The edge is a declared-but-unbound relationship: well-formed and *undefined-pending*, never malformed. This is consistent with the well-formed-but-undefined posture GDX takes elsewhere (predicates need no REL declaration to be used; constraint identifiers are recorded without interpretation).

**Refinement.** Later refinement fills the `#predicate` field on the same edge. Edges are first-class identifiable entities (E6): the edge's identity persists across refinement — nothing is created or replaced; an open field is filled. This is the open-slot refinement pattern of the universal claim rule (§8.2.3): narrowing what was left open, never mutating a prior claim. Because refinement addresses the edge after the fact, an edge with an empty predicate SHOULD carry an `Name` or `Id` so it remains addressable; an unidentified one can be refined only by structural position, which is fragile under restructuring.

**Required disciplines.** Three disciplines keep undefined relationships from becoming invisible debt:

- **Queryable as undefined.** "Show all undefined relationships" MUST be answerable by any consumer that can enumerate edges — an edge with a null Predicate is a distinct, selectable state. Undefined relationships are a visible backlog, not hidden debt.
- **Schema can require specification.** A Template or vocabulary MAY declare empty predicates unacceptable for a given slot or document class (a vocabulary-defined constraint, §8.4), so the permissiveness is opt-out-able where strictness matters — a real-time capture context allows them; a published ontology forbids them. See §8.2.3 for how empty predicates reconcile with Template-declared predicates.
- **Staleness is a tooling concern.** Long-lived undefined relationships are a data-quality signal for tooling to surface; the core takes no position on edge age.

The empty predicate is a legitimate *transitional* state, not a permanent resting place: easy to create when needed, easy to find, and easy to require resolution of where appropriate.

```
<OBJ sensor-hub
    <@OBJ &link-0192 : @device-7>
>
```

The edge asserts "sensor-hub stands in some relationship to device-7, nature pending," keyed for later address. Once classified, the same edge is refined in place:

```
<OBJ sensor-hub
    <@OBJ &link-0192 #gdx:controls : @device-7>
>
```

Same edge, same key, same target — the field is filled.

### 6.5 Block — `BLK`

| Canonical | Minified | Resource? | Identifier |
|-----------|----------|-----------|------------|
| `BLK`     | —        | —         | required (local) |

A Block is a **labeled section** — an organizational grouping that names a region of children sharing a common purpose or context. Conceptually, where a Record asks "what is this composite value?", a Block asks "what context do these children belong to?". A Block is not a data type — it does not represent a structured composite that the parent *has*; it labels a region of the parent's children, asserting that they share a common purpose. Structurally, a Block is a named container that holds children but does not contribute a composite value to its parent. BLK has no minified form.

Blocks accept the same children as Objects and may only appear under an Object, another Block, a REL declaration (§6.15; a Block on a REL labels a region of the predicate's metadata), or a REF to one of these (§7.2 rule 16), or as the occupant of a VAL, where the VAL holds a copy of the section, such as its state at an earlier time (§6.11). The children of a Block are addressed through the Block identifier (e.g., `/article-42/head/title`).

```
<OBJ Article42
    <BLK head
        <STR title : "Introducing GDX">
        <STR author : "Julian Mussi">
        <INT publishedYear : 2026>
    >
    <BLK body
        <REC intro>
        <REC section>
    >
>
```

A Block label says something about its children's purpose in the Object, but is not considered "data" in the sense a Record is. Pick a Record when the children together form a single conceptual value; pick a Block when they share context but do not form a composite. A Block in a VAL is still a Block: the VAL is the value, and what it holds is a section.

**A Block is not the subject of what it holds.** Because a Block is not data, what its children state is about the nearest holder that is not a Block (§3.1.1). In

```
<OBJ &bob
    <BLK contact
        <@OBJ #ex:livesIn : @iowa>
    >
>
```

it is Bob who lives in Iowa, as it would be without the Block. The Block still holds the edge: a path steps through it (`@bob$/contact/…`), and `Name`s are unique among its own children. When the label is meant to change what the children say, as in a group of actions *not* taken, a Block is the wrong element; use a Record or a Set, which are subjects of their own (§6.13.3).

**Decision: a Block is transparent to statements.** *Alternative considered:* the Block as the subject, as a Record is. *Rejected because:* a statement would then be about a label, and moving a line into a Block, which is meant only to organise, would change what the line says.

### 6.6 Annotation — `REM`

| Canonical | Minified | Resource value-kind |
|-----------|----------|---------------------|
| `REM`     | —        | `string`            |

An Annotation is a **note attached to its parent** — out-of-band commentary intended for human or tooling consumption rather than for the data model's content. Conceptually, an Annotation is text added alongside the data: provenance, audit notes, explanatory remarks, processing hints. Structurally, a `REM` element is a leaf-only string-valued element that may appear under any role and never has children. REM has no minified form.

```
<OBJ Order123
    <REM : "Imported from legacy system 2026-04-27">
    <STR customer : "ACME Corp">
    <FLOAT total : 1250.00d>
>
```

Annotations survive round-trip serialization and are part of the document, but carry no semantic weight in the data model. Tooling MAY surface them; data interpretation SHOULD NOT depend on them.

### 6.7 Package — `PKG`

| Canonical | Minified | Resource? | Identifier |
|-----------|----------|-----------|------------|
| `PKG`     | —        | —         | optional   |

A Package is a **transport wrapper** — an envelope around a payload of Objects, HEADs, Templates, and REL declarations along with metadata describing the transmission itself. Conceptually, a Package is what travels between systems: it groups the things being exchanged with the information needed to interpret that exchange (source, timestamp, version, correlation identifiers). A Package is a first-class document root (§7.2) and is the idiomatic root for material *in transit*. "Not persisted as such" (below, and §10.4) describes a *receiver's* behavior — a receiver unpacks the wrapper and stores the contained data items individually, discarding the envelope — and is not a discouragement from authoring Packages; authoring a Package to carry a payload between stages or systems is exactly its purpose. A useful rule of thumb: root in Object(s) for data *at rest* (data that lives somewhere and is referenced), and root in a Package for data *in motion* (a payload being handed from one party or stage to another, with provenance about the handoff). Structurally, a Package is a transport-layer construct (§9) admitting Objects, HEADs, Templates, REL declarations, Properties, Records, Sets, Annotations, and Groups as children. PKG has no minified form.

```
<PKG color-export-2026-04-29
    <STR source : "color-system-v3">
    <OBJ Pantone-485-C ...>
    <OBJ Pantone-186-C ...>
>
```

Packages MUST NOT contain other Packages. See §7.2 rule 10 and §9 for transport semantics.

### 6.8 Group — `GRP`

| Canonical | Minified | Resource? | Identifier |
|-----------|----------|-----------|------------|
| `GRP`     | —        | —         | required (local) |

A Group is a **transport partition** — a named subset within a Package, used to organize the payload into addressable chunks with their own metadata. Conceptually, a Group answers "which slice of the payload does this material belong to?" — vendor partitions, semantic categories, batch identifiers, or any other organizational axis the sender wishes to surface to the receiver. Structurally, a Group is a transport-layer construct (§9) that partitions a Package's contents into named subsets with optional metadata; Groups may only appear as children of Packages or other Groups. Like Packages, Groups are not designed to be persisted. GRP has no minified form.

```
<PKG color-export-2026-04-29
    <GRP pantone
        <STR libraryName : "Pantone Solid Coated">
        <OBJ Pantone-485-C ...>
    >
    <GRP ral
        <STR libraryName : "RAL Classic">
        <OBJ RAL-3020 ...>
    >
>
```

### 6.9 Qualifier — `.`

A Qualifier is a **refinement of how its parent is read** — the meaning of the parent's value or, for a parent that carries no value (an Object, a Record, a REL, an `N`), the meaning of the parent itself. Conceptually, a Qualifier says "the parent, but read it with this additional context": a unit on a measurement, a confidence on an observation, a mode on a configuration value, the language of a piece of text, the formal language of a piece of code. Qualifiers are constitutive: they travel with the data, and removing a Qualifier changes what the data means.

What a Qualifier refines is what its parent stands for (§3.1.1). On an @-edge that is the relationship. On a REF it is the target, and the Qualifier is a claim from outside: a unit on a REF to a weight says how the holder of the REF reads that weight, and the weight keeps the unit it has.

Structurally, the `.` modifier marks an element as a Qualifier. Qualifiers may contain Annotations and Extensions only (per the §7.1 matrix), Sets of Extensions included (§6.13.5); an Extension on a Qualifier is an adjunct statement about the refinement itself.

Qualifier is best understood by contrast with Extension (§6.10). Both attach to an element and both travel with it; they differ in whether the element depends on them. A **Qualifier** is part of what its parent means: remove it and the data means something else (21.5 without its unit is not the same measurement). An **Extension** is a statement made alongside its parent: a consumer that knows its vocabulary acts on it, one that does not ignores it, and removing it does not change what the parent is or means. A constraint on a Template, predicate semantics on a REL, provenance on an Object and display formatting on a Node element are all Extensions. The `.` sigil signals "this refines what its parent *means*"; the `_` sigil signals "this is said *about* its parent".

| Canonical | Minified | Resource value-kind |
|-----------|----------|---------------------|
| `.STR`    | `.S`     | `string`            |
| `.INT`    | `.I`     | `int`               |
| `.FLOAT`  | `.F`     | `float`             |
| `.BOOL`   | `.L`     | `bool`              |
| `.BYTE`   | `.B`     | `bytes`             |

```
<FLOAT temperature : 21.5
    <.STR unit : "celsius">
    <.BOOL observed : true>
>
```

**Typed Qualifiers.** A Qualifier MAY carry a Type claim naming the Property Template of its value-kind, as a Property does (§8.2.2, §8.3). The claim says what the Qualifier's value is, which the value-kind alone often cannot: GDX has no date literal, so a date is a string typed as one.

```
<FLOAT price : 19.99
    <.STR currency : "USD" --gdx:currencyCode>
    <.STR asOf : "2026-12-23" --gdx:date>
>
```

The claim types the value. The Template's value constraints and value default apply to it; the Template's child slots do not, because a Qualifier's only children are Extensions and Annotations. A Set of Qualifiers claims for its members, as any Set does (§6.13.2): `<.STR* holidays --gdx:date>`. A Template declares a typed Qualifier slot by writing the claim on the slot (`<.STR asOf --gdx:date>`), and the claim rule (§8.2.3) reconciles it with the instance's.

### 6.10 Extension — `_`

An Extension is an **adjunct statement** — a vocabulary-defined assertion attached to an element that a consumer may interpret and act upon, but on which the element does not depend for its identity, value, or validity. Unlike `--type` and `Predicate`, which are *constitutive* (claims the element makes about what it is and how it relates), an Extension is *adjunct*: offered alongside the element rather than part of it. The element is complete without the Extension; a consumer that understands the Extension's vocabulary may act on the statement, while one that does not ignores it harmlessly. This adjunct property is what allows multiple vocabularies to coexist on the same element — each consumer reads its own slice and ignores the rest.

Extensions range broadly. Schema-validation rules on Templates (numeric bounds, string patterns — §8.4) are one application. Predicate semantics on RELs (domain, range, inverse, cardinality — §6.15) are another. Provenance metadata, presentation hints, migration directives, ontology axioms, and any other vocabulary-defined assertion attachable to an element all share the same adjunct shape — offered alongside the element rather than constituting it. The Extension is uniformly opaque to GDX-core; the world around it (validator, renderer, migration tool, ontology reasoner) decides how much weight to give it.

Even when a Template incorporates an Extension into a conformance claim — e.g., a `_INT xsd:minInclusive` that the validator enforces against instance values — the Extension itself remains adjunct in nature. Its bindingness is conferred by the validator or Template that chooses to honor its vocabulary, not by the Extension itself. An Extension always speaks about the element it is attached to (on a REF, about its target, §6.16 R3): on a Template that element is a type, so a constraint reads as a rule for the type's instances; on an instance it is that instance. A vocabulary says where each of its Extensions applies; an Extension a vocabulary defines for Templates means nothing on an instance.

Display formatting is an Extension. How a piece of semi-structured text is shown (emphasis, numbering, where a note is placed) is said about the text, not part of it: a reader that ignores it still has all the information. So a formatted run is `<NSTR text : "typed" <_BOOL em : true>>`, and a consumer that does not present the data drops `_` children without needing the vocabulary that defines them. What changes how the text is understood (its language, the formal language of code) is a Qualifier (§6.9).

Structurally, the `_` modifier marks an element as an Extension. Extensions MAY appear as children of any element that admits children (the composition matrix §7.1 lists Extension as an admitted child role on all data-bearing and declaration-bearing parents). The Extension carries a vocabulary-defined identifier in its `Name`-position field (the assertion's name) and a typed Resource (the assertion's value, of value-kind matching the Extension's prefix).

**An Extension carries a primitive value or a REF.** `_` composes with the value primitives and with every REF prefix (§6.16). A `_%KIND` is an Extension whose value is another element, given by its address:

```
<DEFOBJ &acme:Order
    <_%DEFOBJ gdx:supersedes : @acme:OrderV1>
    <%OBJ customer
        <_%DEFOBJ* acme:targetType
            <_%DEFOBJ : @acme:Person>
            <_%DEFOBJ : @acme:Company>
        >
    >
>
```

The first Extension is about the Template: it supersedes another. The second is about what an instance's `customer` may point at (on a REF, an Extension is about the target). Both are statements in a vocabulary; the core does not interpret either.

- *It is an Extension, not a REF.* It stands where an Extension may, and holds what an Extension may: Extensions and Annotations, which are about the statement. On a Template it is not a slot (§8.2.1), and it is not materialized onto instances (§8.2.4). Like any Extension, and unlike a REF, it fills no field of its parent.
- *Its Resource is a REF's.* It is a target literal under the rules of the wrapped `%KIND` (§4.2.6, §6.16 R1 and R5), and it resolves in the same way. A target that does not resolve is not a non-conformance (§6.4.1).
- *Its Type claim is a REF's.* A `_%KIND` MAY carry one, and it types the target (§6.16 R7): `<_%DEFOBJ acme:replacedBy : @acme:Person --acme:Party>` says that the Template it points at is itself an `acme:Party`.
- *It is not a reference target.* `%_%KIND` is malformed (§5.3.3).

**Extension, REF or @-edge.** All three can point at a Template, an Object or another element. The choice between a REF and `_%KIND` is the one between a `STR` and a `_STR`:

- a **REF** (§6.16) is a field of its parent. On a Template it declares a slot that instances fill;
- an **@-edge** (§6.4) records a relationship of its parent to an Object, a REL or a HEAD: `<@OBJ #gdx:domain : @gdx:Person>`. On a Template it declares an edge slot;
- a **`_%KIND`** says something alongside its parent that a reader may ignore.

So whatever a Template says about itself, or about what a slot accepts, is an Extension.

**Decision: `_` takes every REF, not the Template REFs alone.** *Alternative considered:* Extensions with primitive values only, and a plain REF or @-edge for the rest, as before v0.42.0. *Rejected because:* on a Template those declare slots, so a type could not refer to another type. *Alternative considered:* the Template's Id in a `_STR`. *Rejected because:* nothing then says that the string is an address, or of what kind of element. *Alternative considered:* `_%DEF…` only. *Rejected because:* it is an exception with no reason behind it; a list of permitted Objects (`_%OBJ*`) or a shared list of permitted strings (`_%[STR*]`) is the same kind of statement.

See §6.9 for the contrast with Qualifier — both attach to elements, but Qualifier is *constitutive* (refining what the parent's value means; removing changes meaning), while Extension is *adjunct* (an assertion alongside; removing does not change what the parent is or means). See §6.6 for the contrast with Annotation (REM) — Annotation is free-text without a vocabulary identifier; Extension is vocabulary-keyed and typed.

| Canonical | Minified | Resource value-kind |
|-----------|----------|---------------------|
| `_STR`    | `_S`     | `string`            |
| `_INT`    | `_I`     | `int`               |
| `_FLOAT`  | `_F`     | `float`             |
| `_BOOL`   | `_L`     | `bool`              |
| `_BYTE`   | `_B`     | `bytes`             |
| `_%KIND`  | —        | `target` (to KIND)  |

**Typed Extensions.** An Extension MAY carry a Type claim naming the Property Template of its value-kind, on the same terms as a Qualifier (§6.9, §8.2.2): the claim types the Extension's value, and the Template's child slots take no part. (An Extension that carries a REF claims as the REF does, above.) A review date is `<_STR acme:reviewedOn : "2026-12-23" --gdx:date>`. The claim belongs to the Extension and is as adjunct as it is: a consumer that ignores the Extension ignores its claim, resolved or not, and the claim says nothing about the element the Extension is attached to.

A schema constraint on a Template (Extensions' most common use):

```
<DEFSTR &Email
    <_BOOL required : true>
    <_STR pattern : "^[^@]+@[^@]+$">
>
```

A predicate-semantic Extension on a REL:

```
<REL &gdx:knows
    <@OBJ #gdx:domain : @gdx:Person>
    <@OBJ #gdx:range  : @gdx:Person>
    <_BOOL gdx:symmetric : true>
>
```

Provenance attached to an Object instance:

```
<OBJ orders/2026-04-29
    <_STR acme:source-system : "legacy-orders-v3">
    <_STR acme:imported-at : "2026-04-29T14:22:10Z">
    <STR customer : "ACME Corp">
    <FLOAT total : 1250.00d>
>
```

A presentation hint attached to a Property:

```
<INT score : 87
    <_STR ui:color : "green">
    <_STR ui:label : "Performance Score">
>
```

A migration directive attached to a Template:

```
<DEFOBJ &CustomerV2
    <STR firstName>
    <STR lastName>
    <STR email>
    <_%DEFOBJ gdx:supersedes : @CustomerV1>
    <_STR migrate:from-v1 : "add-email-from-default">
>
```

In each case, GDX records the Extension as a well-formed element; what (if anything) happens with it is determined by the consumer that understands the vocabulary. The same value-kind may appear as a Qualifier or as an Extension depending on what is being said:

```
<FLOAT temperature : 21.5
    <.STR unit : "celsius">          ← Qualifier (constitutive): part of the value's meaning
    <_STR acme:precision : "high">   ← Extension (adjunct): an assertion about the measurement
>

<DEFFLOAT &TemperatureReading
    <_STR unit : "celsius">          ← Extension on Template (incorporated into validation by the validator)
>
```

The first is data ("the temperature value, expressed in celsius"); the second is schema ("any instance of TemperatureReading is required to be in celsius"). The grammar makes the distinction explicit at the prefix level.

### 6.11 VAL — `VAL` (GDX as a value)

A VAL is **a field whose value is a section of GDX, held in its native form instead of as a string**, so that it can be parsed and validated without converting between the two. Where a value-bearing prefix says "my value is a {string, int, …}," VAL says "my value is GDX." The value is one element, complete with its own role, identity, resource, and children, written as it would stand in the document it comes from. Serializing it into a string literal would forfeit parsing, validation, and round-trip integrity. The element is read as a literal is: it is the slot's content, one value, and not a further part of the structure the slot belongs to (axiom 7).

The mechanism distinguishes two levels of identity:

```
<REC person
    <VAL #gdx:legalName nameSlot
        <STR #gdx:givenName name : "bob">
    >
>
```

Here the VAL `nameSlot` carries `#gdx:legalName` — the slot's alignment in `person`'s structure. The occupant STR carries `#gdx:givenName` — the value's own semantic alignment. These are two distinct alignments at two different levels; a single-element form would collapse one of them. VAL preserves both.

| Canonical | Minified | Resource? | Identifier |
|-----------|----------|-----------|------------|
| `VAL`     | `V`      | —         | required (local) when in named-attribute position |

#### Axioms

1. **No Resource of its own.** VAL carries no Resource and no `:` separator; the value is its content (axiom 7), not a literal Resource value.

2. **Exactly one occupant.** The element a VAL holds directly is its *occupant*, and a VAL holds exactly one. Annotations, Qualifiers, and Extensions, and Sets of the last two (§6.13.5), MAY additionally appear as children of the VAL itself, refining the slot rather than the value. Zero occupants or several are malformed. Several values, such as several recorded Blocks, are the members of a `VAL*`, one to each VAL (axiom 6).

3. **Occupant role.** The occupant may be of any role a section of GDX is made of: a Property (any value-kind), Record, Block, Object, HEAD (§6.17), Set, Node element, Edge (as the record of a relationship, axiom 7), Reference (as a typed-pointer value), Template or REL. Three are not occupants:

    - *VAL.* A VAL directly in a VAL is a slot whose value is a slot, and adds nothing to the inner one. A VAL deeper in the content, such as a field of an Object that the VAL holds, is part of that Object and is admitted.
    - *Qualifiers, Extensions and Annotations.* Directly under a VAL these, and Sets of the first two, describe the VAL's slot, as they describe any parent they stand under. Read as the occupant too, they would have two readings. To record them, record the element that carries them.
    - *Packages and Groups.* They are transport, not data, and are discarded on receipt (§7.2 rule 11). To record what one carried, hold its payload.

    Only the occupant is limited so. Below it, each element is composed by its own row of §7.1, as anywhere else.

4. **Two-level identity.** The occupant's identity fields (`Name`, `Id`, `Predicate`) are part of the embedded value and describe the value itself. The VAL's own identity fields name the slot the value fills and describe the slot's role in the parent. The occupant is in *positional* context within the VAL (the slot name comes from the VAL, not the occupant), so the §3.2 identifier requirements that apply in named-attribute position are relaxed for it. The occupant MAY be anonymous (slot-named only) or identified (when its own identity carries information — for example, a `Predicate` alignment for the value's semantic content). A Block, a Node element, a Template and a REL are identified wherever they stand, in a VAL too (§3.2, §7.3).

5. **Object licensing.** VAL is the data-layer licensing point for an Object in non-root position. The §7.2 rule-2 Object-exclusion exception that historically permitted `%O` is provided by VAL: besides a HEAD's Body (§6.17) and transport-layer Package and Group payload, a VAL is the only place an Object may stand as a non-root element. This is not nesting: the Object is the slot's value, not a structural child of the VAL's parent. Nor does it call for an `OBJ*`: a list of recorded Objects is a `VAL*` with one Object to each VAL. The same is true of `HEAD*` and `BLK*` (§7.2 rule 13).

6. **`VAL*` is a Set of values that need not be of one kind.** Each member is a VAL with exactly one occupant (Axiom 2). Where every value is of one kind `X` and `X*` exists, `X*` is the plainer form (§6.13.4).

7. **What a VAL holds is content.** The *content* of a VAL is its occupant and everything below it. It is well-formed GDX, checked by the composition rules, and an element in it that carries a Type claim is validated against that claim where the claim resolves; but the elements in it are not elements of the host's structure:

    - *Nothing outside resolves to it.* This holds for every element in the content, whatever its role and however deep it stands, and for every kind of token: a target literal by Id or by path, a `--type` and a `#predicate`. A target literal resolves to an element in the content only when the literal is itself written in that content (§4.2.6). From anywhere else the VAL is the target, as a whole (`%VAL`).
    - *Ids are its own.* Ids in the content are compared only with each other (§4.4.5).
    - *Nothing in it is stated.* An @-edge in the content is recorded, not asserted (§6.4 E7). A REL or a Template held there declares nothing: no `#predicate` or `--type` token, in the content or outside it, resolves to it (§8.5.2). It is a copy of a declaration.
    - *It need not resolve.* An @-edge, a REF or a Type claim in the content that cannot be resolved leaves the document conforming (§6.4.1, §8.5.3). The content may come from another system, or outlive what it refers to.

    References written in the content still point outward: they resolve within the content first and then as they would in the VAL's place (§4.4.5). The VAL's own Qualifiers, Extensions and Annotations describe the slot and are not content. A value that other elements need to reach into is a Record or a Property, not a VAL.

#### Examples

A simple primitive value with an anonymous occupant:

```
<OBJ alice
    <VAL nickname
        <STR : "Allie">
    >
>
```

A structured value (a Record) as the occupant:

```
<OBJ order123
    <VAL deliveryAddress
        <REC <STR street : "123 Main"> <STR city : "Oakland">>
    >
>
```

An Object embedded as the value of a slot:

```
<OBJ orderRecord
    <VAL primaryContact
        <OBJ contacts/alice
            <STR firstName : "Alice">
            <STR email : "alice@example.com">
        >
    >
>
```

Two-level alignment — slot purpose and occupant content both surfaced:

```
<OBJ employee
    <VAL #gdx:emergencyContact contactSlot
        <OBJ contacts/bob --gdx:Person
            <STR #gdx:givenName name : "Bob">
            <STR #gdx:phoneNumber phone : "555-0100">
        >
    >
>
```

The slot says "this is the employee's emergency-contact slot." The occupant says "the value is a Person Object with these attributes."

Two states of one entity, recorded in an audit entry:

```
<OBJ &log/81
    <%OBJ subject : @acme:c-1001>
    <VAL before
        <OBJ &acme:c-1001 --acme:Customer
            <STR &nm name : "ACME Corp">
            <@OBJ #managedBy : @acme:bob>
        >
    >
    <VAL after
        <OBJ &acme:c-1001 --acme:Customer
            <STR &nm name : "ACME Inc">
            <@OBJ #managedBy : @acme:carol>
        >
    >
>
```

The two copies carry the same Ids without colliding, and neither is the live Customer that `@acme:c-1001` names. Neither `managedBy` edge is a statement of the log or of the document. `<%VAL v : @log/81$/before>` resolves to the slot; `@log/81&nm` and `@log/81$/before/[1]` resolve to nothing.

Two states of one section of an Object, each held as the Block it was:

```
<OBJ &log/82
    <%BLK section : @article-42$/body>
    <VAL before
        <BLK body
            <REC intro <STR text : "GDX is a format.">>
        >
    >
    <VAL after
        <BLK body
            <REC intro <STR text : "GDX is a data format.">>
            <REC model <STR text : "Every element has a role.">>
            <REC syntax <STR text : "Elements are bracketed.">>
        >
    >
>
```

The Block is the level at which the state is whole: it holds one Record in the first state and three in the second.

Any number of recorded versions is a `VAL*`, with one Block to each VAL:

```
<OBJ &log/83
    <%BLK section : @article-42$/body>
    <VAL* versions
        <VAL <BLK body
            <REC intro <STR text : "GDX is a format.">>
        >>
        <VAL <BLK body
            <REC intro <STR text : "GDX is a data format.">>
            <REC model <STR text : "Every element has a role.">>
        >>
    >
>
```

A retired Template, kept for the record. No claim resolves to it:

```
<OBJ &acme:schema-history
    <VAL customerV1
        <DEFOBJ &acme:Customer.v1
            <STR name>
        >
    >
>
```

### 6.12 Node — `N`

A Node element is a **semi-structured element**: one whose `Name` says what kind of element it is, whose Node children may repeat a kind and keep their order, and whose children no Template aligns on. Conceptually, Node content says "this is organised by kinds, not by fields": a document's sections, paragraphs and runs of text, a log whose entries repeat, imported markup, metadata of a shape no Template yet describes. In structured content a `Name` names *this* field of its parent; under a Node parent it names the *kind* of the child, and many children may be of one kind.

Structurally, the Node family is the bare `N`, which carries no value, and the `N` modifier on a value primitive, which carries a value of that type. The literal type decides only the value: every Node element composes by the one Node row (§7.1), and any Node element may hold Node children.

| Canonical | Minified | Carries Resource? | Resource value-kind |
|-----------|----------|-------------------|---------------------|
| `N`       | `N`      | No                | —                   |
| `NSTR`    | `NS`     | Yes               | `string`            |
| `NINT`    | `NI`     | Yes               | `int`               |
| `NFLOAT`  | `NF`     | Yes               | `float`             |
| `NBOOL`   | `NL`     | Yes               | `bool`              |
| `NBYTE`   | `NB`     | Yes               | `bytes`             |

**Composition.** A Node element may be held by an Object, Record, Block, Property, @-edge, VAL or another Node element — the roles whose §7.1 row admits it. A Node element's children MAY be Node elements, @-edges, REFs, Qualifiers, Extensions and Annotations (§7.2 rule 5). What each kind of child does under a Node parent:

- a **Node element** is part of the content: its value, if it has one, is content, and its own children continue the structure;
- a **Qualifier** refines how the parent is read (its language, the unit of its value, the formal language of a piece of code) — §6.9;
- an **Extension** is said about the parent, display formatting among it — §6.10;
- a **REF** says where the parent points: a link to another element — §6.16;
- an **@-edge** makes the parent the subject of a graph statement (E7, §6.4): a term in a text that refers to an entity, a passage attributed to a person;
- an **Annotation** is a comment.

Composition is decided by each element's own row and never by its ancestors, so structured content may sit below a Node element through an @-edge's attributes or a REF's children, and Node elements may sit below that again.

**Names.** Every Node element MUST carry a `Name` (§3.2): it is the element's kind. The Node-element children of a Node element MAY share a `Name`; a Qualifier, Set of Qualifiers, REF or @-edge child that carries a `Name` MUST NOT share it with any sibling. Extensions, Sets of Extensions and Annotations are not compared (§4.4.4). Under a structured parent a Node element names one field like any other, so its `Name` is unique there (§4.4.4). Because kinds repeat, Node elements are reached by Id or by `name[n]` in a path (`GDX-Path.md`), and there are no Node Sets: repetition needs no Set.

**Types.** A Node element's children are never aligned to Template slots: the content rules of a Node format (which kinds may hold which) are checked by that format's vocabulary, not by a Template. A scalar Node element MAY carry a Type claim naming the Property Template of its value-kind (§8.2.2), which types its value as a Property's claim does (`<NSTR code : "{…}" --gdx:json>`): the Template's value constraints check the value, and its value default may be materialised (§8.2.4). Only those apply: the Template's child slots are neither checked against the Node element's children nor materialised onto it. An `N` carries no value and there is no Node Template, so an `N` MUST NOT carry a Type claim.

```
<OBJ &doc:article-42
    <STR title : "Introducing GDX">
    <N body
        <N &why section
            <NSTR title : "Why another format?">
            <@OBJ #gdoc:about : @ex:format-design>
            <N para
                <NSTR text : "GDX is a ">
                <NSTR text : "typed" <_BOOL em : true>>
                <NSTR text : " format; read the ">
                <NSTR text : "specification" <%N href : &spec>>
                <NSTR text : " first.">
            >
        >
        <N &spec section
            <NSTR title : "The specification">
            <NSTR code : "{\"a\": 1}" --gdx:json <.STR syntax : "json">>
        >
    >
>
```

Here `body`, `section`, `para`, `text`, `title` and `code` are kinds; the two `section`s and the five `text` runs share their Names. The section `&why` is the subject of an edge, a run carries display formatting, another links to the section `&spec`, and the `code` value claims a semantic type.

Node elements suit material organised by kinds rather than by fields. When the shape of Node content settles into fields, it can be moved to structured roles: the Node elements become Records and Properties with distinct Names, and a Template validates them. The move is a deliberate decision to formalise what was semi-structured.

### 6.13 Set — `*`

A Set is a **multiplicity** — "many of these" as a named element. Conceptually, a Set says "the parent has not one of these but a collection of them": tags on a record, contacts on a person, allowed values in a configuration. The Set itself is the element that participates in its parent's structure; its members are positional rather than named (their order is the document order in which they appear).

Structurally, the `*` suffix promotes a value-bearing primitive, a Qualifier, an Extension, a Record, a VAL, an @-edge or a REF into a multi-valued collection. A Set is a role in its own right, not a transparent overlay on its base role: Set composition rules differ from Property composition rules — a Set may contain its members; a Property cannot.

The `*` is a suffix because Set construction is structurally distinct from the refinement modifiers. A Set's value-kind is "collection of base-instances" rather than the base's single-value-kind. Reading `STR*` as "STR, plural" makes the collection semantics legible at the prefix level. See §5.3.1 for the suffix's role in the overall prefix vocabulary.

| Canonical | Minified | Member type      |
|-----------|----------|------------------|
| `STR*`    | `S*`     | string members   |
| `INT*`    | `I*`     | int members      |
| `FLOAT*`  | `F*`     | float members    |
| `BOOL*`   | `L*`     | bool members     |
| `BYTE*`   | `B*`     | bytes members    |
| `REC*`    | `R*`     | Record members   |
| `VAL*`    | `V*`     | VAL members (§6.13.4) |
| `@OBJ*`, `@REL*`, `@HEAD*` | — | @-edge members (§6.13.3) |
| `%KIND*`  | as `%KIND` | REF members (§6.13.3) |
| `.STR*`, `.INT*`, … | `.S*`, `.I*`, … | Qualifier members (§6.13.5) |
| `_STR*`, `_INT*`, … | `_S*`, `_I*`, … | Extension members (§6.13.5) |

A Set element holds multiple members of its declared element type. Members appear in document order; the term "set" refers to the multi-valued nature of the collection, not to any unordered semantics. Member order is preserved through serialization and is significant for round-trip equivalence. Set members carry their prefix (matching the Set's element type) and MAY omit identifiers when their position and value are sufficient.

```
<STR* tags
    <STR : "blue">
    <STR : "red">
    <STR : "green">
>

<REC* contacts
    <REC alice <STR email : "a@example.com">>
    <REC bob   <STR email : "b@example.com">>
>
```

#### 6.13.1 Empty and Absent States for Sets

Sets have two distinguishable states (in contrast to Properties, which have three per §3.3.3). The simpler taxonomy reflects the fact that a Set's content is determined by its child members rather than by a Resource value:

- **Absent.** The Set element does not appear in the parent at all. The collection is undeclared; consumers cannot determine whether members exist or not.
- **Present.** The Set element appears in the parent, with zero or more member children. The collection is declared to exist; the members are exactly what is present.

A Present Set with zero members — `<STR* tags>` — is an **empty Set**. It is semantically distinct from an Absent Set: the empty form asserts "this collection exists and contains no members"; absence asserts nothing about the collection.

This distinction is significant for database mapping, query semantics, and API design. A `Customer` Object with `<STR* tags>` (no children) and a `Customer` Object with no `tags` element at all are not equivalent. The first declares an empty tag list (which can be serialized, stored, queried as "tag count = 0"); the second declares nothing about tags (which may indicate the field doesn't apply, hasn't been computed, or is unknown).

There is no third "null Set" state analogous to a null Property. Sets do not carry a Resource value of their own — their content is fully expressed through their children — so the present-but-null state has no meaningful encoding for Sets.

Templates that declare a Set property MAY use the `gdx:required` and `gdx:optional` extensions (Common Vocabulary §4.1) to constrain whether the Set element must be present:

- **Required Set.** The Set element MUST appear; it MAY be empty.
- **Optional Set.** The Set element MAY be absent; if present, it MAY be empty.

When emptiness itself is meaningful for the application, the Template MAY use `gdx:minItems` to require at least one member:

- **Required non-empty Set.** The Set element MUST appear and MUST contain at least one member.

#### 6.13.2 Typed Sets

A Type claim on a Set types the Set's **members**, never the Set. A Set has no content of its own but its members and carries no Resource (§7.4), so there is nothing in the Set for a Template to describe; a claim on it can only be a claim about what it holds. `<REC* fabrics --x:fabric>` is a Set every member of which is a `REC` of type `x:fabric`, as `fabric[]` is in a typed programming language. The same holds for every Set form: the members of `<STR* tags --x:colorName>` are strings of the semantic type `x:colorName`, a `DEFSTR` (§8.3).

```
<DEFREC &x:fabric
    <STR code>
    <FLOAT width>
>

<REC* fabrics --x:fabric
    <REC f101 <STR code : "F-101"> <FLOAT width : 1.4>>
    <REC f205 <STR code : "F-205"> <FLOAT width : 1.6>>
>

<STR* tags --x:colorName
    <STR : "teal">
    <STR : "ochre">
>
```

The type is written in one place, all or nothing:

- **Typed Set.** When the Set carries a Type claim, its members MUST NOT carry one. The type is written only on the Set; a member of a typed Set that carries its own claim — matching or not — is malformed (§7.2 rule 6a, §7.5).
- **Untyped Set.** When the Set carries no Type claim, each member MAY carry its own, and members MAY claim different types. A `REC*` of sections whose members claim different section Templates is an untyped Set of typed members.

**Effective type.** A member of a typed Set has the Set's type as its **effective type**: it is an instance of that Template exactly as if it carried the claim itself, and is aligned to the Template (§8.2.1) as one. The effective type holds for every reader, not only for a validator walking down from the Set: a target literal that resolves to the member (§4.2.6), a path that reaches it (`GDX-Path.md`), and a query that selects on type all see the member as typed. A reader that answers "what is this element's type" for a member of a typed Set MUST answer with the Set's claim. The effective type of any other element is its own Type claim. The Set's claim is model content written in the document, not a Template-supplied value, so a member's effective type is visible without resolving any Template and nothing about it is materialized (§8.2.4).

#### 6.13.3 Sets of @-Edges and Sets of REFs

A Set may hold @-edges (`@OBJ*`, `@REL*`, `@HEAD*`) or REFs (`%KIND*`). Everything this section says of Sets holds for them: members are positional and need no `Name`, order is preserved, an empty Set differs from an absent one, and a Set carries no Resource. Members match the Set's prefix exactly: an `@OBJ*` holds `@OBJ` edges and no `@REL`, a `%OBJ*` holds `%OBJ` REFs and no `%REC`.

**The Set is the subject of its member edges.** An @-edge's source is the element that holds it (§6.4 E7), and what holds a member is the Set. Each member states `predicate(the Set, target)`; none states anything of the Set's parent.

```
<OBJ &ex:run-7
    <@OBJ* #ex:actionsNotTaken notTaken
        <@OBJ #ex:empties does : @ex:hopper>
        <@OBJ #ex:changes does : @ex:binder>
    >
>
```

The members say what the `notTaken` collection holds. They do not say that `ex:run-7` empties the hopper, which is the opposite of what the document records. Were the Set transparent, with its parent as the subject of its members, that is the statement they would make.

The choice of form is therefore a choice of subject. **When the parent is the subject, write sibling @-edges**; siblings need no names and may share a predicate (`<@OBJ #knows : @bob> <@OBJ #knows : @carol>`). **When the collection is the subject, write a Set.** The two are different statements, not two spellings of one, and a consumer MUST NOT rewrite one as the other. A consumer that enumerates the graph statements of a document reads the members of edge Sets as it reads any other interior edge, and passes over the content of VALs (§6.4 E7).

**The Set's `#predicate` is the Set's own.** It relates the Set's parent to the collection (§3.1.1), and is not a predicate of the members. A member with no `#predicate` is a relationship undefined as to nature (§6.4.2), whatever the Set carries. An @-edge Set is itself not an @-edge: it has no target, and an empty one records no relationship.

**A Set of REFs is one field with several targets.** Its `Name` and `#predicate` are the Set's, as for any Set. A member needs neither:

```
<OBJ &acme:defaults
    <%OBJ* &revs reviewers
        <%OBJ : @alice>
        <%OBJ : @bob>
    >
>

<OBJ &acme:doc-9
    <%[%OBJ*] reviewers : @acme:defaults&revs>
>
```

The first Object holds a Set of two REFs. The second holds one REF, whose target is that Set. This does not make a REF a reference target (§6.16 R6): the target is the Set, an element with a `Name` and an `Id` of its own, and its members remain unaddressable by a REF.

**Type claims.** A claim on a Set types its members (§6.13.2). On a Set of REFs each member is then a REF with that type, and the claim is about the targets (§6.16 R7): every target of `<%OBJ* reviewers --acme:Person>` is an `acme:Person`. There is no Template for an @-edge, so a claim on a Set of @-edges has nothing to resolve to and is Layer 2 non-conforming (§8.2.2).

#### 6.13.4 Sets of VALs

Every other Set holds members of one kind (§7.2 rule 6). A `VAL*` holds a list whose values may be of different kinds: the arguments of a call, a tuple, a JSON array. Its members all have the prefix `VAL`, as rule 6 asks; what each one holds is its own affair.

```
<OBJ &ex:call-12
    <VAL* args
        <VAL <STR : "resize">>
        <VAL <INT : 300>>
        <VAL <%OBJ : @acme:image-4>>
        <VAL <REC <STR unit : "px">>>
    >
>
```

A VAL may hold a Set, so a `VAL*` also holds a list of lists. The suffix does not stack (`FLOAT**` is malformed):

```
<VAL* rows
    <VAL <FLOAT* <FLOAT : 0.1> <FLOAT : 0.2>>>
    <VAL <FLOAT* <FLOAT : 0.3> <FLOAT : 0.4>>>
>
```

Members are positional and need no `Name`, order is preserved, an empty `VAL*` differs from an absent one, and the Set carries no Resource, as for any Set. A member is a VAL like any other (§6.11): it holds exactly one occupant, and `<VAL>` with none is malformed. It may hold any occupant a VAL may, an Object or a Block included; that element is a value in the list, not a member of the Set.

**Choosing the form.** A list whose values are all of one kind `X` SHOULD be written `X*` where that Set exists. A `VAL*` whose values happen to be of one kind is well-formed: a list that is open to several kinds, as an `args` slot is, does not change its prefix with its content.

**No Type claim.** There is no VAL Template, so a claim on a `VAL*` has nothing to resolve to and is Layer 2 non-conforming (§8.2.2). An occupant whose role admits a claim MAY carry its own.

#### 6.13.5 Sets of Qualifiers and Sets of Extensions

A Set of Qualifiers (`.STR*`, `.INT*`, …) refines how its parent is read, as a single Qualifier does (§6.9). A Set of Extensions (`_STR*`, `_INT*`, `_%DEFOBJ*`, …) is said about its parent, as a single Extension is (§6.10). The Set says it with several values under one name:

```
<STR notice : "Closed on public holidays"
    <.STR* appliesIn
        <.STR : "CA">
        <.STR : "NY">
    >
    <_STR* acme:reviewers
        <_STR : "alice">
        <_STR : "bob">
    >
>
```

**Placement.** A Set of Qualifiers stands wherever a Qualifier may, and a Set of Extensions wherever an Extension may: the Qualifier and Extension columns of §7.1 decide, not the Set column. So a `.STR*` may stand under a `STR`, which holds no other Set, and may not stand under a Package or a Group, which hold other Sets but no Qualifier. Where this specification says that an element admits Qualifiers or Extensions, it admits Sets of them; where it says that an element admits no Set, these two are not meant. Only the prefix of the Set itself counts: `%.STR*` is a Set of REFs (§6.13.3).

**Members.** The children of such a Set follow the Set row, as any Set's do. A child whose prefix is the Set's member prefix is always a member, never a Qualifier or an Extension of the Set itself: every `.STR` in a `.STR*` is a member, and so is every `_STR` in a `_STR*`. Any other Qualifier or Extension child describes the Set, a Set of them included. An `_INT` in a `_STR*` is said about the Set, and so is a `_STR*` in a `_STR*`, which is how a string Extension is said about a Set of string Extensions. It is not a list of lists.

**Names.** Sibling Sets of Extensions may share a `Name`, as Extensions may; a Set of Qualifiers may not share one with a sibling (§4.4.4).

### 6.14 Template — `DEF`

A Template is a **type contract** — a declaration of the shape and constraints an instance must satisfy to claim conformance to a named type (§8). Conceptually, a Template is written in instance vocabulary: it looks like the elements it describes, with the same prefixes and the same composition rules, but with `DEF` declaring "this is the contract, not the data." A Template is what an instance points to through its `--type` field; the instance asserts identity, the Template defines what that identity means structurally.

Structurally, the `DEF` prefix-fragment marks an element as a Template definition. A Template MUST carry an `Id` (its type identity — the token a `--type` claim resolves to, §8.5.2) and follows the composition rules of its base role. Like most roles, Templates admit Extension children (§6.10); on a Template, Extensions carry the constraints a validator enforces against instances (§8.4). Template prefixes are canonical-only; they have no minified form. A Template MAY carry a Type claim of its own, which names its one supertype (§8.2.5).

| Canonical  | Base role |
|------------|-----------|
| `DEFOBJ`   | Object    |
| `DEFREC`   | Record    |
| `DEFSTR`   | Property  |
| `DEFINT`   | Property  |
| `DEFFLOAT` | Property  |
| `DEFBOOL`  | Property  |
| `DEFBYTE`  | Property  |
| `DEFHEAD`  | HEAD      |
| `DEFREL`   | REL       |

Property Templates (`DEFSTR`, `DEFINT`, `DEFFLOAT`, `DEFBOOL`, `DEFBYTE`) typically declare semantic types or representation refinements on top of a base value-kind. A Template does not change the underlying value-kind; it adds interpretation or validation rules that consumers may apply.

A `DEFHEAD` Template (§6.17) declares the shape of a persistent aggregate: its named typed slots, validated by `Name`-alignment against instances (§8.2), and its Body declaration, validated structurally rather than by `Name`-alignment (a HEAD's Body is identified by role category, not by slot name — §6.17 H3). As with every Template, `Id` is excluded from the claim (§8.2.3); when a HEAD instance's `DEFHEAD` cannot be resolved, its conformance is reported as unevaluated (§8.5.3).

A `DEFREL` Template declares the shape of a **REL declaration** (§6.15). It composes as a REL (§7.2 rule 9): its children are whatever a REL admits. Only a REL claims it (§8.2.2). It describes how a predicate is declared, not the edges that carry the predicate.

A Template's *fields* are described using regular prefixes (not `DEF…` prefixes). The DEF prefix appears only at the Template's declaration root; the children are field descriptions using the standard structural and value prefixes.

```
<DEFREC &com.acme.Address
    <STR street>
    <INT number>
>

<DEFSTR &schema:csv
    <_STR separator : ",">
    <_BOOL hasHeader : true>
>

<DEFINT &gdx:i8
    <_INT gdx:min : -128>
    <_INT gdx:max : 127>
>
```

### 6.15 Relation Declaration — `REL`

| Canonical | Minified | Resource? | Identifier |
|-----------|----------|-----------|------------|
| `REL`     | —        | —         | `Id` required (the predicate identity) |

A Relation Declaration is a **predicate as a first-class entity** — the published counterpart to the `#predicate` fields that @-edges and other elements carry. Conceptually, a REL says "this predicate has its own identity, and the metadata describing it lives here": its domain and range, its inverse, whether it is symmetric or transitive, what vocabulary it participates in, what concepts it connects, what humans should read about it. Without RELs, predicates would be opaque identifiers used inline; with RELs, the predicate vocabulary itself becomes part of the data model.

Structurally, a `REL` element declares a predicate as a first-class entity. The `REL` element's `Id` is the predicate identity itself (typically a CURIE such as `gdx:knows` or `schema:givenName`) — the token that predicate tokens and `@REL` edges resolve to (§6.4.1, §8.5.2). A REL MAY additionally carry a descriptive `Name` (a human label); the `Name` is never what `#predicate` resolves on. REL has no minified form.

**Defined by purpose, not by structure.** A REL's function — naming a first-class predicate — is fully discharged by its identifier. It needs no particular children to be well-formed; the predicate-as-named-entity exists once the REL is declared. Children, when present, supply metadata *about* the predicate: data carriers (labels, descriptions, version info), graph-statement axioms about how the predicate relates to concepts and other predicates, primitive-valued semantic claims (symmetry, cardinality), and handles to vocabulary-layer artifacts. None is required; each contributes only what its consumer interprets. A REL is held to no stricter standard than any other element — Properties stand on a REL exactly as they stand on any Object, with meaning conferred by interpreting consumers and meaninglessness never disqualifying.

**Admitted children.** A REL admits:

- **Properties** (`STR`, `INT`, `FLOAT`, `BOOL`, `BYTE` and their variants) — data about the predicate: human-facing labels and descriptions, version markers, authorship, deprecation flags, alias strings. Properties on a REL stand as Properties stand everywhere; GDX-core records them as well-formed typed data, and consumers (documentation tools, vocabulary browsers, lookup indices) decide what to do with them.
- **Records, Sets, Blocks, VAL** — structured data, collections of data, and organizational containers, by the same principle. A REL with a `<REC documentation>` carrying a structured description block, or a `<STR* aliases>` carrying alias strings, is well-formed; the vocabulary that interprets these structures decides their meaning.
- **@-edges** (§6.4) — first-class predicate-axiom statements. An `@OBJ` edge to a concept-Object expresses domain or range (`<@OBJ #gdx:domain : @gdx:Person>`); an `@REL` edge to another REL expresses inverse, subPropertyOf, or equivalent-property relationships (`<@REL #gdx:inverse : @gdx:reportsTo>`). These are first-class assertions about the predicate — they may carry their own identity (per §6.4 axiom E6) and attribute children describing the axiom.
- **Extensions** (§6.10) — primitive-valued vocabulary-defined predicate axioms: symmetry (`<_BOOL gdx:symmetric : true>`), cardinality bounds, transitivity flags, and any other semantic claim a vocabulary defines. An Extension may also carry a REF (`_%KIND`).
- **Qualifiers** (§6.9) — what narrows the predicate's own meaning, of every value-kind and in Sets, as on an Object or a Record: the jurisdiction whose law defines the term (`<.STR jurisdiction : "US">`).
- **REFs** (§6.16) — typed handles to non-graph-entities: a Template that types the range (`<%DEFOBJ #gdx:rangeSchema : @PersonTemplate>`), a documentation document, a related vocabulary file.
- **Annotations** (§6.6) — free-text notes for human readers.

**Excluded children.** A REL does NOT admit:

- **Object** — vocabulary entities don't contain data-instance Objects; an Object inside a REL would make a contextually false claim about what the REL is.
- **Node** — RELs are structured vocabulary entities, not semi-structured pockets.
- **REL** and **Template (`DEF…`) forms** — vocabulary entities do not nest within RELs. This is an explicit carve-out from the Template-transparency rule (§7.2 rule 9): even though REL admits Record and Object base roles would otherwise be admitted via transparency, the `DEF…` Template forms and the `REL` form itself are blocked because they declare vocabulary entities, and nesting one vocabulary entity inside another is structurally false.
- **Transport-layer roles (Package, Group)** — transport wrappers do not appear inside vocabulary declarations.

**A REL MAY claim a `DEFREL` Template** (§6.14) in its `--type` field, and is then checked against it as any instance is against its Template (§8.2):

```
<DEFREL &ex:predicateShape
    <STR label>
>

<REL &ex:somePredicate --ex:predicateShape
    <STR label : "some predicate">
>
```

The claim is optional: a REL needs no structure to name a predicate, and an untyped REL is complete. The claim is on the declaration only. It does not type the edges whose `#predicate` is `ex:somePredicate`, and the Template places no constraint on them. What a `DEFREL` asks for is vocabulary content and is not defined by this specification.

**Property vs Extension on a REL.** Both Properties and Extensions are admitted; authors choose based on what the metadata *is*:

- Use a **Property** for data about the predicate that a downstream consumer reads as-is — `rdfs:label`, `rdfs:comment`, version markers, authorship, alias strings, deprecation flags. The Property's meaning, if any, is conferred by the consuming vocabulary, never by GDX-core.
- Use an **Extension** for a vocabulary-defined semantic axiom about the predicate that a validator or reasoner acts on — `gdx:symmetric`, `gdx:transitive`, cardinality bounds, value-set constraints. The Extension's bindingness is conferred by the validator that recognizes the vocabulary identifier.

The mechanical version: would a validator or reasoner act on it? → Extension. Is it for humans or downstream lookup? → Property. Both are well-formed in either case; the choice is about communicating intent to consumers.

**Qualifier vs Extension on a REL.** The test is that of §6.9 and §6.10. If the predicate would mean something else without the statement, it is a Qualifier; if the statement is made about a predicate that means the same without it, it is an Extension. The semantic axioms a reasoner acts on (`gdx:symmetric`, cardinality) remain Extensions.

```
<REL &ex:employs
    <.STR jurisdiction : "US">
    <_BOOL gdx:symmetric : false>
>
```

A Qualifier on a REL refines the predicate itself, wherever it is used. What refines one relationship stands on the @-edge that states it (§6.4 E3).

**@-edge target convention.** The @-Edge family axioms (§6.4 E5) restrict @-edge targets to Objects, RELs and HEADs structurally. The vocabulary convention for @-edges on a REL is to target *concept-Objects* (Objects with conceptual identifiers like `@gdx:Person`) or other RELs — to make predicate-axiom statements like domain/range/inverse. This is convention, not enforcement; the matrix admits any @-edge, and the concept-vs-data-instance distinction lives in vocabulary practice, not in GDX-core.

```
<REL &gdx:knows
    <STR rdfs:label : "knows">
    <STR rdfs:comment : "Asserts an acquaintance relationship between two Persons.">
    <STR* aliases <STR : "is_acquainted_with"> <STR : "is_connected_to">>
    <@OBJ #gdx:domain : @gdx:Person>
    <@OBJ #gdx:range  : @gdx:Person>
    <_BOOL gdx:symmetric : true>
>

<REL &gdx:manages
    <@REL #gdx:inverse : @gdx:reportsTo>
>
```

The interplay among the three vocabulary-related constructs is:

- The `#predicate` field on any element names a predicate by identifier (§6.15). The token is lightweight — it states `P(parent, value)` (§3.1.1) without requiring the predicate to be declared anywhere. An undeclared `#predicate` is well-formed and simply does not resolve (there is no REL to resolve to); this is the well-formed-but-undefined posture GDX takes throughout.
- A `REL` element declares the predicate with its metadata, making the predicate's semantics part of the data model. The REL's `Id` is the predicate identity.
- An `@REL` @-edge from one REL declaration to another expresses a first-class predicate-to-predicate axiom (inverse, subPropertyOf, etc.).

The three are coordinated by identity: **when** a `#predicate` token matches the `Id` of a REL declaration in scope, that REL's metadata applies to the predicate. When an `@REL` @-edge's target matches a REL's `Id`, the edge resolves to that declaration as a graph-statement-level link between two predicates. Resolution keys on the REL's `Id`, not its descriptive Name — so a predicate token survives a REL being relabeled, and a predicate versioned `acme:pref.v1` → `acme:pref.v2` is a new identity (new Id), not a rename of the old one. A `#predicate` token that matches no REL Id in scope remains a valid, unresolved predicate token; declaration is what enables resolution, not what `#predicate` requires.

**Concept-as-Object.** GDX deliberately has no separate Class or Concept role. When a vocabulary needs to name a concept (a type of entity, an enumeration value, a category), an Object with a conceptual identifier serves that role. RELs reference concepts as Objects (`@gdx:Person`, `@gdx:Organization`), and concept Objects may carry their own properties, labels, and relationships like any other Object. This keeps the data model uniform — vocabulary, schema, and data all use the same element form.

**A small vocabulary document:**

```
<OBJ &gdx:Person
    <STR rdfs:label : "Person">
>

<OBJ &gdx:Organization
    <STR rdfs:label : "Organization">
>

<REL &gdx:knows
    <STR rdfs:label : "knows">
    <STR rdfs:comment : "Asserts an acquaintance relationship.">
    <@OBJ #gdx:domain : @gdx:Person>
    <@OBJ #gdx:range  : @gdx:Person>
    <_BOOL gdx:symmetric : true>
>

<REL &gdx:employs
    <STR rdfs:label : "employs">
    <@OBJ #gdx:domain : @gdx:Organization>
    <@OBJ #gdx:range  : @gdx:Person>
    <@REL #gdx:inverse : @gdx:employedBy>
>

<REL &gdx:employedBy
    <STR rdfs:label : "employed by">
    <@OBJ #gdx:domain : @gdx:Person>
    <@OBJ #gdx:range  : @gdx:Organization>
>

<DEFOBJ &gdx:PersonShape
    <STR firstName>
    <STR familyName>
    <REC* knows>
>
```

This document defines a small vocabulary: two concept Objects (`gdx:Person`, `gdx:Organization`), three predicates with declared domain/range, inverse relationships, and human-facing labels, and one Template (`gdx:PersonShape`) giving the shape of a Person instance. The Template carries its own Id: root Ids share one document scope (§4.4.5), so it cannot reuse the concept's. The entire vocabulary is GDX; consumers parse it with the same parser they use for instances. The labels on each REL are Properties (data carried for downstream consumers like documentation tools); the domain/range/inverse are @-edges (graph statements); the symmetry flag is an Extension (a vocabulary-defined axiom a reasoner may act on).

A REL declaration MAY appear at the document root (alongside or instead of primary Objects) or within a vocabulary document. Resolution of predicate tokens follows the same Id-based mechanism as Type claim resolution (§8.5.2): the `#predicate` token is matched against REL `Id`s across the same scope sequence (local document, loaded vocabularies, globally-resolvable IRIs).

### 6.16 The %-Reference Family — `%KIND`

A %-Reference is GDX's **value-resolution construct**: a field whose value is another element. Read `<%OBJ customer : @bob>` as "the customer is Bob". It is a Property whose value lives elsewhere: the REF carries the target's address, and dereferencing it yields the target. A REF records no relationship that could be described in its own right (that is Edge's job, §6.4), does not contain its target (that is VAL's job, §6.11), and never changes it.

REF is *defined* by value-resolution, not by what it may target. Resolving to a non-identifiable interior field (a Record's street, a Qualifier's unit) is its most common use, but resolving to a whole identifiable element used as a value is equally a REF. The capability boundary between the two link constructs falls exactly on their conceptual boundary: REF-into-a-field is coherent — value-resolution naturally reaches interior resources — while EDGE-into-a-field is incoherent — a labeled relationship connects whole elements; one does not draw a graph edge to half of an object. That what each construct *can address* coincides with what each construct *means* is the structural evidence that REF and @-Edge are genuinely different constructs, not variants of one mechanism.

Both constructs can point at the same Object, and both can say the same thing about it. *Choosing Between a REF and an @-Edge*, below, says how to decide; the Cookbook (Pattern 38) works through more examples.

#### Family Generation: `%` Wraps Any Role-Prefix

The closed REF family is generated by a single composition rule: the `%` sigil wraps any *layer-1 role-prefix*, or a Set prefix in brackets, to produce a REF-to-that-role. Layer-1 role-prefixes follow the established pattern `[@?][refinement-modifier?][base]`. The composition is:

```
%KIND      where KIND is any layer-1 role-prefix
%[KIND*]   where KIND* is any Set prefix without brackets
```

Examples spanning the closed family:

- `%OBJ`, `%REC`, `%BLK` — REF to an Object, a Record, a Block
- `%STR`, `%INT`, `%FLOAT`, `%BOOL`, `%BYTE` — REF to a value Property
- `%.STR`, `%_INT` — REF to a Qualifier, an Extension
- `%N`, `%NSTR`, etc. — REF to a Node element
- `%DEFOBJ`, `%DEFSTR`, `%DEFREC`, etc. — REF to a Template
- `%VAL` — REF to a VAL slot
- `%@OBJ`, `%@REL`, `%@HEAD` — REF to an @-edge (reification; see below)
- `%REL`, `%HEAD` — REF to a REL declaration, a HEAD
- `%PKG`, `%GRP` — REF to a transport wrapper (Package, Group)
- `%[STR*]`, `%[REC*]`, `%[VAL*]`, `%[.STR*]`, `%[@OBJ*]`, `%[%OBJ*]`, `%[_%OBJ*]` — REF to a Set element. Valid wherever the Set prefix inside the brackets is itself valid (rule 13). `%[OBJ*]`, `%[BLK*]`, `%[HEAD*]`, `%[REL*]`, `%[DEF…*]`, `%[N*]`, `%[NSTR*]`, `%[PKG*]` and `%[GRP*]` are malformed because no such Set exists to point at

The transport-wrapper forms (`%PKG`, `%GRP`) follow from the generation rule like every other member; their practical scope follows from their targets' lifecycle. Packages and Groups are transient (§9, §7.2 rule 11), so a REF targeting one is meaningful within the transport context that carries it — a manifest entry pointing at a sibling Group, a correlation handle pointing at the enclosing Package — and becomes an ordinary unresolved reference once the wrapper is unpacked and discarded. That is acceptable and consumer-handled like any other unresolved REF (§6.4.1 failure semantics apply by extension); authors SHOULD NOT persist `%PKG`/`%GRP` REFs beyond the transport exchange they describe.

Six compositions are malformed:

- **`%%KIND`** — no REF-to-REF. A REF is not a reference target (axiom R6); to point at what a REF points at, write the address of the target directly.
- **`%_%KIND`** — no REF to an Extension that carries a REF (§6.10), for the same reason.
- **`@%KIND`** — no @-edge-to-REF. @-edges target only independent graph-entities (§6.4 axiom E5); a REF is a field of its parent.
- **`@@KIND`** — no @-edge-to-@-edge directly. To reify a specific @-edge, use a `%@OBJ`, `%@REL` or `%@HEAD` REF with the edge's key.
- **`%REM`** — no REF to an Annotation. An Annotation carries no semantic weight and data interpretation does not depend on it (§6.6), so it is not a value a slot can take its content from.
- **Nested brackets** (`%[%[STR*]*]`) — brackets hold a Set prefix that has no brackets of its own. The limit keeps the prefix vocabulary finite.

#### Axioms

**R1 — Prefix asserts target role; Resource asserts target identity.** The `%KIND` prefix declares the role the resolved target MUST occupy. `%OBJ` declares an Object target; `%STR` declares a string-Property target; `%@OBJ` declares an Object-edge target; and so on. The Resource is a target literal (`@root`, `&id`, `$path`, `@root&id`, or `@root$path` per §4.2.6) naming the target's address. Resolution dereferences the address and verifies the resolved element's role matches the prefix; mismatch leaves the target unresolved (the REF element remains structurally well-formed; the resolution fails). The one mismatch visible without resolving is a plain `@Base` under a prefix whose role can never stand at root level (`%REC`, `%STR`, `%@OBJ`, …): that REF is malformed (§4.2.6).

The prefix is a *role-to-dereference* (`%OBJ` → resolves to an Object element): it declares the role of the element the address resolves to, and resolution verifies that role. What the slot *stores* is the address — that is what serializes, signs, and round-trips (Appendix A.2); the target's content is never copied into the document. What the slot *means* is the resolved target: dereferencing yields the target element and, for value-Property targets, its value. This is the value-resolution reading (see the lead of this section) of the same structural fact. The two views are layered, not competing — address at the representation layer, resolved value at the consumption layer.

**R1a — The role-assertion is a resolution constraint, particularly pronounced for path and id resolution.** Because path and id targets may be locatable only at resolution time, the role-check piggybacks on the dereference step rather than being verifiable at parse time. The same constraint applies in principle to the root form but can often be verified earlier (when the root is in the same document). The constraint is structural — it stands whether enforcement happens at parse time or resolution time.

**R2 — A REF fills a field with its target.** `<%OBJ customer : @bob>` on an order states that the order has a field `customer` and that its value is Bob. The field is named by the REF's `Name`, its `#predicate` or both, and one of them is required (§7.3). A REF records no relationship (vs. @-Edge) and contains nothing (vs. VAL). Removing it empties the field, and never affects the target.

**R3 — A REF admits what its target's role admits, and its children are outside claims about the target.** A `%KIND` composes by the row of KIND, as a Template composes by the row of its base role (§7.2 rules 9 and 16). A `%OBJ` may hold Properties, Records, @-edges and further REFs; a `%STR` only what a `STR` may.

The children belong to the REF. What they state is about the target, claimed by the root that holds the REF (the context, §6.4 E7):

```
<OBJ &s-1 --ex:statement
    <%OBJ #ex:subject sub : @bob
        <@OBJ #ex:livesIn : @iowa>
        <STR #ex:name name : "not bob">
    >
>
```

`s-1` claims that Bob lives in Iowa and that his name is "not bob". Each line says of Bob what it would say on Bob's own Object. Bob's Object may agree, disagree or say nothing, and it is not changed. Four rules follow:

- *The target is never consulted.* Whether the document is well-formed does not depend on what the target holds. A child MAY repeat a `Name` that the target uses; it then reads as a different value proposed for that field.
- *Names, order and Ids are the REF's side.* A child's `Name` is unique among the REF's children (§4.4.4), its `Id` is scoped to the root that holds the REF (§4.4.5), and a path into the target does not find it.
- *Templates apply on the REF's side.* A Template may declare the REF as a slot and declare slots inside it (§8.2.1). The target's own Template does not see the children, and they fill no slot of it.
- *A consumer MUST NOT report an outside claim as part of the target.* It reports the claim with its context, or leaves it out.

If the target is a Block, the children are about what the Block's own children are about (§6.5). A REF with no target makes no claim. In the content of a VAL the REF and its children are recorded, not stated (§6.11 axiom 7).

*Nothing under a REF describes the link.* A `since` on a REF to Iowa says something about Iowa. As soon as there is something to say about how the parent and the target are connected, use an @-edge, or a Record that holds the REF beside the other facts.

**Decision: a REF's children are claims about its target.** *Alternatives considered:* (a) no structural children, and Qualifiers and Extensions that describe the slot's binding, as before v0.41.0. *Rejected because:* the children of a REF then had a different subject from the REF's value, and a claim about an existing element had no direct form. (b) Children as shadow fields that add to or override the target's. *Rejected because:* a reader would need a rule for which value wins, and a writer would have to look at the target before adding a field. (c) Only children with a `#predicate` and no `Name`. *Rejected because:* a `Name` would be invalid under one family of elements only, and a Template could not find the child by it.

**R4 — A `#predicate` on a REF states `P(parent, target)`, as on every element.** `<%OBJ #ex:replaces old : @order-7>` on `order-9` says that order 9 replaces order 7 (§3.1.1).

This does not make the sigils synonyms. `<%OBJ #X x : @T>` and `<@OBJ #X : @T>` both state `X(parent, T)`. The edge also states that there is a relationship, which can carry an Id, a start date or a source. The REF also states that the parent has a field and that the target is its value. Neither follows from the other: take the `#predicate` away and that difference is what remains.

**R5 — A REF may target any addressable element, by any form of target literal.** An element in the content of a VAL is addressable only from within that content (§6.11 axiom 7). Root elements by their Id (`@root`), id-bearing elements of the current document (including @-edges via E6 identity) by Id (`&id`), elements without an Id by path (`$path`), and elements inside another root by the composed forms (`@root&id`, `@root$path`). The full addressable space — including the interior and reification reach that the @-Edge family (root targets by `@root` only, §6.4 resolution rule) cannot provide — is Reference territory.

The `Base` of a composed form is always a root element (an Object, REL, HEAD, Template, or transport wrapper — see §4.2.6), found by its Id. The "any addressable element" of R5 refers to the *target*, not the `Base`; reaching an interior target is accomplished by a root plus an Id or a path.

**R6 — A REF has no identity of its own beyond the field it fills.** Its `Name` and `#predicate` say which field that is, which is the parent's concern. A REF is **never itself a reference target** — to point at what a REF points at, point at the target directly; do not chain through the intermediate REF. A Set of REFs is not a REF: it is an element with its own `Name` and `Id`, and `%[%KIND*]` addresses it (§6.13.3).

To say something about the link between the parent and the target (who recorded it, when, how surely), use an @-edge, whose children describe the link and which can be identified (E6). To say something about an existing edge from outside, use a `%@OBJ`, `%@REL` or `%@HEAD` REF: its target is the relationship, so its children are claims about the relationship (R3).

**R7 — A Type claim on a REF is about its target.** The prefix says what role the target has; a `--type` says which type it has. `<%OBJ customer : @bob --acme:Person>` reads "the customer is Bob, an `acme:Person`". A `%KIND` MAY claim what a KIND may, and a `%[KIND*]` what a `KIND*` may (§8.2.2). The claim is reconciled with the target's effective type (§6.13.2) as a Template's is with an instance's (§8.2.3), so a declared subtype (§8.2.5) satisfies it:

| Target                        | Result                                                          |
|-------------------------------|-----------------------------------------------------------------|
| claims the same Template      | The claim holds.                                                |
| claims a subtype of it        | The claim holds. The target keeps its own type.                 |
| claims any other Template     | The REF is Layer 2 non-conforming. The target is not.           |
| claims none                   | The target is checked against the Template as if it claimed it. If it does not satisfy it, the REF is non-conforming. |
| absent or unresolved          | The claim is not evaluated.                                     |

The claim changes nothing in the target: an untyped target stays untyped for every other reader, and no value default is taken from the Template. Nor does the Template apply to the REF's own children, which are partial statements about the target (R3): a REF to an `acme:Person` does not have to repeat what a Person requires. In a Template, a claim on a REF slot says what type the slot accepts, and reconciles with the instance's REF like any nested `--type`: under a slot `<%OBJ customer --acme:Person>`, `<%OBJ customer : @bob --acme:Employee>` conforms if `acme:Employee` is a declared subtype and Bob is one.

A supertype does not satisfy a claim for its subtype: a REF that claims `acme:Employee` is non-conforming when its target claims `acme:Person`.

Where the target is itself a Template (`%DEFOBJ` and the like), the claim holds if the target is the claimed Template or a declared subtype of it, and otherwise does not. A Template that declares no supertype is not untyped; it is a type with none, so it is not checked by shape.

This checks the REF, not what its children say, so it does not contradict R3: role and type both say what kind of element the address must lead to (R1).

#### Element Shape and Composition

A REF element is admitted wherever the §7.1 matrix shows REF as a child: under Object, Record, another REF (where the wrapped role admits it), Block, @-Edge (as an attribute child), Set (as a member, when the Set's element type is a `%KIND*` form), REL, Templates (via their base role's row), VAL (as the occupant), and the transport wrappers Package and Group (as metadata handles). Its own children follow the row of the role it wraps (R3, §7.2 rule 16). Its Resource is a target literal per §4.2.6. A `_%KIND` is an Extension that carries a REF as its value (§6.10): R1, R1a, R5 and R7 apply to it, and the other axioms, which are about the field a REF fills and its children, do not.

#### Choosing Between a REF and an @-Edge

*This section is guidance and adds no rules.*

Both forms point at something that lives elsewhere. The difference is what you are telling the reader:

- A **REF** says *what a field contains*. "The order's customer **is** Bob."
- An **@-edge** says *how two things are connected*. "Alice **knows** Bob."

Go through these questions in order and stop at the first yes:

| Ask | If yes |
|-----|--------|
| 1. Is the target something other than a whole Object, REL or HEAD, such as an address inside a customer, one string or a Template? | **REF.** An edge cannot reach it. |
| 2. Is there anything to say about the connection itself: since when, how many, in what role, according to whom? | **Edge.** Its children describe the connection. A REF's children describe the target. |
| 3. Would you want to follow the connection, count it, or refer to it from elsewhere? | **Edge.** It is part of the graph and can have an Id. |
| 4. Would the parent be incomplete without it, as a form is with a blank box? | **REF.** It is one of the parent's own fields. |
| 5. Still unsure? | **Edge.** It leaves room to say more later. |

Some common cases:

| You want to say | Write |
|-----------------|-------|
| Alice knows Bob | `<@OBJ #ex:knows : @bob>` |
| Alice has worked for Acme since 2019 | `<@OBJ #ex:worksFor : @acme <INT since : 2019>>` |
| This order's customer is Bob | `<%OBJ customer : @bob>` |
| This server uses that database | `<%OBJ database : @primary-db>` |
| Ship to the address Bob calls home | `<%REC shipTo : @bob&home>` |
| Three of that product were ordered | `<@OBJ #ex:orders : @product-7 <INT quantity : 3>>` |
| Someone claims that Bob lives in Iowa | `<%OBJ #ex:subject sub : @bob <@OBJ #ex:livesIn : @iowa>>` |

**The mistake to watch for** is putting a fact about the connection on a REF:

```
<%OBJ item : @product-7 <INT quantity : 3>>              ← says the product's quantity is 3
<@OBJ #ex:orders : @product-7 <INT quantity : 3>>        ← says 3 were ordered
<REC line <%OBJ item : @product-7> <INT quantity : 3>>   ← also right: the line has an item and a quantity
```

To check a child, read it aloud about what it describes. Under a REF: "*the product* has a quantity of 3." Under an edge: "*this ordering of the product* has a quantity of 3."

When nothing is ever said about the connection, both forms state the same fact, and what differs is how software treats it. A reader of the parent expects a REF's target to be shown or fetched as part of the parent, and an edge's target to be a link. A query that walks the graph follows edges. A named field holds one target, so a second one needs a Set of REFs (§6.13.3), while a second edge is just another edge.

#### Examples

Configuration / wiring:

```
<OBJ &ServerConfig
    <STR name : "web-01">
    <%OBJ database : @primary-db>
    <%OBJ fallback : @secondary-db>
    <%DEFOBJ #conformsTo : @ServerConfigV2>
>
```

Interior and cross-document addressing:

```
<%REC mailing : @alice$/addresses/[1]>
<%BLK headSection : @article-42$/head>
<%.STR currencyUnit : @global-defaults$/currency>
```

Reification (REF to an @-edge):

```
<OBJ &alice
    <@OBJ &knows-bob-2024 #knows : @bob>    ← @-edge with identity (its Id)
>

<OBJ &audit-record
    <%@OBJ source : @alice&knows-bob-2024>  ← REF to the edge by its Id, inside the root alice
    <STR confidence : "verified">
    <STR auditedBy : "SecurityTeam">
>
```

The audit-record references the specific @-edge by its Id; the edge itself remains owned by `alice` per E2′. The audit-record's own fields, `confidence` and `auditedBy`, are about the audit-record. A claim about the relationship is a child of the REF:

```
<OBJ &correction-3
    <%@OBJ about : @alice&knows-bob-2024
        <INT since : 2021>
    >
>
```

`correction-3` claims that Alice has known Bob since 2021. The edge itself is not changed.

Facts about a link are children of an @-edge, not of a REF:

```
<@OBJ #ex:employer employer : @com.acme
    <_STR audit:bindBy : "import-2024">
    <_STR audit:source : "hr-system">
>
```

The Extensions say how this link was recorded. On `<%OBJ employer : @com.acme …>` they would say it of `com.acme`.

REF to a Set:

```
<%[STR*] allowedTags : @global-defaults&tag-set>
```

A `%[KIND*]` REF is a single REF whose target is a `KIND*` Set element: `%[STR*]` resolves to a `<STR* …>` Set. It carries a Resource, the Set's address. Members written under it are claims about what that Set holds (R3), and add nothing to it. A `%KIND*` element is the other construct, a Set of REFs: it carries members and no Resource (§6.13.3).

#### Resolution

A REF's Resource is a target literal per §4.2.6. Resolution behavior parallels @-Edge target resolution (§6.4.1) with the role-check generalized to the prefix-declared role:

1. **Within the document.** An `IdRef` or `PathRef` resolves within the current document only (§4.4.5, `GDX-Path.md`).
2. **The root.** The `Base` of a `RootRef`, `RootIdRef` or `RootPathRef` resolves to a root element by its Id, in the order of §6.4.1: this document's roots, then loaded document context, then globally-resolvable Ids. The Id or path portion of a composed form is then evaluated within that root.
3. **Role verification.** The resolver MUST verify the resolved element's role matches the REF prefix. Mismatch leaves the target unresolved.
4. **Resolution failure.** Unresolved REFs are reported as structurally non-conforming (Layer 2), except in the content of a VAL (§6.4.1); the REF element itself is representation-conforming (Layer 1).

A REF's Resource MUST resolve to exactly one element of the matching role, whatever its form (§4.2.6 address-mode singularity; `GDX-Path.md` §7).

#### Summary

A %-reference is a field whose value is another element. The prefix declares the target's role; the Resource gives its address by Id or by path; resolution dereferences the address and verifies the role. A `#predicate` states `P(parent, target)`, as on every element. The children are claims about the target, made by the root that holds the REF. A REF does not contain its target (vs. VAL), does not change it, and records no relationship to describe (vs. @-Edge).

### 6.17 HEAD — `HEAD` (persistent aggregate head)

A **HEAD** is a **persistent aggregate head** — a data-layer, root-eligible, independently-addressable container that represents the persistent aggregate a GDX document carries. It holds at most one **Body** (its principal occupant) together with zero or more named typed **slots** describing the aggregate as a whole. A HEAD is the data-layer construct for "this document is one persistent thing, with envelope-level metadata about that thing" — a boundary a transport wrapper (Package) cannot express because a Package is transport-layer and not persisted, and a plain Object cannot express because an Object has children, not a principal-occupant/metadata division. `HEAD` has no minified form.

A HEAD is root-eligible (§7.2) and MAY appear as transport payload (as a Package/Group child) or as a VAL occupant, but MUST NOT appear as an ordinary interior structural child of a data element. A HEAD MUST NOT contain a nested HEAD.

**Genus.** HEAD takes its place among the container roles by a single distinguishing axis — what it is *for* and how its contents divide:

| Role | Primary concern | Layer | Body cardinality |
|------|-----------------|-------|------------------|
| `PKG` | Transport | Transport | Multiple payload items |
| `HEAD` | Persistent aggregate envelope | Data | Zero or one Body |
| `OBJ` | Domain entity | Data | Children, no envelope/body division |
| `BLK` | Contextual grouping | Data | Arbitrary admitted children |

**Composition.** A HEAD's children divide into three disjoint categories, which is what makes the Body unambiguous without appeal to name or order:

- **The Body** — at most one child whose role is an **entity role**: an Object (`OBJ`) or a REL declaration (`REL`). It is the principal model content of the aggregate.
- **Slots** — named typed metadata describing the aggregate, drawn from the **non-entity data roles**: Properties (`STR`, `INT`, `FLOAT`, `BOOL`, `BYTE`) and Records (`REC`). Because slots are never entity roles, the Body is the sole entity-role child and needs no other marker.
- **Adjuncts** — Extensions and Annotations refining the HEAD itself.

Two entity-role children are malformed.

**An empty HEAD.** A HEAD with no Body is well-formed. It states that the aggregate exists and that no Body is present here; its slots and adjuncts still describe the aggregate. It does not say why there is no Body: whether one is pending, was removed or is withheld is said by a slot, if it needs saying. This is the posture GDX takes for an @-edge with no target or no predicate and for an empty Set. An empty HEAD keeps its identity: it MAY be the target of an `@HEAD` edge, and a Body added later does not change what the edge resolves to (H9).

```
<HEAD &reports/2026-q4
    <STR status : "planned">
>
```

**Identity.** A HEAD's `Id` is its durable machine identity (§3.1); as a root-level element it is a **root id** (§4.4.5), participating in the enclosing document scope, and it identifies the HEAD aggregate — *not*, automatically, the subject of its Body. Ids on elements inside the HEAD participate in the HEAD scope and are interior ids, addressable through REF but not as @-edge targets. A HEAD MAY carry a `Name` for descriptive alignment, exactly as any element.

**Templates.** A HEAD MAY claim a `DEFHEAD` Template (§6.14, §8). Template slot alignment (§8.2) applies to the HEAD's named typed slots; the Body is validated separately from it, since bodyhood is structural, not name-aligned: the Body a `DEFHEAD` declares is matched to the instance's Body whatever `Name` either carries, and the instance's Body MUST be of the declared role. A declared Body is required as any declared child is (§8.1, §8.5.1), so an empty HEAD does not conform to such a Template unless the Body is marked optional. A `DEFHEAD` that declares no Body places no constraint on it: an instance may hold a Body or none. `Id` is excluded from Template claims (§8.2.3). When a HEAD's Template cannot be resolved, its conformance is reported as **unevaluated** (§8.5.3), not as conforming or non-conforming.

**Axioms (H1–H9).**

- **H1 — Singular persistent wrapper.** A HEAD is a persistent addressable container carrying at most one principal occupant (its Body).
- **H2 — Occupant eligibility.** A Body's role MUST be Object or REL declaration. Package and Group (transport-layer), Template declarations, and nested HEADs are NOT admitted as the Body. (The admitted Body set is intentionally small; it MAY be widened by a future revision.)
- **H3 — Structural distinction.** A Body, when present, is distinguished by role category — it is the sole entity-role child — not by `Name`, child order, `Id`, or Template availability. All non-entity children are slots (Properties, Records) or adjuncts (Extensions, Annotations).
- **H4 — Ownership.** The Body is owned by its HEAD and is not an independent graph entity while so contained.
- **H5 — Extraction.** Removing the Body from its HEAD and installing it at document root changes its graph-entity status but not its intrinsic role or model fields.
- **H6 — Addressability.** The HEAD's Id participates in the enclosing document scope (a root id); ids inside the HEAD participate in the HEAD scope (interior ids).
- **H7 — Edge targeting.** A HEAD is an independent graph entity and MAY be targeted by `@HEAD` (§6.4). Its Body is not an @-edge target while contained (edges resolve to root-level entities only — §6.4 E5).
- **H8 — Direct roots unchanged.** Wrapping is not required: an unwrapped root Object remains targetable by `@OBJ`; an unwrapped root REL remains targetable by `@REL`. Wrapping in a HEAD makes the HEAD the independent graph entity and the occupant owned interior content.
- **H9 — Replaceable Body.** The Body is replaceable; replacing it does not change the HEAD's identity. The old and new occupants are distinct model elements unless an external vocabulary asserts stronger continuity. The Body may also be removed, or added to an empty HEAD, with the same effect on identity: none. At every conforming observable state, the HEAD contains at most one legal Body.

**Wrapping contrast.** A Package wraps zero or more root-eligible elements for *transport* and is discarded on receipt (§9); a HEAD wraps at most one root-eligible element as a *persistent aggregate* and is retained. An unwrapped root element remains independently addressable by its own role; once wrapped in a HEAD, the HEAD is the independent graph entity and the occupant is owned interior content.

---

## 7. Composition Axioms

GDX nesting is governed by a single matrix indexed by **role**. The table below is the normative source: any prefix is admitted as a child if its role appears in the parent role's row.

Modifier-bearing and operator-bearing prefixes are matched to a row and a column as follows:

- **Refinement modifiers** (`.`, `_`) produce the Qualifier and Extension roles, whatever the value-kind, a REF's included (`_%KIND`). Each has its own row and column. The Node family (`N`, `NSTR`, …) is the Node role and follows the Node row, whatever its value-kind (§6.12). The **`DEF` declaration construct** is transparent for an element's *children* — a Template's contents are validated by its base role's row (`DEFOBJ` composes as Object, `DEFREC` as Record, `DEFREL` as REL, `DEFHEAD` as HEAD, `DEFSTR`/`DEFINT`/… as Property) — but NOT for its *placement*: `DEF…` elements are declarations, admitted as children only where the Template column shows ✓ (Package and Group payload, and a VAL's content) and at the document root (rule 9(c)). VAL is a role rather than a modifier (§6.11), governed by its own row in §7.1.

- **The `*` suffix** (Set), **the `@` sigil**, and **the `%` sigil** produce roles whose composition rules are distinct from their bases. A Set's children follow the Set row, whatever its members (`STR*`, `@OBJ*`, `%OBJ*`, `.STR*`). Its placement follows the Set column, except that a Set of Qualifiers (`.STR*`) follows the Qualifier column and a Set of Extensions (`_STR*`, `_%OBJ*`) the Extension column (§6.13.5); `@OBJ`, `@REL` and `@HEAD` follow the @-Edge row (§6.4); a `%KIND` or `%[KIND*]` follows the REF column for its placement and the row of the role it wraps for its children (rule 16, §6.16).

### 7.1 Allowed Children Matrix

| Parent ↓ \ Child →  | Object | Record | Block | Property | Set | Node | @-Edge | REF | Qualifier | Extension | Annotation | VAL | Template | REL | Package | Group | HEAD |
|---------------------|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **Object**          |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |
| **Record**          |   | ✓ |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |
| **Block**           |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |
| **Property**        |   |   |   |   |   | ✓ |   |   | ✓ | ✓ | ✓ |   |   |   |   |   |   |
| **Set**             |   | ✓ |   | ✓ |   |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |
| **Node**            |   |   |   |   |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |   |
| **@-Edge**          |   | ✓ |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |
| **Qualifier**       |   |   |   |   |   |   |   |   |   | ✓ | ✓ |   |   |   |   |   |   |
| **Extension**       |   |   |   |   |   |   |   |   |   | ✓ | ✓ |   |   |   |   |   |   |
| **Annotation**      |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| **VAL**             | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ | ✓ |   |   | ✓ |
| **REL**             |   | ✓ | ✓ | ✓ | ✓ |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |
| **HEAD**            | ✓ | ✓ |   | ✓ |   |   |   |   |   | ✓ | ✓ |   |   | ✓ |   |   |   |
| **Package**         | ✓ | ✓ |   | ✓ | ✓ |   |   | ✓ |   | ✓ | ✓ |   | ✓ | ✓ |   | ✓ | ✓ |
| **Group**           | ✓ | ✓ |   | ✓ | ✓ |   |   | ✓ |   | ✓ | ✓ |   | ✓ | ✓ |   | ✓ | ✓ |
| **Document root**   | ✓ |   |   |   |   |   |   |   |   |   |   |   | ✓ | ✓ | ✓ |   | ✓ |

There is no REF *row*: a `%KIND` admits what KIND admits, less the root-level elements, by rule 16. (A `_%KIND` is an Extension and follows the Extension row.) There is no Template *row* either: per rule 9, a `DEF…` element's children are validated by its base role's row (`DEFOBJ` admits what Object admits, `DEFREC` what Record admits, `DEFREL` what REL admits, `DEFHEAD` what HEAD admits, Property Templates what Property admits). The Template *column* governs where `DEF…` elements may be placed — Package and Group payload, a VAL's content, and the document root (rule 9(c)).

**Extension admittance is broad.** Extensions are adjunct statements (§6.10) — vocabulary-defined assertions attached to an element that consumers may interpret and act on. Because Extensions don't constitute the element they attach to, they may appear under almost any parent role: data-bearing elements (Object, Record, Property, etc.) for provenance, presentation hints, and other instance-level adjuncts; vocabulary and schema elements (REL, Template) for predicate semantics and schema constraints; transport-layer wrappers (Package, Group) for transport metadata such as signing or routing directives. The Extension column in the matrix shows ✓ for all parent roles that admit children; the one exception is Annotation (leaf-only). On a Node element, Extensions carry display formatting among other adjuncts (§6.10).

The Node row (§6.12) admits Node elements (the content), Qualifiers (how the parent is read), Extensions (what is said about it, display formatting among it), REFs (where it points), @-edges (statements whose subject is the parent, §6.4 E7) and Annotations. It admits no Property, Record, Block or VAL, and no Set but those of Qualifiers and of Extensions (§6.13.5): structured content reaches a Node element only through an @-edge's attribute children, by the @-Edge row, or a REF's children, by rule 16. The Set row admits no Node element: a Set's members match its element type (rule 6), and there are no Node Sets. It admits @-edges, REFs and VALs, which by the same rule stand only in a Set of that prefix (§6.13.3, §6.13.4).

Template (`DEF…`) prefixes compose by their base role's row (rule 9): a `DEFOBJ` admits what an Object admits (including Blocks), a `DEFREC` what a Record admits, a `DEFREL` what a REL admits, a `DEFHEAD` what a HEAD admits, and the Property Templates what a Property admits. In every case this includes Extensions (carrying constraints that the validator enforces against instances — §8.4), REFs (declaring REF slots on instances; what a Template says about another element is a `_%KIND` Extension, §6.10), and — on structure-base Templates — @-edges (declaring edge slots on instances). The Template column fixes their placement: Package and Group payload, a VAL's content, and the document root (rule 9(c)).

The @-Edge row covers `@OBJ`, `@REL` and `@HEAD` (§6.4). Per axiom E3, attribute children describe the edge-as-substance. @-edges admit Records, Properties, Sets, Nodes, other @-edges (recursive: an edge's attribute may itself be an edge), REFs (handles in the attribute structure), VAL, and the adjunct triplet (Qualifier/Extension/Annotation).

A REF (every `%KIND` and `%[KIND*]`, §6.16) has no row of its own. A `%OBJ` admits what the Object row admits, a `%STR` what the Property row admits, a `%@OBJ` what the @-Edge row admits, a `%[STR*]` what the Set row admits for a `STR*`. The children are claims about the target and do not become part of it (R3). Rule 16 says which elements no REF admits.

The REL row admits the full data-carrier set (Properties, Records, Sets, Blocks, VAL) along with @-edges, REFs, Qualifiers, Extensions, and Annotations. It admits Qualifiers as the Object and Record rows do. The widening reflects the principle that a REL is defined by its *purpose* (naming a first-class predicate) rather than by a canonical structure; data carriers on a REL stand exactly as they stand on any Object, with meaning conferred by interpreting consumers (§6.15). The structurally-justified exclusions are Object (vocabulary entities don't contain data-instance Objects), Node (RELs are structured), REL (vocabulary entities don't nest), and the Template (`DEF…`) forms (vocabulary entities don't nest — explicit carve-out from rule 9 below). The matrix admits every @-edge structurally; the vocabulary convention for predicate-axiom metadata is to target concept-Objects and other RELs (§6.15).

The VAL row admits exactly one occupant, of any role but VAL, the refining roles and the transport ones (§6.11 axioms 2 and 3): Object, HEAD, Record, Block, Property, Set, Node, @-Edge, REF, Template and REL. The Qualifiers, Extensions and Annotations it admits, and Sets of the first two, describe the slot and are not the occupant; a VAL that holds only these is malformed. A VAL directly in a VAL, a Package and a Group are not admitted. VAL is admitted by data-container parents (Object, Record, Block, @-Edge, REL), by a `VAL*` as its members (§6.13.4), and by Templates as a slot type; it is NOT admitted by Properties (which are scalar leaves), any other Set (whose members match its prefix), or transport-layer wrappers (which contain Objects directly as payload). A REF admits a VAL where the role it wraps does (rule 16). A VAL whose occupant is a REF with no `#predicate` and no children adds nothing: prefer `<%OBJ slot : @t>` to `<VAL slot <%OBJ : @t>>`. (With either, the VAL records what a REF would state, §6.11 axiom 7.)

The Package row admits Templates (any `DEF…` prefix) and REL declarations as payload along with Objects and HEADs, any number of each. For clarity: a Package may directly contain Object instances (`OBJ`/`O`), HEADs (`HEAD`), Template definitions (`DEF…`), REL declarations (`REL`), Properties (metadata), Records (metadata), Sets (metadata; not Sets of Qualifiers, §6.13.5), REFs (metadata handles — e.g., a manifest entry pointing at a payload item or at another Group), Extensions, Annotations, and Groups for transport-internal organization. A Group admits the same children as a Package except for Package itself.

The HEAD row covers the persistent-aggregate container (§6.17). A HEAD admits at most one **Body** — an Object or a REL declaration (the entity roles) — together with metadata **slots** drawn from the non-entity data roles (Properties, Records) and adjunct Extensions and Annotations. The limit of one Body and the "Body is the sole entity-role child" rule are stated normatively in §6.17 (H1, H3); the matrix admits the roles, and the axioms constrain their multiplicity. A HEAD is admitted as a child only at the document root, as Package/Group payload, and as a VAL occupant; it is never an ordinary interior child, and never contains another HEAD.

The Document root row covers what may appear as the root of a GDX document: an Object, a HEAD, a Template, a REL, or a Package. A document MAY contain multiple top-level elements when each is a recognized root-eligible type.

### 7.2 Derived Rules

The following rules are consequences of the matrix and are repeated here for clarity:

1. **Root rule.** A document root MUST be an Object, a HEAD, a Template, a REL declaration, or a Package. A document MAY contain multiple top-level elements; each top-level element MUST independently be a root-eligible type.

2. **Object exclusion.** No role other than VAL (when its occupant is an Object, §6.11), HEAD (as its Body, §6.17), and the transport-layer roles (Package, Group) may contain another Object. VAL expresses Object-as-element-value within data-layer composition; HEAD contains an Object as the owned Body of a persistent aggregate; Package and Group contain Objects as transport-layer payload, not as ownership relationships.

2a. **HEAD composition.** A HEAD (§6.17) contains at most one Body — an Object or a REL declaration — plus zero or more metadata slots (Properties, Records) and adjuncts (Extensions, Annotations). A HEAD MUST NOT contain a nested HEAD, a Package, or a Group, and MUST NOT appear as an ordinary interior child of a data element (only at the document root, as Package/Group payload, or as a VAL occupant). The Body is identified structurally, as the sole entity-role child (§6.17 H3).

3. **Block containment.** A Block may only appear under an Object, another Block, or a REL declaration (§6.15) — or under a `DEFOBJ` or a `DEFREL`, which compose as Object and as REL per rule 9 — or under a REF that wraps one of these (rule 16), or as the occupant of a VAL (§6.11). Blocks do not appear in transport-layer roles.

4. **Annotations are leaves.** Annotations never have children and are permitted under every role except other Annotations.

5. **Node elements are semi-structured.** A Node element's children MUST be Node elements, @-edges, REFs, Qualifiers, Extensions, Sets of Qualifiers or of Extensions, or Annotations (§6.12). Every Node element MUST carry a `Name` (§3.2); the Node-element children of a Node element MAY share a `Name`, and no other named child may share one with a sibling (§4.4.4). Like every other rule of this matrix, the rule reads only the element's own row: structured content may appear below a Node element through an @-edge's attribute children or a REF's children, and Node elements below that again.

6. **Sets contain members of their declared element type.** A Set's children MUST be elements whose prefix matches the Set's element type. A `STR*` Set contains `STR` members; a `REC*` Set contains `REC` members; an `@OBJ*` Set contains `@OBJ` members; a `%OBJ*` Set contains `%OBJ` members; a `VAL*` Set contains `VAL` members, whose content may differ in kind (§6.13.4). A Set never mixes these: an @-edge in a `REC*` is malformed. Qualifiers, Extensions (where permitted), and Annotations may also appear as Set children to refine or annotate the Set itself, and so may Sets of Qualifiers and of Extensions. In a Set of Qualifiers or of Extensions, a child with the member prefix is always a member (§6.13.5). When the Set carries no Type claim, its members MAY claim different types.

6a. **A typed Set's members carry no Type claim.** A Type claim on a Set types its members (§6.13.2). When a Set carries a Type claim, no member of it may carry one, whether the member's claim matches the Set's or not. The rule is structural: it is decidable from the text alone, without resolving the claim or loading any vocabulary.

7. **Extensions are adjunct.** An Extension is a vocabulary-defined assertion attached to an element (§6.10). It may appear under any parent that admits children except an Annotation (leaf-only). The Extension's bindingness is determined by the consumer that interprets its vocabulary — validators acting on Constraint Extensions on Templates (§8.4), renderers acting on presentation Extensions, ontology reasoners acting on axiom Extensions on RELs, and so on. A consumer that does not recognize an Extension's vocabulary identifier ignores it; this is the property that allows multiple vocabularies to coexist on the same element.

8. **REL declares predicates.** A REL element may carry Extension children that declare predicate semantics (domain, range, inverse, symmetry, cardinality, etc.). The vocabulary of those Extensions is defined by the GDX Common Vocabulary or by application vocabularies. This is one specific application of rule 7's adjunct-Extension mechanism.

9. **Template transparency.** A Template (`DEF…`) admits the children its base role admits. Where a Template may itself stand is not transparent: (b) and (c) below. The refinement modifiers are not covered by this rule. A Qualifier (`.X`) and an Extension (`_X`) are roles of their own and follow the Qualifier and Extension rows and columns, not those of a Property; `N` and its value-bearing forms are the Node role and follow the Node row (rule 5).

    (a) *(Removed in v0.34.0: Node elements are their own role, rule 5.)*

    (b) **REL does not admit Templates.** Although REL admits Record, Property, Set, Block, and VAL (§6.15), the Template (`DEF…`) forms of those roles are NOT admitted under REL. This is an explicit carve-out: vocabulary entities (REL declarations, Template declarations) do not nest within REL declarations, even when Template transparency would otherwise permit it. The same principle excludes nested `REL` children (already absent from the matrix REL row). The carve-out is principled rather than mechanical: a nested vocabulary declaration inside a REL would make a contextually false claim about what the REL is (§6.15).

    (c) **Template placement is not transparent.** The `DEF` construct's transparency covers a Template's *children* (validated by the base role's row), not its *placement*. `DEF…` elements are vocabulary declarations: they are admitted as children only of Package and Group (payload) and of a VAL, and at the document root (the Template column in §7.1). They are NOT admitted in other data-layer positions — a `DEFREC` may not sit inside an Object or Record the way a `REC` may — nor under REL (clause b). In a VAL a Template is a copy and declares nothing (§6.11 axiom 7). Declarations live at declaration positions; instances claim them by Id (`--type`, §8.5.2).

    VAL is not a modifier of a base role — it is its own role (§6.11) and is governed by its own row in the composition matrix.

10. **Transport non-nesting.** Packages MUST NOT contain other Packages. Groups MUST NOT contain Packages. Transport-layer roles form a controlled structure: a Package may contain Groups and data-layer items; a Group may contain other Groups and data-layer items.

11. **Transport non-persistence.** Package and Group elements are not persisted as such by storage layers. Their contents (Objects, HEADs, Templates, REL declarations) are extracted and stored individually; transport-layer metadata MAY be retained as provenance information but the transport wrapping is discarded. Note the layer distinction: a HEAD is data-layer and is retained as an aggregate on receipt, whereas the Package/Group wrapper around it is discarded. See §9 and §10.4.

12. **Refinement modifiers do not stack.** An element carries at most one refinement modifier (`.`, `_`, `N`) or the `DEF` construct. The following are NOT valid prefixes:
    - `.NSTR`, `.N` — Qualifier of a Node element
    - `_NSTR`, `_N` — Extension of a Node element
    - `NN`, `N.STR` — Node modifier on a modified base
    - `DEFN`, `DEFNSTR` — Template of a Node element (there is no Node Template, §6.12)
    - `_.STR` — Extension of a Qualifier
    - `DEFN.STR` — DEF-on-modifier-on-modifier

    A modifier behind a `%` is part of the REF's target and does not count: `%_INT` and `_%_INT` are valid. Of the modifiers, only `_` takes a REF prefix (§6.10); `.%KIND`, `N%KIND` and `DEF%KIND` are NOT valid prefixes.

    The pattern for a role-prefix is `[@?][refinement-modifier?][base]` (§5). At most one of `.`, `_`, `N`, `DEF` may appear in the prefix-position-element slot; the slot is filled by at most one of these.

    Where multi-valued semantics on a template-defined value are needed, the structure is expressed through normal nesting:

    ```
    <REC* tagSets
        <REC group1
            <STR* tags
                <STR : "red">
                <STR : "blue">
            >
        >
        <REC group2
            <STR* tags
                <STR : "green">
            >
        >
    >
    ```

    This restriction keeps the prefix vocabulary closed and bounded. The combinations expressible through nested structure are sufficient for all use cases the specification anticipates.

13. **Set is a suffix, applied last.** The `*` Set marker follows the prefix of the Set's members. It composes with the value primitives, Record and VAL (`STR*`, `REC*`, `VAL*`), with the Qualifier and Extension forms of the primitives (`.STR*`, `_INT*`), with an Extension that carries a REF (`_%DEFOBJ*`, `_%[STR*]*`), with the @-Edge family (`@OBJ*`, `@REL*`, `@HEAD*`, rule 14a), and with every REF prefix (`%OBJ*`, `%.STR*`, `%DEFOBJ*`, `%@OBJ*`, `%N*`, `%[STR*]*`). It does not compose with Object or HEAD (a data element does not nest them, rules 2 and 2a; §5.3.1), REL (a declaration, not collected as a Set), Block (a Block's parent holds its Blocks side by side, each told from the others by its label, §6.5), Annotation, Package or Group, with the Node family (`N*`, `NSTR*`: Node siblings may already share a `Name`, §4.4.4), with `DEF` (Templates are root-level declarations, not collected as a Set), or with itself (`STR**`; a list of lists is a `VAL*`, §6.13.4). A VAL creates no exception: several recorded Objects, HEADs or Blocks are a `VAL*`, one to each VAL (§6.11). A REF to a Set is written in brackets, `%[KIND*]`, and is valid only where the Set prefix `KIND*` is; brackets do not nest (§5.5).

14. **@-Edge family is closed at three members.** The `@` sigil produces the @-Edge family (§6.4), restricted to three members by axiom E5: `@OBJ` (target is an Object), `@REL` (target is a REL declaration), and `@HEAD` (target is a HEAD, §6.17). The sigil does not compose with any other base or modifier-base to produce additional edge prefixes; `@REC`, `@BLK`, `@.STR`, `@DEFOBJ`, `@VAL`, `@N`, `@NSTR`, and so on are NOT @-edges. To point at any of those roles, use a REF (`%REC`, `%BLK`, `%.STR`, `%DEFOBJ`, `%VAL`, `%N`, §6.16).

14a. **Sets of @-edges.** `@OBJ*`, `@REL*` and `@HEAD*` are Sets whose members are @-edges. Each member is a single graph statement (§6.4 axiom E2′) whose subject is the Set (§6.4 axiom E7, §6.13.3). Edges whose subject is the parent are written as siblings (`<@OBJ #knows : @bob> <@OBJ #knows : @carol>`).

15. **Sigil composition prohibitions.** The following compositions are malformed:
    - `@@KIND` — no @-edge whose target is itself an @-edge. To reify a specific @-edge, use a `%@OBJ`, `%@REL` or `%@HEAD` REF with the edge's key (§6.16 R5).
    - `%%KIND` — no REF whose target is itself a REF (§6.16 axiom R6). A REF is not a reference target; to point at what a REF points at, address the target directly.
    - `%_%KIND` — no REF whose target is an Extension that carries a REF, on the same ground.
    - `@%KIND` — no @-edge whose target is a REF. @-edges target independent graph-entities (§6.4 axiom E5); a REF is a field of its parent, not a graph-entity.
    - `%REM` — no REF whose target is an Annotation (§5.3.3).

16. **A REF composes by the role it wraps.** A `%KIND` admits the children that KIND's row admits, and a `%[KIND*]` those of a `KIND*`; a `%DEF…` follows its base role (rule 9). The children are outside claims about the target (§6.16 R3). Two limits apply:

    (a) *No root-level element.* A REF admits no Object, HEAD, Template, REL, Package or Group, whatever the row says. Rule 2 already refuses the Object: a REF is not one of the roles that may contain one. So a `%HEAD` admits the HEAD's slots and no Body, a `%PKG` or `%GRP` admits metadata and no payload, and a `%VAL` admits an occupant only of the other roles.

    (b) *Nothing is required.* A rule that a role must hold something, such as a VAL its one occupant, is met by the target. A `%VAL` holds one occupant or none, never two.

    A REF's Resource is a target literal (§4.2.6), and it carries a `Name` or a `#predicate` (§7.3). A `%KIND*` is not a REF but a Set, and follows the Set row. A `_%KIND` is not a REF but an Extension, and follows the Extension row.

### 7.3 Identifier Rules

Per §3.2, the following roles MUST carry at least one identifier (`Name`, `Id`, or `Predicate`) when in named-attribute position:

- Object (`OBJ`/`O`, `DEFOBJ`)
- Record (`REC`/`R`, `DEFREC`) when not in Set member position
- Property (`STR`/`S`, `INT`/`I`, `FLOAT`/`F`, `BOOL`/`L`, `BYTE`/`B` and their Qualifier, Extension and Template variants) when not in Set member position
- Node element (`N`, `NSTR`/`NS`, `NINT`/`NI`, `NFLOAT`/`NF`, `NBOOL`/`NL`, `NBYTE`/`NB`) — always, and MUST carry a `Name` specifically (its kind, §6.12); an `Id` or `Predicate` alone does not satisfy this
- Template (any `DEF…`) — MUST carry an `Id` specifically (the resolution target for `--type`, §8.5.2); a Name alone does not satisfy this
- REL (`REL`) — MUST carry an `Id` specifically (the resolution target for `#predicate` and `@REL`, §6.15, §8.5.2); a Name alone does not satisfy this
- VAL (`VAL`/`V`) when not in Set member position and when used as a named slot
- REF (`%KIND`, `%[KIND*]`) when not in Set member position or a VAL's occupant — MUST carry a `Name` or a `Predicate`: it fills a field, and one of the two says which (§6.16 R2)
- Block (`BLK`) — Blocks always require an identifier; the identifier names the partition
- Group (`GRP`) — Groups always require an identifier; the identifier names the partition within a Package

Set members are exempt from the identifier requirement but MUST carry their prefix.

Package (`PKG`) carries an optional identifier. When present, the identifier is used for transport correlation (request/response matching, deduplication, audit) and is local to the transport context.

Other roles MAY carry identifiers but do not require them.

### 7.4 Resource Rules

Per §3.3, when a Resource is present, its value-kind MUST be consistent with the element's prefix family:

- String-family prefixes (`STR`/`S`, `.STR`/`.S`, `_STR`/`_S`, `NSTR`/`NS`) carry `string` resources.
- Int-family prefixes (`INT`/`I`, `.INT`/`.I`, `_INT`/`_I`, `NINT`/`NI`) carry `int` resources.
- Float-family prefixes (`FLOAT`/`F`, `.FLOAT`/`.F`, `_FLOAT`/`_F`, `NFLOAT`/`NF`) carry `float` resources.
- Bool-family prefixes (`BOOL`/`L`, `.BOOL`/`.L`, `_BOOL`/`_L`, `NBOOL`/`NL`) carry `bool` resources.
- Bytes-family prefixes (`BYTE`/`B`, `.BYTE`/`.B`, `_BYTE`/`_B`, `NBYTE`/`NB`) carry `bytes` resources.
- Set prefixes (`STR*`, `REC*`, `@OBJ*`, `%OBJ*`, and every other prefix ending in `*`) carry NO Resource of their own — a Set's content is its member children (§6.13). The members carry resources of the base family. For the same reason a Set's Type claim types its members, not the Set (§6.13.2).
- @-Edge prefixes (`@OBJ`, `@REL`, `@HEAD`) carry `target` resources whose role matches the prefix: `@OBJ` resolves to an Object; `@REL` resolves to a REL declaration; `@HEAD` resolves to a HEAD (see §6.4).
- REF prefixes (every `%KIND` and `%[KIND*]` form, §6.16) carry `target` resources. The Resource is a target literal (any of the five forms per §4.2.6) whose resolved-element role is declared by the wrapped prefix: `%OBJ` → Object; `%REC` → Record; `%DEFOBJ` → Template; `%@OBJ` → Object-edge; `%[STR*]` → Set of strings; and so on.
- An Extension that carries a REF (`_%KIND`, `_%[KIND*]`, §6.10) carries a `target` resource, on the terms of the `%KIND` it wraps.
- Annotation prefix (`REM`) carries `string` resources.

The Resource itself is optional on Resource-bearing roles; an element with no Resource represents a null value (instance context) or a slot declaration (Template context). See §3.3.3.

Object, Block, Record, the valueless Node element (`N`), Set, Template (all `DEF…`), Relation Declaration (`REL`), HEAD, Package, and Group elements do not carry Resources at the element level. Their content is conveyed through their children. A Template (`DEFSTR`, `DEFREC`, etc.) declares a contract for instances; it does not carry an instance value itself.

### 7.5 Validation

A conforming parser MUST reject any document containing:

- An element whose prefix is not in the closed vocabulary (§5.2).
- A child element whose role is not admitted by the parent role's row in §7.1, or, under a REF, by §7.2 rule 16.
- A required identifier that is missing (§7.3).
- A Resource whose value-kind does not match the prefix family (§7.4).
- A Node element without a `Name` (§7.3).
- An `N` carrying a Type claim (§6.12). (A scalar Node element whose claim resolves to a Template of the wrong base role is a Layer 2 failure, §8.2.2.)
- Two siblings that share a `Name` where §4.4.4 forbids it: any two named siblings, except two Node-element children of a Node element, Extensions and Annotations, Set members, a VAL's occupant, and Package or Group payload.
- A prefix composed against §5 and §7.2 rules 12 to 14, including `NREC`, `NR` and any other `N` on a non-primitive base, `N*`, `NSTR*` and the other Node Set forms, `NN`, `.N`, `_N`, `@N`, `DEFN`, `.%KIND` and `N%KIND`; and against rules 13 and 15, including `%_%KIND`, `%REM`, nested brackets, and brackets around anything but a valid Set prefix.
- A slot of a Template with neither a `Name` nor a `Predicate`, or two sibling slots without a `Name` that share prefix and `Predicate` (§8.2.1).
- A Set carrying a Resource (§7.4).
- A Set containing a member whose prefix does not match the Set's element type.
- A Set carrying a Type claim with a member that also carries one (§7.2 rule 6a).
- An Object appearing as a non-root child in a position other than the occupant of a VAL slot (§6.11), a HEAD's Body (§6.17), a Package payload, or a Group payload.
- A VAL with no occupant or more than one, or with a VAL, a Package or a Group as a child (§6.11 axioms 2 and 3).
- A HEAD with more than one entity-role child (§6.17). A HEAD with none is accepted.
- A Package containing another Package.
- A Group containing a Package.
- A Block at the document root or in any position other than as a child of an Object, another Block, a REL, a `DEFOBJ` or a `DEFREL`, of a REF that wraps one of these (§7.2 rule 16), or as the occupant of a VAL slot (§7.2 rule 3).
- A Block missing its required identifier.
- A Group missing its required identifier.

A conforming parser MUST accept any element with an identifier but no Resource section. Such elements are well-formed and represent null values (instance context) or slot declarations (Template context). A conforming parser MUST likewise accept an @-Edge element with no `#predicate` field: the empty predicate parses to null and denotes a relationship that exists but is undefined as to nature (§6.4.2).

The above are the *primitive axioms* of GDX validity — Layer 1 (§2.2). They are owned by GDX, evaluated at parse time, and absolute. Constraint validity beyond these axioms (numeric bounds, string patterns, regex matches, semantic types) is vocabulary-defined and evaluated externally; GDX hosts those constraints as Extension elements but does not interpret them. See §6.4.1 and §8 for the structural validation model (Layer 2 — Structural Conformance, covering both resolution and Template-instance alignment) and Constraint Extensions (Layer 3 — Constraint Conformance).

---

## 8. Schemas and Validation (Templates)

> **Status:** §8.1 through §8.5 are stable. §8.6 describes mechanisms that are committed in principle but require companion specifications for full normative treatment.

Schemas in GDX are themselves GDX documents. This section defines the schema mechanism in three layers, mirroring the conformance model of §2.2.

- **Template structure (§8.1, §8.3).** Templates are GDX elements with `DEF…` prefixes. They declare the structural shape an instance is expected to satisfy: which child slots exist, what role each carries, what Predicate each aligns to, what Type each claims. Templates are GDX-native: this specification defines their grammar, their composition rules, and how they are resolved.

- **Template-instance alignment (§8.2).** An instance carrying a Type claim asserts that its structure aligns to the claimed Template. Conformance is two steps: the `--type` token is first resolved to a Template by the Template's `Id` (§8.5.2), then the instance's children are aligned to that Template's slots by `Name`, and where no `Name` matches by prefix and `Predicate` (§8.2.1). The universal claim rule (§8.2.3) governs how Template-declared and instance-declared values reconcile on aligned slots; a Template may declare one supertype, whose slots then accept its instances (§8.2.5); materialization (§8.2.4) is the recommended persistence form. Both steps are part of Layer 2 — Structural Conformance (§2.2).

- **Constraint Extensions (§8.4).** Constraint vocabularies — XSD, JSON Schema, OWL profiles, bespoke domain vocabularies — are expressed as Extension elements on Template slots. The Extension carriers (`_STR`, `_INT`, `_%KIND`, etc.) are GDX-native. The constraint identifiers they carry (`xsd:minInclusive`, `json:pattern`, etc.) are vocabulary-defined and opaque to GDX. This is Layer 3 — Constraint Conformance (§2.2). Multiple constraint vocabularies MAY coexist on the same Template; each is interpreted independently by consumers that understand its identifiers.

This layered model is what makes GDX a structural schema with pluggable constraint vocabularies (§1.2). The structural surface — what Templates declare, how slots align, how Extensions attach — is fixed by this specification. The constraint surface is open: any vocabulary may define its own constraint identifiers and ride atop the GDX carrier mechanism without negotiating with GDX or with other vocabularies.

### 8.1 Templates

A Template is an element with a `DEF…` prefix. It declares an *interface* — a set of properties, records, edges, and constraints — that an instance element claims to satisfy via its `--type` field.

```
<DEFREC &com.acme.Address
    <STR street>
    <INT number>
    <STR country
        <_BOOL optional : true>
    >
>
```

A Template's children describe the *expected shape* of conforming instances. By default, every declared child is required. Optional fields are marked with the `_L optional` Extension (or other vocabulary-defined optionality markers).

Templates are themselves GDX elements. They use the same composition rules, the same identifier grammar, and the same syntactic conventions as data elements. The schema is data. Tools that read GDX read Templates the same way they read instances; tools that write GDX write Templates the same way they write instances. There is no separate schema language.

A Template MUST carry an `Id` — the Template's durable identity, and the token a `--type` claim resolves to (§8.5.2). The Id follows the same lexical rules as any other identifier (§4.4) and typically takes a namespace-qualified CURIE form (`gdx:Address`, `com.acme.Person`) for cross-vocabulary clarity and to encode publisher/namespace as a resolution hint. A Template MAY additionally carry a descriptive `Name`; the `Name` is a human-facing label and is never what `--type` resolves on.

### 8.2 Conformance via `--type`

An instance element claims a Template by writing the Template's `Id` in its `--type` field. The validator resolves the token (§8.5.2) to locate the Template, then checks that the instance's children satisfy the located Template's declared shape (§8.2.1). Resolution keys on the Template's Id; the subsequent slot alignment keys on `Name`, then on `Predicate`.

```
<REC address --com.acme.Address
    <STR street : "Main St">
    <INT number : 100>
>
```

The Type claim is a Layer 2 (structural) assertion (§2.2). Resolving the token and validating the instance against the Template are operations performed after parsing and representation validation. An instance may be representation-conforming (Layer 1) without being structurally conforming (Layer 2): the structure is well-formed, but the contents may not satisfy the claimed Template.

**Type identity is nominal, not structural.** An instance carrying `--com.acme.Customer` asserts that it is of type `com.acme.Customer` — the identity is the Template's Id, resolved as such (§8.5.2). Two Templates that happen to declare the same shape are nonetheless distinct types, because their Ids differ; an instance of one is not silently an instance of the other. It is one only where a Template declares the other as its supertype (§8.2.5). Nominal typing is exactly what Id-based resolution provides: identity travels as a durable token, independent of structural coincidence and independent of any descriptive Name either Template carries.

**Conformance is a separately observable relation.** An instance of type A MAY structurally conform to a Template B — its children align to B's slots, its values satisfy B's declared metadata — without B being its type. This cross-type conformance is observable and useful: validators can check an instance against multiple schemas, versioning tools can detect that the Template with Id `acme:swatch.v1` conforms to the one with Id `acme:swatch.v2`, migration tooling can identify candidate transformations between related types. But conformance does not redefine identity: the `--type` claim — resolved by Id — is what travels with the data. Consumers MUST NOT silently substitute one type for another even when their instances mutually conform; the original type claim is preserved and any cross-conformance is surfaced as a derived observation, not a rewrite. Accepting an instance of a declared subtype (§8.2.5) is not such a substitution: the relation is declared and checked, and the instance keeps its own type.

#### 8.2.1 Slot Alignment

Slot alignment is the second step of Template conformance: it applies *after* the `--type` token has been resolved to a Template by Id (§8.5.2). Resolution answers "which Template"; alignment answers "do this instance's children fill that Template's slots." The two steps use different keys — resolution keys on the Template's Id, alignment keys on `Name`, then on `Predicate`.

Alignment compares the children of one instance element with the slots of the Template element it aligns to. The rules below apply again at every level at which the Template declares slots: under a nested Record, a Block, an @-edge or a REF as under the Template itself. The children of a REF are aligned to the slots declared under the REF's slot, never to those of the target's Template (§6.16 R3). All comparisons are case-sensitive ordinal (§3.1).

1. **By `Name`.** An instance child whose `Name` is a slot's `Name` aligns to that slot.
2. **By `Predicate`.** An instance child that no slot matches by `Name`, because it carries none or carries another, and that carries a `Predicate`, MUST align to a slot with the same prefix and the same `Predicate`:
    - to the slot that has no `Name`, if there is one;
    - otherwise to the named slot, if exactly one qualifies, no child fills it by `Name`, and no other child qualifies for it.
3. **Otherwise** the child aligns to no slot and is an undeclared child (§8.5.1). An unnamed @-edge with no `Predicate` is always one.

Alignment by `Predicate` supports cross-vocabulary instances, whose local names differ from the Template's, and elements that carry no `Name`, as most @-edges do. It does not rename the child: a `Name` is not reconciled by the claim rule (§8.2.3) or materialized (§8.2.4).

**A named slot takes one child; an unnamed slot takes any number.** Sibling `Name`s are unique (§4.4.4), so at most one child fills a named slot. Sibling edges with one `Predicate` are ordinary, so every child that step 2 brings to an unnamed slot fills it, and each is checked against it. One is enough for the slot to be present. A limit on how many is a constraint (§8.4).

```
<DEFOBJ &x:person
    <STR #schema:givenName firstName>
    <@OBJ #x:knows
        <STR since>
    >
>

<OBJ &alice --x:person
    <STR #schema:givenName prenom : "Alice">
    <@OBJ #x:knows : @bob <STR since : "2019">>
    <@OBJ #x:knows : @carol <STR since : "2024">>
>
```

`prenom` fills `firstName` by its `Predicate`. Both edges fill the one unnamed slot.

**A slot must have a key.** Two rules hold among the children of any one element of a Template, the Template itself included. They compare siblings only, as the rule on sibling names does (§4.4.4), so the same unnamed slot may appear under two different parents. A Template that breaks either is malformed (§7.5):

- A slot MUST carry a `Name` or a `Predicate`. With neither, or with only an `Id`, nothing could align to it.
- Two slots without a `Name` MUST NOT share both prefix and `Predicate`. Nothing would tell them apart.

These children are not slots: they take no part in steps 1 to 3, and the two rules do not apply to them: Extensions, Sets of Extensions and Annotations, which are adjunct; the children of a Node element, which no Template aligns on (§6.12); Set members and a VAL's occupant, which are positional (§3.2); and the Body of a `DEFHEAD`, which is matched by its role (§6.17).

When an element is untyped, its `Name`s are free identifiers — they carry semantic weight on their own, because there is no Template to resolve them against. When an element claims a `--type`, resolution (by Id, §8.5.2) locates the Template, and the type then declares a set of expected slot names to which the instance's `Name`s bind. The `Name` still says which field of its parent the child is (§3.1.1); the type adds what that field means. The name must still be carried by the instance because alignment is an instance-to-template match: which filler claims which slot is irreducible instance information the type cannot supply. `Name` and `--type` therefore operate at different levels — `--type` resolves the Template by Id; `Name` aligns the instance's children to that Template's slots — and reinforce rather than duplicate.

**Set slots.** A Template declares a Set slot as it declares any slot, with the Set prefix and a Name (`<REC* fabrics>`). A Type claim on the slot names its members' Template, as it does on an instance Set (§6.13.2): `<REC* fabrics --x:fabric>` declares a slot whose members are `x:fabric` Records. The slot's claim reconciles with the instance Set's under the claim rule (§8.2.3) like any nested `--type`, and materialization writes it onto the instance Set, not onto its members, unless a member carries a claim of its own (§8.2.4). Each member of the instance Set is then aligned to the claimed Template. When the instance Set carries no claim and a member does, the slot's claim reconciles with each member instead: a member that claims the slot's Template or a subtype of it (§8.2.5) conforms, any other claim is a conflict, and a member with no claim takes the slot's. One Set can therefore hold several subtypes of the slot's type. A Set that carries a claim itself types all its members, and none of them may carry one (§7.2 rule 6a). Constraints on the number of members (`gdx:minItems` and similar, §6.13.1) are carried by the slot as before and are unaffected by its Type claim. An @-edge or REF Set slot (`<@OBJ* members>`, `<%OBJ* reviewers --acme:Person>`) is declared the same way, the first without a Type claim (§6.13.3); its `Predicate` reconciles with the instance Set's, never with a member's. So is a `<VAL* args>` slot (§6.13.4).

```
<DEFREC &x:roll
    <STR label>
    <REC* fabrics --x:fabric
        <_INT gdx:minItems : 1>
    >
>
```

The `Id` field plays no role in Template-instance alignment. Ids are an independent named-id mechanism (§4.4.5) used by every target literal (§4.2.6); they are not consulted during schema validation and are excluded from the universal claim rule (§8.2.3).

#### 8.2.2 Cross-Role and Transport Restrictions

A `--type` token MUST resolve to a Template whose base role matches the instance's role:

- An `STR`/`S` instance may claim `DEFSTR` only.
- An `INT`/`I` instance may claim `DEFINT` only.
- A `FLOAT`/`F` instance may claim `DEFFLOAT` only.
- A `BOOL`/`L` instance may claim `DEFBOOL` only.
- A `BYTE`/`B` instance may claim `DEFBYTE` only.
- A `REC`/`R` instance may claim `DEFREC` only.
- An `OBJ`/`O` instance may claim `DEFOBJ` only.
- A `REL` may claim `DEFREL` only (§6.15). An @-edge may not claim one, `@REL` included: a `DEFREL` describes the declaration of a predicate, not an edge.
- A `HEAD` may claim `DEFHEAD` only (§6.17).
- A Qualifier or an Extension claims the Property Template of its value-kind, by the Property row above: `.STR`/`.S` and `_STR`/`_S` may claim `DEFSTR` only, `.INT` and `_INT` `DEFINT` only, `.FLOAT` and `_FLOAT` `DEFFLOAT` only, `.BOOL` and `_BOOL` `DEFBOOL` only, `.BYTE` and `_BYTE` `DEFBYTE` only. The claim types the value: only the Template's value constraints and value default apply (§6.9, §6.10).
- A Template claims a Template with the same prefix, its supertype (§8.2.5): a `DEFOBJ` may claim a `DEFOBJ` only, a `DEFREC` a `DEFREC` only, and so on.
- A REF claims the Template of its **target** (§6.16 R7), by the row of the role it wraps: `%STR` may claim `DEFSTR` only, `%OBJ` `DEFOBJ` only, `%[REC*]` `DEFREC` only, and a `%DEF…` what its base role may. A REF to a role that claims nothing (`%N`, `%BLK`, `%VAL`, `%@OBJ`, `%PKG` and so on) may claim none. An Extension that carries a REF (`_%KIND`) claims as its `%KIND` does.
- A Set (`STR*`, `REC*`, and the other `*` forms) claims the Template of its **members** (§6.13.2), by the member's row above: a `STR*` may claim `DEFSTR` only, a `REC*` `DEFREC` only, and so on. There is no Set Template (`DEF…*` does not exist, §7.2 rule 13); the Set's claim is checked as each member's claim. A Set of REFs claims as its members do. A Set of @-edges or of VALs may claim none, because no Template has an @-edge or a VAL as its base role (§6.13.3, §6.13.4).
- A scalar Node element claims the Property Template of its value-kind, by the Property row above: `NSTR`/`NS` may claim `DEFSTR` only, `NINT`/`NI` `DEFINT` only, `NFLOAT`/`NF` `DEFFLOAT` only, `NBOOL`/`NL` `DEFBOOL` only, `NBYTE`/`NB` `DEFBYTE` only. The claim types the value, as a Property's does (§8.3): only the Template's value constraints and value default apply. Its child slots are neither checked against the element's children nor materialised onto it, and take no part in the claim rule (§8.2.3). An `N` carries no claim (§6.12).

Cross-role claims (e.g., a Record instance claiming an Object Template) are Layer 2 structural-conformance failures.

Transport-layer roles (Package, Group) are not subjects of Templates in the core specification. Their structure is defined entirely by §7 composition rules and §9 transport semantics. Vocabularies MAY define Templates for transport-construct validation purposes, but support for such Templates is a vocabulary concern, not a core requirement.

#### 8.2.3 The Universal Claim Rule

A Template MAY declare values for fields that the instance can also carry: the `Predicate` field, the `--type` field (in nested slots), and a default `Resource` value. When both the Template and the instance carry a value for the same field on the same aligned slot, the values are reconciled by a uniform rule that applies independently to each claim-bearing field.

| Template state | Instance state | Effective value | Disposition |
|---|---|---|---|
| silent | silent | none | No claim on this field for this slot. |
| silent | claimed | instance | The instance freely supplies a value; the Template imposes no constraint. |
| claimed | silent | Template | The Template's value is the effective value, implicitly carried by the instance. |
| claimed | claimed (matching) | confirmed | Both sides agree. The claim is affirmed. |
| claimed | claimed (a declared subtype; `Type` only) | instance | **Narrowed.** The instance conforms, and is checked against the Template it claims (§8.2.5). |
| claimed | claimed (differing otherwise) | — | **Conflict.** The instance is Layer 2 non-conforming. |

The rule applies independently to each field. An instance MAY satisfy the rule for `Predicate` (case 3 — Template-supplied) while freely supplying its own `Resource` value where the Template declares no default (case 2 — free instance claim), with both outcomes being valid.

**The `Id` field is excluded from the claim rule.** An Id is an addressing decision of the document it is written in, never a Template claim. A Template is an element like any other, so an Id on one of its slots is that slot's identity within the Template (declaration-scoped, §4.4.5): other definitions MAY refer to the slot by it, as a REF reaches any interior id (§6.16), and it stays stable when the slot's Name changes. It is not a claim on the slot's instances: it is not reconciled with an instance's Id, not materialized onto the instance (§8.2.4), and not consulted during schema validation (§8.2.1). The exclusion is structural, not stylistic: Ids are scope-unique (§4.4.5) while a Template is a reusable shape, so a slot's Id offered to every instance would stamp a scope-unique value onto each — two instances of the same Template within one Object scope, or the members of a typed Set, would carry colliding Ids, producing a malformed document from conforming inputs — and would take the instance's own Id, which is what its references bind to. Instances freely carry Ids of their own. Whether a Template may, through vocabulary-defined metadata, offer its slot's Id to an instance in particular situations (for example a slot that occurs once in each instance, so that references to the instance's element survive a rename of the field) is not defined by this specification.

**The `Type` field accepts a declared subtype.** Where a slot claims `acme:Person`, an instance that claims `acme:Employee` conforms if `acme:Employee` declares `acme:Person` as its supertype, directly or through others (§8.2.5). The instance's claim is the effective one and is never rewritten to the slot's. The reverse is a conflict: a slot that claims `acme:Employee` does not accept an `acme:Person`. The rule for the other fields is unchanged.

The differing-claims case (the conflict row) MUST be reported as a Layer 2 non-conformance. Implementations MUST NOT silently prefer one side over the other.

**Empty predicates under the claim rule.** An @-edge with an empty predicate (§6.4.2) is *silent* on the `Predicate` field: the relationship's existence is asserted by the role, but the field carries no claim about its nature. The standard matrix applies — when the aligned Template slot declares a predicate, the Template's name is the effective value (case 3), and materialization (§8.2.4) fills the field on the same edge (such an edge can only have aligned by its `Name`, §8.2.1): refinement of what was left open, never mutation of a prior claim. A Template MAY instead declare, through a vocabulary-defined constraint (§8.4), that undefined relationships are unacceptable for a slot or document class; an instance edge with an empty predicate is then Layer 3 non-conforming with respect to that vocabulary.

**Scope of "default."** Templates declaring a default `Resource` value declare the value as a fallback: when the instance is silent, the default applies; when the instance carries a value, the instance's value is the effective value. This is case 3 of the rule. A future revision MAY define a "fixed" claim scope, in which a Template's value is required (and a differing instance is a conflict) rather than a default; the distinction is one of claim scope, but the matrix above is unchanged.

#### 8.2.4 Materialization

Per §8.2.3 case 3, a Template-supplied value is an implicit claim of the instance. The value is logically present, but it is not visibly written in the instance's text. An instance read in isolation — without resolving the Template — does not show that claim.

This creates a real difference between the instance's logical content and its persisted form. A query "find all elements with Predicate `schema:givenName`" returns the instance only if the resolver has loaded the Template. Without the Template, the same data is invisible to the query. The instance's identity drifts depending on whether the schema is available.

**Materialization** is the build-time operation that resolves §8.2.3 case 3 in the persisted form: it writes the Template-supplied values into the instance as explicit fields. The materialized instance carries its full identity without needing the Template at read time.

```
# Template:
<DEFREC &com.acme.Customer
    <STR firstName #schema:givenName>
    <STR locale : "en-US">
>

# Authored instance (Template values are implicit; locale is present but null):
<REC alice --com.acme.Customer
    <STR firstName : "Alice">
    <STR locale>
>

# Materialized instance (Template values are explicit):
<REC alice --com.acme.Customer
    <STR firstName #schema:givenName : "Alice">    # Predicate materialized from Template
    <STR locale : "en-US">                          # default Resource materialized
>
```

Materialization applies to the claim-bearing fields named in §8.2.3: `Predicate`, `Resource` defaults, and nested `--type` claims. A nested `--type` on a Set slot materializes onto the instance Set only; its members take it as their effective type (§6.13.2) and are not given a claim of their own. The exception is an instance Set without a claim in which a member carries one (§8.2.1): the slot's claim then materializes onto each member that has none, and not onto the Set, which would be malformed (§7.2 rule 6a). A claim narrowed to a subtype (§8.2.3) is already written and stays as it is. It does NOT extrapolate beyond what the Template explicitly declares; missing slots are not added — including slots for which the Template declares a default Resource — and Constraint Extensions (§8.4) are not copied from Template to instance (constraints are vocabulary-defined and remain Template-scoped). The absent-slot rule is deliberate: the instance is the reality, and a slot's absence may itself be meaningful (the slot may have been deliberately removed); materialization refines what is present, it never resurrects what is not. A default Resource therefore materializes only into a *present-but-null* slot. Imparting Template defaults into a brand-new instance — filling in every defaulted slot at creation time — is an *instantiation* operation performed by authoring tooling, not part of materialization; once instantiated, the materialized representation is authoritative.

**Materialization is RECOMMENDED for persistence and exchange.** Documents that will be persisted, transmitted, archived, or signed SHOULD be materialized before they are written. This preserves the search and self-description properties of the data when the Template is not accessible at read time. Materialization is OPTIONAL for in-memory processing; tools MAY apply the §8.2.3 claim rule on-the-fly during processing without rewriting the document.

A materialized instance is semantically equivalent to its non-materialized form: per §8.2.3 case 4, every materialized field's value matches the Template's claim, producing affirmed conformance. A receiver of a materialized document MUST treat it as equivalent to the corresponding non-materialized document.

#### 8.2.5 Supertypes

A Type claim on a Template declares the Template's **supertype**. `<DEFOBJ &acme:Employee --acme:Person …>` says that every `acme:Employee` is an `acme:Person`: an instance of Employee is accepted wherever a Person is claimed.

```
<DEFOBJ &acme:Person
    <STR #schema:name name>
    <REC home --acme:Address>
>

<DEFOBJ &acme:Employee --acme:Person
    <STR #schema:name name>
    <REC home --acme:USAddress>
    <STR badge>
>

<DEFOBJ &acme:Invoice
    <%OBJ customer --acme:Person>
>
```

If Bob claims `acme:Employee`, an invoice's `customer` may be Bob. `acme:USAddress` is taken to declare `acme:Address` as its supertype.

**One supertype.** A Template declares at most one, because an element carries at most one Type claim. Supertypes chain: if Manager declares Employee and Employee declares Person, a Manager is a Person. Template B is a **subtype** of Template A when following the supertypes from B reaches A. A chain MUST NOT return to a Template already in it; every Template in such a cycle is Layer 2 non-conforming.

**Nothing is inherited.** The subtype writes out every slot it has, those it shares with its supertype included (§8.6). No slot, `Predicate`, default or Extension is copied from the supertype to the subtype or to the subtype's instances. An instance is checked against the Template it claims, and not again against the supertypes.

**The declaration is checked.** The supertype is resolved as any Type claim is (§8.5.2). The subtype's slots are then aligned to the supertype's by the rules that align an instance's children (§8.2.1), and at every level at which the supertype declares slots:

- Every slot of the supertype MUST be filled by a slot of the subtype with the same prefix. A slot without a `Name` does not fill a named one, since it takes any number of children and a named slot takes one.
- Where the supertype's slot carries a `Predicate`, the subtype's MUST carry the same one.
- Where the supertype's slot carries a Type claim, the subtype's MUST claim the same Template or a subtype of it. While a declaration is being checked it is taken to hold, so a type may refer to itself: Person may have a slot of type Person which Employee narrows to Employee.
- What is matched by position or by role and not by name, such as the occupant of a VAL or the Body of a `DEFHEAD`, is compared in the same way.

The subtype MAY do anything else: add slots, add a `Predicate` or a Type claim where the supertype's slot has none, and set, change or omit a default Resource, which is a fallback and not a requirement (§8.2.3).

**Extensions are not compared.** What they mean belongs to their vocabulary (§8.4). A validator that knows the vocabulary SHOULD report a subtype whose constraints accept what its supertype's refuse, including a slot that the supertype requires and the subtype marks optional. That is a Layer 3 finding about the subtype.

**When the check fails.** The subtype is Layer 2 non-conforming, and the report names the subtype and the slot at fault. A supertype that does not resolve is reported on the subtype as any unresolved claim is (§8.5.3). In both cases, and in a cycle, the declaration establishes nothing: the Template is still a type, but its instances are not accepted as instances of the supertype.

**An instance has one type.** Bob's type is `acme:Employee`, whichever slot Bob fills. A reader that is asked for the type answers with that claim; a reader that is asked whether Bob is an `acme:Person` follows the supertypes.

**Decision: a Template's own `--type` declares one supertype, which is checked and gives the subtype nothing.** *Alternative considered:* unrelated Templates, as before v0.43.0. *Rejected because:* a slot could then accept one type and no variant of it, and a vocabulary cannot repair that: a vocabulary may refuse what the core accepts, but not accept what the core refuses. *Alternative considered:* inheriting the supertype's slots. *Rejected because:* of the failures described in §8.6. A checked declaration has the opposite effect, since a subtype that no longer fits is reported. *Alternative considered:* accepting any Template whose shape fits. *Rejected because:* type identity is nominal (§8.2), and two types with one shape need not mean the same thing. *Alternative considered:* several supertypes, by repeating `--type`. *Rejected because:* an element carries one Type claim, and a Template is an element like any other. Whether an instance also has the shape of an unrelated Template remains a separate observation (§8.2).

### 8.3 Property Templates and Semantic Types

Property Templates (`DEFSTR`, `DEFINT`, `DEFFLOAT`, `DEFBOOL`, `DEFBYTE`) declare semantic types or representation refinements on top of a base value-kind. A Property Template does not change the underlying value-kind; it carries vocabulary-defined constraint and interpretation rules that consumers process externally per §8.4.

A typical Property Template uses Extensions to express constraints:

```
<DEFSTR &gdx:email
    <_STR gdx:pattern : "^[^@]+@[^@]+$">
    <_INT gdx:maxLength : 254>
>

<STR contact : "alice@example.com" --gdx:email>
```

A scalar Node element claims a Property Template the same way (§8.2.2), which is how a value inside semi-structured content declares what it holds: `<NSTR code : "{\"a\": 1}" --gdx:json>`. So does a Qualifier (§6.9), `<.STR asOf : "2026-12-23" --gdx:date>`, or an Extension (§6.10).

The same pattern serves several common needs: width-bounded numerics (`<DEFINT &gdx:i8>` with min/max constraints), format-bounded strings (patterns, length limits), semantic interpretation (a `gdx:csv` Template signaling structured string content), and domain typing (a `gdx:uuid` Template constraining a string to UUID format). The constraint vocabulary on the Template determines what each Template means.

The interpretation rules are carried by Extensions on the Template. The Extension vocabulary is application-extensible; the GDX Common Vocabulary defines a base set (§8.6).

The specific identifiers used in examples (`gdx:email`, `gdx:i8`, `gdx:csv`, `gdx:uuid`, `gdx:date`, `gdx:currencyCode`) are illustrative. Whether these specific Templates exist, and what their constraints are, is a vocabulary concern, not a core specification concern. The patterns are general; their realization in any particular vocabulary is documented by that vocabulary.

### 8.4 Constraint Extensions

Constraint Extensions are one specific application of the broader Extension mechanism (§6.10): Extensions attached to Template slots that vocabulary-aware validators interpret as constraints on instances. Other applications of the Extension mechanism — provenance on Objects, presentation hints on Properties, predicate semantics on RELs (§6.15), and so on — share the same underlying shape (vocabulary-defined adjunct statements) but are interpreted by other consumers. This section covers the constraint use specifically; the general adjunct-Extension framing is in §6.10.

Extensions on Template properties carry vocabulary-defined constraints that instances may be evaluated against. The structural carriers — the closed set of Extension prefixes (`_STR`/`_S`, `_INT`/`_I`, `_FLOAT`/`_F`, `_BOOL`/`_L`, `_BYTE`/`_B`, and `_%KIND` for a REF) — are defined by this specification (§6.10). The *vocabulary* of constraint identifiers (such as `xsd:minInclusive`, `json:pattern`, `gdx:maxLength`, or any application-defined equivalents) is defined by external vocabularies, not by this core specification.

**GDX records but does not interpret.** Constraint identifiers are extension-layer content (§2.1): the core records them as well-formed elements but assigns no meaning. The parser validates that each Constraint Extension is structurally well-formed (correct carrier prefix, valid value-kind, attached at a position where Extensions are admitted per §7.1). It does not interpret the identifier itself. Implementations MUST NOT interpret constraint semantics at the core layer; meaning is supplied by the vocabulary that defines the identifier, evaluated by a consumer that understands that vocabulary.

**Decision: the core records constraints but never interprets them.** Constraint semantics live entirely in the extension layer; the core assigns no meaning even to constraints that look primitive. *Alternative considered:* having the core interpret a base set of common constraints itself — `min`, `max`, `pattern`, length bounds — so that simple validation needs no vocabulary. *Rejected because:* the moment the core holds a constraint opinion, it competes with the constraint vocabularies layered on top. A core `min` and an `xsd:minInclusive` could disagree, raising the unanswerable question of which wins, and that competition would break the parallel-vocabulary coexistence that §8.4.1 depends on. By keeping core validation at only the primitive axioms (Layer 1) and treating *all* constraints as extension-layer content (Layer 3), the core never competes with any vocabulary, and multiple vocabularies — XSD, JSON Schema, bespoke — coexist on the same Template, each interpreted by its own consumer. The discipline is what enables the pluralism; a convenience built-in constraint set would forfeit it.

This discipline is structural: by holding constraint semantics out of the core, GDX ensures that no constraint-semantic conflict can originate at the core layer. Constraint vocabularies (XSD, JSON Schema, OWL profiles, bespoke domain vocabularies) own their respective semantics independently and evolve without coordination with GDX or with each other.

The general form of a Constraint Extension on a Template slot is:

```
<DEFX &TemplateName
    <X slotName
        <_X constraintIdentifier : constraintValue>
    >
>
```

Where `_X` is one of the Extension carrier prefixes (`_STR`/`_S`, `_INT`/`_I`, `_FLOAT`/`_F`, `_BOOL`/`_L`, `_BYTE`/`_B`, `_%KIND`) and `constraintIdentifier` is drawn from a constraint vocabulary.

**A constraint may name other elements.** A `_%KIND` or a Set of them (§6.10) states a restriction in terms of Templates, Objects or shared values: which types a REF slot, an edge slot or a string slot accepts, or which Objects are permitted. A `--type` on a slot is checked by the core, names one Template and accepts its declared subtypes (§8.2.5); a constraint is checked by its vocabulary, may name several, and can stand on a slot that takes no claim, such as an @-edge. What the constraint means, including whether a subtype of a listed type also counts, is the vocabulary's to say.

#### 8.4.1 Parallel Constraint Vocabularies

Because constraint identifiers are opaque to GDX, multiple constraint vocabularies MAY coexist on the same Template. A single Template MAY carry equivalent or complementary constraints expressed in different vocabularies; each is evaluated independently by consumers that understand its identifiers.

A worked example showing XSD, JSON Schema, and a bespoke vendor vocabulary on the same Template:

```
<DEFSTR &UserHandle
    <_STR xsd:pattern : "^[a-z0-9_]+$">
    <_INT xsd:minLength : 3>
    <_INT xsd:maxLength : 32>

    <_STR json:pattern : "^[a-z0-9_]+$">
    <_INT json:minLength : 3>
    <_INT json:maxLength : 32>

    <_STR acme:semantic-class : "account-identifier">
>
```

Seven Constraint Extensions; three vocabularies. The core validates that all seven are well-formed Extension carriers attached to a Property Template. It assigns no meaning to `xsd:pattern`, `json:minLength`, or `acme:semantic-class`. Three classes of consumer process the Template:

- An **XSD-aware consumer** reads the `xsd:` identifiers and applies XSD validation semantics. It ignores the `json:` and `acme:` identifiers.
- A **JSON-Schema-aware consumer** reads the `json:` identifiers and applies JSON-Schema semantics. It ignores the others.
- An **`acme:`-vocabulary-aware consumer** reads `acme:semantic-class` to drive its domain-specific behavior.

None conflicts; all coexist; the core hosts all three without knowing what any of them mean. The Template is one document; the consumers each read their own slice of it.

**This pluralism is a direct consequence of GDX holding constraint semantics out of the core.** If core validation extended even to a primitive like `min` or `pattern`, the core would have its own constraint opinion competing with the extension-layer vocabularies, and parallel-vocabulary coexistence would break — a core `min` and an `xsd:minInclusive` might disagree, raising the question of which wins. By keeping core validation at only the primitive axioms (Layer 1, §2.2) and treating all constraints as extension-layer content (Layer 3), the core never competes with any vocabulary. The discipline is what enables the pluralism.

#### 8.4.2 Validator Behavior

A validator processing a Template applies the Constraint Extensions it recognizes and ignores those it does not:

- If the validator recognizes a constraint and the instance satisfies it, validation continues.
- If the validator recognizes a constraint and the instance fails it, the instance is reported as Layer 3 non-conforming with respect to that vocabulary.
- If the validator does not recognize a constraint identifier, the validator MAY emit a warning (to indicate that a constraint was present but not checked) and MUST NOT fail validation on the unrecognized identifier alone.
- If the validator recognizes a constraint but needs a target of it (`_%KIND`) that does not resolve, it reports the constraint as **unevaluated**, neither satisfied nor violated.

This permissive behavior on unrecognized identifiers allows vocabularies to evolve without breaking implementations that have not been updated, and allows multiple vocabularies to coexist as described above. An implementation that supports vocabulary version N reads documents using vocabulary version N+1 successfully, treating unknown identifiers as advisory. An implementation that supports only XSD reads a document carrying both XSD and JSON-Schema constraints successfully, applying XSD semantics and warning (or silently ignoring, per the implementation's mode — §8.5.1) on the JSON-Schema portion.

An implementation MAY claim conformance to one or more constraint vocabularies. A vocabulary-conforming implementation honors that vocabulary's defined constraints according to the vocabulary's specification. The core specification does not require any particular constraint vocabulary to be supported; implementations choose which vocabularies they speak.

### 8.5 Conformance Modes, Type Resolution, and Error Reporting

#### 8.5.1 Conformance Modes

Validators MAY operate in **strict** mode or **lenient** mode:

- **Strict mode** (default): Every declared Template child MUST be present and conforming on the instance. Undeclared children on the instance are an error. Unrecognized extensions produce warnings.
- **Lenient mode**: Missing optional fields produce warnings. Undeclared children on the instance are accepted. Unrecognized extensions are silently ignored.

Implementations declare their default mode and provide configuration to override it.

#### 8.5.2 Type Resolution

A `--type` token is resolved to a Template by matching it against Template **Ids**, walking a defined sequence of resolution scopes. Resolution keys on the Template's `Id`, never on its descriptive `Name`: a Template's Name may change over its lifetime (relabeling, localization) without breaking the claims that name it, exactly as an Object's Name may; the Id is the stable resolution target. The default resolution order is normative:

1. **Local document.** Templates declared within the same document as the claim are checked first. A `--gdx:Person` claim is satisfied by a `<DEFREC &gdx:Person>` declaration in the same document if one exists — matching the token against the Template's Id.
2. **Loaded vocabularies.** Templates from explicitly-loaded vocabularies are checked next, in the order the vocabularies were loaded. CURIE prefixes (`gdx:`, `vocab:`) expand to their declared IRI bases via the resolver's vocabulary mapping table.
3. **Globally-resolvable IRIs.** Templates whose Id is a full IRI (e.g., `--https://acme.com/vocab/Person`) MAY be resolved by a network-aware resolver if the implementation supports it. Implementations are not required to perform network resolution.
4. **Resolution failure.** If no scope yields a Template whose Id matches, the claim is unresolved.

A Template in the content of a VAL (§6.11 axiom 7) is a copy, not a declaration, and is not matched in any scope. The same holds for a REL there and a `#predicate` token (§6.15).

Implementations MUST follow this order by default. Implementations MAY provide configuration to alter the order — for example, to disable network resolution, to prepend an in-memory registry, or to invert the local/vocabulary precedence — but the spec-defined default applies when no explicit configuration is provided.

The default order (local first, then declared vocabularies, then global) reflects the principle that closer scopes are more specific and authoritative. A Template defined within a document is always intended for that document; vocabulary-defined Templates are shared definitions; globally-addressable Templates are the most general fallback.

A Template's own `--type` token, its supertype (§8.2.5), is resolved in the same way. A resolver that follows supertypes MUST detect a cycle.

Resolvers SHOULD cache resolved Templates to avoid repeated lookups. Cache invalidation is implementation-defined; resolvers MAY treat resolved Templates as stable for the lifetime of a process or until an explicit reload.

**Why Id, not Name.** The `--type` token resolves on the Template's durable Id rather than its descriptive Name because a Type claim, like every link, points at an identity — the same reasoning that makes an @-edge resolve to an Object's Id (§6.4.1). Anchoring resolution to Name would put the one mechanism that most requires stability on top of the one field the model defines as non-durable (§3.1, §4.4.2). It would also force an asymmetry under versioning: a published Template evolving `acme:swatch.v2` → `acme:swatch.v3` mints a new identity, and if identity and descriptive label were the same field, the "don't rename referenced identities" discipline and the "version by minting a new identifier" discipline would collide on one token. Splitting them dissolves the collision — the Id carries versioned identity, the Name carries whatever human label the author wants, and the two evolve on their own schedules. This mirrors established practice: RDF/OWL resolve on IRI while `rdfs:label` floats; Protocol Buffers bind the wire contract to field numbers while field names change freely; capability and content-addressed systems bind to identity tokens, never mutable labels.

#### 8.5.3 Resolution Failure Behavior

When a `--type` token cannot be resolved:

- The element carrying the claim is reported as structurally non-conforming (Layer 2).
- The error MUST identify the unresolved Type claim and the element that carries it.
- Validation of the rest of the document continues; resolution failures do not halt validation.

A resolution failure is distinct from a Template-mismatch error. The former means "the `--type` token matches no known Template Id"; the latter means "the token resolves to a Template, but the instance does not align to it." Implementations should distinguish these in error reports. A supertype that a Template does not satisfy (§8.2.5) is a mismatch of the second kind, reported on the Template that declares it.

In the content of a VAL (§6.11 axiom 7) an unresolved claim is not a non-conformance: the element's conformance to that Template is reported as **unevaluated**. A claim there that does resolve is checked as anywhere else, and a mismatch is an error.

#### 8.5.4 Error Accumulation

Validators SHOULD accumulate validation errors and report them as a set, rather than failing at the first error encountered. A single validation pass over a document SHOULD produce a complete list of all conformance violations the validator can detect.

This recommendation exists because fail-fast validation forces users to fix one error, re-run, fix the next, re-run, etc. — a workflow that wastes time on documents with multiple independent issues. Accumulating errors lets users address all issues in one round.

Implementations MAY provide a fail-fast mode for use cases where early termination is preferred (e.g., performance-critical pipelines validating known-good data). When both modes are supported, accumulating mode SHOULD be the default.

Error reports SHOULD include:

- The element where the violation occurred (path or location)
- The nature of the violation (resolution failure, constraint failure, etc.)
- A reference to the relevant Template constraint when applicable
- A severity indicator (error, warning, info)

The format of error reports is implementation-defined; the recommendation is for completeness and clarity, not for a specific schema.

### 8.6 Templates Are Flat; Companion Vocabulary

GDX Templates are flat shape declarations. A Template's effective contract is exactly what the Template declares; Templates do not inherit fields or constraints from other Templates, a declared supertype (§8.2.5) included. Shared structure across Templates is achieved through application convention, vocabulary versioning, or tooling — not through a Template-level inheritance mechanism.

This decision is deliberate. Inheritance in distributed-vocabulary environments — where Templates from different vocabularies may reference each other across publication boundaries, without compile-time checking to catch breaks — creates failure modes (silent constraint propagation, transitive dependency brittleness, schema-evolution surprises) that outweigh the authoring conveniences inheritance provides. Applications needing shared structure across Templates should publish Templates as flat declarations, possibly generated by tooling from a common source.

Declaring a supertype does not reintroduce these failures. It says that one type may stand where another is expected, and copies nothing. If the supertype changes, the subtype does not change with it: the declaration is checked again, and a subtype that no longer fits is reported.

A Template is related to other Templates in two ways. Its own Type claim says what it *is* (§8.2.5). The Type claims on its child elements say what it *contains*. A Customer Template that has an `address` Record whose shape conforms to an Address Template uses `<REC address --Address>` — a structural claim at the field level, not at the Template level. This composition pattern at the field level provides the shared-shape benefit without the propagation problems that Template-level inheritance would introduce.

**The GDX Common Vocabulary.** The GDX Common Vocabulary is a companion specification, separately versioned from this core specification. It defines a base set of widely useful Templates and Constraint Extensions covering numeric width and representation refinements, common semantic types (identifiers, dates, durations, currency), cryptographic and hash types, constraint identifiers, and predicate refinement extensions for use on REL declarations.

The Common Vocabulary is one vocabulary among many. It ships with GDX as a convenience and as a reference vocabulary for the patterns described in this specification, but it has no privileged status at the core layer: per §8.4, constraint identifiers from `gdx:` are extension-layer content in exactly the same way that identifiers from `xsd:`, `json:`, or any application-defined vocabulary are. A document using `xsd:minInclusive` is no less GDX-conformant than a document using `gdx:min`; consumers select which vocabularies they speak.

The Common Vocabulary is versioned independently of the core specification. Vocabulary additions and refinements may occur without revising the core; structural changes to GDX require core revision. Conforming implementations SHOULD support the Common Vocabulary in addition to the core; an implementation that supports only the core is conforming but limited, since common types and constraints will require explicit declaration in every document that uses them.

---

## 9. Transport Semantics

Package (§6.7) and Group (§6.8) are the two roles reserved for transport: they wrap and partition data items during exchange between systems. This section defines how transport-layer wrappers behave operationally — how to populate them with metadata and payload, how receivers unpack them, and what survives serialization. Definitions of the prefix tokens, composition rules, and required identifiers live in §6.7 and §6.8.

### 9.1 Package Patterns

A Package carries Objects, HEADs, Templates, and REL declarations as payload, alongside Properties, Records, Sets, and Annotations as transport metadata. The identifier (when present) is used for transport correlation: request/response matching, deduplication, audit.

A Package with transport metadata and payload:

```
<PKG customer-import-2026-04-29
    <STR source : "crm-v3">
    <STR contentType : "customer-batch">
    <INT count : 2>
    <REM : "Daily customer sync">
    
    <OBJ Alice ...>
    <OBJ Bob ...>
>
```

A Package whose Objects each travel with header metadata of their own. Each one is wrapped in a HEAD (§6.17), and the Package holds as many HEADs as it needs, side by side, as it holds Objects:

```
<PKG customer-sync-2026-12-23
    <STR source : "crm-v3">

    <HEAD &acme:customers/alice
        <INT revision : 3>
        <STR status : "approved">
        <OBJ customer <STR name : "Alice">>
    >
    <HEAD &acme:customers/bob
        <INT revision : 1>
        <STR status : "draft">
        <OBJ customer <STR name : "Bob">>
    >
>
```

The Package is discarded on receipt; each HEAD is stored with its slots and its Body. Objects and HEADs may be mixed in one Package. A Group names a subset of them (§9.2).

A vocabulary export Package carrying Templates and RELs:

```
<PKG color-vocab-v1
    <STR vocabName : "color-science">
    <STR version : "1.0.0">
    
    <DEFREC &ColorReading
        <FLOAT l>
        <FLOAT a>
        <FLOAT b>
    >
    
    <REL &color:measuredBy>
    <REL &color:hasReading>
>
```

### 9.2 Group Patterns

A Group identifier is local to its containing Package. Two different Packages may both contain a Group named `pantone`; these are independent. Groups are not globally addressable; their identifiers exist only within the transport scope of their Package.

Multiple color libraries in a single Package:

```
<PKG color-export-2026-04-29
    <STR source : "color-system-v3">
    
    <GRP pantone
        <STR libraryName : "Pantone Solid Coated">
        <STR version : "2023">
        <OBJ Pantone-485-C
            <FLOAT l : 47.2>
            <FLOAT a : 67.8>
            <FLOAT b : 54.1>
        >
        <OBJ Pantone-186-C ...>
    >
    
    <GRP ral
        <STR libraryName : "RAL Classic">
        <STR version : "2022">
        <OBJ RAL-3020 ...>
        <OBJ RAL-9010 ...>
    >
>
```

A choice-of-one transport pattern, where Package metadata signals the receiver to apply only one of the contained Groups:

```
<PKG config-update-2026-04-29
    <STR choose : "one">
    
    <GRP production-config
        <STR environment : "production">
        <OBJ Server-1 ...>
        <OBJ Server-2 ...>
    >
    
    <GRP staging-config
        <STR environment : "staging">
        <OBJ Server-1 ...>
        <OBJ Server-2 ...>
    >
>
```

### 9.3 Unpacking Behavior

A receiver processing a transport-layer wrapper:

1. Reads transport-level metadata (Package and Group identifiers, Properties, Records, Annotations) for any provenance or processing context.
2. Extracts the data-layer payload (Objects, HEADs, Templates, REL declarations) from the wrapper.
3. Stores or processes the extracted data items according to the receiver's data-layer rules.
4. Discards the transport wrapping; Package and Group elements are not part of what the receiver retains as data.

Receivers MAY log transport metadata as audit information and MAY use Group identifiers to correlate processing of contained items. Receivers MUST NOT treat transport identifiers as part of the data layer; the identifier `pantone` on a Group does not become part of the identity of any contained Object.

### 9.4 Round-Trip Considerations

Transport-layer wrappers do not survive a parse-store-serialize round-trip in their original form. A receiver that imports a Package and later exports the same data items will not necessarily produce a Package; the items might be exported bare or as a different Package with metadata reflecting the export rather than the original import.

Persistence layers MAY retain transport metadata as provenance attached to the imported data items (for example, as a Qualifier or Annotation noting the source Package's identifier and timestamp). Such retention is application-defined and is not part of the core specification's round-trip contract. The data items themselves (Objects, HEADs, Templates, REL declarations) round-trip per Appendix A regardless of the transport wrapper they arrived in.

---

## 10. Data Persistence

This section addresses how GDX data is stored and how stored data round-trips through serialization. It is informative: it originates no normative requirement of its own. The data model (§3), the canonical text form (§4), and the round-trip contract (Appendix A) are the normative sources; this section shows how those layer onto persistence and interchange, and defers to them for every conformance question.

### 10.1 Wire Formats

The Standard Form defined in §4 is the normative reference. Two additional wire formats are defined in companion specifications:

- **Compact Form** — a line-oriented form using indentation rather than brackets to convey structure, designed for human authoring and for environments where bracket noise is unwanted. Each element occupies one line; child elements are indented under their parents. The Compact Form preserves all fields of the Standard Form; only the structural delimiters differ.
- **Binary Form** — a binary encoding optimized for fast wire transfer, compact size, and efficient parsing. The Binary Form preserves the data model of §3 with no information loss; round-trip through the Binary Form produces a document equivalent to the original Standard Form input.

A wire format preserves a GDX document when it carries the data model of §3 intact and admits round-trip equivalence under Appendix A; the Compact and Binary Forms are defined against that bar in their companion specifications, which are the authoritative source for their grammars and encoding rules.

### 10.2 Database Persistence

GDX maps cleanly to relational storage with a row-to-element mapping. This is one of several persistence strategies; document stores, graph databases, and key-value stores can also serve as GDX backends.

A single table can store an arbitrary GDX document with the following column structure:

| Column         | Purpose                                                            |
|----------------|--------------------------------------------------------------------|
| `RowId`        | Unique identifier for this element row                             |
| `RootId`       | The RowId of the document's root element                           |
| `ParentId`     | The RowId of this element's parent (NULL for the root)             |
| `NextSiblingId`| The RowId of the next sibling, for ordered child traversal         |
| `Prefix`       | The element's prefix token                                         |
| `Id`          | The element's Id field (NULL if not present)                      |
| `Predicate`          | The element's Predicate field (NULL if not present)                      |
| `Name`           | The element's Name field (NULL if not present)                       |
| `ValueKind`    | The value-kind of the Resource (NULL if not present)               |
| `ResourceValue`| The Resource value, encoded per the value-kind                     |
| `Type`         | The element's Type claim (NULL if not present)                     |

The `Type` column holds the claim as written, so a member of a typed Set has NULL there and its parent Set's row holds the claim. The rows below a `VAL` row are that slot's content (§6.11 axiom 7): a lookup that starts outside it, and a query for the statements a document makes, pass over them. A query that selects on type selects on the *effective* type (§6.13.2): the row's own `Type`, or, for a Set member, its parent Set's. A store MAY index the effective type directly. A query for every instance of a type *or its subtypes* (§8.2.5) first collects the subtypes from the `Type` column of the Template rows; that column holds a Template's supertype, so a query for instances passes over Template rows. The `Type` of a REF row is about its target (§6.16 R7), so a query for elements of a type passes over REF rows.

**Finding what is said about an element.** The statements about Bob are in two groups of rows: those whose parent is Bob's row, and those whose parent is a REF row whose value is Bob. The first are Bob's own record; the second are outside claims (§6.16 R3), and a query reports them with their `RootId`, which says who makes them. The second group is one join on the value a REF row already holds. The query MUST select on the `%` prefix as well as the value: an @-edge to Bob holds the same target, and its children describe the relationship. So does a `_%OBJ` Extension, whose children are about the Extension.

A Block has no value to join on. The subject of a row under a Block is found by climbing `ParentId` past every Block (§6.5), so a store that holds Blocks MAY index the subject's `RowId` beside the parent's.

This single-schema approach allows GDX storage without per-document schema migration. Adding a new Object role, Property, or Template requires no schema changes — just additional rows.

Store-native columns beyond those above (a persistence identifier, a row version, delta-handling state) are the at-rest form of an element's metadata channel (§4.8): they annotate how the element is stored, not what it means, and they are the natural source and sink for the `{...}` block when the element is serialized out or parsed in. Because metadata is out-of-model, these columns are outside the round-trip contract (§A.2) — a backend MAY carry, add, or drop them without affecting model-conforming round-trip.

@-Edge and REF targets stored as `ResourceValue` strings can be resolved at query time by Id, never by `Name`: the `@Base` of a target literal is joined against the `Id` column of root elements, an `&Id` against the `Id` column of the rows inside the root it searches (§4.4.5), and a path is walked over `ParentId` and `Name` (`GDX-Path.md`). For systems where the target is known at write time, it can be denormalized to a `TargetRowId` column for direct lookup. The resolution strategy is implementation choice; both approaches are conforming. Per §6.4 axiom E2′, @-edges are owned by their source element and SHOULD be modeled with `ON DELETE CASCADE` on the source foreign key so that deleting a source removes its edges.

Other persistence strategies (document store, graph database, key-value store) follow analogous principles: preserve the data model, preserve element ordering, and preserve the round-trip contract (§10.4).

### 10.3 Data Interchange

GDX maps to and from common data interchange formats (JSON, YAML, XML, RDF). Each mapping has trade-offs: GDX features without direct equivalents in the target format (predicate alignment, native bytes, schema-as-data) require convention-based encoding or are lost in conversion. Implementations performing format conversion SHOULD document their conventions.

Side-by-side comparisons between GDX and other formats, along with discussion of mapping considerations, are in the Format Comparison companion specification.

### 10.4 Persistence Round-Trip

A persistence layer is *round-trip conforming* if a document parsed, stored, and serialized back produces a document equivalent to the original. The normative round-trip contract — what MUST be preserved, what MAY be normalized, and what MUST NOT be altered — is the serialization-conformance contract of Appendix A.2; a round-trip-conforming persistence layer is one that satisfies A.2 across the parse-store-serialize cycle. This section does not restate those requirements; Appendix A.2 is authoritative.

What persistence adds over plain serialization is only that the round-trip passes *through storage* rather than directly between two serializations. A relational backend (§10.2) satisfies A.2 by giving each preserved field (prefix, the identity fields, resource value-kind and value with its representation tag, Type claim, child order, and REM annotations) a faithful column or row representation, and by reconstructing the document in original child order on read. A document store satisfies it by storing and returning the serialized form unaltered. The mechanism differs by backend; the contract does not.

Transport-layer roles (Package, Group) are not subjects of the round-trip contract; see §9.4.

---

## 11. Open Issues

This section enumerates issues that the v1.0 specification SHOULD resolve before final publication. Each entry describes the issue and references the affected section.

### 11.1 Common Vocabulary Specification

**Section:** §8.6

The GDX Common Vocabulary is a companion specification, separately versioned. The current draft (v0.2) defines a Core / Standard / Extended level structure with approximately 70 normatively-defined identifiers across Core and Standard levels and a sketch of Extended-level content. Full population of Extended-level content, refinement based on implementer experience, and additional domain-specific vocabularies remain ongoing work.

### 11.2 Compact Form Grammar

**Section:** §10.1

The Compact Form is described conceptually and demonstrated by example in this specification. A companion grammar specification (v0.2) now defines the indentation rules, line-continuation handling, escape conventions, multi-line literals, and the precise mapping to Standard Form. 

### 11.3 Three-State Constraint Vocabulary

**Section:** §3.3.3

The introduction of distinct absent/null/present states implies three independent constraint dimensions for Templates: required-vs-optional (whether the Property may be absent), nullable-vs-non-nullable (whether a present Property may have no Resource), and value constraints (what values are permitted when a Resource is present). The Common Vocabulary v0.2 begins addressing this through `gdx:required`, `gdx:optional`, and value-constraint extensions; the full taxonomy and the relationship between optionality and nullability may benefit from further refinement based on implementer experience.

### 11.4 Path-Mode Target Resolution — Resolved

**Section:** §4.2.6, §6.16, §7.1

**Status:** Closed as of v0.11.0.

Path-mode target resolution is normatively specified by the companion GDX Path Expressions Specification (`GDX-Path.md`). All sub-items previously open under this issue are addressed:

- **The path expression grammar.** Specified in `GDX-Path.md` §3 and §3. Three segment kinds — `NameSegment`, `PredicateSegment`, `OrdinalSegment` — separated by `/`. Id-based addressing is provided through the `IdRef` and `RootIdRef` target-literal forms rather than as a path segment.
- **The resolution algorithm.** Specified in `GDX-Path.md` §5. Left-to-right segment traversal from a defined starting element, with per-segment match semantics and explicit handling of zero, one, and multi-match outcomes.
- **The composition matrix expansion.** Specified in `GDX-Path.md` §8.5 (changes required of this specification). `%REC`, `%BLK`, `%.STR`, `%_INT`, `%VAL`, value-Property targets, and other interior elements become resolvable when the resource is a `PathRef` or `RootPathRef`. Parent-context restrictions are unchanged; only target-addressability expands. (Under v0.13.0, these targets are addressed via the REF family `%KIND`; prior to v0.13.0 they were addressed via leaf-like `@KIND` references, now migrated.)
- **Modifier-stacking interaction.** The `%`-with-modifier-bases pattern (`%.STR`, `%_INT`) resolves through path-mode target literals.

The composed form `@Base$PathExpression` is the canonical mechanism for reaching by path inside another root: the `Base` resolves a root element by its Id (per §6.4.1), and the path portion traverses structurally from there. This form replaces the speculative path-style identifier convention (e.g., `@/people/alice`) used in earlier revisions; with the v0.11.0 narrowing of `NameStartChar` (§4.4.1), identifiers no longer begin with `/`.

### 11.5 A Target Base Through a Local Edge — Considered

**Section:** §4.2.6, §4.4.5, §6.4, §6.16

**Status:** Considered, not adopted. Recorded 2026-10-20 as a possible enhancement; no grammar or resolution rule is proposed yet.

**The problem.** A document whose references reach many elements inside a few other roots repeats each root's full Id in every target literal (`@{root id}&{id}`). A bare `IdRef` never leaves its document (§4.4.5), and no form lets a document declare a base once. In a document of many small records (a table whose cells each name a column defined in another document) the repeated root Id can be most of the document's size.

**The form considered.** A base that names a local @-edge by its Id: the target resolves to the element with the given Id inside the root that the edge targets. The sketch below is illustrative only; `{via &s}` is a placeholder, not a proposed production:

```gdx
<@OBJ &s #com.acme.vocab:structure : @com.acme:wb/_private:structure>
<%REC column : {via &s}&col-status>
```

What it would give:

- the root's Id is stored once per document, in the edge, and each reference carries only a short local Id;
- the dependency on the other root is declared once, as an edge, which is what a consumer tracing a document's dependencies already looks for;
- a change to the other root's Id (a reissue, a move) rewrites one edge rather than every reference.

What it would need:

- a grammar for the base, distinct from `RootIdRef` and `IdRef`;
- a resolution rule: one hop inside the current document to the edge, then the edge's target root, then the Id inside it; a missing edge, a non-edge element, or a role mismatch at either step is an unresolved target (Layer 2, Appendix A.1);
- its interaction with the payload-root stop inside a Package or Group (§4.4.5), and whether the edge must be a direct child of the document's root;
- a statement that the form is not an alias: the edge stores the full root Id, so storage policies that forbid stored aliases are unaffected.

**The alternative that needs no change.** An application can keep a local section of ordinary elements, each holding one cross-document target, and point at them with bare `IdRef`s (§6.16). The indirection is then application data, not syntax, and the long root Id appears once per local element instead of once per reference. The first known use case (a workbook's cells naming columns in a shared structure document) is evaluating that alternative first; this issue records the syntactic form in case the pattern proves general.

---

## Appendix A — Conformance

This appendix defines what it means for a serialization, a parser, and a document to be conforming to this specification. Conformance is layered: a document may be representation-conforming without being structurally conforming or constraint-conforming, and an implementation may support any subset of the three layers.

### A.1 Conformance Layers

This subsection is the authoritative normative statement of GDX's layered conformance model (introduced conceptually in §2.2). Conformance is layered into three rungs with three owners, numbered flatly — Layer 1, Layer 2, Layer 3 — rather than as Layer 1 alongside a lettered Layer 2a/2b pair: the sub-lettered form implied Layer 2a and Layer 2b were variants of one thing, when the owner split that actually matters falls between Layer 2 and Layer 3, not within a shared "Layer 2."

**Layer 1 — Representation Conformance** addresses how data is encoded. It covers the structural rules of §3 through §7: prefix vocabulary, identifier grammar, literal forms, composition rules, and resource value-kind matching. Owned by GDX. Decidable at parse time without external context.

**Layer 2 — Structural Conformance** addresses whether targets resolve and whether data aligns to declared shapes. It covers: @-Edge and REF target resolution (§6.4.1, §6.16) — including role-mismatch detection; `--type` and `#predicate` resolution to a Template or REL by that declaration's **Id** (§8.5.2); the check of a Template against its declared supertype (§8.2.5); and Template-based alignment (§8.1, §8.2, §8.3) — instance children align to Template slots by **Name**, and where no Name matches by prefix and `Predicate` (§8.2.1). Resolution (by Id) and alignment (by Name, then Predicate) are distinct steps: resolution answers "which Template," alignment answers "do the instance's children fill its slots." Owned by GDX. Decidable by any consumer that can resolve Templates and targets, without external vocabulary knowledge.

**Layer 3 — Constraint Conformance** addresses whether instance values satisfy the constraints expressed by a particular constraint vocabulary. Covers the Constraint Extensions of §8.4 (XSD, JSON Schema, the GDX Common Vocabulary, or any other). Owned by the constraint vocabulary, not by GDX. Decidable only by a consumer that understands the vocabulary's constraint identifiers. A document MAY be Layer 3-conforming with respect to one vocabulary and Layer 3-non-conforming with respect to another; the verdicts are independent and vocabulary-relative.

A document is **fully conforming** at Layer 1 + Layer 2 if it is representation-conforming and structurally conforming with respect to all Templates claimed via `--type` and all @-Edge/REF targets it carries. A target or Type claim in the content of a VAL that does not resolve does not count against it (§6.4.1, §8.5.3), nor does the target of a `_%KIND` Extension (§6.4.1). A document with no Type claims and no unresolved targets is fully conforming at Layer 1 + Layer 2 if it is representation-conforming. **Layer 3 conformance is always vocabulary-qualified**: a document is "Layer 3-conforming with respect to vocabulary V" when consumed by a V-aware consumer that finds no constraint violations. Claims of Layer 3 conformance MUST name the vocabulary against which the claim is made.

The layers are independent: a document may be Layer 1-conforming but Layer 2-non-conforming (well-formed but not satisfying its Template's structure, or carrying an unresolved target), and Layer 2-conforming but Layer 3-non-conforming for one vocabulary while Layer 3-conforming for another (same data; one vocabulary's constraints pass, another's fail). A conforming implementation MUST report and handle these verdicts distinctly; it MUST NOT collapse them into a single valid/invalid answer.

**Terminology note.** Prior to v0.26.0, this model was expressed as Layer 1 / Layer 2a / Layer 2b under a "Schema Conformance" umbrella spanning 2a and 2b. That form is retired; see Appendix B, v0.26.0, for the rationale. Detailed revision history entries prior to v0.26.0 use the earlier terms as written and are not retroactively edited.

### A.2 Serialization Conformance

A serialization is **representation-conforming** if and only if a round-trip through it preserves, for every element in the document:

1. The Prefix.
2. The presence and value of `Id`, `Predicate`, `Name`, and `Type` (string-equal, ordinal comparison). An @-edge's absent Predicate (§6.4.2) round-trips as absent — the field is not invented or defaulted. An empty identity field is absent (§3.1), and a serialization carries it as absent.
3. The Resource — including:
   - The null state (an element with no Resource value MUST round-trip as a null-state element).
   - The value-kind of the Resource (per §3.3).
   - The value of the Resource (per §3.3 and §4.2).
   - Any representation tag carried by the Resource (numeric width suffixes, bytes encoding prefixes).
4. The ordered list of children (recursively conforming).
5. Annotation (REM) elements in their original positions.

A serialization MAY normalize:

- Whitespace within and between elements (per §4.1.2).
- Hex digit case in bytes literals (canonical form is lowercase).
- Boolean literal forms (canonical form is `true`/`false`; serializers normalize `t`/`f` and uppercase variants to lowercase spelled-out form).
- Null Property forms (canonical form is the bare `<STR name>`; serializers normalize the empty-value form `<STR name : >` to the bare form).
- Indentation in Standard or Compact forms.
- The choice of Standard, Compact, or Binary form (so long as the chosen form is itself conforming).
- The metadata channel (§4.8). Metadata is out-of-model: a serialization MAY add, alter, or drop metadata blocks without affecting representation-conformance. A serialization that preserves metadata is not thereby *more* conforming, and one that drops it is not *less* conforming — the round-trip contract above ranges over model content only. (Preserving metadata is nonetheless RECOMMENDED where downstream carriage depends on it; §4.8.4.)

A serialization MUST NOT alter:

- Numeric representation suffixes. A value stored as `25i8` is retrieved as `25i8`, not as `25` or `25i64`.
- String content within quotes. Escape sequences are part of the literal and round-trip exactly.
- Element identity, order, or structure.
- The semantic distinction between null and present-with-value. The bare and empty-value forms of null are interchangeable; null and present-with-value are not.

### A.3 Parser Conformance

A parser is **representation-conforming** if it:

1. Accepts every document well-formed under §3 through §8.
2. Rejects every document that violates a MUST clause in §3 through §8 and §4.4.
3. Reports rejection as a *malformed document* error, distinct from structural or constraint validation errors.
4. Preserves all information required for representation-conforming round-trip serialization (§A.2).

A parser MAY additionally implement structural conformance (Layer 2), constraint conformance (Layer 3), or both. A parser that implements only representation conformance is conforming for the purposes of this specification; structural and constraint validation may be performed by a separate component or implementation.

### A.4 Document Conformance

A document is **representation-conforming** if a representation-conforming parser accepts it without error.

A document is **structurally conforming** (Layer 2) with respect to a set of Templates if, for every element carrying a Type claim resolvable to one of those Templates, the element's children align to the Template's declared slots (§8.1–§8.3), or, on a REF, the target meets the claim (§6.16 R7; for a `_%KIND` Extension this is not required, §6.4.1), or, on a Template, the Template satisfies its supertype (§8.2.5), and if every @-Edge and REF target it carries resolves (§6.4.1, §6.16), those in the content of a VAL and those of Extensions (`_%KIND`) excepted (§6.4.1). This claim is vocabulary-independent: it is decidable by any consumer that can resolve Templates and targets, without loading any constraint vocabulary.

A document MAY separately claim **constraint conformance** (Layer 3) with respect to one or more constraint vocabularies. A document is constraint-conforming with respect to vocabulary V if a V-aware consumer finds no violations of V's Constraint Extensions (§8.4) on the document. This claim is always vocabulary-qualified, per A.1: a bare "constraint-conforming" claim naming no vocabulary is not well-formed, since a document may be constraint-conforming for one vocabulary and non-conforming for another.

A document MAY claim conformance to one or more vocabularies (§8.6). A document is **vocabulary-conforming** to a vocabulary if its use of that vocabulary's identifiers (in `Predicate`, `Type`, and Extension positions) is consistent with the vocabulary's specification. This is distinct from constraint conformance: constraint conformance asks whether *values* satisfy the vocabulary's declared constraints; vocabulary conformance asks whether *identifiers* are used as the vocabulary intends. A document may use `xsd:` identifiers correctly (vocabulary-conforming) while still failing the constraints those identifiers declare (not constraint-conforming), and vice versa is not possible — a value cannot be evaluated against a constraint identifier that is itself misused — so vocabulary conformance is a precondition a V-aware consumer checks before it can render a constraint-conformance verdict.

The four conformance claims (representation, structural, constraint, vocabulary) are independent in the sense that none implies another, though constraint conformance for V presupposes vocabulary conformance for V as just described. A document may be representation-conforming without being structurally conforming, and either without being constraint-conforming or vocabulary-conforming for any given vocabulary.

A document containing transport-layer roles (Package, Group) is conforming under the same rules as any other document. Conforming receivers unpack transport wrappers per §9.3 before applying structural, constraint, or vocabulary validation to the contained data items. These claims apply to the data items extracted from transport wrappers, not to the wrappers themselves.

### A.5 Strict Canonical Form

For applications requiring byte-for-byte stability (content-addressable storage, signed payloads, cryptographic hashing), this specification defines a **strict canonical form**. A document in strict canonical form satisfies the following constraints in addition to all representation-conformance requirements:

1. A single ASCII space character separates adjacent fields within an element.
2. A single ASCII space character appears on each side of the `:` separator when a Resource is present.
3. No whitespace appears immediately after `<` or immediately before `>`.
4. Children of multi-line elements are indented with four ASCII space characters per nesting level.
5. Each child element appears on its own line.
6. No trailing whitespace appears on any line.
7. Lines are terminated by a single line-feed character (`\n`).
8. Hex digits in bytes literals appear in lowercase.
9. Boolean values appear as `true` or `false` (lowercase spelled-out form). The single-letter forms (`t`, `f`) and uppercase variants are NOT used in canonical output.
10. Null Properties appear in the bare form (`<STR name>`), not the empty-value form (`<STR name : >`). The empty-value form is accepted on input but normalized to the bare form on canonical output.
11. Field write order is exactly Prefix · Id · Predicate · Name · Resource · Type.
12. Prefixes appear in **canonical form** — three-letter (or longer where natural) names in uppercase: `STR`, `INT`, `BOOL`, `FLOAT`, `BYTE`, `REC`, `OBJ`, `GRP`, `STR*`, `INT*`, `.STR`, `_STR`, `VAL`, `N`, `NSTR`, `NINT`, `NBOOL`, `NFLOAT`, `NBYTE`, `DEFSTR`, `DEFINT`, `DEFBOOL`, `DEFFLOAT`, `DEFBYTE`, `DEFREC`, `DEFOBJ`, `DEFREL`, `REL`, `REM`, `PKG`, `BLK`, the @-Edge family (`@OBJ`, `@REL`, `@HEAD`), the REF family (every `%KIND` and `%[KIND*]` form, §5.3.3), the Extensions that carry a REF (`_%KIND`), the Sets of any of these (`@OBJ*`, `%OBJ*`, `_%OBJ*`), and `VAL*`. A prefix contains no whitespace, brackets included. The minified single-letter forms (`S`, `I`, `L`, `F`, `B`, `R`, `O`, `G`, `S*`, `.S`, `_S`, `V`, `NS`, etc.) are valid GDX but do not produce strict canonical bytes; conversion to canonical form is required before content addressing. The `E` minified slot is unassigned (formerly the minified form of `EDGE`, now removed in v0.12.0; see changelog entry 41).

Two strict-canonical-form documents that represent the same data model produce byte-identical serializations. This property allows the strict canonical form to serve as the input to content-addressing functions.

The strict canonical form is OPTIONAL. Implementations not requiring byte-stability may produce any representation-conforming serialization, including the minified form for transport efficiency.

**Minified form output.** Implementations MAY produce minified form output for transport-efficiency contexts. The minified form replaces canonical prefix names with their single-letter equivalents where they exist (`STR` → `S`, `STR*` → `S*`, `NSTR` → `NS`, etc.). Prefixes without minified equivalents (`REL`, `REM`, `PKG`, `BLK`, `DEFSTR`, `DEFREC`, etc.) are emitted unchanged. Minified output produces a different byte sequence than canonical output for the same data; content addresses computed against minified output are NOT comparable to addresses computed against canonical output.

### A.6 Implementation Claims

An implementation claiming conformance to this specification SHOULD declare:

- Which conformance layer(s) it implements (representation only, or representation and schema).
- Which wire format(s) it supports (Standard, Compact, Binary).
- Whether it produces strict canonical form output.
- Which vocabularies it supports, with version identifiers.

The specification does not define a formal conformance certification process. Claims are self-attested.

### A.7 Conformance Test Suite Outline

A conforming implementation SHOULD verify its behavior against a test suite covering the cases enumerated below. This appendix outlines the categories of tests; the actual test corpus is a separate deliverable maintained alongside the specification.

**Lexical and grammatical tests (Layer 1):**

- Valid documents at every prefix in §5 (one positive test per prefix).
- Identifier forms: local names, single letters, paths, CURIEs, GUIDs, IRIs (one positive test per form per applicable position).
- Literal forms: each value-kind including representation suffixes (`i8` through `u64`, `bigint`, `f32`/`f64`, the `d`/`d32`/`d64`/`d128` decimal family), boolean variants (`true`/`false`/`t`/`f` and case variants), bytes (`0x` and `0z` forms), null forms (bare and empty-value).
- Sigil tightness: positive tests for valid `&`, `#`, `--`, `@` usage; negative tests for whitespace violations.
- Empty predicates on edges: an @-Edge element with no `#predicate` accepted (positive); bare `#` rejected everywhere (negative); round-trip preserves the empty Predicate without inventing or defaulting a predicate (§6.4.2); Template-declared predicate fills the empty field under the claim rule and materialization (§8.2.3, §8.2.4).
- Whitespace handling: documents with various legal whitespace patterns; round-trip equivalence to canonical form.
- Comments: file-level `#` comments in Compact Form (positive); rejection of comment-position `#` in Standard Form (negative).

**Composition tests (Layer 1):**

- Each row of the §7.1 composition matrix represented as a positive test (parent role contains valid child role) and at least one negative test (parent role contains invalid child role).
- Top-level element restriction: positive tests for Object/HEAD/Template/REL/Package as document root; negative tests for other roles at document root.
- Set member rules: positive tests for homogeneous Set members; negative tests for heterogeneous members where applicable.
- Sets of @-edges and REFs: `@OBJ*`, `@REL*`, `@HEAD*`, `%OBJ*`, `%DEFOBJ*`, `%@OBJ*`, `%N*` and `%[STR*]*` with matching members and empty (positive); a `%STR*` or `@OBJ*` carrying a Resource, an `@OBJ` in a `REC*`, an `@REL` in an `@OBJ*`, and a member REF of another prefix (negative).
- Sets of VALs: a `VAL*` with occupants of different kinds, of one kind, holding Sets, and empty (positive); a `VAL*` carrying a Resource, a member that is not a VAL, a member VAL with no occupant or two, a VAL in any other Set, a `VAL*` with a Type claim (Layer 2), and `FLOAT**` (negative).
- VAL content: two VALs of one Object holding copies with the same Ids, the same Id inside a VAL and outside it, a `%VAL` reference to the slot, and a reference inside the content to an element of the content and to one of the host (positive); a reference from outside to an element of the content, by `&id`, `@root&id`, `$path` and `@root$path` (unresolved); two elements of one content sharing an Id (negative); an edge in the content absent from the document's enumerated statements; an @-edge, a REF and a Type claim in the content that do not resolve (conforming, the claim unevaluated), and the same three outside a VAL (Layer 2 errors); a claim in the content that resolves and is not satisfied (Layer 2 error).
- VAL occupants: an occupant of every role §6.11 axiom 3 admits, a `VAL*` whose members hold Blocks, a VAL that holds an Object with a VAL of its own, and a VAL's own Qualifier beside its occupant (positive); a VAL with no occupant, with only Qualifiers, Extensions or Annotations, or with two occupants; a VAL, a Package or a Group directly in a VAL; a Block without an identifier, a Node element without a `Name`, a Template or a REL without an Id in a VAL; a Block directly under a Record that a VAL holds; `OBJ*`, `HEAD*` and `BLK*` in a VAL (negative); a `--type` or `#predicate` token whose only match is in the content of a VAL (unresolved).
- Sets of Qualifiers and of Extensions: a `.STR*` under a Property, a Set, a Node element, a `%STR`, an Object, a REL and a VAL beside its occupant, a `_STR*` under each of these and under a Qualifier, an Extension, a HEAD, a Package and a Group, an `_INT` and a `_STR*` in a `_STR*`, and two sibling `_STR*` with one `Name` (positive); a `.STR*` under a Qualifier, an Extension, a HEAD, a Package or a Group, a `STR*` under a Property or a `%STR`, a VAL whose only child is a `.STR*`, two sibling `.STR*` with one `Name`, and a typed `.STR*` with a `.STR` child that carries a claim (negative).
- Extensions that carry a REF: `_%OBJ`, `_%DEFOBJ`, `_%_INT`, `_%@OBJ` and `_%[STR*]` under each role that admits an Extension, a Set of each, matching members and none, `%[_%OBJ*]`, and two sibling `_%DEFOBJ` with one `Name` (positive); `%_%OBJ`, `.%OBJ`, `N%OBJ`, `_%%OBJ`, `@_%OBJ`, `_@OBJ`, `_%REM`, a `_%REC` with a bare `@Base`, a `_%OBJ` with a string, a `_%DEFOBJ*` with a `%DEFOBJ` or a `_%DEFREC` in member position or with a Resource, and a Property under a `_%OBJ` (negative).
- HEAD Bodies: a HEAD with an Object, with a REL, with slots and no Body, and with no children at all (positive); a HEAD with two Objects, or with an Object and a REL (negative).
- Template slot keys, tested on the Template's own children and on those of a Record, a Block and an @-edge inside it: two unnamed slots with different Predicates, or with one Predicate and different prefixes, and the same unnamed slot under two different parents (positive); a slot with neither `Name` nor `Predicate`, one with only an `Id`, and two unnamed siblings with the same prefix and Predicate (negative).
- Qualifiers on a REL: a Qualifier of each value-kind and a Set of them under a REL and under a `DEFREL` (positive).
- REF children: each row of §7.1 under a REF that wraps its role, including a Property, a Record, an @-edge and a Block under a `%OBJ`, a Property under a `%@OBJ`, a member under a `%[STR*]`, an occupant under a `%VAL` and none, and a child that repeats a `Name` of the target (positive); a Property under a `%STR`, a Block under a `%REC`, an Object under a `%HEAD`, a `%PKG` or a `%VAL`, a Template under a `%PKG`, a member of another prefix under a `%[STR*]`, two occupants under a `%VAL`, and two children of one REF sharing a `Name` (negative).
- REF identifiers: a REF with a `Name`, with a `Predicate` and with both, and a REF with neither in a Set or as a VAL's occupant (positive); a REF with neither anywhere else (negative).
- Bracketed REFs: `%[STR*]`, `%[VAL*]`, `%[@OBJ*]` and `%[%STR*]` (positive); `%[STR]`, `%[OBJ*]`, `%[N*]`, `%[%[STR*]*]`, `@[OBJ*]`, `%REM`, whitespace inside the brackets, and `%[STR*]` with a bare `@Base` (negative).
- Typed Sets: a typed Set with untyped members and an untyped Set with members of different types (positive); a typed Set with a member carrying its own claim, matching or not (negative, §7.2 rule 6a).
- Node elements: positive tests for each child role the Node row admits (Node element, @-edge, REF, Qualifier, Extension, Annotation) under `N` and each scalar Node form, and for structured content below an @-edge inside a Node element; negative tests for a Property, Record, Set, Block or VAL directly under a Node element, a Node element without a `Name`, an `N` with a Type claim, `NREC`, `NR`, the Node Set forms, and `NN`, `.N`, `_N`, `@N`, `DEFN`.
- Sibling names: positive tests for Node-element children of a Node element sharing a `Name`, Set members sharing one, and Package payload sharing one; negative tests for two named children of a structured parent sharing one (two `N` children of an Object included) and for two named Qualifiers under a Node element sharing one.

**Resource and value tests (Layer 1):**

- Each value-kind with edge values: zero, negative numbers, max/min values per width, infinity, NaN, very long strings, empty strings, empty bytes.
- Target resolution within a single document: positive tests where targets exist; tests for unresolved targets (which produce Layer 2 errors per §6.4.1, not Layer 1).
- Round-trip preservation: a document parsed and serialized to canonical form, then re-parsed, produces an identical data model.

**Structural conformance tests (Layer 2):**

- Template alignment: instances whose Type claims resolve (by Template Id) and satisfy / fail the Template's declared slot structure (aligned by Name).
- Alignment by Predicate: an unnamed child filling a named slot and an unnamed one, a child with another `Name` filling a slot, several edges filling one unnamed slot with each one checked, and a child whose `Name` matches one slot and whose Predicate matches another aligning by `Name` (positive); a child whose Predicate matches but whose prefix does not, two children that qualify for one named slot, a child that qualifies for two named slots, and an unnamed edge with no Predicate (each an undeclared child).
- HEAD Templates: an empty HEAD fails a `DEFHEAD` that declares a Body in strict mode, and conforms to one that declares none; a Body aligns whatever its `Name`; a HEAD claiming a `DEFOBJ` fails (Layer 2).
- Resolution keys on Id: a `--type` token resolves against Template Ids, not Names — positive test (token matches a Template Id) and negative test (token matches only a Template's descriptive Name, which MUST NOT resolve). Same for `#predicate` against REL Ids.
- Rename stability: a Template/REL whose descriptive Name changes while its Id is held fixed continues to resolve; a claim does not break under a Name change.
- Template identity: a Template or REL with a Name and no `Id` is malformed (negative), and is not resolved by its Name.
- Slot Ids: a Template whose slots carry Ids is well formed (positive); two elements of one Template sharing an Id are malformed (negative); two Templates, two RELs or two HEADs in one Package each holding an interior element with the same Id are well formed (positive), while two payloads sharing a root id are malformed (negative); an instance whose aligned child carries a different Id, or none, conforms, and materialization does not copy a slot's Id onto the instance (positive).
- Resolution order: tests confirming the §8.5.2 default order is followed (local document first, then loaded vocabularies, then global IRI).
- Resolution failure: tests confirming unresolved Type claims produce Layer 2 errors per §8.5.3.
- Typed Sets: each member of a typed Set aligns to the claimed Template; a Set claiming a Template of the wrong role (a `REC*` claiming a `DEFSTR`) fails (§8.2.2); a Template Set slot's claim reconciles with the instance Set's; under an instance Set with no claim, members that claim the slot's Template or different subtypes of it conform, and one that claims an unrelated Template does not (§8.2.1); materialization of such a Set writes the slot's claim onto the members without one and not onto the Set (§8.2.4).
- Typed Qualifiers and Extensions: a `.STR` and a `_STR` claiming a `DEFSTR`, a `.STR*` whose claim types its members, and a Template slot `<.STR asOf --x:date>` whose claim reconciles with the instance's (positive); a `.STR` or `_STR` claiming a `DEFINT` or a `DEFREC` (Layer 2); a claimed Template's child slots neither checked against the element nor materialized onto it.
- Extension REFs on a Template: a `_%DEFOBJ` on the Template and on a slot, not required of an instance and not materialized onto one; an unresolved one, on a Template and on an instance (conforming); one whose target is of another type than it claims (conforming).
- Typed REFs: a REF and a REF slot whose claim matches the target's, a target typed by its Set, an untyped target that satisfies the Template, a typed `%OBJ*`, a `%DEFOBJ` whose target claims the Template, and a REF whose children do not fill the Template's slots (positive); a target that claims another Template, an untyped one that does not satisfy it, a `%STR` claiming a `DEFOBJ`, a `%VAL` or a `%@OBJ` with a claim (Layer 2, reported on the REF); the target's own effective type unchanged.
- Supertypes (§8.2.5): a slot, a REF, a Set of REFs and a typed Set slot that claim a type, each filled by a direct and by an indirect subtype; a subtype that adds a slot, narrows a slot's type, changes a default, or renames a slot that aligns by Predicate; a slot of the type itself narrowed to the subtype (positive). A slot of the subtype filled by the supertype; two Templates of one shape with no declaration between them; a REF to a Template of the right shape that declares no supertype; a subtype that lacks a slot of its supertype, changes a slot's prefix, drops or changes its Predicate, or widens or drops its Type claim; an unnamed slot for a named one; a `DEFOBJ` that claims a `DEFREC`; a cycle, and a Template that claims itself; an unresolved supertype (Layer 2). An instance of a subtype that omits a slot the subtype declares, reported once, against the subtype; materialization that writes nothing from the supertype and leaves the instance's claim as written.
- Typed RELs: a `REL` that claims a `DEFREL` and fills its slots, and an untyped `REL` (positive); a `REL` missing a declared child, a `REL` claiming a `DEFREC` or a `DEFOBJ`, an `OBJ` claiming a `DEFREL`, and an `@REL` or `@OBJ` edge claiming a `DEFREL` (Layer 2); an edge that uses the predicate, not checked against the `DEFREL`.
- Validator modes: strict and lenient mode behavior on the same input documents.
- Error accumulation: validator returns multiple errors from a single pass (per §8.5.4).
- @-Edge target resolution: tests confirming §6.4.1 behavior for resolved and unresolved `@OBJ`/`@REL`/`@HEAD` targets, including role-mismatch detection (an `@OBJ` resolving to a REL is unresolved).
- Outside claims: the children of a REF aligned to the slots declared under the REF's slot; the target's conformance to its own Template unchanged by them; a path into the target that does not find them; the children enumerated with the target as subject and the holding root as context (positive).
- Subjects: an edge under a Block, and under a Block in a Block, enumerated with the nearest holder that is not a Block as its subject; an edge in an `@OBJ*` under a Block with the Set as its subject.
- REF target resolution: tests confirming §6.16 behavior for resolved and unresolved REFs, including role-mismatch detection.

**Constraint conformance tests (Layer 3):**

- Constraint Extension well-formedness: correct carrier prefix, valid value-kind, attachment only where §7.1 admits Extensions (independent of any vocabulary understanding the identifier).
- Single-vocabulary satisfaction: instance values checked against one vocabulary's constraints (e.g., `xsd:minInclusive`, `json:pattern`) — positive (satisfies) and negative (violates) cases.
- Multi-vocabulary coexistence: a Template carrying Constraint Extensions from two or more vocabularies; a consumer aware of only one applies its semantics and ignores the others without error.
- Unrecognized-identifier tolerance: a validator encountering a constraint identifier from an unsupported vocabulary emits at most a warning and MUST NOT fail validation on that identifier alone (§8.4.2).
- Unresolved constraint targets: a recognized constraint whose needed `_%KIND` target does not resolve is reported as unevaluated (§8.4.2).
- Vocabulary-qualified reporting: tests confirming that constraint-conformance verdicts name the vocabulary against which they were evaluated (§A.1), and that pass/fail for one vocabulary does not imply a verdict for another.

**Canonical form tests:**

- Documents in non-canonical form serialize to byte-identical canonical form per Appendix A.5.
- Two structurally-equivalent documents produce the same canonical form.
- Boolean normalization (`t`/`f` and uppercase forms normalize to lowercase spelled-out).
- Hex-bytes case normalization (uppercase normalizes to lowercase).
- Null form normalization (empty-value form normalizes to bare form).

**Resilience and security tests:**

- Documents at the recommended depth limit (positive); documents exceeding it (rejected per §1 of the Security Considerations companion).
- Documents at the recommended element-count limit (positive); documents exceeding it (rejected).
- Numeric literals at maximum length (positive); numeric literals exceeding it (rejected per §1 of the Security Considerations companion).
- Cycles in @-Edge graphs: cycles are valid data; tests confirm parsers accept them and traversal-based operations terminate.

**Compact Form tests (when supported):**

- Equivalence: every Standard Form test document, converted to Compact Form, should parse to the same data model.
- Indentation: documents with various consistent indent units; rejection of mixed indents.
- Multi-line strings (`|` and `|<` forms).
- Round-trip: Compact → Standard → Compact (data-model preservation; comment loss is expected per Compact Form spec).

The test suite is exhaustive in concept and bounded in practice. Each category above expands to dozens of specific tests when fully populated. A conformance test suite covering these categories is a substantial deliverable; implementations may bootstrap from a subset and expand coverage over time. The intent is that an implementation passing the full suite has demonstrably correct behavior on the cases that matter for interoperability.

---

## Appendix B — Detailed Revision History

This appendix records the per-revision change descriptions accumulated during the pre-1.0 working-draft phase. The Revision History table at the top of this document gives the version + date summary; this appendix carries the prose detail. Once the specification reaches v1.0, this appendix will be archived and subsequent revisions will use a leaner change-log format.

### v0.43.0 — A Template may declare one supertype

**(117) A Type claim on a Template declares its supertype, and a declared subtype satisfies a claim (§3.1, §4.3, §6.14, §6.16 R7, §8 opening, §8.2, §8.2.2, §8.2.3, §8.2.5 new, §8.4, §8.5.2, §8.5.3, §8.6, §10.2, A.1, A.4, A.7).** §4.3 showed a Template with a `--type`, and nothing said what it meant. The claim rule compared types for equality alone, so a slot typed `acme:Person` refused an `acme:Employee`, and nothing an author could write changed that. The claim now names the Template's one supertype. A validator checks that the subtype has every slot of the supertype, and the claim rule and R7 then accept its instances. Templates stay flat: nothing is copied from the supertype. §8.2.5 records the alternatives.

*A REF to a Template.* R7 checks a target that claims no type by its shape. For a `%DEF…` that would accept a Template that never declared the supertype, whose instances a slot would then refuse. A REF to a Template therefore goes by declaration alone.

*Presence.* Which slots are optional is still said by an Extension (§8.1), so the core does not compare it between a subtype and its supertype.

*Migration:* a Template that carries a `--type` is now checked against the Template it names. Drop the claim if it was not meant as a supertype. A slot or a REF accepts more than before, never less, except that a `%DEF…` with a claim no longer accepts a Template by shape.

**(118) A Set slot accepts members of different subtypes (§8.2.1, §8.2.4, A.7).** Under a typed Set slot, a member's own claim was always non-conforming, because materialization wrote the slot's claim onto the Set and made the member's malformed (entry 82). With supertypes that would leave no way to write a list of mixed subtypes. When the instance Set carries no claim and a member does, the slot's claim now reconciles with each member, and materializes onto the members that have none. Rule 6a is unchanged: in the text, a Set and its members never both carry a claim.

*Migration:* none.

### v0.42.0 — An Extension may carry a REF; a REF may claim its target's type

**(114) `_` composes with every REF prefix: `_%KIND` (§3.1.1, §3.3.2, §4.2.6, §5, §5.2, §5.3.1, §5.3.3, §5.4, §5.5, §6.4.1, §6.10, §6.13.5, §6.15, §6.16, §7 opening, §7.1, §7.2 rules 12, 13, 15 and 16, §7.4, §7.5, §8.2, §8.2.2, §8.4, §8.4.2, §10.2, A.1, A.4, A.5, A.7).** Entry (39) limited Extensions to primitive values and sent every other adjunct statement to a REF or an @-edge. On a Template that does not work, because a REF or an @-edge there declares a slot (§8.2.1). So a Template could not refer to another type, and a slot could not list the types it accepts. An Extension may now carry a REF. It is an Extension in every other respect, and `_%KIND*` follows from the Set rules. The core gives no meaning to any such Extension. §6.10 records the alternatives. Entry (39)'s objection to `_OBJ` stands: an Object is not a value, but a target is.

*An unresolved target is not an error.* A reader may ignore any Extension, so its target does not decide whether a document is structurally conforming (§6.4.1).

*Left out:* a Qualifier that carries a REF (`.%KIND`). It can be added later without changing any document.

*Migration:* none. Every new prefix was malformed before.

**(115) `gdx:supersedes` on a Template is an Extension (§6.10, §6.16 R4, §7.1).** The example `<%DEFOBJ #gdx:supersedes : @CustomerV1>` in a Template declared a slot, which every instance had to fill. It is now `<_%DEFOBJ gdx:supersedes : @CustomerV1>`, and R4 has an example on an Object. A `%DEFOBJ` on a REL is not affected: a REL is not a Template, and the REF there is one of its fields.

*Migration:* in a Template, a REF or an @-edge that was meant to say something about the type becomes a `_%KIND`.

**(116) A Type claim on a REF types its target (§3.1, §3.1.1, §4.3, §6.4.1, §6.10, §6.13.3, §6.16 R7 new, §8.2.1, §8.2.2, §8.4, §10.2, A.4, A.7).** A REF could claim no type, because no Template has a REF as its base role. But a `%KIND` composes as a KIND (entry 110), and a KIND may have a type, so the claim has a natural reading: the type of what the REF points at. A REF slot can now state the one type it accepts, and the core checks it. Sets of REFs and `_%KIND` follow. An @-edge still takes no claim: its children describe the relationship, so a type on it would be the relationship's.

*Alternative considered:* applying the claimed Template to the REF's children. Rejected: they are statements about the target, not a copy of it, so a REF would have to repeat every required field.

*Migration:* none. A claim on a REF could not conform before.

### v0.41.0 — What edges, REFs and predicates state

The specification gave a `#predicate` a different reading in different places. §3.1 said that it names the relationship between an element and its parent, §6.15 that the element "represents" the predicate, and §6.16 R4 that on a REF it asserts nothing. The specification's own examples, such as `<%DEFOBJ #gdx:supersedes : @CustomerV1>`, need the first. These entries give one reading and fit the two link constructs to it.

**(109) A `#predicate` states `P(parent, value)` on every element (§3.1, new §3.1.1, §5.3.2, §5.3.3, §6.4 E4, §6.10, §6.13.3, §6.15, §6.16 R2 and R4, §8.2.1).** §3.1.1 lists what each field states and that the statements are independent. R4 is reversed and the proof by collapse goes: an edge and a REF may both state `P(parent, target)` and still differ, because an edge also records a relationship and a REF also fills a field.

*Alternative considered:* keeping R4, so that a predicate on a REF only labels the slot. Rejected: `livesIn` would hold of a parent when its value is the string "Iowa" and not when it is a REF to Iowa.

**(110) A REF's children are outside claims about its target (§5.3.3, §6.4 E7, §6.9, §6.10, §6.13.5, §6.16 lead, R2, R3, R6 and examples, §7 opening, §7.1, §7.2 rules 3 and 16, §7.5, §8.2.1, §10.2, A.7).** A REF admitted only Qualifiers, Extensions and Annotations, which described its binding. It now admits what its target's role admits, root-level elements excepted, and all its children are about the target. They belong to the REF, change nothing in the target and need no knowledge of it. R3 records the alternatives. The matrix loses its REF row, as Templates have none.

*Migration:* a Qualifier or an Extension on a REF that described the binding now reads as a claim about the target. Write the link as an @-edge and put it there, or put the REF in a Record beside it. A Qualifier under a REF whose target's role admits none (`%.STR`, `%_STR`, `%HEAD`, `%PKG`, `%GRP`) is now malformed.

**(111) A REF needs a `Name` or a `Predicate` (§3.2, §5.3.3, §6.16 R2, §7.3, A.7).** Outside a Set and a VAL, a REF with neither filled a field that nothing identified.

*Migration:* give such a REF a `Name` or a `Predicate`. No example in this specification or its companions lacks both.

**(112) A Block is not the subject of what it holds (§3.1.1, §6.4 E7, §6.5, §10.2, A.7).** §6.5 says that a Block is a label and not data, while E7 made it the subject of an edge inside it. The subject is now the nearest holder that is not a Block. The Block still holds the edge.

*Migration:* a Block whose label was meant to change what its edges say becomes a Record or a Set.

**(113) A guide to choosing between a REF and an @-edge (§6.16).** Plain-language guidance, with no rules. It replaces *Earning Its Keep*, whose three uses of a REF are in the examples.

### v0.40.0 — A HEAD may be empty; slots without a Name align by Predicate

**(105) A HEAD holds at most one Body (§5.2, §6.17, §7.1, §7.2 rule 2a, §7.5, A.7).** §6.17 required exactly one at every observable state, so an implementation that creates the aggregate before its content had no conforming form for it. A HEAD with no Body is now well-formed and states that the aggregate exists and no Body is present. The Body is still the only entity-role child, so finding it needs no new marker. A second one stays malformed, and §7.5, which never listed the case, now does. A `DEFHEAD` that declares a Body still requires one; one that declares none leaves the Body unconstrained.

*Alternative considered:* a placeholder Body, an Object with no children. Rejected: it asserts an entity that does not exist yet and fixes its role as Object before that is known.

*Migration:* none for documents. A consumer that reads a HEAD's Body must handle its absence.

**(106) A Template may stand in a VAL: §7.1 corrected.** The paragraph after the matrix left the VAL out of the Template column, against the matrix, rule 9(c) and the rest of §7.1. The lists of Templates by base role there and in the opening of §7 also gain `DEFHEAD`.

**(107) `@HEAD` named wherever the @-Edge family is listed (§3.2, §3.3, §4.2.6, §5.2, §5.3.2, §5.3.3, §6 opening, §6.4 E1, §6.4.2, §6.10, §6.15, §6.16, §7.1, §7.2 rules 15 and 16, §7.4, §8.2.2, A.7).** Several passages still listed two members, and the lists of reification REFs left out `%@HEAD`. §8.2.2 also gains the missing row: a HEAD may claim `DEFHEAD` only. §7.4 gains HEAD among the roles that carry no Resource.

**(108) Slots without a `Name` (§2.2, §4.4.4, §7.5, §8 opening, §8.2, §8.2.1, §8.2.3, A.1, A.7).** §8.2.1 aligned by `Name`, and let a child align by `Predicate` as a MAY. An unnamed slot, which §6.4 E1 shows, therefore had no certain way to be filled, and two conforming validators could disagree about one document. Alignment is now by `Name` first and then, as a MUST, by prefix and `Predicate`, for a child with another `Name` as for one with none. Any number of children may fill an unnamed slot; a named slot takes one. Where the `Predicate` leaves more than one answer among named slots, none is chosen.

A slot with neither `Name` nor `Predicate`, and two unnamed siblings that share prefix and `Predicate`, are malformed. Both are checked at each level among siblings alone, without resolving anything.

*Alternative considered:* one child to an unnamed slot. Rejected: two edges with one `Predicate` are ordinary siblings, and the second would have been an undeclared child.

*Migration:* a Template that breaks either rule gives the slot a `Name` or a `Predicate`. A Template that holds the same unnamed REF twice as metadata (two `<%DEFOBJ #gdx:supersedes …>`, for example) names them or uses a Set. A child that a validator left unaligned despite a matching `Predicate` now aligns, and is checked.

### v0.39.0 — Sets of Qualifiers and of Extensions stand where single ones do; a REL admits Qualifiers

**(103) A Set of Qualifiers follows the Qualifier column, and a Set of Extensions the Extension column (§3.2, §4.4.4, §5.3.1, §6.3, §6.9, §6.11 axiom 2, §6.12, §6.13, §6.13.5 new, §6.15, §6.16 R3, §7 opening, §7.1, §7.2 rules 5, 6, 9 and 16, A.7).** §6.11 axiom 3 says that Sets of Qualifiers and of Extensions describe the parent they stand under, as single ones do. §7 placed every Set by the Set column, so a `STR` that admits a `.STR` refused a `.STR*`, and a Package that refuses a `.STR` admitted a `.STR*`. This entry changes no cell of the matrix; the text that says which column a prefix follows now separates these two Sets from the others. The children of such a Set still follow the Set row.

| Parent | Set of Qualifiers | Set of Extensions |
|---|---|---|
| Property, Set, Node, REF | newly admitted | newly admitted |
| Qualifier, Extension, HEAD | refused, as before | newly admitted |
| Package, Group | no longer admitted | admitted, as before |
| Object, Record, Block, @-Edge, VAL, REL (entry 104) | admitted, as before | admitted, as before |

A Template follows its base role's row: the Property Templates gain both, and `DEFHEAD` gains Sets of Extensions.

*A child with the member prefix is a member.* Rule 6 admits both members and Qualifiers in a Set, and in a `.STR*` a `.STR` could be read as either. It is now always a member. The cost is that a single `_STR` cannot be said about a `_STR*`; an Extension of another value-kind or a nested `_STR*` can.

*Sibling Sets of Extensions may share a `Name`*, for the reason sibling Extensions may: nothing aligns to them by `Name`.

*Rule 9 no longer covers Qualifiers and Extensions.* It said, as the opening of §7 did, that the modifiers never change what may contain an element. Read literally, that placed a `.STR` as a Property and refused it under a `STR`. Both now say that Qualifiers and Extensions are roles with their own rows and columns, which is how the matrix has always treated them.

*Alternative considered:* removing `.STR*` and `_STR*`. Rejected: sibling Qualifiers cannot share a `Name`, so a Qualifier with several values under one name needs the Set.

*Migration:* a document with a Set of Qualifiers directly under a Package or a Group no longer conforms; the values can be a Set of Extensions or of Properties there. A `.X` in a `.X*`, or a `_X` in a `_X*`, that was meant to describe the Set is now read as a member of it.

**(104) A REL admits Qualifiers (§6.9, §6.13.5, §6.15, §7.1, A.7).** The REL row gains the Qualifier column, so a REL and a `DEFREL` hold every Qualifier that an Object or a Record holds: all five value-kinds, and Sets of them. The exclusion had two successive reasons, and neither holds. v0.13.0 said that a REL carries no Resource, so there is nothing to refine; but an Object, a Record and an `N` carry none and admit Qualifiers. v0.34.0 (entry 86) said instead that a REL's meaning is refined by its Extensions and @-edges; but an Extension never changes what its parent means (§6.10) and an @-edge states a relationship, so neither can say what a Qualifier says.

*A Qualifier on a REL refines the predicate, not one use of it.* A refinement of a single relationship stands on its @-edge, as before. *Predicate axioms remain Extensions.*

*Migration:* none. A composition table must add the cell.

### v0.38.0 — A VAL holds a section of GDX

**(101) A Block is a VAL occupant (§6.5, §6.11 axioms 3 and 4, §7.1, §7.2 rules 3 and 13, §7.5, A.7).** This reverses entry 96. That entry settled a contradiction, axiom 3 and the matrix admitting a Block in a VAL and rule 3 refusing it, in favor of rule 3. The reason it gave, that a Block is not a value and leaves the slot nothing to hold, does not follow: an Object is not a value either, and a VAL holds one as content (axiom 7). The need is recorded state. A VAL keeps a section of an Object as it was at one time, and the section may hold one Record in one version and three in another, so the Block is the level at which the state is whole. Rule 3 now names the VAL. §7.5 also gains the REL and Template parents that rule 3 already admitted. The rest of entry 96, on HEAD and REL, stands.

*A Block in a VAL keeps its identifier*, since a Block always has one. *Alternative considered:* recording the section as a Record, which entry 96 advised. Rejected: the copy would then have another role than the element it records.

**(102) A VAL is a field whose value is a section of GDX (§3.2, §5.3.1, §6.11 opening and axioms 2 to 7, §6.12, §6.13.4, §7.1, §7.2 rules 9(c) and 13, §7.5, §8.5.2, A.7).** The definition is now stated outright: a VAL is like a string field, except that the GDX in it is kept in its native form, to be parsed and validated without conversion. It holds exactly one element, as before.

*The roles refused.* Axiom 3 refused a Node element, a Template and a REL. Each can be a section worth keeping, and a REL was already admitted there inside a HEAD. All three are admitted. A VAL directly in a VAL stays out, because the outer slot adds nothing to the inner one. Qualifiers, Extensions and Annotations stay out, because directly under a VAL they already describe the slot. Packages and Groups stay out, because they are transport.

*Several recorded elements are a `VAL*`*, one to each VAL. *Alternative considered:* `BLK*`, `OBJ*` and `HEAD*`, valid only in a VAL. Rejected: no document contains such a Set, so there is none to record. They stay malformed everywhere. *Alternative considered:* several occupants side by side in one VAL. Rejected: a VAL is one value, and a list of values already has a form.

*Nothing outside resolves to anything in a VAL.* Axiom 7 said so of Ids and paths; it now names Type claims and predicate tokens too. *A Template or a REL in a VAL declares nothing*, to the document or to the rest of the content. An archived Template would otherwise become the type of a live element that claims it.

*Migration:* none. Every document that conforms to v0.37.0 still does.

### v0.37.0 — A REL may be typed: the `DEFREL` Template

**(100) `DEFREL` declares the shape of a REL declaration (§4.2.6, §6.14, §6.15, §7.1, §7.2 rule 3, §8.2.2, A.5, A.7).** An Object, a HEAD and a REL are the independent graph-entities (§6.4 E5), and the REL alone had no Template form. The grammar admits a Type claim on any element, but no Template had REL as its base role, so a claim on a REL could never conform, and no text said so. `DEFREL` is the ninth `DEF` form. It composes as a REL, stands where any Template stands, and is claimed only by a REL. `%DEFREL` and `%DEFREL*` follow from the generative `%` family (§5.5), and `DEFREL*` is malformed as every `DEF…*` is. The prefix vocabulary is reopened as in entry 59, while the specification is pre-1.0.

*A REL is still defined by its purpose, not by its structure.* The claim is optional and an untyped REL is as complete as before. *The Template describes the declaration, not its use.* It says nothing about the edges that carry the predicate, and an @-edge cannot claim it. *What a `DEFREL` asks for is vocabulary content*, not core.

*Migration:* none for documents. An implementation that recognizes the closed prefix set must add `DEFREL`.

### v0.36.0 — Sets of @-edges, of REFs and of VALs; a rule for reading prefixes; VAL content; typed Qualifiers and Extensions

**(91) `@OBJ*`, `@REL*` and `@HEAD*` are Sets of @-edges (§5.2, §5.3.1, §5.3.2, §6.4 E5 and E7, §6.13.3 new, §7.1, §7.2 rules 6, 13 and 14a, §8.2.1, §8.2.2, A.7).** Since v0.13.0 these forms were malformed, on the ground that each @-edge is a single graph statement and that several edges are siblings, a collection being recovered by filtering the parent's children. The first part does not exclude a Set: a Set does not merge its members, and each remains its own statement. The second part loses what a Set is for: siblings cannot state that a collection is present and empty, cannot be declared as one Template slot, and cannot carry a Qualifier or an Id for the collection. The ban also invited a workaround, edges placed directly in a `REC*`, which rule 6 does not allow. The Set row of the matrix admits @-edges, and rule 14a is reversed.

*The Set is the subject.* E7 is unchanged in substance: the source is the element that holds the edge, so a member's subject is the Set. E7 now says so. *Alternative considered:* a transparent Set, whose members have the Set's parent as subject. Rejected: a Set of actions not taken would then state of its parent that it took them, and edges whose subject is the parent already have a form, the sibling edge. *Alternative considered:* the Set's `#predicate` as the effective predicate of its members, as a Type claim is their effective type (§6.13.2). Rejected: the Set's predicate says what the collection is to its parent, and the members' predicates say something else; `#ex:actionsNotTaken` on the Set and `#ex:empties` on a member are both meant.

**(92) `%KIND*` is a Set of REFs; a REF to a Set is written `%[KIND*]` (§4.2.6, §5, §5.2, §5.3.1, §5.3.3, §6.13.3, §6.16, §7.1, §7.2 rules 13 and 16, §7.4, §7.5, A.5, A.7).** v0.13.0 gave `%KIND*` both meanings and v0.21.0 kept only the REF to a Set. Both are needed, and with `@OBJ*` admitted the suffix would have meant a Set of edges after `@` and a pointer to a Set after `%`. The suffix now applies last everywhere. The Set row of the matrix admits REFs. `%KIND*` is valid for every REF prefix, so `%OBJ*`, `%DEFOBJ*`, `%REL*`, `%@OBJ*` and `%NSTR*`, refused before because no such Set could be a target, are now well-formed: their members each target one element. `%[KIND*]` is valid wherever `KIND*` is, `%[%KIND*]` included; that is a REF to a Set, not to a REF, so R6 stands. Brackets do not nest, so the prefix vocabulary stays finite.

*Migration:* rewrite `%KIND*` as `%[KIND*]` wherever it is a REF to a Set. An instance that carries a target is detected by any conforming parser, since a Set carries no Resource. One without a target — a null REF, or a Template slot — still parses and changes meaning, so Templates need to be checked by hand.

**(93) `%REM` is malformed (§5.3.3, §6.16, §7.2 rule 15).** The REF family's enumerations omitted Annotations without saying so, and the generation rule and the Grammar produced the prefix. An Annotation carries no semantic weight, so no slot takes its content from one. The enumerations also gain `%REL` and `%HEAD`, which §4.2.6 already named.

**(94) Reading a composed prefix (§5.5 new).** The rule that gives every prefix one reading is stated in one place, with a table, and the two rules that decide which compositions of `%` and `*` exist replace the lists of exceptions.

**(95) Why there is no `OBJ*` or `HEAD*` (§5.3.1, §7.2 rule 13).** The forms stay malformed; the reason given for `OBJ*` was wrong. It said that several Objects are siblings, which is true at the document root and in a Package or Group and false inside an Object, where rule 2 refuses them. The reason is that rule: a data element does not nest Objects, or HEADs (rule 2a), so a Set of them has nowhere to stand. *Alternative considered:* `OBJ*` as a list of embedded Objects, since a VAL embeds one. Rejected: a VAL's Object is the slot's value, while the members of an `OBJ*` would be Objects standing in the parent's own structure, which is nesting. A list of Objects held as values is a `VAL*` (97). A list of Objects or HEADs is a Package's payload when they travel together, and a Set of REFs or of @-edges when a data element lists them. That a Package or Group carries any number of HEADs was already so (§6.7, §7.1, §9.1); two passages that listed the payload without them now name them. §9.1 gains an example.

**(96) A Block is not a VAL occupant (§6.11 axiom 3, §7.1).** *Reversed by entry 101.* Axiom 3 and the matrix admitted it, against rule 3, which places a Block only under an Object, another Block or a REL. A Block labels a region of its parent's children and is not a value (§6.5), so there is nothing for the slot to hold. *Migration:* a VAL that wraps a Block becomes the Block itself, or a VAL of a Record. The same passages now agree with the rest of the text on two points: axiom 3 names HEAD as an occupant (§6.17), and the prose on the VAL row no longer says that a REL refuses a VAL, which the matrix and §6.15 admit.

**(97) `VAL*` is a Set of values that need not be of one kind (§5.3.1, §5.5, §6.11 axioms 5 and 6, §6.13, §6.13.4 new, §7.1, §7.2 rules 6 and 13, §8.2.1, §8.2.2, A.5, A.7).** v0.12.0 refused `VAL*` because a Set of `X`-typed values is written `X*` directly. That holds only when every value is of one kind. A list of mixed kinds (call arguments, a tuple, a JSON array) and a list of lists had no form except a `REC*` in which each Record exists to hold one VAL. The Set row of the matrix admits VAL, and by rule 6 only in a `VAL*`. `%[VAL*]` follows. `X*` stays the recommended form for values of one kind. *Alternative considered:* making `X*` mandatory there. Rejected: whether a list is well-formed would then depend on which values it holds at the time, and a list with room for several kinds would have to change its prefix when it holds one.

**(98) What a VAL holds is content (§3.2, §4.2.6, §4.4.5, §6.4 E7, §6.4.1, §6.11 axiom 7 new, §6.13.3, §6.16, §8.5.3, §10.2, A.1, A.4, A.7).** A VAL's occupant is read as a literal is: the slot's one value. The text said otherwise in four places. References by Id and by path reached into it. The occupant's own Id belonged to the host's scope, so two recorded copies of one entity in one Object collided. An edge that occupied a VAL was a statement of the VAL's parent. An edge deeper in the content was a live statement of the document, so an audit record of a past relationship asserted it. Axiom 7 states the principle, and the Id, target and edge rules follow it. Nor does anything in the content have to resolve, whether @-edge, REF or Type claim (§6.4.1, §8.5.3): the test is a VAL that holds an Object from another system, or an archive that refers to something since removed. Its form is still valid; it does not resolve, which is the expected behavior. This is why an Object in a VAL is not nesting (axiom 5), and it replaces the transparency of VAL that (87) wrote into E7 and the embedded-Object scope of (52). *Alternative considered:* keeping the content addressable by path only. Rejected: a path into a value ties the reference to the inside of something that is replaced as a whole.

*Migration:* a reference from outside into a VAL's content no longer resolves; target the VAL, or write the value as a Record. An edge that occupies a VAL and is meant as a statement becomes a child of the VAL's parent.

**(99) A Qualifier or an Extension may carry a Type claim (§6.9, §6.10, §8.2.2, §8.3, A.7).** Nothing forbade it: the Type field and the grammar admit a claim on any element. But §8.2.2, which lists which prefix may claim which Template, named the Properties and, since (88), the scalar Node elements, and said nothing of `.STR`, `_STR` and the other Qualifiers and Extensions, so whether a claim there was conforming was left to the reader. It is, by the Property row. The need is plainest for dates, which are strings in GDX and are told from other strings only by their type. As for a scalar Node element, the claim types the value and the Template's child slots take no part. A claim on an Extension stays adjunct with it. No grammar change; no document changes meaning.

### v0.35.0 — A Template must carry an Id; a slot's Id is the Template's own

**(89) A Template or REL with no `Id` is malformed, wherever it stands; the Name-as-Id migration note is removed (§7.3, A.7).** §7.3 required a Template and a REL to carry an `Id`, and §8.5.2 resolves a claim on the Id, never the Name, yet the migration note from v0.26.0 read a Template whose sole identifier was in Name position as carrying it as its `Id`. Implementations followed the note and resolved such a Template by its Name, which the A.7 negative test forbids. The note is removed: a Template or REL with a Name and no `Id` is malformed and is never resolved by its Name. §7.3 also said "at declaration position" without defining it; it now names every place a Template or REL may stand, including a REL that is a HEAD's Body, since a `#predicate` resolves to that REL as to any other. Migration: give each such declaration an `Id`, usually its former Name.

**(90) A slot's `Id` identifies the slot within its Template; it is not a claim and is not offered to instances (§4.4.1, §4.4.5, §6.17, §8.2.3, A.7).** §8.2.3 said Templates MUST NOT declare an `Id` on a slot, because a Template-declared Id stamped onto every instance would collide. That reason holds for offering the Id to instances, not for the Id itself. A Template is an element like any other, so an Id on its slot now means what an Id means anywhere: the slot's identity in the document it is written in, scoped within the Template. §4.4.5 gains a declaration-scoped case covering a Template, a REL and a HEAD alike: §6.17 H6 already scoped a HEAD's interior ids to the HEAD, which §4.4.5's list did not say, and a REL's metadata had no scope of its own, so two RELs in one Package could not each give an interior element the same Id while two Objects could. The bare-IdRef lookup widens through these elements as through Objects. Other definitions may refer to a slot by it, and it is stable across a rename of the slot. It is excluded from the claim rule as before: never reconciled with an instance's Id, never materialized, never consulted during validation. Whether vocabulary metadata may offer a slot's Id to instances in particular situations is left open. Migration: none for documents. An implementation that refused a slot's Id accepts it; one that reconciled or materialized it as a claim stops doing so.

### v0.34.0 — Node elements are semi-structured content

**(83) `N` replaces `NREC`; there are no Node Sets (§2.1, §5, §5.2, §5.3.1, §5.3.3, §5.4, §6.12, §6.16, §7.2 rules 12 and 13, §7.3, §7.4, A.5).** The valueless Node element is the bare `N` again, with its own production in the prefix grammar. This reverses an earlier revision's migration of `<N>` to `<NREC>`: `NREC` reads as a Record, a compound property with a shape, and a Node element with no value is not one; `N` with an optional literal type reads as "a node, and the kind of value it carries". `NREC` and `NR` are removed, not kept as aliases, so the misleading reading does not live on. The Node Set forms (`NSTR*` and the others, and `%NSTR*`) are removed: Node-element children of a Node element may share a `Name`, so a Set would be a second way to say "many of these". Because `N` is now a base as well as the Node modifier letter, the compositions the general prefix pattern would otherwise admit — `NN`, `.N`, `_N`, `N*`, `@N`, `DEFN` — are refused by name. The Binary Form's prefix values do not move: the value that was `NREC` is `N`, and the value that was `%NREC` is `%N`.

**(84) The Node row admits @-edges, REFs, Qualifiers and Extensions; Node elements are named (§3.2, §6.12, §7.1, §7.2 rules 5, 7 and 9, §7.3, §7.5, A.7).** Rule 5 made a Node subtree isolated: only Node elements and Annotations inside it. That kept Node material inert, which suited ad-hoc payloads and left no way to link, annotate or format semi-structured content such as a document. Rule 5 is now a plain row rule: a Node element's children are Node elements, @-edges, REFs, Qualifiers, Extensions or Annotations. Composition stays context-free — each element's children are decided by its own row, never by its ancestors — so structured content reaches a Node element only through an @-edge's attributes, and Node elements may sit below that again. Rule 9(a), the isolation exception to modifier transparency, and rule 7's exception for Node subtrees are removed; the Set row's Node column, which rule 6 already made unreachable, is cleared. Every Node element MUST carry a `Name`, because under a Node parent the `Name` is the element's kind; an `Id` or `Predicate` alone does not satisfy this. VAL still does not hold a Node element, with a new reason (§6.11): a Node element takes its own named position.

*Alternatives considered.* (a) **Keep Node isolated and put links and formatting in Node children.** Rejected: a link or a graph statement written as a Node scalar is invisible to resolution and to queries, which is what REFs and @-edges exist for. (b) **Admit the new children only inside a Node subtree established by some ancestor.** Rejected: it makes composition depend on ancestors, which no other rule does. (c) **Allow unnamed Node elements as text runs.** Rejected: running text is a kind like any other, and a format names it (`text`); requiring the Name keeps every Node element's kind explicit.

**(85) Sibling names are set by the parent (§4.4.4, §6.12, §7.5).** §4.4.4 said two siblings MAY share a Name, while `GDX-Path.md` §4.4 said duplicate Names are malformed. Under a Node parent, two Node-element children MAY share a `Name`: there it names a kind, and kinds repeat. Every other named child in named-attribute position MUST have a `Name` no sibling shares — every named child of a structured parent (a Node element there names one field like any other), and every named Qualifier, REF or @-edge under a Node parent — because a field name that repeats leaves a path and a Template slot without one answer. Set members, a VAL's occupant and Package or Group payload are positional and are not compared. Extensions and Annotations are not compared either: they are adjunct statements, not slots, and the Common Vocabulary states one term several times on purpose (one `enum` Extension per permitted value).

*How the rule was lost.* From v0.10.0 to v0.29.0 this section said that "identifiers in the same scope MUST be unique among elements that compete for resolution", the identifier being the field now called `Name` and the scope its parent. The rule meant that a parent's members have one name each, as an object's do, but the reason it gave was resolution. When v0.25.0 separated `Id` from `Name` and v0.30.0 (71) bound every reference to an Id, the rule followed its stated reason to Ids, and v0.30.0 added "two siblings MAY share a Name". `GDX-Path.md` §4.4 kept "collisions are malformed" throughout. This entry restores the member-name rule and gives it its own reason: a structured parent models an object, and a list is a Set.

Migration: a document in which two named children of a structured parent share a Name is now malformed. A repeated member becomes a Set (`<REC Tags <STR item> <STR item>>` becomes `<STR* Tags <STR : "a"> <STR : "b">>`); several handles become sibling REFs identified by their `#predicate`, with no Name (§6.16); a repetition that is meant, as in markup, makes the parent a Node element.

**(86) Display formatting is an Extension; §6.9 and §6.10 agree (§5.4, §6.9, §6.10, §7.1).** §6.9 still contrasted Qualifiers with Extensions as "schema rules… NOT part of the data model", a description left from before Extensions became adjunct statements (v0.11 entry 38). Both now rest on one test: removing a Qualifier changes what its parent means; removing an Extension does not. §6.9 also says that on a parent with no value a Qualifier refines how the parent itself is read. §6.10 adds that an Extension always speaks about the element it is attached to, and that display formatting on semi-structured text (`<NSTR text : "typed" <_BOOL em : true>>`) is an Extension, so a consumer that does not present the data drops `_` children without loading the vocabulary that defines them. Because a Qualifier may now refine a parent with no value, the REL row's exclusion of Qualifiers (§6.15, §7.1) is restated: a REL's meaning is refined by its Extensions and @-edges, not because it carries no Resource.

*Alternative considered.* **Widen Qualifiers to carry formatting, with a vocabulary marking which are presentational.** Rejected: it weakens the guarantee that a Qualifier is part of the meaning, and a generic tool could tell formatting from interpretation only by loading the vocabulary.

**(87) E7: an @-edge's source is the subject of its statement; its root is the context (§6.4).** §6.4 said an edge relates its source to its target, and that sources may be any role that admits edges, without saying what an interior source means for the statement. E7 says it: an edge states `predicate(source, target)`, the source is the subject, and the root that holds it is the context, where the statement is made. Two passages of one document that `support` and `refute` the same claim are two statements by two subjects in one context, not contradictory statements by the document. E7 also settles three edge cases: inside a HEAD the context is the HEAD; an edge occupying a VAL has the VAL's parent as its source; an edge slot in a Template is a declaration, not a statement.

*Alternative considered.* **The root is the subject and the interior source is only where the statement is anchored.** Rejected: it attributes to the whole document what one part of it says, so a document that holds two views contradicts itself, and the anchor would have to be read as part of the subject anyway.

**(88) A scalar Node element may claim the Property Template of its value-kind (§6.12, §8.2.2, §8.3, §7.5).** A Node element's children are never aligned to Template slots, but its value may carry a semantic type as a Property's does: `<NSTR code : "{…}" --gdx:json>` claims a `DEFSTR`. An `N` has no value and there is no Node Template, so an `N` carrying a claim is malformed.

### v0.33.0 — A Type claim on a Set types its members

**(82) A Type claim on a Set types the Set's members, never the Set; when the Set carries one its members MUST NOT (§3.1, §4.3, §6.13.2 new, §7.2 rules 6 and 6a, §7.4, §7.5, §8.2.1, §8.2.2, §8.2.4, §10.2, A.7).** The specification let a Set carry a `--type` but never said what the claim meant. A Set has no content but its members and carries no Resource (§7.4), so there is nothing in it for a Template to describe, and §8.2.2 listed no Template a Set could claim, since no `DEF…*` exists (§7.2 rule 13). An implementation that checked the claim checked the Set as one Record and found a role mismatch; the members, which are what the claim was written about, were never checked. Applications that needed "a collection of `x:fabric`" each checked member types by hand because nothing in the format could say it. A claim on a Set now names its members' Template: `<REC* fabrics --x:fabric>` is a Set every member of which is a `REC` of type `x:fabric`, like `fabric[]`, and `<STR* tags --x:colorName>` holds strings of a `DEFSTR` semantic type. The type is written in one place, all or nothing. When the Set carries a claim, a member carrying its own is malformed, whether it matches or not (rule 6a); when the Set carries none, members MAY carry their own and MAY differ, which is what an untyped `REC*` of mixed sections relies on (rule 6). A member of a typed Set has the Set's type as its **effective type** for every reader, including a target literal that resolves to it, a path and a query. In a Template, a Set slot's claim names its members' Template; it reconciles with the instance Set's under the claim rule and materializes onto the Set only. Member-count constraints (`gdx:minItems` and similar) are unchanged.

*Malformed, not non-conforming.* A member's claim inside a typed Set is a Layer 1 error because it is visible from the text alone: the Set's claim and the member's are both written, and no Template or vocabulary is needed to see that two are present. A matching member claim is rejected as well as a differing one, so there is one written form for a typed Set and a reader never has to decide whether a repeated claim is redundant or a conflict. The case the text cannot show, a Template supplying the Set's claim to an instance whose members carry their own, is a Layer 2 non-conformance (§8.2.1), since materializing it would produce the malformed form.

*Alternatives considered.* (a) **Members repeat the type**: each member of a typed Set carries the same claim as the Set, and a differing one is a conflict. Rejected: it writes the type once per member, gives the Set's claim nothing to add, and leaves a document with two places that can disagree. (b) **Members may omit and inherit**: a member without a claim takes the Set's, and a member with one keeps its own or must match. Rejected: it gives a typed Set two written forms for the same content, so a reader comparing documents or a store indexing type has to normalize first, and "may match" reopens the question of which claim wins when they differ. (c) **The claim types the Set itself**: rejected because a Set has no content of its own for a Template to describe. Writing the claim only on the Set states it once, keeps it visible without resolving anything, and leaves untyped Sets free to mix member types.

Migration: a document whose Set carries a claim and whose members also carry claims is now malformed; drop the members' claims if they equal the Set's, or drop the Set's claim if they differ. A document whose Sets carried no claim is unchanged. A validator that checked a Set's claim against the Set as one Record checks each member against it instead, and a reader or store that answers an element's type answers the effective type.

### v0.32.0 — A bareword before `:` is a role marker only when it is a `BaseRole` keyword

**(81) A bareword before `:` that is not a `BaseRole` keyword is part of a CURIE-style Id, never an "unknown role keyword" (§4.2.6, `GDX-Grammar.md` §5.6, `GDX-Path.md` §5.2 and §8.4).** §4.2.6 settled how a `Base` is split: when the part before its first `:` is a `BaseRole` keyword, that `:` is the role separator, and otherwise the bareword and `:` are part of the Id (`GDX-Path.md` §5.3). The same sections also said that a parser MUST reject an "unknown role keyword", and `GDX-Path.md` §5.2 gave `@FOO:bar` as an example of one. Under `Base ::= (BaseRole ":")? IdToken` the two cannot both hold: a bareword outside the closed set is not a role keyword of any kind, and nothing in the grammar tells `FOO:` apart from a CURIE prefix such as `gdx:` or `ISO:`. The rule now says only what the grammar can check. A `BaseRole` keyword before the first `:` is a marker, and an Id token MUST follow its `:` (`@OBJ:` alone is malformed); any other bareword before `:` is a CURIE prefix and part of the Id, so `@FOO:bar` is the root whose Id is `FOO:bar` and `@ISO:3166/NZ` the root whose Id is `ISO:3166/NZ`. A CURIE prefix need not be declared for the literal to be well formed; whether the prefix expands, and whether the Id then resolves, is a resolution matter (§4.4.2, §6.4.1), as it already is for an undeclared `#predicate` (§6.15). A conforming application MAY apply its own policy to stored Ids, such as expanding known aliases, without making an undeclared prefix malformed. Resolution-time checking of a marker is unchanged. Migration: none for documents. A parser that refused `@FOO:bar` as an unknown role keyword reads it as a root Id.

### v0.31.0 — The value an edge or a reference carries is a target

**(80) The value an @-edge or a REF carries is a *target literal*, and the element it designates is its *target*; "reference" names only the `%KIND` family (§1.1, §2.1, §2.2, §3.1, §3.3, §3.3.2, §4.1.1, §4.2, §4.2.6, §4.4, §4.8.2, §4.8.3, §5.2, §5.3.2, §6.4, §6.4.1, §6.10, §6.16, §7.2, §7.4, §8.2.1, §10.2, §11.4, Appendix A).** After v0.30.0 every link binds by Id, and the two link constructs are distinct: an @-edge (`@OBJ`, `@REL`, `@HEAD`, §6.4) asserts a relationship, and a %-reference (`%KIND`, §6.16) fills a slot. Both carry the same kind of value in their Resource (`@x`, `&x`, `$path`, `@x&y`, `@x$path`), and the specification called that value a "reference" as well: the `reference` value-kind, the "reference literal", "reference resolution", an "unresolved reference". So "reference" read two ways, as the `%` construct and as the value an edge also carries, and a sentence such as "an @-edge's Resource is a reference" said that an edge holds a reference. This is the same kind of confusion v0.30.0 removed from `@`, which had meant one thing in a prefix and another in a Resource. The value is now named by what E1 and R1 already said of it, "the Resource asserts the target's identity": it is the **target**, written as a **target literal**. *Reference* names only the %-Reference family; an `@OBJ`, `@REL` or `@HEAD` element is an *edge*.

Renamed: the value-kind `reference` → `target` (§2.1, §3.3, the §3.3.2 heading "Reference Value-Kind" → "Target Value-Kind", the §4.2 literal table, the Resource value-kind columns of §5.2 and §6.4, and §7.4); "reference literal" → "target literal", and the production `ReferenceLiteral` → `TargetLiteral` (§4.2.6, retitled "Target Literals"; `GDX-Grammar.md` v0.17, `GDX-Path.md` v0.11, `GDX-Compact-Form.md` v0.13); "reference resolution", "unresolved reference" and "reference resolver" → "target resolution", "unresolved target" and "resolver" where they speak of the value either construct carries (§2.2, §6.4.1, retitled "@-Edge Target Resolution", §11.4, retitled "Path-Mode Target Resolution — Resolved", and Appendix A); and the prose names of the five forms, "root reference" and "Id reference", → "root form" and "Id form". The productions `RootRef`, `PathRef`, `IdRef`, `RootPathRef` and `RootIdRef` (and the Standard Grammar's `RootReference` … `RootIdReference`) keep their names: they name the forms a target literal takes. The Binary Form companion renames its `reference` kind row to `target`; it assigns no kind codes yet, so no tag number, byte or wire value changes. Where a sentence is about a `%` element it keeps "reference" or "REF", and where it is about an @-edge it says edge.

Two neighbouring uses of "reference" go too. The `--` and `#` fields carry bare Id tokens, not target literals, so a "Type reference" is now a **Type claim** (§4.3, retitled "Type Claims"; its token is the `--type` token) and a "Predicate reference" or "`#predicate` reference" a **predicate token** (§2.1, §2.2, §3.1, §3.2, §4.4.2, §6.14, §6.15, §7.2, §8, §10.2, §10.4, Appendix A). The Standard Grammar's documentation alias `ReferenceElement`, which named the @-edge a reference, becomes `EdgeElement` beside a new `RefElement`, and the Compact Form's `ReferencePrefix ::= "@"` gives way to the Standard Grammar's `EdgeSigil`/`RefSigil` prefix productions (`GDX-Grammar.md` v0.17, `GDX-Compact-Form.md` v0.13). Stale cross-references are corrected: REF target resolution is §6.16, not §6.15 (§2.2, A.1, A.4, A.7), and §10.2 resolves stored targets by the root's Id rather than by joining on the `Name` column.

Terminology note: entries prior to this one use "reference literal", the `reference` value-kind and "reference resolution" as originally written; they are not retroactively edited, as with v0.27.0 and v0.30.0.

Migration: terminology only. No document, prefix, sigil or wire value changes, and the Standard Grammar's §7.1 `Prefix` productions, which a parser uses, are unchanged; two documentation and inherited productions are corrected (the Grammar's `EdgeElement`/`RefElement` aliases and the Compact Form's prefix grammar), neither changing what a parser accepts; a document that conformed to v0.30.0 conforms to v0.31.0 with the same meaning. An implementation that names the value-kind or the production may rename `reference` to `target` and `ReferenceLiteral` to `TargetLiteral`.

### v0.30.0 — Links and references bind by Id; `@` addresses a root

**(71) Every link and reference binds to an Id; resolution by Name is withdrawn (§3.1, §4.2.6, §4.4.2, §4.4.3, §4.4.5).** v0.25.0 separated the descriptive `Name` from the durable identity (now `Id`), and v0.26.0 (64) moved `--type` and `#predicate` to resolve by Id. The `@` reference literal was left resolving by Name, so a label still served as an address in one place: an edge or REF written `@bob` bound to whatever element was labelled `bob`, and broke when it was relabelled. A reference literal now never resolves by Name. The only place a Name still takes part in addressing is a path segment (`GDX-Path.md`), which locates an element by its place in the tree and is already the fragile, location-bound form the specification tells authors to avoid when an Id is available. An element that is to be linked to must carry an Id; one with only a Name is reachable by path. There is no fallback: `<OBJ bob>` does not satisfy `@bob`. §4.4.4's uniqueness rule, which said two top-level Objects with the same Name are malformed, now speaks of Ids, since Names no longer compete for resolution.

**(72) `@` addresses a root element by its Id; `&` stays within the document (§4.2.6, §4.4.5, §6.4.1, §6.16).** Under v0.29.0 the two sigils overlapped in what they reached: `@name` searched this document, then loaded documents, then IRIs, and `&id` searched outward to the document root and then, for an IRI or CURIE Id, the same loaded-document and IRI tiers. Which one an author wanted depended on whether the target was a root and where it lived, and an @-edge and a REF read `&id` with different expectations — a REF meant an element of this document, an edge meant a root, possibly elsewhere. Each sigil now has one reach, fixed by the literal: `@Base` is a root element, found by its Id in this document's roots, then loaded document context, then (for a globally-resolvable Id) global resolution; `&Id` is an Id within the current document and never leaves it; `@Base&Id` and `@Base$path` reach inside a root. The global tier moves from `&` to `@`. The `@` in a prefix and the `@` in a Resource now mean the same thing, a crossing to another root, which withdraws the "different roles of the same character" explanation of (65). `Base` takes an Id token (§4.4.3) rather than an identifier, so a root Id that begins with a digit, such as a GUID, is written directly; the `@7f3a…` example of §4.2.6 was already of this form. Where the part of a `Base` before its first `:` is a `BaseRole` keyword, that `:` is the role separator, never part of a CURIE; v0.29.0 implied this by lookup against the closed set but did not say which reading wins.

**(73) An @-edge's Resource is a `RootRef` only (§3.3.2, §5.3.2, §6.4 E1, E5, Resolution, §6.4.1).** E5 already restricted @-edges to root-level targets, but v0.29.0 let the target be written `@name` or `&id`, and R5 still described the family as "entities-by-name-only". An @-edge's Resource is now a plain `@Base`; an `IdRef`, `PathRef`, `RootIdRef` or `RootPathRef` on an @-edge is malformed. The form is visible in the literal, so a parser refuses it without resolving anything. This keeps E5 and its reason — edges join whole, self-declaring entities; reaching inside one is a REF's job — and makes it a rule about the literal rather than about what resolution happens to find. The §6.4.1 recommendation to prefer `&id` over `@name` for edges is replaced by the rule itself, since both of its cases now bind to the Id.

**(74) The reference-literal productions are renamed: `NameRef` → `RootRef`, `NamePathRef` → `RootPathRef`, `NameIdRef` → `RootIdRef` (§4.2.6, `GDX-Path.md`, `GDX-Grammar.md`).** The old names described a lookup the forms no longer perform. `Base`, `BaseRole`, `PathRef` and `IdRef` are unchanged. Terminology note: entries prior to this one use the former names, and the words "name-mode" and "key", as originally written; they are not retroactively edited.

**(75) Examples and stale wording corrected.** Roots that examples link to now carry the Ids the links resolve to (`<OBJ &bob>`, `<REL &gdx:knows>`, `<DEFOBJ &CustomerV2>`); the REL table already required an Id, but the examples declared RELs by Name. "@-edge with identity" examples that carried only a Name (`edge-1`, `employmentEdge`, the §6.16 reification edge `knows-bob-2024`) now carry an Id, as E6 requires; the reification REF `@alice&knows-bob-2024` previously looked up an Id that nothing carried. REFs to Templates, which are roots, are written `@Template` rather than `&Template`. The leftover word "key" for `&` (from before the v0.24.0 Key/Anchor and v0.26.0 Anchor/Id renames) is replaced by "Id" in §3.3.2, §4.2.6, §4.4.5, R1, R1a and the §6.16 summary. A `%STR*` example that targeted a Set by root reference now reaches it inside its root, since a Set is never a root. The vocabulary example's Template gets its own Id (`gdx:PersonShape`), since root Ids share one document scope and it previously shared the concept Object's.

**(76) A root reference under a prefix whose role can never be a root is malformed (§4.2.6, §6.16).** A plain `@Base` resolves only to a root element. Under `%REC`, `%BLK`, a value-primitive REF, `%VAL`, a modifier REF, a Set REF or `%@OBJ`/`%@REL`, no root can ever have the declared role, so the reference is unresolvable by construction. Making it malformed (Layer 1) lets a parser report it with the reason, as it does an @-edge with a local part (73), instead of leaving it to surface later as an ordinary unresolved reference. The §6.16 example `<%STR* allowedTags : @global-tag-set>` was of this kind and now reaches the Set inside its root.

**(77) An unmarked `Base` matches a root of any root-eligible role (§4.2.6, §4.4.5, `GDX-Path.md` §5).** v0.29.0 defaulted the base of a composed reference to an Object, so `@my-rel&x` failed to resolve when `my-rel` was a REL unless the author wrote `@REL:my-rel&x`. Now that a base is found by its Id, the default has no work to do: root Ids are unique within a document, so the Id alone picks the root; an unmarked base matches whatever root carries it, and a marker, when present, is a check that the root has the named role.

**(78) Template and REL declarations carry their Id in the `&` field; whitespace before `:` is restated in §4.1.2 (§4.1.2, §4.3, §5.1, §6.14, §8).** §4.3 still said that a bare leading identifier on a Template or REL declaration is read as that declaration's Id, and the declarations in §4.3, §5.1, §6.14 and §8 were written that way (`<DEFREC com.acme.Address …>`, `<REL color:measuredBy>`). That was a leftover of the field model before v0.25.0, when the leading identifier was the identity. Since then `Name` and `Id` are separate fields read the same way on every element, and since (71) a Name is never resolved, so a declaration written that way had a Name and no Id, and nothing could reach it: neither `--type`, `#predicate`, an @-edge nor a REF. The special reading is withdrawn and the examples carry `&` (`<DEFREC &com.acme.Address …>`, `<REL &color:measuredBy>`). §4.1.2 still said the `:` separator MAY have whitespace on either side and offered `<STR name:"Alice">` as a compact form, which (67) had already made a different element; it now restates (67).

**(79) Inside a Package or Group, a bare `IdRef` stops at its payload's root (§4.4.5).** (68) widened the `IdRef` search outward to "the whole document", which left open what that means when the document is a Package or Group carrying several payloads. If the search went on to the whole Package, an `&id` inside one payload could reach into the interior of a sibling payload, which is a different root, and a reference's meaning would change when its payload was packed with others or unpacked. (72) gives that job to `@`: reaching another root, or inside one, is `@sibling` or `@sibling&id`. The last region of the search is now the root that holds the reference: the payload root inside a Package or Group, the document root otherwise. A reference carried directly by the Package or Group, outside any payload, still searches the whole transport element. Migration: an `&id` inside a payload that resolved to an element of a sibling payload becomes `@sibling&id`.

Supersedes: (65)'s statement that `@` resolves by Name and its §6.4.1 nudge; the default-Object rule for unmarked bases in composed references.

Migration: a reference written `@x` whose target carries `x` only as a Name must give the target the Id `x` (or be rewritten to the target's existing Id). An @-edge written with an `&rootid` Resource becomes `@rootid`. A reference to a globally-resolvable Id written `&https://…` or `&prefix:local`, meant to reach another document, becomes `@https://…` or `@prefix:local`. An @-edge whose Resource reached inside a root (a path, an interior Id, or a composed form) was already outside E5 and is now malformed; if it was meant to reach inside, it becomes a REF of the target's role (`%REC`, `%OBJ`, …) with the same literal. A bare `&id` that resolved within its own document is unaffected. A REF to a non-root role written with a bare `@x` (for example `%STR* tags : @tag-set`) becomes `&x` within the document or `@root&x` across documents. A composed reference that relied on the default-Object rule to fail on a non-Object root now resolves to that root; add a role marker to keep the check. A Template or REL declared with a bare leading identifier (`<DEFREC com.acme.Address …>`) writes it as its Id (`<DEFREC &com.acme.Address …>`), or keeps it as a Name and adds an Id.

### v0.29.0 — Empty identity fields are absent; strings are Unicode scalar values

**(69) An identity field or Type is absent or a non-empty identifier (§3.1).** An empty string in `Id`, `Predicate`, `Name` or `Type` is the field being absent. The text form already could not write an empty identifier (§4.4.1), and an empty Predicate already parsed to null (§6.4.2), but the model did not say so for every field, and the realizations disagreed: a tree built in a runtime with an empty Name read back from text without one, and a content digest that told absent from empty gave the two different digests. Stating it in the model makes every realization agree. A.2 item 2 and §6.4.2 now say an absent Predicate "round-trips as absent" where they said "as empty". A string Resource is unaffected: the empty string remains a value, distinct from null (§3.3.3).

**(70) A string is a sequence of Unicode scalar values (§3.3, §4.2.1).** §3.3 called a string a "UTF-16 character sequence", which admits an unpaired surrogate. No byte encoding can carry one faithfully: UTF-8 cannot represent it, and an encoder either refuses it or replaces it with U+FFFD, which changes the value. A string is now a sequence of Unicode scalar values; a `\u{X}` escape naming a surrogate code point is malformed, and a realization refuses an unpaired surrogate rather than replacing it.

Migration: a document written in Standard Form is unaffected by (69), since the text form could not hold an empty identifier. A document that held an unpaired surrogate, through a `\u{D800}`-style escape, is now malformed. The Binary Form companion (GDX Binary Form, Draft v0.1) relies on both rules.

### v0.28.0 — `IdRef` lookup widens outward to the document root

**(68) A bare `IdRef` searches outward from the reference to the document root (§4.4.5, §6.4.1).** v0.22.0 (52) made `IdRef` lookup consult exactly one scope, with no outward walk and no shadowing, so that a bare `&key` inside an Object could not see an Id anywhere else in the document. That restriction is withdrawn: it removed the main purpose of the bare form, which is to reach any id-bearing element of the document without naming where it sits. Lookup now searches the nearest enclosing Object (with everything nested in it), then each wider enclosing Object, then the whole document; the first region containing the Id decides; more than one match in that region is ambiguous and is not resolved; an inner Id shadows an outer one; and the search never leaves the document root, so cross-document addressing still uses `NameIdRef` or a globally-resolvable id. The uniqueness rules of §4.4.5 (Object-scoped, document-scoped, embedded Objects opening a fresh scope) are unchanged: they say where an Id must be unique, not how far a reference can see. The globally-resolvable tier now applies when the outward search finds nothing, and §6.4.1's id-addressed resolution refers to the outward lookup.

Migration: a reference that resolved under v0.27.0 resolves to the same element, unless an Object nested inside the referencing element's Object carries the same Id, in which case the first region now holds two matches and the reference is ambiguous; pin it with `NameIdRef`. References that were unresolved because their target sat outside the referencing element's scope now resolve.

### v0.27.0 — Relationship field renamed `Rel` → `Predicate`

This revision renames the field that names an element's relationship to its parent. It is a terminology change: no semantics, no grammar shape, and no document content changes. The `#` sigil is unchanged. (Terminology note: entries prior to this one use the field's former name `Rel`, and the lowercase shorthand "rel", as originally written; they are not retroactively edited, consistent with this appendix's role as a historical record.)

**(67) Identity-portion fields are whitespace-delimited; whitespace before the `:` separator is mandatory.** §3.1's separator rules are tightened from "Whitespace MAY appear on either side of `:`" to "**whitespace MUST precede the `:` separator**", plus a companion rule that "**whitespace MUST separate each field from the token that precedes it**". *The problem.* `:` has two grammatical roles that earlier revisions left mutually ambiguous. It is the value separator (§3.1), and it is also a `NameContChar` (§4.4.1) — it has to be, because CURIE and IRI identifiers (`gdx:Person`, `https://acme.com/x`) carry interior colons, and §4.4.1 admits those forms in *every* identifier position including the `Name` field. With whitespace optional around the separator, the tight form `<STR gdx:Person:"x">` was ambiguous between the Name `gdx:Person` + resource `"x"` and the malformed Name `gdx:Person:` + no separator; a parser had to pick one by convention, and the two known implementations picked *differently* (one admitted colon-bearing Names, the other rejected any `:` in a bare Name — a silent divergence that lost element content in one and not the other). *The fix* makes whitespace the sole disambiguator: a `:` preceded by whitespace is the separator, a `:` not preceded by whitespace continues the identifier. This is a **regression fix and an internal-consistency fix, not a loosening** — §4.4.1's `NameContChar` already admitted `:` and `/`, so colon- and slash-bearing Names (the CURIE-qualified Extension/Qualifier names that motivated this, e.g. `<_STR porthol:ns : "com.acme">`) were *already* well-formed per the grammar; what was missing was an unambiguous rule for reading the separator next to them. *Why this shape and not the alternatives* (all evaluated and rejected): making `:` its own Id-scope exception fails because the ambiguity is not edge-specific — any Object with two CURIE-named extensions hits it, and a document that evolves cannot guarantee a fixed Id stays singular; moving the vocabulary key into `--type` repurposes a conformance field to carry authority and, with no `DEFEDGE` template, has nothing to resolve against; requiring a well-formed CURIE for Name conformance layers exception-handling rules onto the grammar to manage a case the whitespace rule dissolves outright; replacing `:` with another separator character invalidates every existing document and the specification's own examples. Whitespace-delimited identity fields also make field-boundary parsing independent of whether a character is a sigil or an identifier character, so the unconstrained field order of §4.1 (`NAME &id` ≡ `&id NAME`) needs no special munching rule. *Migration.* Documents using the tight value-separator form (`<STR age:30>`) MUST insert the space (`<STR age : 30>`); the canonical form (Appendix A.5) already emits a space on each side of `:`, so any canonicalized document is unaffected. Sections touched: §3.1 (separator rules + a "why" paragraph), §4.4.1 (the dual-role note and the colon-terminated-Name consequence). No prefix, wire-value, or resolution-semantics change.

**(66) The relationship field is renamed `Rel` → `Predicate` (full sweep).** The field defined in §3.1 as "a predicate-style label naming the relationship between this element and its parent" is renamed to the word the specification already used for it in prose. *Rationale.* Three reasons, in order of weight. (a) **The name follows the field's essence, and the prose had already arrived there.** Every substantive discussion of this field in the specification calls its content a predicate — axiom E4 ("the role asserts existence; the field specifies nature"), E6's substance/predication split ("the `Id` is what the edge *is*; the `#rel` is what it currently *asserts*"), §6.15's Relation Declaration, and entry (64)'s "lightweight-undeclared-predicate" property. `Rel` was an abbreviation of *relation* that named the field's neighbourhood rather than its content; the field does not carry a relation, it carries the predicate that specifies one. (b) **The rename resolves a standing name collision.** The `Rel` *field* and the `REL` *role* (§6.15) differed only in case, so grammar productions for the two were separated by nothing but capitalization — `Rel`/`RelContent` for the field against `RelPrefix`/`RelElement`/`RelDeclaration` for the role. After this revision the two are lexically distinct and the relationship between them is legible in the names themselves: a **REL** declares a relation as a first-class entity; a **Predicate** field references one. (c) **Pre-1.0 is the cheap window**, and the field's name never appears in a serialized document, so the cost is confined to prose and production names.

**The dual role is deliberate and is not a defect of the name.** The field serves two contexts: on an @-Edge it is *associative*, asserting the parent-to-target meaning (§6.4), and on a REF it is *compositional*, aligning a slot to a vocabulary predicate (§6.16 axiom R4, §8.2). Only the first is predication in the RDF sense, and the name is chosen with the second in view rather than in spite of it: in both cases the field names *the relationship this element bears to its parent*, which on an edge is a graph predicate and on a slot is a structural one. The `%`/`@` sigil partition (§6.5) already carries the associative/compositional distinction, and it carries it better than a field name could; duplicating that split in the field's name — or splitting one mechanism across two names — would be a regression. Readers importing a strict RDF reading of "predicate" should take §6.16 R4 as the governing statement for REF contexts.

**No abbreviated form is introduced.** `Predicate` is spelled out in every position, including grammar productions (`PredicateContent`, `PredicateSegment`). The canonical/minified system of §5.1 applies to *prefix tokens*, which appear in documents; field names are addressed by sigil (`&`, `#`, `--`) and never appear in a serialized document, so an abbreviation would buy nothing at the wire level while adding a second spelling to keep synchronized across the specification family. `REL` remains canonical-only (§5.1), and the single-stem discipline makes cross-document consistency a mechanical check.

**Token renames.** Field `Rel` → `Predicate`; grammar production `Rel ::= "#" RelContent` → `Predicate ::= "#" PredicateContent`; `RelContent` → `PredicateContent`; path segment `RelSegment` → `PredicateSegment` (Path §4.2, and the "Rel-Based Selection" appendix heading → "Predicate-Based Selection"); the §6.4.2 heading "Undefined Relationships — the Empty Rel" → "— the Empty Predicate"; the data-model/API field row (§10) `Rel` → `Predicate`. The lowercase prose shorthand "rel" (as in "an empty rel") becomes "predicate" throughout. **Not renamed:** the `REL` role and every `REL`-family production (`RelPrefix`, `RelElement`, `RelDeclaration`), the `@REL` and `%REL` prefixes, and ordinary English uses of *relation* and *relationship*. The `#` sigil is unchanged and continues to introduce the field.

**Sections touched.** §3.1 (element tuple, field table, existence/specification split), §3.2 (identifier requirements), §4.1/§4.1.1 (general form, field write order, sigil table), §4.4 (identifier grammar), §5.1 (case sensitivity), §6.4 and axioms E3/E4/E6 (@-Edge), §6.4.2 (the empty predicate), §6.15 (REL), §6.16 axiom R4 (REF compositional alignment), §7.2 (composition rules, incl. rule 16), §8.2–§8.2.4 (Template alignment, the universal claim rule, materialization), §10 (data model / API), and Appendix A (round-trip equality, write order rule 11, conformance test outline).

**Migration:** mechanical and total. The `#` sigil is unchanged, so **no GDX document requires any edit** — every serialized predicate value is byte-identical before and after, and no parser's accept/reject behavior changes. Only artifacts that name the field need updating: an object model's `Rel` property → `Predicate`; a parser's `RelContent` production → `PredicateContent`; a path implementation's `RelSegment` → `PredicateSegment`; syntax-highlighting grammars targeting the `*.rel.gdx` TextMate scopes → `*.predicate.gdx`. Companion documents are updated in lockstep: Standard Grammar v0.15, Path Expressions v0.9, Compact Form v0.12, Cookbook v0.21.0.

### v0.26.0 — Durable identity field renamed `Anchor` → `Id`

This revision renames the durable machine-identity field and completes the identity/naming separation begun in v0.25.0. It is a breaking change, admissible pre-1.0. No serialized `&token` value changes; the `&` sigil is unchanged.

**(60) The durable machine-identity field is renamed `Anchor` → `Id` (full sweep).** The field renamed `Key` → `Anchor` in v0.24.0 and recast as the durable machine identity in v0.25.0 (entry 56) is now renamed `Anchor` → `Id`. The rename follows the field's essence: the field determines *which enduring element this is* — persistence binds to it, edge substance is determined by it, and changing it **re-identifies** the element — and "Id" names that identity-establishing role directly, where "Anchor" named only the downstream consequence of being a reference target. The sweep is total across the specification family: the field `Anchor`→`Id`, and the reference machinery in parity — `AnchorToken`→`IdToken`, `AnchorStartChar`→`IdStartChar`, `AnchorRef`→`IdRef`, `NameAnchorRef`→`NameIdRef`, and the spelled-out grammar productions `AnchorReference`/`NameAnchorReference`→`IdReference`/`NameIdReference`. The `&` sigil is **unchanged**: it continues to introduce both the field and the `IdRef` reference literal (`&alice`, `&7f3a2b9c-…`, `@Base&id`). The reference-base production `Base` and its `BaseRole` set are unaffected — they were freed from the name `Anchor` in v0.24.0. The "anchor" addressing metaphor survives only as explanatory prose (an `IdRef` performs scope-relative, anchor-style lookup), never as a production name. Together with the v0.25.0 `Id`→`Name` rename of the descriptive field, the identity model is now `Name` (descriptive) / `Id` (durable machine identity) / `--type` (schema claim). **Migration:** mechanical and total — rename the field and any `Anchor…` reference-literal terminology to the `Id…` forms; serialized `&token` values do not change, so no document requires an edit for the rename itself.

**(61) §4.4.3 identifier-form-IRI scope clarified; §8.2.1 `Name`/`--type` reinforcement.** Two prose corrections ride with the rename. (a) The claim that the identity field admits "the full range of identifier schemes … IRIs" is narrowed: the `Id` token admits only *identifier-form* IRIs — clean path-style IRIs and CURIEs expressible in the identifier character set. An IRI requiring reserved characters (`?`, `#`, `&`, `=`) cannot be carried by the bare token and is out of scope for the field, mirroring Turtle's split between bare `PN_LOCAL` and bracketed `IRIREF`; a delimited form is deferred pending a concrete query/fragment-IRI use case. (b) §8.2.1 gains a paragraph clarifying that an untyped element's `Name`s are free identifiers carrying semantic weight on their own, while a `--type` claim shifts each `Name` to aligning with a type-defined slot — the two reinforce rather than duplicate, with responsibility migrating on type-claim.

**(62) Conformance layers renamed and flattened: Layer 1 / 2a / 2b → Layer 1 / 2 / 3.** The sub-lettered form (Layer 1 alongside a "Schema Conformance" umbrella containing Layer 2a and Layer 2b) is retired in favor of three flatly-numbered, independently-named layers: **Layer 1 — Representation Conformance** (unchanged), **Layer 2 — Structural Conformance** (formerly Layer 2a, "Template structural conformance"), and **Layer 3 — Constraint Conformance** (formerly Layer 2b, "Constraint-vocabulary conformance"). *Rationale:* the sub-lettered form implied Layer 2a and Layer 2b were minor variants of one thing sharing a parent, when the consequential split — stated in §2.2's own decision rationale — falls between (Layer 1 + old-2a) as the GDX-owned core layer and (old-2b) as the vocabulary-owned extension layer. The numbering fought the prose it sat next to. Flat numbering removes the false grouping without disturbing the owner-based rationale, which is unchanged. Layer 2's scope is also clarified to explicitly include @-Edge and REF reference resolution (§6.4.1, §6.15), which was already being labeled "Layer 2" in body text throughout the specification but was not previously named in Layer 2a's Appendix A.1 scope description (which enumerated only Template alignment). **Consequence:** Appendix A.4 ("Document Conformance") is corrected in the same pass — its prior "schema-conforming" claim bundled structural and constraint satisfaction into one undifferentiated, non-vocabulary-qualified verdict, inconsistent with A.1's careful vocabulary-qualification requirement for constraint conformance. A.4 now states structural conformance (Layer 2, vocabulary-independent) and constraint conformance (Layer 3, vocabulary-qualified) as separate claims, alongside the pre-existing, distinct "vocabulary-conforming" claim (§8.6, identifier-usage consistency — not renamed, and not the same concept as constraint conformance). Appendix A.7's test outline is updated: the "Schema validation tests" category is renamed "Structural conformance tests (Layer 2)," and a new "Constraint conformance tests (Layer 3)" category is added, since no such category previously existed despite Layer 2b/3 being a normatively defined rung. **Terminology note:** detailed revision history entries prior to this one use the retired Layer 2a/2b terms as originally written; they are not retroactively edited, consistent with this appendix's role as a historical record. **Migration:** documentation, tooling, and error messages referring to "Layer 2a" or "Layer 2b" should be updated to "Layer 2" and "Layer 3" respectively; no change to document content, grammar, or validation behavior — this is a naming and scope-clarity change only.

**(63) §4.4.5 corrected: a Template's root id does not confer @-edge targetability.** §4.4.5 previously stated that a root id (defined as occurring on "a document-root Object, REL, HEAD, or Template") "identifies an independent graph entity" and "MAY be the target of an @-edge" — without qualification. This directly contradicted axiom E5 (§6.4) and Rule 14 (§7.2), both of which close the @-Edge family to exactly three members (`@OBJ`, `@REL`, `@HEAD`) on the explicit grounds that only Object, REL, and HEAD are independent graph-entities; Templates are named in E5 itself as vocabulary-layer artifacts that are *not* independent graph-entities and are categorically REF-addressed (`%DEFOBJ`, etc.), never @-edge-addressed. The contradiction surfaced while evaluating a related question about `--type`/`#rel` resolution parity with the durable-id mechanism (v0.25.0, entry 57). **Fix:** §4.4.5 now states that root-id status (document-scoped, durable, survives rename) applies uniformly to all four root-eligible roles, but @-edge targetability is a strictly narrower property holding only for the three E5-enumerated roles; a Template's root id — like any interior id — is REF-addressed only. No grammar, wire form, or validation behavior changes: this corrects a prose contradiction, not a mechanism. **Open follow-on:** whether `--type` and `#rel` resolution should gain durable-id-based resolution paths (paralleling what @-edges already have for Object/REL/HEAD targets) remains an open design question, tracked separately. *(Resolved in entry 64.)*

**(64) `--type` and `#rel` resolution shifted from Name to Id.** The open question left by entry 63 is settled: reference resolution for `--type` (→ Template) and `#rel` (→ REL) now keys on the target declaration's **`Id`**, not its descriptive **`Name`**. *Rationale:* a reference is by definition a pointer to an identity, so it should resolve on the durable-identity field, not the field the model defines as non-durable (§3.1, §4.4.2). The decisive case is versioning: because a published Template/REL evolving `acme:swatch.v2` → `acme:swatch.v3` mints a new identity, a single field serving as both identity and descriptive label would force the "don't rename referenced identities" discipline and the "version by minting a new identifier" discipline to collide on one token — resolvable only by applying "don't rename" asymmetrically to exactly the field that also carries the version label. Splitting the two dissolves the collision: `Id` carries versioned identity and is the resolution key; `Name` carries a free human-facing label. This aligns `--type`/`#rel` with how @-edges already resolve Objects/RELs/HEADs (by Id, §6.4.1), and follows established practice (RDF/OWL resolve on IRI while `rdfs:label` floats; Protocol Buffers bind to field numbers while names change; capability/content-addressed systems bind to identity tokens). *Two distinct operations named explicitly:* resolution (locate the Template/REL, by Id) and slot alignment (bind instance children to the located Template's slots, by Name, with `Rel` as cross-vocabulary bridge) are now stated as separate steps throughout §8; they were previously blurred because both happened to key off the same token. *Scope of change:* this is a **reclassification, not a syntax change** — the authored form is unchanged (`--gdx:Person`, `#gdx:knows` are exactly as before); the token following `--`/`#` is now read as an `Id` reference rather than a `Name` reference. Sections touched: §3.1 (Type field), §3.2 (identifier-role reclassification; Template/REL grouped with entity-identifying roles; resolvability requires an Id), §4.3 (Type References), §4.4.2 (identifier-forms prose + table), §6.15 (REL identity is its Id; three-construct coordination; lightweight-undeclared-predicate property preserved — an undeclared `#rel` remains well-formed and simply does not resolve), §7.2 rule 9(c), §7.3 (Template/REL MUST carry an Id specifically), §8.1, §8.2 (resolution keys on Id; "type identity is nominal, not structural" re-anchored from Name to Id), §8.2.1 (alignment framed as the post-resolution Name-keyed step), §8.5.2 (resolution algorithm rewritten to match Template Ids, with a "why Id, not Name" rationale block), §8.5.3, §2.2 and Appendix A.1/A.7 (Layer 2 scope and tests). **Migration:** a pre-existing Template or REL that carried a single identifier in what was formerly Name position is read under the new model as carrying that identifier as its `Id`; documents therefore require no edit for the reclassification itself. Authors who wish to carry both a stable identity and a separate mutable label may now add a descriptive `Name` alongside the `Id`. Tooling that indexed Templates/RELs by Name for `--type`/`#rel` lookup MUST re-index by Id.

**(65) Unifying resolution-sigil principle stated (clarification, no mechanism change).** Following the `--type`/`#rel` shift to Id resolution (entry 64), a natural question is whether @-edge resolution should likewise change — e.g. making the bare `@bob` form resolve by Id, or renaming the edge prefix sigil to `&` for surface symmetry (`<&OBJ knows : &bob>`). The evaluation concluded no mechanism change is warranted, and the appearance of inconsistency is resolved by stating a principle the spec had left implicit: **resolution mode is chosen by the resolution sigil, uniformly — `@` = by Name, `&` = by durable Id, `$` = by path — everywhere a reference is resolved (@-Edge Resources, REF Resources, composed forms).** Unlike Templates/RELs (which are id-only because name-resolution of a vocabulary artifact has no use case), @-edges legitimately need both modes — `@bob` for local same-document convenience, `&bob` for durable cross-document links — and both remain first-class (§6.4.1). §4.2.6 now states the principle and disambiguates two things that read as inconsistencies but are not: (a) the `@` in an @-edge *prefix* (`@OBJ`, a family marker) is a different role of the character from the `@` of name-resolution in an @-edge *Resource* (`@bob`) — the edge family is fixed by the prefix while the target's resolution mode is chosen per-reference by the Resource's sigil; (b) `--type`/`#rel` carry a *bare* identity token resolved by Id at the field level, which is a separate mechanism from the sigilled reference literals, not `@` "meaning Id" in those positions. §4.4.2 cross-references the principle. Options considered and rejected: making `@` mean Id and minting a new name sigil (inverts an established, load-bearing meaning of `@` across the whole reference grammar for zero capability gain); renaming the edge prefix sigil to `&` (conflates the prefix-position marker with the id-field sigil §4.1.1 keeps separate, only achieves surface symmetry in the id case while the name case stays asymmetric, and reopens the closed @-Edge family enumeration E5/Rule 14 for no semantic change). §6.4.1 additionally gains a SHOULD-style nudge preferring the `&id` edge-target form for durable and cross-document edges (name-addressed targets bind to the non-durable `Name` and break under rename; id-addressed targets bind to the durable `Id` and resolve cross-document when globally-resolvable), reserving `@name` for local same-document convenience — mirroring the existing Id-over-path preference in §4.2.6. No grammar, wire form, or validation behavior changes; the nudge is a recommendation, both forms remain first-class.

### v0.25.0 — Identity/naming separation; the `HEAD` persistent-aggregate role

This revision lands the Phase 1 identity/naming separation and introduces the `HEAD` role. Both are breaking changes, admissible pre-1.0. (Terminology note: this entry describes the v0.25.0 state, in which the durable field was named `Anchor`; that field was renamed `Anchor` → `Id` in v0.26.0.)

**(55) The `Id` field is renamed to `Name` and recast as descriptive, not durable.** The identity/naming field `Id` becomes `Name` throughout the specification family, along with its grammar tokens (`NameRef`, `NamePathRef`, `NameAnchorRef`, `NameSegment`, `NameStartChar`, `NameContChar`, and the corresponding `*Reference` productions). `Name` is the element's descriptive name — used for Template slot alignment, path and `@name` resolution, and structural reference — and is explicitly **not durable**: renaming an element does not change its machine identity. **Migration:** rename the field and any `IdRef`/`Id…Ref` reference-literal terminology to the `Name…` forms; document content is otherwise unchanged.

**(56) `Anchor` becomes the durable machine identity.** The `Anchor` field (introduced as a rename of `Key` in v0.24.0) is recast as the element's durable machine identity — the token that persistence and durable graph relationships bind to. Changing an Anchor **re-identifies** an element; changing a Name merely renames it. The `AnchorToken` grammar is unchanged: its continuation set already admits IRIs, CURIEs, GUIDs, and hierarchical locals, so a durable identity may be written in any of those forms (only the leading-`/` path form remains reserved). §4.4.2/§4.4.3 move the "canonical globally-resolvable scheme" role from the descriptive Name to the durable Anchor. §4.4.5 adds the root-anchor/interior-anchor distinction and a global-resolution tier for globally-resolvable (IRI/CURIE) anchors; an element MUST carry an Anchor to be an `AnchorRef` target, and a persistence profile MAY require Anchors on stored entities.

**(57) An @-edge MAY address a root entity by durable Anchor; targets tightened to root-level entities.** §6.4 axioms E1/E5 and the Resolution rule are revised: an @-edge's Resource may address its target by `Name` (`@identifier`) or by durable identity (`AnchorRef`, `&anchor`) when the anchor is a **root anchor** resolving to an independent graph entity of the declared role. Edge targets are now explicitly root-level entities only; interior anchors, `$path`, and the composed `@Base&anchor` / `@Base$path` forms remain Reference (REF) territory. E6 is recast so the **Anchor** is the edge's durable substance and the `Name` merely names it (previously the descriptive field carried the substance role).

**(58) New `HEAD` role — a persistent aggregate head (§6.17).** `HEAD` is a data-layer, root-eligible, independently-addressable container representing the persistent aggregate a document carries. It holds exactly one **Body** — an Object or REL declaration (the entity roles) — plus named typed metadata **slots** (Properties, Records) and adjuncts (Extensions, Annotations). The Body is identified structurally, as the sole entity-role child (no Name/order/Template tie-breaker). Axioms H1–H9 govern its composition, ownership, extraction, addressability, and Body replacement. A HEAD's Anchor identifies the aggregate (a root anchor), not automatically its Body subject; interior anchors are REF-addressable only. A HEAD MUST NOT nest another HEAD, and appears only at the document root, as Package/Group payload, or as a VAL occupant.

**(59) `HEAD` family additions reopen the closed prefix vocabulary.** The closed-vocabulary guarantee binds implementations, not the specification; while pre-1.0, a revision may add a prefix for a genuinely new role. This revision adds the `HEAD` base prefix, the `@HEAD` @-edge (the @-Edge family is now three members — `@OBJ`, `@REL`, `@HEAD` — E5 unchanged in principle: each targets an independent graph entity), the `DEFHEAD` Template prefix (8th DEF form), and `HEAD`/`DEFHEAD` role markers in the reference-literal `BaseRole` set. `%HEAD` follows automatically from the generative `%` family. §5, §5.2, §5.3.2, §6.4, §6.14, §6.17, §7.1 (matrix column + row), §7.2 (root rule; Object-exclusion; new rule 2a), §9, the Grammar, and the Path specification are updated accordingly.

### v0.24.0 — `Key` field renamed to `Anchor`; reference-base production renamed to `Base`

(54) **The `Key` field is renamed to `Anchor` throughout the specification family, and the reference-literal `Anchor` production is renamed to `Base`.** This is a pure terminology change: no semantics, no grammar shape, and no document content changes. Every construct behaves exactly as before under a different name.

- **Rationale.** The field is, and since v0.22.0 has purely been, a scope-local, opaque, location-stable reference target — precisely what every neighbouring format calls an *anchor* (YAML `&anchor`, JSON Schema `$anchor`, HTML fragment anchors). The name `Key` imported two wrong intuitions from readers' backgrounds: a relational identity constraint (XSD `xs:key`/`xs:keyref`, database keys) and a dictionary lookup key (JSON object keys) — neither of which the field is. The v0.22.0 claim-rule exclusion severed the field's last tie to schema alignment, leaving the name as the only remaining source of confusion. Renaming pre-1.0 is the cheap window.

  > *Superseded: v0.25.0 promoted this field from reference target to durable machine identity, and v0.26.0 renamed it `Anchor` → `Id`; the fragment-anchor rationale above reflects the v0.24 concept only.*

- **Field and token renames.** `Key` → `Anchor`; `KeyRef` → `AnchorRef`; `NameAnchorRef` → `NameAnchorRef`; `KeyToken` → `AnchorToken`; `KeyStartChar` → `AnchorStartChar`. In the Standard Grammar, `KeyReference` → `AnchorReference` and `NameAnchorReference` → `NameAnchorReference`. The `&` sigil is unchanged and continues to introduce the field and the anchor-mode reference literal.

- **The reference-base production is renamed `Anchor` → `Base` (with `AnchorRole` → `BaseRole`).** The reference grammar previously used `Anchor` for the `@`-resolved *starting element* of a composed reference (`@Anchor$path`, `@Anchor&key`) — a different thing from the field. Renaming the field to `Anchor` would have collided head-on with it. `Base` is the more honest name for that production regardless: it is the element a composed reference resolves *from*. Composed references now read `@Base&Anchor` — the `@` portion establishes the base scope, the `&` portion names the anchor within it.

- **Not renamed.** The metadata channel's key/value pairs (§4.8) keep the word *key* — a `MetaKey` is a KVP key, not an anchor, and the two concepts are deliberately distinct. Ordinary English uses of "key" (RFC 2119 "key words", "key-value store") are likewise untouched.

Migration: mechanical and total. Documents are unaffected — the serialized form (`&name`) does not change, so **no GDX document requires any edit**. Only tooling that names the field in an API surface (an object model's `Key` property, a parser's `KeyToken` production) needs the rename. Companion documents are updated in lockstep: Standard Grammar v0.13, Path Expressions v0.7, Compact Form v0.10, Security Considerations v0.16, and the non-normative companions.

### v0.23.0 — Realization metadata channel (`{...}`)

(53) **A per-element metadata channel is added: a brace-delimited block of flat key/value pairs, written last, carrying out-of-model carriage annotation** (persistence identifiers, stream/instance identifiers, delta-handling state). The channel fills a real gap — previously the only homes for such information were Extensions (model content, wrong: they travel with equality, signing, and round-trip) or a reserved-name hack in the data namespace (the CouchDB `_id`/`_rev`, Mongo `_id`, OData `@odata.etag` pattern, with its documented leakage and collision costs). The design mirrors USD's metadata dicts and the HTTP header/body split: a lexically distinct, structurally ignorable channel.

- **New §4.8 (Metadata).** Defines the channel: out-of-model status as a Layer 1 structural fact (§4.8.1), grammar (§4.8.2), the representational-not-semantic typing boundary (§4.8.3), and positions/persistence/signing consequences (§4.8.4). Syntax: `{ key = literal, key = literal }` — keys are identifiers (CURIEs admitted for namespacing), values are the five Resource-literal value-kinds (no references), `=` separates key from value and `,` separates pairs. The channel is deliberately impoverished (flat, no nesting, no elements, no references, no semantic typing); the poverty is what makes the not-data claim credible and routes richer needs to Extensions or Records.

- **Element tuple and field model updated (§3, §3.1).** The element tuple gains a trailing `Metadata?`; the §3.1 field table gains a `Metadata` row explicitly marked out-of-model. The six model fields are unchanged; metadata is set apart as a channel, not a seventh model field.

- **Field order and lexis (§4.1, §4.1.1).** Write order becomes `Prefix · Anchor · Rel · Name · Resource · Type · Metadata`; the general form and the sigil/separator table are updated (`{ }` delimit the block). Trailing position lets a reader or stripping tool consume all model content before the annotation.

- **Persistence and conformance (§10.2, §A.2).** §10.2 notes that store-native columns (persistence id, row version, delta state) are the at-rest form of the metadata channel and sit outside the round-trip contract. §A.2 adds metadata to the MAY-normalize set with an explicit out-of-model note: adding, altering, or dropping metadata does not affect representation-conformance, which ranges over model content only. The canonical form (§A.5) excludes metadata, so signatures over canonical content cover model content only.

Migration: purely additive. No existing document changes; documents with no `{...}` block are unaffected. Implementations that round-trip model content remain conforming; those that wish to carry metadata gain a defined channel. The Compact and Binary Form companions SHOULD define a flat key/value metadata block aligned to §4.8; a realization MAY omit the channel and remain model-faithful.

### v0.22.0 — Anchor field: claim-rule exclusion, unified token grammar, embedded-Object scope

(52) **Three corrections to the Anchor mechanism, closing a materialization defect and two underspecifications.** Findings from a red-team review of the Anchor field against prior art (JSON Schema `$id`/`$anchor`, YAML anchors, `xml:id`, protobuf field numbering).

- **`Anchor` removed from the universal claim rule (§8.2.3, §8.2.4, §8.2.1).** Templates could previously declare a `Anchor` value on a slot, reconciled by the claim rule and written into instances by materialization. This was incoherent: Anchors are scope-unique (§4.4.5) while Templates are reusable shapes, so a Template-declared Anchor materialized into two same-typed instances within one Object scope produced an Anchor collision — a malformed document generated from conforming inputs by a RECOMMENDED operation. The claim-bearing field list is now `Rel`, nested `--type`, and default `Resource`; a normative exclusion paragraph in §8.2.3 records the rationale (Templates MUST NOT declare a `Anchor` on a slot). This removes the last residue of the pre-v0.11 Template-slot-alignment role of Anchors (entry 7).

- **Anchor token grammar unified; the “numeric form” framing removed (§4.4.3, §4.2.6, §4.4).** The Anchor field previously admitted two forms — standard identifiers and all-digit “numeric Anchors” — which left digit-leading mixed tokens (GUIDs such as `7f3a2b9c-…`, already used as examples in §4.2.6 and §4.4.3) formally admitted by neither form. The Anchor token is now a single grammar: an identifier token whose start set additionally admits digits (`AnchorToken ::= (ALPHA | DIGIT | "_") NameContChar*`). The relaxation is lexically safe because Anchor tokens are always `&`-introduced, so the digit-start/numeric-literal ambiguity behind the `NameStartChar` restriction cannot arise. Anchor tokens carry no numeric interpretation; comparison remains ordinal (`&01` ≠ `&1`). Authority for `AnchorToken` moves from `GDX-Path.md` into §4.4.3 (the field's home); `GDX-Path.md` retains `PathExpression` and the resolution algorithms and MUST be aligned to the §4.4.3 grammar in its next revision.

- **Anchor scope pinned for embedded Objects; single-scope lookup made explicit (§4.4.5).** An Object occupying a VAL slot opens a fresh Anchor scope: its interior Anchors are scoped to it, while its own Anchor belongs to the host's scope. `AnchorRef` resolution consults exactly one scope — no outward walk, no shadowing, no fallback — and cross-boundary addressing uses `NameAnchorRef`. Previously the nearest-enclosing-container rule left the VAL-occupant case implicit and the single-scope discipline unstated, inviting divergent lexical-scoping implementations.

Migration: Templates that declare `Anchor` on slots MUST remove the declaration (instances carry their own Anchors). Documents using digit-leading GUID Anchors — previously present in the specification's own examples but admitted by neither lexical form — become formally valid. No other document changes.

### v0.21.0 — Matrix/prose consistency pass; Template placement pinned; `%PKG`/`%GRP` confirmed

(51) **Hygiene revision resolving the internal contradictions accumulated across the v0.11–v0.13 reworks, in preparation for implementation conformance work.** No new constructs; several rules are clarified or pinned where prose and the §7.1 matrix disagreed. Sub-items:

- **Stale Extension restriction removed (§7.5, §6.14).** §7.5 still rejected "an Extension appearing outside a Template parent" and §6.14 still claimed Templates were "the only role" with Extension children — both leftovers from before the adjunct-Extension broadening (v0.11 entry 38), contradicting §6.10 and the matrix. The §7.5 bullet is deleted (the general matrix bullet covers Extension placement); §6.14 is corrected.
- **Qualifier children (§6.9).** Prose said "Annotations only"; the matrix admits Extensions and Annotations. Resolved in favor of the matrix, consistent with the adjunct-Extension principle: Qualifiers admit Annotations and Extensions.
- **Set row admits Record (§7.1).** The matrix Set row omitted Record, contradicting `REC*` (§6.13) and rule 6. Record added.
- **Block containment widened to REL (§6.5, §7.2 rule 3).** Rule 3 said Object-or-Block only, contradicting the REL row and §6.15's admitted-children list (v0.13 widening). Rule 3 and §6.5 now name Object, Block, and REL (and `DEFOBJ` via rule 9).
- **Template and Package child columns added; Template row removed (§7.1, rule 9(c)).** The matrix previously could not express "Package admits Templates" or the root rule's Template/Package eligibility (no columns), while carrying a single Template *row* that contradicted rule 9 (one row cannot serve `DEFOBJ`, `DEFREC`, and the Property Templates, whose base rows differ). Resolution: a `DEF…` element's *children* are validated by its base role's row (rule 9 transparency — so `DEFOBJ` admits Blocks exactly as Object does); its *placement* is fixed by the new Template column — Package and Group payload and the document root only. New rule 9(c) states the placement rule explicitly: declarations live at declaration positions; data-layer nesting of `DEF…` (e.g., a `DEFREC` inside an Object) is malformed.
- **REF admitted under Package and Group (§7.1, §6.16).** The matrix omitted REF from the transport rows while §6.16 said REFs follow the Property row (and Property is admitted there) — REFs are useful as transport metadata handles (manifest entries, correlation pointers). The rows gain REF; the §6.16 admitting-parent list is corrected to the full set (it had also omitted Set and REL).
- **`%PKG` and `%GRP` confirmed as REF-family members (§5.2, §5.3.3, §6.16).** The generation rule ("% wraps any layer-1 role-prefix") produces them, and the §4.2.6 anchor-role set already included PKG and GRP, but the family enumerations omitted them. They are now listed, with a lifecycle note: transport wrappers are transient, so such REFs are meaningful within the transport context that carries them and SHOULD NOT be persisted beyond it.
- **Example-annotation marker normalized (` -- ` → ` ← `).** Example blocks used ` -- ` as an inline annotation marker — visually colliding with the `--` Type sigil and producing non-parseable example lines. All example annotations now use ` ← `, the marker §6.10's examples already used. GDX itself remains comment-free (§4.6).
- **Mechanical staleness:** §8 status note renumbered (pre-v0.17 "9.1–9.5" → "8.1–8.5"); Appendix A.7's matrix reference corrected (§8.1 → §7.1) and its suffix enumeration completed (`bigint`, `d`/`d32`/`d64`/`d128`); §6.12's "for v0.9 conformance" version pin dropped.
- **`%KIND*` pinned to REF-to-Set; the Set-of-REFs reading removed (addendum).** §6.16's example had given `%KIND*` two readings (children = Set of REFs; Resource = REF to a Set). Resolved: only the REF-to-Set reading exists — `%STR*` is a REF resolving to a `<STR* …>` element; multiple handles are sibling REFs. Consequently `%KIND*` is valid only where the wrapped Set prefix exists (value primitives, REC, modifier Sets): `%DEF…*`, `%REL*` (Templates and RELs are root-level declarations — a Set of them does not make sense), `%OBJ*`, and `%@OBJ*` are malformed. §5.2, §5.3.3, §6.16, rule 13 updated; the Set row's REF admittance (a v0.13 artifact of the removed reading) is withdrawn from the matrix.
- **§8.2.4 example aligned with the absent-slot rule (addendum).** The materialization example showed a Template default materializing an *absent* slot into existence, contradicting the normative "missing slots are not added." The example now shows the `locale` slot present-but-null in the authored instance; new prose states the rationale (the instance is the reality; absence may be deliberate; materialization refines what is present and never resurrects what is not) and distinguishes creation-time *instantiation* (tooling imparts defaults into a new instance) from materialization.
- **Rule 16 aligned with v0.20 (addendum).** §7.2 rule 16 still said an @-Edge "MUST carry a `#rel` predicate" — missed in the v0.20 empty-rel pass. Corrected: the field may be empty per E4/§6.4.2.
- **§7.4 Set-resource contradiction resolved (addendum).** The five family bullets listed Set forms (`STR*`, `INT*`, …) as resource-carrying while the closing paragraph correctly listed Set among the no-Resource roles (and §6.13 defines a Set's content as its members). Set forms removed from the family bullets; an explicit no-Resource bullet added for Sets.
- **§5.4 stale `@`-composition sentence corrected (addendum, found during implementation conformance).** §5.4 still said "the reference operator `@` may prefix any modifier-base composition: `@.STR`, `@_BOOL`, `@NSTR`" — a pre-v0.13 leftover contradicting rule 14 and axiom E5 (the @-Edge family is closed at two members). Corrected to the `%` sigil, which is the operator that wraps modifier-base compositions.

Migration: none for documents. One previously-underspecified case is now explicitly malformed (a `DEF…` element nested in a data-layer position, per rule 9(c)) and one previously-contradicted case is now explicitly valid (Extensions outside Templates, Record members in `REC*` Sets, Blocks under REL, REFs under transport wrappers) — implementations should re-derive their composition tables from the §7.1 matrix as revised.

### v0.20.0 — Empty rels on @-edges (the existence/specification split)

(50) **An @-edge's `#rel` field MAY be empty — the relationship exists by role, undefined as to nature.** Previously E4 made the predicate mandatory on every @-edge. This revision splits what that rule had fused: the *role* (`@OBJ`, `@REL`) asserts that a relationship **exists** — an @-edge is, by its role, a relationship — while the `#rel` field **specifies** what the relationship is, and may be empty. An edge with no `#rel` parses to a null Rel, is well-formed, and round-trips as empty; no special syntax and no distinct construct are involved. The empty rel is never ambiguous about whether a relationship exists (the role settled that); it is silent only as to the relationship's nature. Later refinement fills the field on the same edge — edges are identity-bearing entities (E6), so the edge's identity and any references to it survive refinement; nothing is created or replaced.

The motivating need: an edge must sometimes be created before the form of the relationship is known (real-time capture, pending classification, a connection observed before its nature is determined). Forcing a fully-specified rel at creation time means inventing a placeholder or failing to capture the connection; both are worse than recording "connected, nature to be determined."

Normative changes:
- **§3.1** — the existence/specification split stated at the model layer: role asserts existence; Rel specifies nature and may be empty (null).
- **§4.1.1** — sigil tightness restated: a bare sigil is malformed everywhere; an empty field is expressed by omitting the sigil.
- **§6.4 E4** — rewritten from "predicate is mandatory" to "role asserts existence; `#rel` specifies nature and MAY be empty." The construct-discrimination function the mandatory field once served is obsolete since the v0.13 sigil partition (`@` is edges, `%` is REFs). The empty rel is not an idiom for permanent type-free adjacency — that remains a designated predicate value.
- **§6.4 E6** — identity with an empty rel is well-formed and is the canonical capture-first pattern.
- **§6.4.2 (new), "Undefined Relationships — the Empty Rel"** — the split, the motivation, the refinement model (same edge, field filled; `Name`/`Anchor` RECOMMENDED for addressability), and the three disciplines: queryable-as-undefined (MUST), schema-may-require-specification (vocabulary constraint, §8.4), staleness-is-tooling. Empty rels are a transitional state — easy to create, easy to find, easy to require resolution of.
- **§6.4 identifier table, §5.3.2** — `#rel` is OPTIONAL (empty = undefined nature).
- **§7.5** — a conforming parser MUST accept an @-Edge element with no `#rel` field.
- **§8.2.3** — an empty instance rel is the instance-silent case of the universal claim rule: a Template-declared predicate supplies the name (case 3) and materialization (§8.2.4) fills the field on the same edge; a vocabulary constraint may instead forbid undefined relationships (Layer 2b).
- **Appendix A.2 / A.7** — an empty Rel round-trips as empty (not invented, defaulted, or dropped); test-suite outline updated.

Migration: none. The change is additive permissiveness — documents previously rejected for a missing edge predicate become well-formed; no existing well-formed document changes meaning.

### v0.19.0 — REF as value-resolution; link-construct rationale recorded

This revision reconciles the Link-Types design memo (REF/EDGE, 2026-05-23) against the v0.12–v0.13 revisions that implemented its sigil reallocation. Most of the memo had already landed: `@` is the edge sigil, `%` the reference sigil, embedding is a role, edge targets are role-explicit and name-addressed only, REL-to-REL axioms are edges. The memo's "EMBED role" is the VAL role (§6.11) under its adopted name; the memo's open verification item — that the role form preserves everything the `%`-embedding sigil expressed — was discharged by the v0.12 VAL design (two-level identity, closed occupant enumeration; changelog entry 40). Three items from the memo are integrated here:

(47) **§6.16 reframed: REF is GDX's value-resolution construct.** The section lead now defines a %-Reference by what it asserts — "the value here is the value of the resolved target" — with the slot-filler/typed-handle description retained as its structural realization. Axiom R1 is reworded to layer the two views instead of opposing them: what the slot *stores* is the address (the representation-layer content that serializes, signs, and round-trips per A.2); what the slot *means* is the resolved target (dereferencing yields the target element and, for value-Property targets, its value). The prior "never a value-kind-to-fetch" sentence, which denied the value-resolution reading outright, is replaced. Two clarifications from the memo are adopted: REF is defined by value-resolution, *not* by "non-identifiable targets only" (interior fields are the most common use, not the definition); and the capability boundary is the conceptual boundary — REF-into-a-field is coherent, EDGE-into-a-field is incoherent, which is the structural evidence the two link constructs are genuinely different. A non-normative pointer on choosing REF vs @-Edge in borderline cases routes to the Primer and Cookbook. The §6.16 summary paragraph is aligned. No grammar, vocabulary, composition, or conformance requirement changes.

(48) **§5.3.2 ADR: the `@` sigil marks the @-Edge family.** Records the three grounds for the v0.12–v0.13 sigil reallocation (origin: the edge is GDX's original link construct; frequency: the primary use cases are edge-shaped; centrality: GDX is a property graph with a light ontology layer) against the rejected alternative of keeping `@` on references, so the reallocation is not mistaken for arbitrary churn.

(49) **§6.4: both endpoints are role-explicit.** A new paragraph makes explicit what the model implied: the source endpoint's role is self-declared by the containing element's prefix, the target endpoint's role is declared by the @-edge prefix and verified at resolution (E1), and any source/target combination admitted by the composition matrix is expressible. The same paragraph states why interior (`$path`/`&key`) addressing is barred at edge endpoints: an interior has no role-declaring definition for the endpoint claim to verify against.

Migration: none. Documents and implementations conforming to v0.18.0 remain conforming.

### v0.18.0 — §1.1 reframed around model primacy and realizations

§1.1 (What GDX Is) is rewritten to lead with the model/realization relationship and the document's role relative to it. The opening now states explicitly that the model is the primary, authoritative thing and that the text form, binary form, and in-memory form are *realizations* of it — concrete forms the same abstract content takes — rather than co-equal "representations." A second paragraph makes the consequence explicit: the specification defines a model together with the rules a realization must satisfy to carry it without loss, and conformance (deferred to Appendix A) is layered. The orienting framing — "GDX is not, at bottom, a file format; it is a model, and a realization conforms by carrying that model faithfully" — is introduced here and developed fully in the GDX Primer. This sharpens the model-primacy that §3's intro (the data model is the single authoritative content every realization faithfully renders) already stated normatively; §1.1 now introduces it at the top rather than leaving it to §3. No normative semantics change; the conformance definition in Appendix A is unchanged and authoritative.

### v0.17.0 — §1.4 removed; §3 stub removed and sections renumbered

Two cleanups completed the spine/primer separation begun in v0.16.0. No normative semantics change; documents and implementations conforming to v0.16.0 remain conforming.

- **§1.4 (Where GDX Fits) removed.** The applicability discussion — a "well-suited to / not the right tool for" use-case enumeration — was editorial positioning, not a normative requirement, and was the only such content in the document. It is not replaced; a specification adjudicates conformance and does not prescribe where the format should be applied. The former §1.5 (Scope of This Document) is renumbered §1.2, closing the §1.2/§1.3 gap the v0.16.0 split had left in §1.

- **§3 relocation stub removed and sections renumbered.** v0.16.0 retained an empty §3 slot (a "moved to the Primer" notice) to preserve section numbering. That stub is now removed and the following sections renumbered to close the gap: the former §4–§12 become §3–§11. The mapping is a uniform decrement by one for all sections at or above the old §4:
  - §4 Abstract Data Model → §3
  - §5 Canonical Text Form → §4
  - §6 Prefix Vocabulary → §5
  - §7 Element Roles → §6 (the REF genus split and proof-by-collapse, formerly §7.16, is now §6.16; the @-Edge family, formerly §7.4, is now §6.4)
  - §8 Composition Axioms → §7
  - §9 Schemas and Validation → §8
  - §10 Transport Semantics → §9
  - §11 Data Persistence → §10
  - §12 Open Issues → §11
  All internal cross-references and the table of contents were updated accordingly. **Companion documents that cite specification sections by number (the Path specification, the Cookbook, and any others) must re-point their references using the mapping above.** Appendix B entries below this one are frozen historical records and retain the section numbers that were correct at the time each was written.

### v0.9.7

§1 (Introduction) restructured into §1.1 What GDX Is, §1.2 Existing Approaches, §1.3 GDX Design Goals, §1.4 Where GDX Fits, §1.5 Scope. Conventions and Terminology promoted back to top-level §2, scoped to term definitions only (Core Terms, Conformance Layers, Vocabulary Terms, Identifier Schemes). The GDX Element and Core Data Model renumbered to §3 and §4. §6 renamed to "Element Kinds." Field Sigils and Separators (previously in §2.7 of Conventions) absorbed into §3.4. No normative semantics change.

### v0.9.8

The technical term "Kind" (naming the closed enumeration of Object, Record, Edge, etc.) renamed to "Role" throughout. "Kind" was ambiguous against generic English usage and competed with "value-kind." §6 renamed from "Element Kinds" to "Element Roles"; §6.3 from "Kinds in Detail" to "Roles in Detail." §4.1 renamed from "Field Roles" to "Element Fields" to avoid collision with the new technical term; its column header changed from "Role" to "Purpose." The §3.4 sigil table column header changed from "Role" to "Purpose" for the same reason. Sub-subsection numbering in §4.3 corrected from the stale §3.3.x to §4.3.x. The term "value-kind" (the value-category of a Resource) is preserved unchanged; only the structural-position concept renamed. No normative semantics change.

### v0.9.9

Sharpened the conceptual / data-model / text-form boundary across §3, §4, §5. Each section now has a distinct focus, signaled by its title: §3 "GDX Concepts" defines what GDX expresses; §4 "The GDX Abstract Data Model" defines what an implementation represents at runtime; §5 "Canonical Text Form" defines how elements are written. Substantial content moved between sections to eliminate the three-way overlap that had accumulated. The Sigils and Separators subsection moved from §3.4 to §5.1.1 (sigils are textual mechanics, not conceptual). The Real-Number Representation subsection from §4.3.2 merged into §5.2.3 Float Literals (suffix mechanics are textual). The two textual forms of null values (bare and empty-value) moved from §4.3.4 to a new §5.1.3, while the three-state Property semantics (Absent/Null/Present-with-value) remain in §4. A new §3.4 "The Implicit Parent-Child Relationship" promotes a conceptual point previously buried in §3.2's closing paragraph. Cross-references throughout the spec updated accordingly. No normative semantics change.

### v0.9.10

Corrections: (1) §8.4 Resource Rules erroneously listed DEF prefixes (`DEFSTR`, `DEFINT`, etc.) as Resource-bearing; Templates declare a contract for instances and do not carry an instance value themselves. The DEF prefixes have been removed from the resource-family bullets and added to the list of roles that do not carry Resources. (2) Appendix C.2 was reframed from "Reference Cycle Detection" (a generic implementation-correctness concern) to "Reference Cycle Exploitation," emphasizing the adversarial framing consistent with the rest of Appendix C. (3) Several Quick Start examples in Appendix D (§D.1, §D.2, §D.3, §D.4, §D.6, §D.7, §D.8) were updated to wrap their content in an Object or Template root; the previous examples placed bare Properties, Records, or Sets at the document root, which violates the conformance requirement that a document's root MUST be an Object, Template, REL declaration, or Package (§8). No normative semantics change.

### v0.10.0

Substantial changes:

(1) **Reference operator `@` added.** The `@` prefix produces typed references, joining the existing modifier vocabulary. The `@KIND` family composes universally with role bases and modifier-bearing bases (subject to a `@@` prohibition: references cannot target other references). The composition reads as "a reference to a KIND-element." Closed-vocabulary expansion: the §6 specification describes the composition pattern rather than enumerating every cell; valid `@KIND` prefixes are derived from the pattern. This adds the reflexivity primitive — any addressable element can be referenced by any other element through a typed pointer.

(2) **Set notation moved to suffix.** The Set marker `*` is now a suffix: `STR*`, `REC*`, `*INT` notation is replaced by `INT*`. This is a breaking change. The suffix position reflects Set's structural distinction from the refinement modifiers — `*` is value-kind-redirecting (creates a collection) rather than value-kind-preserving. The suffix also unlocks compositions previously forbidden by the no-modifier-stacking rule: `.STR*` (Set of Qualifiers), `_INT*` (Set of Extensions), `@STR*` (reference to a Set) are all valid.

(3) **§3 trio framing added.** New §3.6 "Embedding, Referencing, and Graph Relationships" articulates the three distinct mechanisms for involving an addressable element from within another: `%X` for inline embedding, `@X` for typed references, EDGE for graph statements. Each has a distinct structural shape and use case.

(4) **§6 restructured around the composition pattern.** The §6 intro introduces the prefix pattern `[@?][refinement-modifier?][base][*?]`. §6.1 (Canonical/Minified Forms) and §6.2 (Base Vocabulary) cover the core role vocabulary. §6.3 (Special Operators) introduces the `*` suffix and `@` operator. §6.4 (Refinement Modifiers) covers `.`, `_`, `%`, `N`. §7 (Roles in Detail) is the detailed per-role treatment, renumbered from old §6.3.x with `@KIND` added as §7.16. The base vocabulary is grouped by category: value primitives, structural roles, declaration roles, transport roles.

(5) **Reference literal grammar reserves `$` for path expressions.** The reference literal grammar accepts `@Identifier` (normative in this revision) and reserves `$PathExpression` for a future revision. Path-mode resolution is an open issue (§12).

(6) **§7.4 EDGE clarified.** A note distinguishes EDGE (structured graph-statement element with its own children) from `@OBJ` (leaf-like typed pointer). Both carry references to Objects but have different structural shapes.

(7) **§8.1 Composition Matrix expanded.** New Reference column and row reflect the leaf-like nature of `@KIND` elements (Qualifiers and Annotations as children only). REL and Template rows admit Reference children for vocabulary metadata.

(8) **§8.2 rules updated.** Rule 12 reframed to describe the refinement-modifier-non-stacking constraint precisely. New rules 13 (Set as suffix), 14 (universal `@` composition), 15 (`@@` prohibition), 16 (References are leaf-like).

(9) **Migration impact.** All `*PREFIX` notation in existing documents must migrate to `PREFIX*`. The `@KIND` family is additive and does not affect existing documents. EDGE is unchanged. Templates and RELs are unchanged.

(10) **Appendix split.** The previously-included Appendices B (Format Comparison), C (Security Considerations), and D (Quick Start) have been extracted into separate companion specifications, joining the existing Grammar, Compact Form, and Cookbook companions. The previously-included Appendix A (Conformance) remains in the core specification as normative content. Cross-references throughout the spec updated to point at the new companion documents. The split reduces the core specification by approximately 700 lines and clarifies the boundary between normative content (this specification, Appendix A, Grammar) and non-normative content (Format Comparison, Security Considerations, Quick Start, Cookbook).

### v0.11.0

(1) **Path-mode and key-mode reference resolution are now normative.** The `$PathExpression` form reserved in v0.10.0 §12.4 is fully specified in a new companion document, the GDX Path Expressions Specification (`GDX-Path.md`). The path grammar supports three segment kinds — `NameSegment` (bareword, matches `Name`), `RelSegment` (`#R`, matches `Rel`), and `OrdinalSegment` (`[N]`, matches by 1-based document order). The `&Anchor` reference literal provides key-based addressing through the location-stable `Anchor` anchor. Five reference-literal forms are recognized: `NameRef` (`@Base`), `PathRef` (`$PathExpression`), `AnchorRef` (`&Anchor`), `NamePathRef` (`@Base$PathExpression`), and `NameAnchorRef` (`@Base&Anchor`). The composed forms express cross-document addressing. The `@Base` production carries an optional role marker (`@OBJ:id`, `@REL:id`, `@DEFOBJ:id`, etc.) drawn from the closed prefix vocabulary; when omitted, composed references default to an Object anchor. The marker enables composed references to non-Object anchors (RELs, Templates, transport-layer containers) without requiring resolver inference.

(2) **§12.4 closes.** Path-mode reference resolution is no longer an open issue. References to §12.4 in earlier revisions are satisfied by the companion specification.

(3) **`/` removed from `NameStartChar` (§5.4.1).** Breaking change. Identifiers may no longer begin with `/`. The `NameContChar` set is unchanged, so identifiers may continue to contain `/` (e.g., IRIs like `https://acme.com/people/alice` remain valid). The narrowing makes the `$/...` path-mode form unambiguous and the `@Identifier$PathExpression` boundary lexically clean. Path-style local identifiers such as `<OBJ /people/alice>` MUST be migrated; the recommended migrations are documented in `GDX-Path.md` Appendix C.

(4) **§5.4.2 identifier-forms table updated.** The "Path" row is removed; path-style local naming is replaced by path-mode reference resolution. The remaining identifier forms (Local name, Single letter, CURIE, Dotted CURIE local, GUID/opaque, IRI) are unchanged.

(5) **§5.2.6 reference literal grammar updated.** The five-form `ReferenceLiteral` production replaces the placeholder. Address-mode singularity is incorporated by reference to `GDX-Path.md` §8.

(6) **§8.1 composition matrix expands the resolvable target set.** `@KIND` references composed with a `PathRef`, `AnchorRef`, `NamePathRef`, or `NameAnchorRef` resource may now resolve against Records, Blocks, value Properties, Qualifiers, Extensions, and Embedded elements. Parent-context restrictions on where `@KIND` reference elements may appear are unchanged; only the addressability of the target expands.

(7) **`Anchor` field reframed from Template-slot identifier to location-stable anchor.** The §3.2 description of `Anchor` is rewritten: Anchors are an opt-in named-anchor mechanism providing stable reference targets for elements that lack global identifiers. The Template-alignment justification is removed. A new §5.4.5 defines Anchor uniqueness rules (scoped to the enclosing Object, or to the document at transport-layer position). The numeric Anchor form is retained as a lexical convenience but no longer carries Template-slot semantics.

(8) **§9.2 Template-instance alignment pinned.** A new normative paragraph specifies that alignment is by `Name` matching (case-sensitive ordinal), with `Rel` matching as a cross-vocabulary fallback. The `Anchor` field plays no role in alignment.

(9) **§5.1.1 sigils table updated.** The `$` row is updated from "reserved, grammar deferred" to "introduces a path-mode reference literal (§5.2.6, `GDX-Path.md`)."

(10) **Migration impact.** Existing documents using leading-slash identifiers MUST be migrated (drop the leading slash, retaining any interior `/`). Existing documents using only `@Identifier` references are unaffected. Existing documents that used `&K` numeric Anchors for Template-slot alignment MUST be migrated to named-Name Template slots; the `Anchor` field continues to be lexically valid but no longer carries slot-alignment semantics. Templates that previously used `&1`, `&2` positional slots are migrated to named slots (`firstName`, `lastName`, etc.). Existing documents that used a non-normative `$`-prefixed literal under v0.10.0 §12.4's implementation-defined window MUST conform to the v0.11.0 grammar.

(11) **§1.3 adds the substrate-with-pluggable-constraints positioning.** A new design-goal paragraph names GDX as a structural schema (the prefix vocabulary, element model, Template structure, composition axioms) with no constraint implementation. Constraint vocabularies layer on top as Constraint Extensions whose identifiers GDX records but never interprets.

(12) **§2.2 decomposes Layer 2 conformance.** The single "Schema Conformance" layer splits into Layer 2a (Template structural conformance, owned by GDX) and Layer 2b (constraint-vocabulary conformance, owned by the constraint vocabulary). The decomposition makes explicit that an instance may be Layer 2a-conforming while Layer 2b-non-conforming for one vocabulary and Layer 2b-conforming for another; verdicts are vocabulary-relative above the primitive floor. Appendix A is updated to mirror the split.

(13) **§8.5 closes with a primitive-axioms statement.** A new closing paragraph names the §8.5 validation requirements as the GDX-native floor (Layer 1) and points to §9 for the schema layer.

(14) **§9 gains a layered-intro paragraph.** A new paragraph at the top of §9 frames the section in three layers — Template structure, Template-instance alignment, and Constraint Extensions — and ties each to the §2.2 conformance layers.

(15) **§9.4 renamed and rewritten.** Previous title "Validation Extensions" becomes "Constraint Extensions" to reflect that GDX hosts, vocabularies validate. New normative MUST: GDX implementations MUST NOT interpret constraint semantics; constraint identifiers are opaque to GDX. A new §9.4.1 "Parallel Constraint Vocabularies" formalizes the multi-vocabulary coexistence property and gives a worked example showing XSD, JSON Schema, and a vendor vocabulary on the same Template. §9.4.2 covers validator behavior on recognized vs unrecognized identifiers.

(16) **§9.6 updates Common Vocabulary framing.** The Common Vocabulary is positioned as one vocabulary among many — it ships with GDX as a convenience and reference but has no privileged status at the GDX layer. `gdx:` constraint identifiers are opaque to GDX in the same way as `xsd:`, `json:`, or any other.

(17) **§9.2 expands into subsections covering the universal claim rule and materialization.** §9.2.1 (Slot Alignment) carries forward the Name-and-Rel alignment rule. §9.2.2 (Cross-Role and Transport Restrictions) carries forward the prefix-matching rules. §9.2.3 (The Universal Claim Rule) is new: a four-case matrix governs how Template-declared and instance-declared values reconcile on any claim-bearing field (Rel, Anchor, default Resource, nested `--type`). Differing claims are conflicts; matching claims are confirmed; silent-on-one-side defers to the other. §9.2.4 (Materialization) is new: defines the build-time operation of writing Template-supplied values into the instance as explicit fields, motivated by the searchability and self-description requirements of persisted documents. Materialization is RECOMMENDED for persistence and OPTIONAL for in-memory processing.

(18) **§9.2 distinguishes named type identity from observable conformance.** Two new paragraphs in §9.2: (a) `--type` is an identity claim anchored to the Template name; two Templates with identical shapes are different types, and an instance of one is not silently an instance of the other; (b) cross-type conformance — an instance of type A structurally satisfying Template B — is a separately observable relation, useful for validation against multiple schemas, version-compatibility checks, and migration tooling. Conformance does not redefine identity. Consumers MUST NOT silently substitute one type for another even when their instances mutually conform; any cross-conformance is surfaced as a derived observation, not a rewrite of the original `--type` claim.

(19) **§1.1 reframes GDX as an abstract data model with concrete representations.** A new opening paragraph establishes that GDX is the data model — the abstract content — and that Standard Form, Compact Form, Binary Form, and programmatic in-memory form are alternative concrete representations of that model. This clarifies the boundary "what is GDX?" and positions the various forms as faithful realizations rather than separate things.

(20) **§4 (Abstract Data Model) intro reinforces the model/representation distinction.** New paragraph ties the data model defined in §4 to its concrete realizations: each preserves the same elements, prefixes, field semantics, and composition relationships; conversions transform surface syntax without changing content.

(21) **§2.1 adds Core / Extension definitional pair.** New terminology entries formally distinguish the **core** (what GDX itself defines and interprets — prefix vocabulary, element model, grammars, composition, Template-instance alignment, claim rule, primitive value-kind axioms) from **extension** (vocabulary-defined material that rides on top of the core — Rel identifiers, Type identifiers, Constraint Extension content). The pair names the **interpretation** boundary between what GDX understands and what GDX hosts. The terms *core layer* and *extension layer* are introduced as a convenient shorthand for the two sides of the boundary.

(22) **§3.7 articulates the optional-elaboration principle.** New subsection: elements are valid at their minimum form (Prefix alone); elaboration is opt-in and proceeds along two structurally distinct patterns. Identity elaboration is orthogonal across three independent axes (`Name`, `Anchor`, `Rel`). Value elaboration is layered across five layers (category, value, structural identity, constraint attachment, constraint semantics), where each layer is optional given the layer above and the layers live in different places (instance, Template, vocabulary). The principle organizes how to read the rest of §3 and explains why simple GDX stays simple while richer cases grow without restructuring.

(23) **§1.3 adds integration-surface, not-LCD framing.** A clause in the substrate-paragraph clarifies that GDX is the integration surface where multiple vocabularies coexist, not a lowest-common-denominator subset of them. The structural schema is opinionated and complete; what's neutral is the constraint layer.

(24) **Targeted wording sweep: core/extension terminology adopted across §2.2 and §9.4.** Replaced phrases like "the GDX layer" and "hosted on top" with "core layer" and "extension layer" where the new terminology disambiguates the interpretation boundary from the mechanism boundary. Other places — where wording was already clear — were left as-is to avoid churn.

(25) **§1 restructured.** §1.1 (What GDX Is) trimmed for redundancy: removed the duplicate prose paragraph (with `strutural`/`resouce` typos), pulled the "single repeating element shape" paragraph forward from §1.3's tail, and framed the small example explicitly as Standard Form (one realization of the abstract model). §1.2 and §1.3 swapped positions: design goals now lead, format comparison follows. The rhetorical flow shifts from "survey landscape, explain choices" to "introduce model, state goals, validate against alternatives."

(26) **§1.2 (Design Goals) rewritten with nine model-focused goals.** Replaced the previous mixed list (which combined model goals with serialization-format virtues) with nine goals that each articulate a capability GDX commits to and a corresponding gap in established formats or data models. The new goals: Typed elements baked into the form; Inline semantic alignment; Schema is data; Structural schema with pluggable constraint vocabularies; Unified document and graph model; Self-describing instances without the schema; Reflexivity through typed references; Layered validity with clear ownership; Minimum-is-enough elaboration. Serialization-format virtues (round-trip stability, encoding efficiency, canonical content addressing) are explicitly relegated to §5 as properties of Standard Form rather than goals of the data model.

(27) **§1.3 (Comparison with Existing Formats) absorbed the side-by-side example.** The composite-record side-by-side comparison block (showing the same record in GDX Standard, GDX Compact, JSON, YAML, and XML) moved from the tail of the old §1.3 to the tail of the new §1.3 (the comparison section). It now functions as a synthesizing example after each format's individual discussion rather than as an interruption of the design-goals list. The new §1.3 also gets typo cleanup (`unweildly`, `loosing`, `Write and Read`) and a sharpened opening that frames the section as validation of the §1.2 claims against the landscape.

(28) **Three cross-references updated for the §1.2/§1.3 swap.** §3.1 ("responds to the problems §1.2 named" → "§1.3 names"); §9 layered-model paragraph ("(§1.3)" → "(§1.2)"); the new §1.3 closing references "(§1.2)" for the layering/pluralism design goals. Historical changelog entries that reference §1.3 at the time of their item are left as-is; they correctly describe the change at the point it was made.

(29) **Role definition reframed as both structural and conceptual.** §2.1 and the §6 intro paragraph now describe Role as carrying both the structural shape (what fields and children are admitted) and the conceptual interpretation (how the element is to be read in relation to its parent). This makes explicit a property the spec previously relied on implicitly — that two roles may share a structural shape and still differ as roles because their conceptual interpretation differs.

(30) **§7 role descriptions sharpened with explicit conceptual leads.** Each per-role subsection now leads with a one-sentence conceptual identity for the role before describing structural mechanics. Object is "a thing with identity"; Record is "a compound property"; Property is "an attribute of its parent"; Edge is "a graph statement"; Block is "a labeled section"; Annotation is "a note attached to its parent"; Package is "a transport wrapper"; Group is "a transport partition"; Qualifier is "a refinement on its parent's value"; Extension is "a schema rule attached to a Template"; Embedded is "a structured value in a scalar's position"; Node is "a semi-structured pocket"; Set is "a multiplicity"; Template is "a type contract"; REL is "a predicate as a first-class entity"; Reference is "a typed pointer to another element". The conceptual lead resolves why structurally-similar roles (Object/Record being the load-bearing example) exist as distinct roles — the distinction lives in interpretation, not in structure.

(31) **§7.2 adds explicit Object/Record comparison.** A new paragraph at the end of §7.2 names that Records and Objects share structural shape but differ conceptually, with the consequences for addressability, persistence, and document root spelled out.

(32) **RELs admit Extension children — internal inconsistency resolved.** The §8.1 composition matrix and rule 8 already allowed Extensions on RELs (for predicate semantics like domain, range, inverse, cardinality), but §7.10, §8 modifier transparency, §8.1 prose, and §8.2 rule 7 contradicted this by saying "Extensions only under Templates." All five passages now consistently state that Extensions are valid under Templates or RELs. §7.10's conceptual lead is broadened from "a schema rule attached to a Template" to "a schema rule attached to a Template or REL." The composition matrix is unchanged (REL row already shows Extension as admitted child).

(33) **§1.2 adds "First-class predicates and vocabulary documents" design goal.** Elevates Rel to a design-level concern, framed as a single primitive — a vocabulary-defined named relationship between two roles — whose expressed form (compositional alignment, associative predicate, predicate-axiom) is parameterized by the role-combination it sits in. The structural side — the `Rel` field, the `REL` element, References — is the implementation of that primitive. Concept-as-Object is named as the decision that lets GDX have RDF/OWL's ontology-building primitive without a separate Class role.

(34) **§3.7 (new) Predicates and Vocabularies.** New subsection between §3.6 and (former) §3.7 articulating the foundational principle — a Rel is a single, constant primitive that names a relationship between two roles; the form of statement it expresses is parameterized by role-context (one rule, three readings: compositional alignment, associative predicate, predicate-axiom). The three coordinated structural mechanisms (Rel field, REL element, @REL reference) are presented as the implementation of that principle. Names the concept-as-Object decision. Defines what a vocabulary document is. Optional Elaboration moves to §3.8.

(35) **§7.15 (Relation Declaration) sharpened.** Expanded to show: the three-component vocabulary system in detail; what Extensions and References on RELs do; the concept-as-Object pattern; a small worked vocabulary document combining concept Objects, REL declarations with domain/range Extensions, predicate-to-predicate References, and Templates.

(36) **Cookbook Pattern 25 (Complete Vocabulary Document) added.** Shows a full vocabulary document with concept Objects, RELs carrying predicate-semantic Extensions, inverse References between RELs, and Templates bound to concepts. Patterns 25-34 renumbered to 26-35; TOC ranges updated.

(37) **§6.5 promoted to standalone §7 (Element Roles); subsequent sections renumbered.** The per-role catalog (formerly §6.5.1 through §6.5.16) is now §7 as a top-level section, with each role at `###` depth instead of `####`. §6 is renamed from "Element Roles" to "Prefix Vocabulary" to reflect its narrowed scope (the prefix grammar, base vocabulary, special operators, and refinement modifiers). The new §7 is the authoritative role reference. Subsequent sections shift up by one: Composition Axioms (was §7) → §8, Schemas and Validation (was §8) → §9, Transport (was §9) → §10, Data Persistence (was §10) → §11, Open Issues (was §11) → §12. All body cross-references to §6.5.x → §7.x, §7.x → §8.x, §8.x → §9.x, §9 → §10, §10.x → §11.x, §11.x → §12.x. The Table of Contents and the v0.11.0 changelog entries are updated to current section numbers; older changelog entries (v0.9.x, v0.10.0) are also updated since the sections being described still exist at the new numbers.

(38) **Extensions reframed as adjunct statements; structural restriction lifted.** §7.10 (Extension) is rewritten to define Extensions as *adjunct statements* — vocabulary-defined assertions attached to an element that consumers may interpret and act upon, but on which the element does not depend for its identity, value, or validity. This reframing replaces the prior "schema rule attached to a Template or REL" framing, which described one application of Extensions rather than what they are. The "harmlessly ignored" property (consumers that don't recognize an Extension's vocabulary ignore it) follows directly from the adjunct nature and is what allows multiple vocabularies to coexist on the same element.

Structurally, Extensions are no longer restricted to Templates and RELs. §8.1 composition matrix is updated: the Extension column shows ✓ for all parent roles that admit children, with the exceptions of Annotation (leaf-only) and Node (isolated-subtree per rule 5). §8.2 rule 7 is rewritten to state the adjunct property; rule 9 (modifier transparency) drops the Extension-restriction exception. This is an additive change for existing documents — Constraint Extensions on Templates still work exactly as before; predicate-semantic Extensions on RELs still work; what is now also permitted is provenance Extensions on Objects, presentation Extensions on Properties, audit Extensions on Edges, signing Extensions on transport wrappers, and any other vocabulary-defined adjunct statement attached to any element.

§9.4 (Constraint Extensions) retains its title and content as a normative description of one specific Extension application (schema validation on Templates). A new opening paragraph in §9.4 frames constraint validation as one use of the broader Extension mechanism.

Cookbook Pattern 20 (Adjunct Extension for Non-Schema Metadata) added, showing provenance on an Object, presentation hint on a Property, migration directive on a Template, and confidence Extension on an Edge. Pattern 19 (Annotation for Provenance) updated to clarify the Annotation-vs-Extension distinction (free-text vs vocabulary-keyed) with a pointer to Pattern 20. Patterns 20-35 renumbered to 21-36; TOC ranges updated.

(39) **Extension value-kind scope clarified; broken `_OBJ` examples fixed.** §7.10 (Extension) adds a normative paragraph stating that Extensions carry primitive value-kinds only (the closed table: `_STR`, `_INT`, `_FLOAT`, `_BOOL`, `_BYTE`). Reference-valued adjunct statements use a Reference (`@KIND`, §7.16) child with a `#rel` predicate naming the assertion. Extensions and References together cover the adjunct-statement surface — Extensions for primitive values, References for reference values — and both attach as vocabulary-keyed children of the parent.

The prior commit (38) introduced examples in §7.10, §7.15, and Cookbook Pattern 26 that incorrectly used `_OBJ` (`<_OBJ gdx:domain : @gdx:Person>`) to express reference-valued REL metadata. `_OBJ` is not in the closed Extension prefix vocabulary and would semantically mean "Extension whose Resource is an Object" — either meaningless (Objects are not a value-kind) or illegal (embedding an Object inside an Extension violates §8.2 rule 2 Object exclusion). All occurrences corrected to use References with `#rel` predicates: `<@OBJ #gdx:domain : @gdx:Person>` for Object references, `<@DEFOBJ #gdx:supersedes : @CustomerV1>` for Template references. No structural change required; the composition matrix already admits References as REL and Template children.

### v0.12.0

(40) **Embedded modifier `%` replaced by VAL role.** The Embedded refinement modifier (`%STR`, `%REC`, `%OBJ`, etc.) is removed from the prefix vocabulary and replaced by a new first-class role, **VAL** (minified **V**), defined in §7.11. Where `%X` previously expressed "an X element in property-value position," `<VAL name <X : value>>` now expresses "a slot named `name` whose value is an X element." The change is motivated by two structural needs the modifier could not express: (a) two-level identity — VAL distinguishes the slot's identity (Name/Anchor/Rel on the VAL itself) from the occupant's identity (Name/Anchor/Rel on the contained element), allowing a single position to be both vocabulary-aligned at the slot level and addressable at the occupant level; (b) closed occupant enumeration — VAL admits Properties, Records, Objects, Blocks, Sets, Edges, and References as occupants under a single uniform role, rather than requiring a separate `%`-form for each primitive.

§6.2 adds the VAL/V row. §6.4 drops the `%` modifier row and gains a paragraph pointing readers to VAL. §8.1 adds a VAL column and VAL row to the composition matrix. §8.2 rules 2 (Object exclusion), 9 (modifier transparency), 12 (modifier stacking), and 13 (Set as suffix) are updated to reference VAL rather than `%`. §8.4 drops `%X` from the value-kind family lists. §8.5 validation lists VAL rather than `%O` as the data-layer Object licensing form. §4.2 gains an "occupant of a VAL slot" carve-out paragraph mirroring the Set-member positional exemption, so that an occupant inherits the slot's named-attribute role without needing its own identifier.

Migration: every `%X` element becomes `<VAL #rel name <X : value>>`, with the slot's `#rel` predicate (and any Name/Anchor) moved to the VAL and the value moved into the occupant. The `VAL*` form is malformed (§7.11 axiom 6); Set-of-VAL semantics are expressed as a Set of the underlying occupant role. Examples throughout the spec, Cookbook, Path, Grammar, Compact Form, and Quick Start companions are migrated. Cookbook Pattern 10 (Embedded Structured Value) and Pattern 11 (Embedded Alternative Representations) are rewritten to demonstrate slot-level and occupant-level alignment respectively.

(41) **EDGE prefix replaced by the @-Edge family (`@OBJ`, `@REL`); §7.4 rewritten as the @-Edge Family with axioms E1–E6.** The `EDGE`/`E` prefix is removed from the closed vocabulary. Where `<EDGE #knows : @bob>` previously expressed a graph-statement element, `<@OBJ #knows : @bob>` now does. `@REL` is promoted from a leaf-like reference to a first-class @-edge whose target is a predicate (REL declaration). The two members of the @-Edge family, `@OBJ` and `@REL`, are enumerated by target role and restricted to *independent graph-entities* — Objects (including concept-Objects per §3.7's concept-as-Object pattern) and REL declarations. All other `@KIND` forms remain in the Reference family (§7.16, pending a separate refinement pass), which retains leaf-like-pointer semantics.

§7.4 is rewritten as "The @-Edge Family" and adds six normative axioms:
- **E1.** Prefix asserts target role; Resource asserts target identity; the assertion stands even when the Resource is empty (`<@OBJ #knows : >` in Template context declares an Object-edge slot).
- **E2′.** First-class but dependent: an @-edge is its own entity (carries identity, predicate, attributes) but is owned by and serialized within its source. Dies with source (relational projections SHOULD use `ON DELETE CASCADE`); dangles on target loss.
- **E3.** Attribute children describe the relationship-entity. When the edge carries identity (E6), attributes belong to the persistent edge-entity, not to any single predication.
- **E4.** Predicate (`#rel`) is MANDATORY. No unlabeled adjacency — adjacency-if-wanted is a designated `#rel` value, not its absence.
- **E5.** Family is enumerated by target role and restricted to independent graph-entities. Exactly two members (`@OBJ`, `@REL`); source role is orthogonal.
- **E6.** Identity (`Name`/`Anchor`) is optional and orthogonal to predicate. Identity is the edge's *substance* — the persistent entity that endures across predicate/attribute changes and disambiguates multiple edges between the same endpoints. Two @-edges with the same (source, predicate, target) ARE distinct if their identities differ; uniqueness is by identity, not by the triple. Identity-without-predicate is malformed; predicate-without-identity is the common case.

The substance/predication split is the spine: Name is what the edge *is*, `#rel` is what it currently *asserts*, attributes ride on the substance. This delivers named edges, predicate mutation over stable identity, and multi-edge disambiguation — all from E2′ with no RDF-style reification machinery.

Cascade changes:
- §3.5 (graph statements) updated to use `@OBJ` instead of `EDGE`.
- §3.6 (trio framing) re-anchored: VAL = embedding, @-Edge = graph relationships, Reference = leaf-like pointing.
- §3.7 (predicates and vocabularies) updated to describe @-edge children on RELs alongside Extensions.
- §4.3.2 (reference value-kind) and §4.3 (Resource definition) updated to use `@OBJ` examples.
- §6.2 (base vocabulary) drops the `EDGE`/`E` row; adds a graph-statement-roles subsection listing `@OBJ`/`@REL`.
- §6.3.2 (Reference Operator) rewritten to describe the @-Edge / Reference structural split.
- §7.15 (REL) updated to describe three kinds of vocabulary-metadata children (@-edges, Extensions, References) with the new framing.
- §7.16 (References) rewritten: family scope explicitly excludes `@OBJ` and `@REL`; transitional-status note added.
- §8.1 composition matrix: `Edge` column/row renamed to `@-Edge`; REL row gains `@-Edge` admittance (`✗` → `✓`) for vocabulary metadata.
- §8.2 rule 16 reframed around the @-Edge-vs-Reference split.
- §8.4 (resource rules) splits the former `EDGE` resource line into separate `@-Edge` and `Reference` lines.
- Appendix A.5 (canonical form) removes `EDGE` from the prefix list and notes the `E` slot is unassigned.
- Appendix A.7 (test suite) updated.
- §11 (Data Persistence) gains an `ON DELETE CASCADE` recommendation per E2′.

The `E` minified slot is currently unassigned; reassignment is deferred to the Reference-family refinement pass where the full minified-letter map can be reconsidered together.

Companion-document updates:
- **Cookbook Pattern 7 (Edge Between Entities)** rewritten with `@OBJ` syntax and a new example demonstrating edge-as-substance via E6 identity.
- **Cookbook Pattern 22** retitled "Typed Reference to a Non-Graph-Entity"; examples replaced with `@DEFOBJ`/`@REC` targets to match the new Reference-family scope (graph-entity references are @-edges, covered by Pattern 7).
- **Path spec** Appendix B.4 and B.6 examples migrated from Edge targets to Property targets to remain neutral with respect to the pending Reference-family refinement (cross-references to specific @-edges are a Reference-side concern).
- **Grammar / Compact Form** drop `EdgePrefix` production.
- **Quick Start** §5 retitled "Edges Between Objects" with the new syntax.
- **Format Comparison** §5 (graph data) updated; @-Edge model now positioned with named-edge / substance-without-reification as a distinguishing feature.
- **Security Considerations** §2 (reference cycles) updated to use @-edge framing.

Migration: every `<EDGE …>` element becomes `<@OBJ …>`. The `#rel` requirement is unchanged (it was already required for EDGE). Existing `@OBJ`/`@REL` references that *do* carry `#rel` continue to work; those that *don't* carry `#rel` are no longer well-formed @-edges and must either add a `#rel` (becoming proper @-edges) or migrate to the Reference family when its surface form is refined. The `E` minified prefix is unassigned and MUST NOT appear in new documents.

### v0.13.0

(42) **REF family completed; `%` sigil added; the slot-filler trichotomy made structural.** The Reference family is given its own sigil `%`, distinct from the `@` sigil that names the @-Edge family. Every `@KIND` prefix that previously served as a leaf-like reference (`@DEFOBJ`, `@REC`, `@BLK`, `@.STR`, `@_INT`, `@VAL`, value-Property forms, and their Set forms) is renamed to `%KIND`. The `@` sigil is now exclusively the @-Edge sigil, restricted to its two members (`@OBJ`, `@REL`) by §7.4 axiom E5.

The closure rule: the `%` sigil wraps any layer-1 role-prefix to produce a REF-to-that-role. The closed REF family is generated by this single composition:

- `%OBJ`, `%REC`, `%BLK` — REF to an Object, Record, Block
- `%STR`, `%INT`, `%FLOAT`, `%BOOL`, `%BYTE` — REF to a value Property
- `%.STR`, `%_INT` — REF to a Qualifier, Extension
- `%N`, `%NSTR`, etc. — REF to a Node element
- `%DEFOBJ`, `%DEFSTR`, etc. — REF to a Template
- `%VAL` — REF to a VAL slot
- `%@OBJ`, `%@REL` — REF to an @-edge (reification)
- `%KIND*` — REF to a Set (or, in Set-member position, a Set of REFs)

The genus split is the load-bearing structural commitment: `%` always fills a slot (compositional `#rel`); `@` always asserts a relationship (associative `#rel`); the two sigils are never synonyms. The proof-by-collapse (§7.16 axiom R4): if `<%OBJ #X x : @T>` and `<@OBJ #X : @T>` could both assert "parent X T," the sigils would be interchangeable spellings and the partition would dissolve. They do not — the `%` form is "slot holds a handle, slot semantically aligned with `#X`"; the `@` form is "parent stands in relation `#X` to `T`."

§7.16 is rewritten as "The %-Reference Family" with six normative axioms:

- **R1.** Prefix asserts target role; Resource asserts target identity; resolution dereferences and verifies the role.
- **R1a.** The role-assertion is a resolution constraint, particularly pronounced for path/key resolution.
- **R2.** A REF fills a slot; it asserts nothing about its parent.
- **R3.** A REF is Property-shaped — admits `#rel` (compositional), Qualifiers, Extensions, an `Name` (slot name), and Annotations; admits no structural children.
- **R4.** `#rel` on a REF is always compositional alignment (slot-level), never associative (parent-relationship). Associative is the exclusive province of @-Edge.
- **R5.** A REF may target any addressable element by any resolution mode (name, path, key, composed cross-document) — including @-edges by key (reification via `%@OBJ`/`%@REL`).
- **R6.** A REF has no identity of its own beyond its slot; a REF is never itself a reference target.

The trichotomy and edge framing in §3.6 is rewritten around the genus split: Property fills a slot with a literal; VAL fills a slot with a dependent element; REF fills a slot with a handle to an independent element; @-Edge asserts a relationship its source participates in. The three slot-fillers share Property-shaped elaboration (compositional `#rel`, Qualifiers, Extensions); the @-Edge stands apart with associative `#rel`, attribute children, and identity.

Edge-side fall-out:

- **§7.4 axiom E5 strengthened:** `@OBJ*` and `@REL*` are declared malformed. Each @-edge is a single graph statement (per E2′); multiple edges from one source are expressed as siblings, not as Set members. Multiple-edges-as-a-collection is implicit in the document structure, not collected into a Set.
- **§8.2 derived rules 14, 14a, 15, 16 rewritten.** New rule 14 narrows the @-Edge family to two members. New rule 14a closes off `@OBJ*`/`@REL*`. Rule 15 enumerates the three malformed sigil compositions: `@@KIND`, `%%KIND`, `@%KIND`. Rule 16 distinguishes Property-shaped (REF) from statement-shaped (@-Edge) composition.

Cascade changes in Core Spec:
- §3.6 rewritten as "The Slot-Filler Trichotomy and Graph Statements"
- §4.3.2 (reference value-kind) updated for the two-family split
- §6.2 base vocabulary: REF row added; reading note updated
- §6.3 split into §6.3.2 (sigil `@`) and §6.3.3 (sigil `%`); §6 prefix-pattern intro updated to the two-layer grammar
- §7.16 rewritten as "The %-Reference Family"
- §8.1 matrix: Reference column/row renamed to REF; Set row admits REF (for Sets of REFs)
- §8.4 resource rules: REF prefix family clause added
- §A.5 (canonical form) prefix list updated
- Closed-enumeration listings in §7 intro and §1.2 reflexivity goal updated

Companion-doc cascade (to be migrated):
- Cookbook: Pattern 22 rewritten in `%` syntax; reification pattern added (`%@OBJ`); Template-version-chain examples migrated with the conceptual-shift note
- Path spec: §8.6 expanded; Appendix B examples migrated to `%KIND`
- Grammar / Compact Form: add `%` sigil production; document layer-2 wrapping
- Quick Start, Security, Format Comparison: incidental cleanup
- All companions bumped to v0.13.0 (or next minor)

Migration: every leaf-like `@KIND` reference (no `#rel`, no attribute children) becomes `%KIND` mechanically. `@DEFOBJ`, `@REC`, `@BLK`, `@.STR`, `@_INT`, `@VAL`, `@KIND*` for non-graph-entity targets all migrate. The `@OBJ` and `@REL` forms WITH `#rel` and attribute children continue to work as @-edges with no syntactic change; the conceptual reading shifts (under v0.12, leaf-like vocabulary-metadata links; under v0.13, first-class associative graph statements per E4). Documents using `@OBJ #conformsTo : @Template` patterns where `#conformsTo` is *compositional* (slot-aligning, not relating) migrate to `%DEFOBJ #conformsTo : @Template`; the change is semantically meaningful and documents will need review on a case-by-case basis. The `@OBJ*` and `@REL*` Set forms (rare in practice) are no longer well-formed; multiple edges become siblings.

(43) **§7.15 REL composition widened; "defined by purpose, not by structure" principle made explicit.** A REL is defined by its purpose — naming a first-class predicate — and that purpose is fully discharged by its identifier. The prior matrix held RELs to a stricter standard than any other role ("every child must be semantically load-bearing"); the new matrix admits the full data-carrier set, with structurally-justified exclusions only.

The REL composition row widens from `@-Edge, REF, Extension, Annotation` to add `Property, Record, Block, Set, VAL`. Authors may now attach labels (`<STR rdfs:label : "knows">`), descriptions (`<STR rdfs:comment : "...">`), version markers, authorship, alias Sets, documentation Records, or any other data carrier directly to a REL — the same kinds of children that stand on any Object. Properties on a REL are data carriers whose meaning is consumer-conferred, never by GDX-core; meaninglessness is never disqualifying. RELs are held to no stricter standard than any other element.

The structurally-justified exclusions remain:

- **Object** — vocabulary entities don't contain data-instance Objects; a contextually false claim about what the REL is.
- **Node** — RELs are structured vocabulary entities, not semi-structured pockets.
- **Qualifier** — RELs carry no Resource, so there is nothing to refine.
- **REL (self)** and **Template (`DEF…`) forms** — vocabulary entities don't nest within RELs. The Template exclusion is an explicit carve-out from modifier transparency (§8.2 rule 9(b)): even though `DEFREC` would otherwise be admitted as a Record-modifier (and REL now admits Record), the `DEF…` forms are blocked because they declare another vocabulary entity, and one vocabulary entity does not nest inside another.
- **Transport-layer roles (Package, Group)** — transport wrappers do not appear inside vocabulary declarations.

**Property-vs-Extension guidance on RELs.** Both are admitted; the choice communicates intent to consumers:

- Use **Property** for data about the predicate (labels, descriptions, version, authorship) — meaning conferred by the reading consumer (documentation tool, vocabulary browser, lookup index).
- Use **Extension** for a vocabulary-defined semantic axiom (symmetry, transitivity, cardinality bounds) — meaning conferred by the validator or reasoner that recognizes the vocabulary identifier.

Mechanical rule: would a validator/reasoner act on it? → Extension. Is it for humans or downstream lookup? → Property.

**@-edge target convention on RELs.** The @-Edge family axioms (§7.4 E5) restrict @-edge targets to Objects or RELs structurally. The vocabulary convention for @-edges on a REL is to target concept-Objects or other RELs (predicate-axiom statements like domain/range/inverse). This is convention, not structural enforcement; the matrix admits any @OBJ or @REL target, and the concept-vs-data-instance distinction lives in vocabulary practice.

Cascade in Core Spec:
- §7.15 rewritten with the "purpose, not structure" framing and the full admitted/excluded enumeration
- §8.1 matrix REL row: Property, Record, Block, Set, VAL added (✓)
- §8.2 rule 9 updated with the REL-doesn't-admit-Templates carve-out as new clause 9(b); existing Node-zone isolation becomes clause 9(a)
- Small vocabulary example in §7.15 updated to show Property usage alongside @-edges and Extensions

Migration: existing REL declarations continue to work; the change is additive. New patterns become available — labels, descriptions, alias Sets, documentation Records can sit on a REL directly without Extension wrapping. Existing uses of `<_STR rdfs:label : "...">` (Extension form) on RELs remain syntactically valid, but `rdfs:label` is data about the predicate rather than a semantic axiom — the cleaner expression is `<STR rdfs:label : "...">` (Property form). Authors should review their `_STR`/`_INT` uses on RELs and reclassify by the Property-vs-Extension guidance above when convenient.

---

### v0.14.0

This revision is an editorial / hygiene pass — no change to the data model, prefix vocabulary, composition rules, or any conformance requirement. It resolves register leaks (informative content carrying normative weight, and normative content mislabeled as informative), de-duplicates content that was stated authoritatively in two places, and corrects a stale token. It is the first in a planned sequence of passes preparing the specification for an eventual split into a lean normative spine and a separate non-normative Primer; the changes here pre-cut extraction seams without moving content out of this document.

(44) **Register-hygiene and de-duplication pass.** Ten in-place corrections, each a correctness fix rather than a packaging change:

- **§11 (Data Persistence) made honestly informative.** §11 declares itself informative, but §11.4 (Persistence Round-Trip) carried its own MUST / MAY / MUST-NOT preservation lists — normative content inside a non-normative section — which also duplicated the serialization-conformance contract of Appendix A.2. §11.4 is rewritten to defer to A.2 as authoritative and to keep only persistence-specific informative framing (how the round-trip passes *through storage*). §11.1's normative-reading "a wire format is *conforming* if…" clause is softened to defer to §4 and Appendix A. The §11 introduction now states explicitly that the section originates no normative requirement of its own. No requirement is lost: the round-trip law lives in A.2, where it already lived.

- **Conformance-layer model: single authoritative home.** The Layer 1 / 2a / 2b model was stated in full in both §2.2 (under "Conventions and Terminology") and Appendix A.1, with A.1 even cross-referencing §2.2 as its source while restating the whole model — a duplication with a circular deferral. A.1 is now the single authoritative normative statement; §2.2 is reduced to a conceptual introduction that defers to A.1 and retains the *decision rationale* (the core/extension ownership split, and the rejected monolithic-verdict alternative). The normative reporting requirement formerly in §2.2 ("all four verdicts MUST be reported and handled distinctly") is moved into A.1 and strengthened ("MUST NOT collapse them into a single valid/invalid answer"). This also removes normative content from the terminology section, where it did not belong.

- **Root rule de-duplicated.** The "Document" term entry in §2.1 stated the root rule as a MUST, duplicating §8.2 rule 1. It now defers to §8.2 as authoritative and states the root set only informally. (True normative duplication — two copies of one rule that could drift into a conformance ambiguity — is the case that warrants hard de-duplication.)

- **Slot-filler proof-by-collapse de-duplicated.** §3.6 restated the full proof-by-collapse argument that §7.16 axiom R4 owns authoritatively. §3.6 now gives the intuition and the contrasting readings of `<%OBJ #X x : @T>` versus `<@OBJ #X : @T>`, then points to §7.16 R4 for the argument itself, which is no longer reproduced. The unique conceptual framing in §3.6 (the spine, the genus split, the construct/question table, the question-matching guidance) is retained.

- **§5.7 (Use-Case Adaptability) trimmed.** The "look how it scales" worked simple-to-rich example was informative teaching at the tail of the normative §5. The point (the form scales without changing parser; features are opt-in) is kept in one sentence; the worked progression is noted as belonging to the introductory material and the Cookbook rather than reproduced in the normative text.

- **§7.7 (Package) clarity.** The phrase "Packages are not persisted as such; receivers unpack them" reads, to a careful modeler, as a discouragement from authoring Packages at all. A clarifying passage now states that "not persisted as such" describes a *receiver's* unpack behavior, not a reason to avoid the construct, and gives a rule of thumb: root in Object(s) for data *at rest*, root in a Package for data *in motion*. (This correction was prompted by a real modeling error made while authoring GDX-formatted tooling against the spec.)

- **§9.1 stale token corrected.** The prose described a Template as "an element with a `TD…` prefix"; the prefix is `DEF…` (per §7.14). Corrected.

No migration is required. Every change either removes a redundant statement in favor of an existing authoritative one, relocates a normative clause's authority without changing its content, or rewords informative prose. Documents and implementations conforming to v0.13.0 remain conforming to v0.14.0.

### v0.15.0

Additive editorial pass: four design-decision records (ADRs) written inline at the section each decision governs. No change to the data model, vocabulary, composition rules, or conformance. ADRs are kept inline (rather than collected into a consolidated section) so each decision sits beside the role or rule it justifies; the uniform inline shape is **Decision / Alternative considered / Rejected because**, and an ADR is written only where a real alternative was rejected for a concrete reason.

(45) **Four inline ADRs added for decisions whose rationale was previously undocumented or only present in teaching prose:**

- **§5.4.1 — ASCII identifier start.** Records the human-factors rationale (identifiers stay greppable and keyboard-reachable) behind `NameStartChar = ALPHA | "_"`, which the spec previously justified only on numeric-ambiguity and path-syntax grounds.
- **§6 — closed prefix vocabulary.** Records why the prefix set is closed (structural validity must not depend on loading a vocabulary; an open set would collapse the Layer 1 / Layer 2b boundary), against the rejected open/extensible-prefix alternative.
- **§4.1 — the identity/value split.** Records the data-model basis for the split (self-describing elements; the typed-elements and inline-alignment goals) against the rejected JSON/XML/RDF alternatives. Placed in §4.1 (the authoritative field model) rather than §3.3 (which teaches the concept).
- **§9.4 — core records but does not interpret constraints.** Records why the core holds no constraint opinion even for primitives (a built-in `min` would compete with vocabulary constraints and break parallel-vocabulary coexistence), against the rejected core-interprets-common-constraints alternative.

The five ADRs already present in the role catalog (§7.4 substance/predication over RDF reification; §7.11 VAL over the embedded modifier; §7.15 concept-as-Object over a Class role; §7.16 the genus split / proof-by-collapse; §9.6 flat Templates over inheritance) are unchanged; this entry only adds the four that lacked a home. No migration required.

### v0.16.0

**The specification splits into a normative spine and a non-normative Primer.** This revision extracts the teaching and motivation content into a separate companion document, the **GDX Primer**, leaving this document as the lean normative specification. The split is structural, not semantic: no data-model, vocabulary, composition, or conformance requirement changes, and documents/implementations conforming to v0.15.0 remain conforming. This is the long-planned spine/primer separation prepared by the v0.14.0 register-hygiene pass and the v0.15.0 ADR pass.

(46) **Extraction of the Primer.**

- **Moved to the GDX Primer (companion, non-normative):** the former §1.1 (What GDX Is, full version), §1.2 (Design Goals), §1.3 (Comparison with Existing Formats), and all of §3 (GDX Concepts) in its entirety. The Primer is the document a reader new to GDX should start with; it teaches the model by example and states the rationale, citing the specification sections that define each concept normatively.

- **§1 (Introduction) made spine-appropriate.** §1.1 is rewritten as a compact "what GDX is" orientation that retains the small worked example, states that this document is the normative definition, and routes the learner/evaluator to the Primer. §1.4 (Where GDX Fits) and §1.5 (Scope) are retained. The design-goals enumeration and the five-format comparison now live in the Primer.

- **§3 retained as a relocation stub.** The §3 slot is kept (numbering is unchanged to preserve cross-references in this document and its companions) and now contains a short notice that the conceptual development is in the Primer, with pointers to the normative homes of those concepts (§4 data model, §5 text form, §6 vocabulary, §7 roles/axioms, §8 composition).

- **Spine cross-references re-pointed to spine-internal homes.** Every reference that previously cited §3.x for a concept the spine depends on now cites the authoritative spine section instead: genus-split / proof-by-collapse citations point to §7.16 axiom R4; predicate-model citations point to §7.4 and §7.15; the Anchor-anchor citations point to §5.4.5; the identity/value-split mentions in the §4.1 ADR point to the Primer for the concept and to §4.1 itself for the authoritative basis. The specification body now contains no cross-reference *into* the Primer for any normative dependency — the spine stands alone for an implementer.

- **Section numbering preserved.** Rather than renumber (which would invalidate section citations in this document and in the Path, Cookbook, Format Comparison, and other companions), the original numbers are kept, with §3 occupied by the relocation stub. The TOC marks §3 as moved.

Migration: none for data or implementations. Readers who used §1.1–1.3 or §3 for learning should now use the GDX Primer; readers using the normative sections are unaffected. Companion documents that cite §3.x of the specification for *conceptual* material should re-point to the Primer; companions citing the normative sections are unaffected.

---
