# GDX — Cookbook of Canonical Patterns

- **Status:** Draft v0.29.0 (companion to GDX Core Specification v0.43.0, working draft, pre-1.0)
- **Date:** 2026-12-31
- **Editors:** 
- **Authors:** Julian Mussi


## Abstract

This document is a companion to the GDX Core Specification. It is non-normative: it documents idiomatic GDX shapes for common modeling tasks. The patterns demonstrate the structural and schema mechanisms defined by the core specification (§3 through §7); they do not introduce new semantics.

Section references of the form §3, §5, §7 etc. refer to the GDX Core Specification.

The vocabulary identifiers used in these examples (`gdx:`, `schema:`, `vocab:`, etc.) are illustrative. Specific vocabulary content is defined by the relevant vocabulary specification, not by this document. The short prefixes are aliases chosen for readability; data that is stored or exchanged carries the authority each alias stands for (the full expansion of the CURIE), not the alias.

Every example is a complete GDX document: its top-level elements are root-eligible (Objects, HEADs, Templates, REL declarations, or Packages — Core Spec §7.2 rule 1). A Record or a Property never stands at the root. Where an edge or a reference in an example names a root that the example does not show (`@bob`, `@com.acme`), that root is assumed to carry that Id in this document or in one loaded alongside it (Core Spec §6.4.1). GDX has no comment syntax (Core Spec §4.6), so explanation sits in the prose around each example, never inside it.

## Status of This Document

This is the v0.29.0 working draft of the Cookbook, companion to the GDX Core Specification v0.43.0. v0.29.0 adds Pattern 41, a type that is a kind of another type (Core Spec v0.43.0, entries 117 and 118). Pattern 40 says that a slot's `--type` accepts subtypes, and Pattern 27 that a new version is not one unless it says so.

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.28.0 working draft of the Cookbook, companion to the GDX Core Specification v0.42.0. v0.28.0 adds Pattern 40, which restricts a slot to certain types, with a `--type` on a REF (Core Spec v0.42.0, entry 116) or with Extensions that carry REFs (`_%DEFOBJ`, entry 114). In Patterns 20 and 27, what a Template says about another Template is now such an Extension, not a REF, which declared a slot (entry 115).

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.27.0 working draft of the Cookbook, companion to the GDX Core Specification v0.41.0. v0.27.0 adds a guide to choosing between a REF and an @-edge (Pattern 38) and the form for recording what someone says about an existing element (Pattern 39). Pattern 22 follows the new reading of a REF's children, which are claims about its target (Core Spec v0.41.0, entries 109 to 111): its `role` example is now an @-edge. Patterns 7, 25 and 27 are aligned.

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.26.0 working draft of the Cookbook, companion to the GDX Core Specification v0.40.0. v0.26.0 adds the empty HEAD to Pattern 37 (Core Spec v0.40.0, entry 105), and Template slots without a Name to Pattern 6 (entry 108).

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.25.0 working draft of the Cookbook, companion to the GDX Core Specification v0.38.0. v0.25.0 adds recorded versions of a section, a `VAL*` with one Block to each VAL, to Pattern 11 (Core Spec v0.38.0, entries 101 and 102).

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.24.0 working draft of the Cookbook, companion to the GDX Core Specification v0.36.0. v0.24.0 adds two shapes to Pattern 22: a Set of REFs (`%OBJ*`) with a REF to a Set (`%[%OBJ*]`), and a Set of @-edges (`@OBJ*`) beside sibling edges (Core Spec v0.36.0, entries 91 and 92). Pattern 10 gains a list of values of different kinds (`VAL*`, entry 97). Pattern 11 no longer reaches inside a VAL, whose value is content (entry 98), and shows recorded copies. Pattern 8 shows typed Qualifiers (entry 99).

This is the v0.23.0 working draft of the Cookbook, companion to the GDX Core Specification v0.34.0. v0.23.0 follows the Node-element revision of Core Spec v0.34.0: the valueless Node element is spelled `N` (`NREC` is gone), every Node element carries a Name that says its kind, Node siblings may share a Name, and Node elements may hold @-edges, REFs, Qualifiers and Extensions. Pattern 18 is rewritten as "Semi-Structured Content (Node Elements)", and Pattern 23 adds the name-and-ordinal path segment (`para[2]`).

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.22.0 working draft of the Cookbook, companion to the GDX Core Specification v0.31.0, whose wording it follows: the value an edge or a reference carries is its *target*, written as a target literal (Core Spec v0.31.0, entry 80). v0.22.0 aligns the patterns with link-by-Id (Core Spec v0.30.0, entries 71–77): every link and reference binds to an Id, and a Name is a label that no reference resolves (a path segment aside). Roots and edges that examples link to now carry the Ids the links resolve to (`<OBJ &bob>`, `<REL &gdx:knows>`, `<DEFOBJ &CustomerV2>`); @-edges carry only a plain `@root` Resource; REFs to Templates are written `@Template`; the identity of an identified edge is its Id (`&employment-1`), not a Name; a composed reference's unmarked base matches a root of any role; and the reference productions are named `RootRef`, `PathRef`, `IdRef`, `RootPathRef` and `RootIdRef`. Alongside that pass: every example is now a complete document (Records and Properties that stood at the root are placed inside an Object; Patterns 6, 9, 11 and 35 no longer root a document in a `REC`, and Pattern 32 no longer roots one in Properties); the `--` and `//` "comments" in Patterns 22 and 28 are replaced by prose, since GDX has no comments; `...` elisions are replaced by valid content; the vocabulary document of Pattern 26 gives its Templates their own Ids (`acme:PersonShape`), since root Ids share one document scope; path examples use Names without `/`, since a path segment cannot contain one; the Abstract notes that stored data carries authorities, not aliases; and a new Pattern 37 shows a persistent aggregate (`HEAD`, Core Spec §6.17), appended so that no other pattern is renumbered.

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.21.0 working draft of the Cookbook, companion to the GDX Core Specification v0.27.0. v0.21.0 is a terminology alignment: the `Rel` field is renamed `Predicate` (Core Spec v0.27.0, entry 66), and the lowercase shorthand "rel" becomes "predicate" in prose. The `#` sigil is unchanged, so no example's authored content changes — the predicate *values* in these patterns (`#gdx:knows`, `#schema:author`, and the rest) are byte-identical to v0.20.0. Pattern 5 (Predicate-Aligned Property) and Pattern 17 (Predicate Declaration) already carried the word in their titles.

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.20.0 working draft of the Cookbook, companion to the GDX Core Specification v0.20.0. v0.20.0 adds a capture-first subsection to Pattern 7: an @-edge's `#rel` may be empty (the relationship exists by role, undefined as to nature, refined later on the same edge — Core Spec §6.4.2). v0.19.0 updates Pattern 22 with the value-resolution framing of REF (Core Spec §6.16) and expands the REF-vs-@-Edge choice guidance, which the Core Specification now routes to this document and the Primer as the non-normative home for borderline-case guidance.

This document was previously the v0.13.0 working draft, companion to the GDX Core Specification v0.13.0. The patterns documented here have stabilized alongside the core; future revisions will add patterns as common use cases emerge but will not remove existing entries except to merge or restructure them. v0.13.0 migrates all leaf-like `@KIND` references to the new `%KIND` REF family (Core Spec §6.16, entry 42 of the v0.13.0 changelog); Pattern 22 is rewritten as "Typed REF — Slot Holding a Handle to an Independent Element" and now includes a reification subsection (REF to an @-edge via `%@OBJ`/`%@REL`); Pattern 27 (Template Version Chain) is updated with the conceptual-shift note (Templates are vocabulary-layer, not graph-entities, so version chains are slot-bindings via `%DEFOBJ`, not graph statements). v0.13.0 also widens REL composition (Core Spec §6.15, entry 43): Pattern 17 (Predicate Declaration) is rewritten to demonstrate Properties (labels, descriptions, alias Sets) alongside @-edges and Extensions on a REL, with Property-vs-Extension choice guidance; Pattern 26 (Complete Vocabulary Document) updated to show the mixed-metadata-kinds pattern on RELs. v0.12.0 migrates `<EDGE …>` examples to `<@OBJ …>` per the @-Edge family (Core Spec §6.4, entry 41 of the v0.12.0 changelog); Pattern 7 (Edge Between Entities) is rewritten to demonstrate the new family including an edge-as-substance example (axiom E6 identity). v0.11.0 migrates leading-slash identifiers in examples to the new hierarchical-local form (no leading `/`); adds Pattern 16 (Parallel Constraint Vocabularies on One Template) demonstrating Layer 2b vocabulary pluralism; adds patterns demonstrating path-mode references (Pattern 23) and key-mode anchor references (Pattern 24); adds Pattern 20 (Adjunct Extension for Non-Schema Metadata) demonstrating Extensions beyond schema constraints; and adds Pattern 26 (Complete Vocabulary Document) showing how RELs with predicate-semantic Extensions, concept Objects, and Templates compose into a self-contained vocabulary.

Changes in v0.10.0 from v0.9.6 reflect Core Specification v0.10.0:

- **Set notation migration.** All `*PREFIX` Set notation has been migrated to `PREFIX*` suffix form (`*STR` → `STR*`, `*REC` → `REC*`). Examples in §3, §4, and §28 (formerly §25) are updated.
- **New `@KIND` reference patterns.** Three new patterns added: §20 (Typed Reference to an Addressable Element), §21 (Vocabulary Metadata Link), §22 (Template Version Chain). These cover the typed-reference primitive added in Core v0.10.0.
- **EDGE-vs-`@OBJ` clarification.** §7 (Edge Between Entities) now distinguishes EDGE's graph-statement role from the `@OBJ` typed-pointer role and cross-references §20.
- **Renumbering.** Former §20–§28 renumbered to §23–§31 to accommodate the inserted reference patterns. Internal cross-references updated.
- **Cross-references.** Compact Form section reference updated from §11.1 to §11.2 (its new location in Core v0.10.0).

---

## Table of Contents

The Cookbook is organized by pattern type:

- **Basic Shapes** (1–9): named Objects, composites, sets, edges, embedded values, qualifiers.
- **Schema and Constraints** (10–16): Templates, semantic types, validation, refinement, layered conformance, parallel constraint vocabularies.
- **Predicates and Vocabulary** (17): REL declarations.
- **Node Content, Annotation, and Adjunct Extensions** (18–20): semi-structured content, free-text notes, vocabulary-keyed adjunct statements.
- **References and Vocabularies** (21–27): identifier schemes, typed pointers, path-mode addressing, id references, vocabulary metadata, complete vocabulary documents, version chains.
- **Property State** (28): null, absent, and present.
- **Transport** (29–31): packaging, grouping, vocabulary export.
- **Use-Case Framings** (32–36): typed configuration through graph-structured data.
- **Persistent Aggregates** (37): a HEAD with its Body.
- **Linking** (38–39): choosing between a REF and an @-edge, and recording what someone says about an existing element.
- **Types** (40–41): limiting a slot to certain types or elements, and declaring that one type is a kind of another.

---

## 1. Named Object with Properties

The most common shape: an Object as the root, with Properties as direct children.

```
<OBJ &people/alice Alice
    <STR name : "Alice">
    <INT age : 24>
    <BOOL active : true>
>
```

The root carries an Id (`&people/alice`), its durable identity: persistence and every link and reference bind to it. `Alice` is its Name, a descriptive label free to change. An Object that nothing links to may carry a Name alone, as several later examples do, but it is then reachable only by a structural path; a target written `@Alice` would not find it, because no target literal resolves by Name (Core Spec §4.2.6).

## 2. Composite Property (Record)

When an Object has substructure that should be treated as a composite value, use a Record.

```
<OBJ Order123
    <REC shipping
        <STR carrier : "UPS">
        <STR tracking : "1Z999AA10123456784">
    >
    <FLOAT total : 1250.00>
>
```

The Record contains its children — `shipping` is not a separately addressable entity; it's a structured value belonging to the order.

## 3. Multi-Valued Attribute

Use a Set when an attribute has multiple values of the same type.

```
<OBJ Post42
    <STR title : "GDX is interesting">
    <STR* tags
        <STR : "blue">
        <STR : "red">
        <STR : "green">
    >
>
```

Set members carry their prefix but may omit identifiers — they identify themselves by position and value within the Set.

## 4. Multi-Valued Records

Sets may also carry Records as members. Record members within a Set typically carry meaningful identifiers.

```
<OBJ AddressBook
    <REC* contacts
        <REC alice
            <STR name : "Alice">
            <STR email : "a@example.com">
        >
        <REC bob
            <STR name : "Bob">
            <STR email : "b@example.com">
        >
    >
>
```

## 5. Predicate-Aligned Property

When a property has a shared semantic identity across documents, attach a `#predicate`.

```
<OBJ &people/alice
    <STR #schema:givenName fname : "Alice">
>
```

Two documents using `#schema:givenName` are talking about the same attribute regardless of how they locally name it. The `fname` Property above is semantically equivalent to the `firstName` Property in this document from another system:

```
<OBJ &crm/contact-17
    <STR #schema:givenName firstName : "Alice">
>
```

## 6. Schema-Aligned Slot

A Template declares slots with `Name` fields; an instance satisfies the Template by giving its children the same `Name` values. Cross-vocabulary alignment uses `#Predicate` to bridge differing local names.

```
<DEFREC &schema:address
    <STR #schema:streetName street>
    <STR #schema:city city>
    <STR #schema:usStateCode state>
    <INT #schema:extendedUSZip zip>
>

<OBJ &people/alice
    <REC homeAddress --schema:address
        <STR street : "Broadway">
        <STR city : "Oakland">
        <STR state : "CA">
        <INT zip : 94610>
    >
>
```

The Template is a root, and its Id (`&schema:address`) is what the instance's `--schema:address` resolves to. The instance is a Record, so it sits inside a root Object (a Record never roots a document), and it claims a `DEFREC` because a Record instance may claim only a Record Template (Core Spec §8.2.2).

Instance children align to Template slots by `Name` matching. When local names differ from Template slot names (for example, a localized instance using `prenom` where the Template declares `firstName`), the `#Predicate` field provides the alignment bridge:

```
<OBJ &profiles/fr-17 ProfileFR --schema:Person
    <STR #schema:givenName prenom : "Alice">
    <STR #schema:familyName nom : "Smith">
>
```

Here the instance is an Object claiming an Object Template (`schema:Person`, a `DEFOBJ` not shown). Its children have local `Name`s `prenom` and `nom`, which do not match the Template's slot `Name`s. The shared `#Predicate` values (`schema:givenName`, `schema:familyName`) align them to the corresponding slots.

A slot needs no `Name` when its `#Predicate` is enough, as is usual for an edge. Any number of edges may fill it, and each is checked against it:

```
<DEFOBJ &acme:Member
    <STR name>
    <@OBJ #acme:memberOf
        <STR since>
    >
>

<OBJ &people/bob --acme:Member
    <STR name : "Bob">
    <@OBJ #acme:memberOf : @teams/finance <STR since : "2021">>
    <@OBJ #acme:memberOf : @teams/audit <STR since : "2024">>
>
```

A slot with neither a `Name` nor a `#Predicate` is malformed, and so are two unnamed slots under one parent with the same prefix and `#Predicate` (Core Spec §8.2.1).

The `&Id` field is NOT used for Template-instance alignment; the Id is an element's durable machine identity and location-stable target, a separate concern from the `Name`-based (and `Predicate`-bridged) alignment shown here (see Pattern 24).

## 7. Edge Between Entities

@-edges (`@OBJ`, `@REL`, `@HEAD`) express directed relationships between graph-entities.

```
<OBJ &alice Alice
    <@OBJ #knows : @bob>
>

<OBJ &bob Bob>
```

This reads as: alice — knows → bob. The edge's Resource `@bob` names the root whose **Id** is `bob`; it never matches a Name, so a target written `<OBJ Bob>` (a Name only) would leave the edge unresolved. An @-edge's Resource is always a plain `@root`: edges join whole roots, and reaching inside one (`&id`, `$path`, `@root&id`, `@root$path`) is a REF's job (Pattern 22; Core Spec §6.4).

@-edges with attributes carry them as Record-like children:

```
<OBJ &alice Alice
    <@OBJ #knows : @bob
        <STR since : "2024-01-15">
        <FLOAT weight : 0.8>
    >
>
```

The edge attributes describe the *relationship*, not either endpoint.

An @-edge with identity is a persistent edge-entity — its substance endures across changes to predicate or attributes, and the edge can be referenced from other documents:

```
<OBJ &alice Alice
    <@OBJ &employment-1 #worksFor : @com.acme
        <STR startDate : "2024-01-15">
        <FLOAT confidence : 0.95>
    >
>
```

The Id `employment-1` is the edge's substance (Core Spec §6.4 axiom E6); the `#worksFor` predicate is its current assertion; the attributes describe the edge itself. Two edges with the same source, predicate, and target are distinct if their Ids differ. An edge may also carry a Name, but a Name only labels it; the identity is the Id. Another document reaches this edge with a REF to `@alice&employment-1` (see the reification example in Pattern 22).

An @-edge asserts a graph statement and admits attribute children. When the other element is instead the value of one of the parent's fields, use a REF (Pattern 22). Pattern 38 helps you choose.

**Capture-first: the undefined relationship.** An edge's `#predicate` may be omitted entirely. The role asserts that a relationship *exists* (it's an edge); the `#predicate` field specifies *what* it is, and may be empty — the relationship is then undefined as to nature (Core Spec §6.4.2). This is the shape for connections captured before their form is known: real-time capture, pending classification, a link observed before its nature is determined.

```
<OBJ sensor-hub
    <@OBJ &link-0192 : @device-7>
>
```

"sensor-hub stands in some relationship to device-7 — nature pending." Give the edge an `Id` — its durable identity, the substance that endures while the predicate is still pending — so it stays addressable; when the relationship is classified, refine the *same* edge by filling the field:

```
<OBJ sensor-hub
    <@OBJ &link-0192 #gdx:controls : @device-7>
>
```

Same edge, same Id, same target — identity and any references to the edge survive the refinement. Keep undefined relationships a visible backlog, not a resting place: they are queryable as a distinct state ("show all edges with an empty predicate"), and a Template can forbid them where strictness matters (a vocabulary-defined constraint, Core Spec §8.4) — a capture pipeline allows them, a published ontology rejects them.

## 8. Refining a Property with Constraints

Qualifiers attach metadata to a Property without changing its value.

```
<OBJ &sensors/room-4
    <FLOAT temperature : 21.5
        <.STR unit : "celsius">
        <.BOOL observed : true>
    >
>
```

Qualifiers refine the meaning of their parent and travel with the data. A consumer reading the temperature should consider the unit Qualifier when interpreting the value.

A Qualifier may carry a Type claim, as a Property may. Use one when the value-kind does not say what the value is, as with a date:

```
<FLOAT price : 19.99
    <.STR currency : "USD" --gdx:currencyCode>
    <.STR asOf : "2026-12-23" --gdx:date>
>
```

The Template named by the claim is a `DEFSTR`, and its value constraints apply to the Qualifier's value (Core Spec §6.9). An Extension takes a claim the same way: `<_STR acme:reviewedOn : "2026-12-23" --gdx:date>`.

## 9. Schema Definition and Materialization

Templates define the shape; instances claim them with `--type`. The Template may declare values for slot metadata (Predicate, default Resource) that the instance is silent about; those values are logically present on the instance via §8.2.3 of the Core Specification.

```
<DEFOBJ &com.acme.Customer
    <STR #schema:givenName firstName>
    <STR #schema:familyName lastName>
    <STR locale : "en-US">
>

<OBJ &customers/alice --com.acme.Customer
    <STR firstName : "Alice">
    <STR lastName : "Smith">
>
```

The customer is an Object, the unit of persistence, so the Template is a `DEFOBJ` (an Object instance may claim only an Object Template, Core Spec §8.2.2); `--com.acme.Customer` resolves to the Template's Id.

The instance is silent about each child's `Predicate`, and silent about `locale` entirely. By the universal claim rule (Core Spec §8.2.3): for `firstName` and `lastName`, the Template-supplied `Predicate`s are the effective values; for `locale`, the Template's default `Resource` is the effective value. The instance logically carries `Predicate`s of `schema:givenName` and `schema:familyName`, and a `locale` of `"en-US"`.

When the document is persisted, exchanged, or archived, **materialize** those Template-supplied values into the instance. The materialized form is what readers see when the schema is not available at read time:

```
<OBJ &customers/alice --com.acme.Customer
    <STR #schema:givenName firstName : "Alice">
    <STR #schema:familyName lastName : "Smith">
    <STR locale : "en-US">
>
```

The materialized instance is self-describing. A reader that does not load `com.acme.Customer` still sees the predicate alignments; a query for elements with `Predicate` `schema:givenName` finds this instance without resolving the Template. Materialization is recommended for persistence; it is optional for in-memory processing where the Template is already available.

Materialization does not extrapolate beyond what the Template explicitly declares. Missing slots are not invented; Constraint Extensions on the Template (Core Spec §8.4) remain Template-scoped and are not copied into the instance.

## 10. Embedded Structured Value (VAL)

When a structured value must occupy a value-bearing slot, use the VAL role. VAL provides a named slot whose value is itself an element, held in its native form instead of as a string.

```
<OBJ contact
    <VAL details
        <REC <STR email : "a@example.com"> <STR phone : "555-0100">>
    >
>
```

The VAL `details` is the slot in the containing Object; the Record occupant is the structured value the slot holds. The slot stays named in the parent's structure; the occupant carries the structured content with its own role intact.

When the slot itself is semantically aligned (the *slot* corresponds to a vocabulary predicate, distinct from the value's own alignment), put the `#predicate` on the VAL:

```
<OBJ employee
    <VAL #gdx:emergencyContact contactSlot
        <OBJ contacts/bob
            <STR #gdx:givenName name : "Bob">
            <STR #gdx:phoneNumber phone : "555-0100">
        >
    >
>
```

The VAL says "this is the employee's emergency-contact slot." The occupant Object says "the value is `contacts/bob`, a Person with these attributes." Two levels of alignment, one structural mechanism.

When a list holds values of different kinds, use a Set of VALs. Each member wraps one value:

```
<OBJ &ex:call-12
    <VAL* args
        <VAL <STR : "resize">>
        <VAL <INT : 300>>
        <VAL <%OBJ : @acme:image-4>>
    >
>
```

A VAL may hold a Set, so a `VAL*` is also the form for a list of lists. When every value is of one kind, use that kind's Set (`STR*`, `REC*`, `%OBJ*`) and no wrapper (Core Spec §6.13.4).

## 11. Embedded Alternative Representations

A common case for VAL is when an entity has multiple equivalent representations that should travel together. Each representation is a complete Object filling a named slot in the parent.

```
<OBJ &readings/swatch-17 colorReading
    <VAL lab
        <OBJ <FLOAT l : 50.0> <FLOAT a : 25.3> <FLOAT b : -12.7>>
    >
    <VAL rgb
        <OBJ <INT r : 124> <INT g : 89> <INT b : 200>>
    >
>
```

Each VAL names the representation slot (`lab`, `rgb`); each Object occupant is itself a structured entity. The slot identifies which representation the value provides; the occupant carries the structured content. Each representation is addressable as a slot of `colorReading`, by path (`<%VAL v : @readings/swatch-17$/lab>`) or by an Id on the VAL. What the slot holds is content: a reference reaches the representation as a whole, never a number inside it (Core Spec §6.11 axiom 7). If other elements need to point at `l` or `r`, write the representation as a Record, `<REC lab …>`.

The same rule makes a VAL the form for a recorded copy. Copies of one entity may carry the same Ids in one Object, and the edges in a copy state nothing about the present. Nothing in a copy has to resolve: it may come from another system, or refer to something since removed:

```
<OBJ &log/81
    <%OBJ subject : @acme:c-1001>
    <VAL before <OBJ &acme:c-1001 <STR name : "ACME Corp"> <@OBJ #managedBy : @acme:bob>>>
    <VAL after  <OBJ &acme:c-1001 <STR name : "ACME Inc"> <@OBJ #managedBy : @acme:carol>>>
>
```

A section of an Object is recorded the same way, as the Block it is. Each member of the `VAL*` is one version; the second has a Record the first did not:

```
<OBJ &log/83
    <%BLK section : @acme:article-42$/body>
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

A VAL holds exactly one element; several recorded elements are the members of a `VAL*` (Core Spec §6.11).

## 12. Width-Bounded Numeric Values

When a numeric value must commit to a specific representation width, use a representation suffix.

```
<OBJ &telemetry/frame-881
    <INT packetSize : 1500u16>
    <INT temperature : 25i8>
    <FLOAT angle : 1.5708f32>
    <INT largeBalance : 9999999999999999999bigint>
>
```

The suffix is a Layer 1 (representation) assertion. The value MUST fit the suffix's range; the implementation MUST preserve the representation through round-trip.

## 13. Decimal Precision for Real Numbers

When a real number requires exact decimal representation, use a decimal suffix.

```
<OBJ &orders/123
    <FLOAT price : 25.50d>
    <FLOAT taxRate : 0.0875d>
    <FLOAT coordinate : 37.7749295d128>
>
```

Without a suffix, the implementation chooses a representation. With a decimal suffix, the value is committed to decimal arithmetic semantics — exact for any finite decimal literal.

## 14. Bytes-Typed Properties

Use the `BYTE` prefix and the `0x...` literal form for opaque binary data.

```
<OBJ Contract2024
    <STR title : "Service Agreement">
    <BYTE contentHash : 0xe3b0c44298fc1c149afbf4c8996fb92427ae41e4>
    <BYTE signature : 0x4a3f8c2b9d1e7f0a5c8b6d4e2f1a9c7b8d3e5f0a>
>
```

Hex is the canonical form. For larger byte sequences where compactness matters, the `0z` base64 form is available:

```
<OBJ &attachments/greeting
    <BYTE compactBlob : 0zSGVsbG8sIHdvcmxkIQ==>
>
```

## 15. Combining Layer 1 and Layer 2 Assertions

A single property can carry both a representation suffix (Layer 1) and a Type claim (Layer 2).

```
<OBJ &inventory/bin-12
    <INT count : 25i8 --vocab:positive-i8>
>
```

The suffix asserts representation (`i8` width). The Type claim asserts structural conformance — the element resolves the `vocab:positive-i8` Template (by its `Id`, Core Spec §8.5.2) and aligns to its shape; any value constraint that Template carries (here, greater than zero) is checked separately.

The two assertions operate independently and are validated separately. Per Core Spec §2.2, conformance is layered into three rungs: representation (Layer 1), **structural conformance** (Layer 2 — resolution and Template-instance alignment, owned by GDX) and **constraint conformance** (Layer 3 — constraint-vocabulary checks, owned by external vocabularies). The Type claim here is a Layer 2 assertion; the greater-than-zero constraint the Template carries is Layer 3. The next pattern shows how Layer 3 admits multiple constraint vocabularies on a single Template.

## 16. Parallel Constraint Vocabularies on One Template

A single Template MAY carry constraints expressed in multiple constraint vocabularies simultaneously. Each vocabulary's identifiers are opaque to GDX (Core Spec §8.4); GDX records them as well-formed Extensions and assigns no meaning. Consumers each read the vocabularies they understand and ignore the rest.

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

The Template carries seven Constraint Extensions drawn from three vocabularies (`xsd:`, `json:`, `acme:`). GDX validates that all seven are well-formed Extension carriers structurally attached to the `DEFSTR` Template. It does not interpret any of the constraint identifiers.

Three classes of consumer process this Template:

- An **XSD-aware consumer** reads the `xsd:` constraints, applies XSD validation semantics, and ignores the rest.
- A **JSON-Schema-aware consumer** reads the `json:` constraints, applies JSON-Schema semantics, and ignores the rest.
- A **vendor-specific consumer** reads `acme:semantic-class` to drive domain behavior; it ignores the validation vocabularies entirely.

None of the consumers conflict; all coexist on the same data. This is the parallel-schemas property: GDX is the substrate, the constraint vocabularies ride on top, and pluralism falls out for free.

This pattern is useful when a single document needs to satisfy reviewers in different ecosystems — for example, an integration that ships data into both an XSD-validated pipeline and a JSON-Schema-validated pipeline without forking the document. It is also useful for migrations: a Template may carry both an old constraint vocabulary and a new one during a transition period, with consumers reading whichever they support.

## 17. Predicate Declaration

Use `REL` to declare a predicate as a first-class entity. A REL's purpose is fully discharged by its Id, which a REL MUST carry: it is what a `#predicate` field and an `@REL` edge resolve to. Children are metadata about the predicate, and authors choose what to attach based on what the consumer needs to read.

```
<REL &gdx:knows>

<REL &gdx:manages
    <STR rdfs:label : "manages">
    <STR rdfs:comment : "Asserts a management relationship between two Persons.">
    <STR* aliases <STR : "supervises"> <STR : "leads">>
    <@REL #gdx:inverse : @gdx:reportsTo>
    <_BOOL gdx:transitive : false>
>

<REL &gdx:reportsTo>
```

The bare REL declares a predicate with no metadata. The `@REL` edge resolves to the root REL whose Id is `gdx:reportsTo`, declared here in the same document. The second form attaches a mix of metadata kinds:

- **Properties** (`<STR rdfs:label …>`, `<STR rdfs:comment …>`, `<STR* aliases …>`) carry data about the predicate — labels, descriptions, alternative names. The values are consumer-conferred: a documentation tool reads `rdfs:label`, a search index reads `aliases`. GDX-core records them as data; nothing in the core interprets them.
- **@-edges** (`<@REL #gdx:inverse …>`) carry graph-statement assertions about how the predicate relates to other vocabulary entities. The inverse edge is a first-class statement linking `gdx:manages` to `gdx:reportsTo`.
- **Extensions** (`<_BOOL gdx:transitive …>`) carry primitive-valued vocabulary-defined semantic axioms a validator or reasoner acts on.

**Property vs Extension on a REL.** Both are admitted; choose by what the metadata *is*:

- Property → data for humans or downstream lookup (labels, descriptions, version, authorship)
- Extension → semantic axiom for a validator or reasoner (symmetry, transitivity, cardinality)

Mechanical rule: would a validator/reasoner act on it? → Extension. Is it for humans or downstream lookup? → Property.

REL declarations may appear at the document root or within vocabulary documents.

## 18. Semi-Structured Content (Node Elements)

Use Node elements when material does not fit GDX's structured kinds: imported data whose shape is not known in advance, ad-hoc payloads, or running content such as a document's body. A Node element's `Name` says what kind of element it is, Node siblings may repeat that Name, and their order is kept (Core Spec §6.12).

```
<OBJ Import427
    <STR source : "legacy-system-v3">
    <INT recordCount : 4521>
    <N rawAuditData
        <NSTR originalFormat : "csv">
        <NINT columnCount : 12>
        <N row
            <NSTR field1 : "value">
            <NINT field2 : 42>
        >
        <N row
            <NSTR field1 : "other">
            <NINT field2 : 7>
        >
    >
>
```

`N` is the Node element with no value; `NSTR`, `NINT`, `NFLOAT`, `NBOOL` and `NBYTE` carry a value of that kind. Every Node element MUST carry a `Name`, its kind: `row` here, which repeats. Two Node elements may share a Name only when their parent is a Node element. Under a structured parent every named child is unique, Node elements included (`<N rawAuditData>` names one slot of its Object), and under a Node parent the named Qualifiers, Extensions, REFs and @-edges are still unique (Core Spec §4.4.4).

Node content is not isolated. A Node element's children are Node elements, @-edges, REFs, Qualifiers, Extensions and Annotations (Core Spec §7.2 rule 5), so running content can carry links, interpretation and display formatting:

```
<OBJ &notes/2026-11-30
    <N body
        <NSTR heading : "Findings">
        <N para
            <.STR lang : "en">
            <NSTR text : "The second run ">
            <NSTR text : "confirms"
                <_BOOL em : true>
            >
            <NSTR text : " the earlier result."
                <@OBJ #cite:supports : @study-12>
            >
        >
    >
>
```

- The Qualifier `<.STR lang>` is part of what the paragraph means (Core Spec §6.9); removing it changes the data.
- The Extension `<_BOOL em>` is display formatting (Core Spec §6.10). A consumer that does not know its vocabulary ignores it, and a tool that wants plain text drops every `_` child without knowing the format.
- The @-edge states `cite:supports(run, study-12)`. Its source, the `text` run that holds it, is the subject of the statement; the root `notes/2026-11-30` is only its context, where it is stated (Core Spec §6.4, axiom E7). A query for "which notes cite study-12" reads edges and their context roots.

An `N` carries no `--type`: there is no Node Template, and a format's content rules are a profile over Node content. A scalar Node element MAY claim the Property Template of its value kind, as a Property does (`<NSTR code : "{…}" --gdx:json>`; Core Spec §8.2.2).

A path reaches into Node content like any other (GDX Path Expressions §10.1). Where Node siblings share a Name, `@notes/2026-11-30$/body/para/text` matches three elements and is unresolved as a REF's target; `@notes/2026-11-30$/body/para/text[2]` selects the second run (Pattern 23).

## 19. Annotation for Provenance

Use `REM` to attach human-readable notes that should travel with the data.

```
<OBJ Order123
    <REM : "Imported from legacy system 2026-04-27">
    <REM : "Reviewed by jmussi 2026-04-28">
    <STR customer : "ACME Corp">
    <FLOAT total : 1250.00d>
>
```

Annotations carry no semantic weight in the data model but survive round-trip serialization. They are appropriate for provenance, audit trails, and editorial notes when the content is free-text intended for human or tooling consumption without a vocabulary-defined interpretation.

When the metadata is keyed to a vocabulary and intended for a specific consumer to interpret, use an Extension instead — see the next pattern.

## 20. Adjunct Extension for Non-Schema Metadata

Extensions (Core Spec §6.10) are not limited to schema-validation constraints on Templates. The same vocabulary-defined adjunct-statement mechanism is used wherever a consumer needs to attach a typed, vocabulary-keyed assertion to an element — provenance, presentation hints, migration directives, audit trails, application-specific metadata. Each Extension is opaque to GDX; the consumer that understands the vocabulary acts on it, others ignore it.

Provenance attached to an Object instance:

```
<OBJ orders/2026-04-29
    <_STR acme:source-system : "legacy-orders-v3">
    <_STR acme:imported-at : "2026-04-29T14:22:10Z">
    <_INT acme:import-batch : 42>
    <STR customer : "ACME Corp">
    <FLOAT total : 1250.00d>
>
```

A presentation hint attached to a Property:

```
<OBJ &reviews/2026/emp-42
    <INT score : 87
        <_STR ui:color : "green">
        <_STR ui:label : "Performance Score">
    >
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
    <_STR migrate:default-email : "unknown@example.com">
>
```

`_%DEFOBJ` is an Extension that carries a REF to a Template. A Template is a root, so it reaches `CustomerV1` with the root form, `@CustomerV1` (the Template is shown in Pattern 27).

A confidence Extension on an @-edge:

```
<OBJ &alice
    <@OBJ #knows : @bob
        <_FLOAT analytics:confidence : 0.87>
        <_STR analytics:source : "co-authorship-graph">
    >
>
```

In each case, GDX records the Extension as a well-formed element; nothing in GDX-core interprets the vocabulary identifier (`acme:source-system`, `ui:color`, `migrate:from-v1`, `analytics:confidence`). A consumer that understands the vocabulary processes the Extension; one that doesn't ignores it. Multiple vocabularies may coexist on the same element — the same Object, Property, or @-edge may carry `xsd:`, `acme:`, `ui:`, and `analytics:` Extensions side by side, each processed by its respective consumer.

**Extension vs Annotation.** Annotations (Pattern 19) are free-text without a vocabulary identifier; Extensions are vocabulary-keyed and typed. Use Annotation for human commentary that doesn't need machine interpretation; use Extension when a specific consumer needs to recognize the metadata by identifier and act on it programmatically.

**Extension vs Qualifier.** Qualifiers (Pattern 8) are *constitutive*: they refine how their parent is read (Core Spec §6.9), and removing a Qualifier changes what the parent means. Extensions are *adjunct* — removing an Extension does not change the parent's identity, value, or validity. Use Qualifier when the metadata is part of the value's meaning (a unit on a measurement); use Extension when the metadata is an assertion alongside the value (a provenance claim about the measurement).

## 21. Target with Custom Identifier Scheme

Object Ids are not constrained to any particular scheme. Use whatever fits your system: a local token, a hierarchical local, a GUID (an Id may begin with a digit), a CURIE, or an IRI.

```
<OBJ &alice>
<OBJ &people/alice>
<OBJ &7f3a2b9c-4e21-4f88-91d5-abcdef012345>
<OBJ &gdx:Person>
<OBJ &https://acme.com/people/alice>
```

These are five distinct roots, one per scheme. @-edges to them use the `@OBJ` prefix and name each root by its Id:

```
<OBJ &reading-list
    <@OBJ #knows : @alice>
    <@OBJ #references : @people/alice>
    <@OBJ #describes : @7f3a2b9c-4e21-4f88-91d5-abcdef012345>
    <@OBJ #cites : @https://acme.com/people/alice>
>
```

The resolver finds each root by its Id, first among this document's roots, then in documents loaded alongside, then — for an IRI, or a CURIE that expands to one — by global resolution where the implementation supports it (Core Spec §6.4.1); the format does not constrain the scheme. The Id goes on the `&` field: an Object that carried `people/alice` only as its Name would not be found by `@people/alice`. Ids may not begin with `/` (Core Spec §4.4.1, §4.4.3); the leading-slash form is the path-mode target syntax (see Pattern 23).

## 22. Typed REF — Slot Holding a Handle to an Independent Element

When a slot's content should be *sourced from another element* — a configuration pointing at a service, a schema-bound instance pointing at its Template, a derived view pulling a value from an interior position in a source document — use the REF family (Core Spec §6.16). A REF is GDX's **value-resolution** construct: "the value here is the value of the resolved target." The document stores the address (that is what round-trips); dereferencing yields the target — a whole element used as a value, or a field inside one. Read `<%OBJ database : @primary-db>` as "the database is primary-db". REFs use the `%KIND` prefix, which tells them from @-edges (`@OBJ`, `@REL`, `@HEAD`): an edge records a relationship between two whole entities.

Configuration / wiring:

```
<OBJ &ServerConfig
    <STR name : "web-01">
    <%OBJ database : @primary-db>
    <%OBJ fallback : @secondary-db>
    <%DEFOBJ #conformsTo : @ServerConfigV2>
    <%REC sharedDefaults : @global-defaults$/server-defaults>
>
```

`%OBJ` is a REF whose target is an Object; `%DEFOBJ` targets a Template; `%REC` targets a Record at an interior path. The reader and validator know the target's kind from the prefix: `%OBJ` resolves to an Object, `%REC` to a Record, `%BLK` to a Block, `%.STR` to a string Qualifier, `%@OBJ` to an @-edge (reification — see below), and so on.

The literal says how far the reference reaches. `@primary-db` and `@ServerConfigV2` take the root form: each names a root (an Object, a Template) by its Id. `@global-defaults$/server-defaults` is a root plus a path, reaching a Record inside the root `global-defaults`. A plain `@root` can only ever find a root, so it is malformed under a prefix whose role is never a root — `%REC`, `%STR`, `%.STR`, `%@OBJ`, a REF to a Set — and such targets are reached with `&id`, `$path`, `@root&id` or `@root$path` instead (Core Spec §4.2.6).

The closed REF family is generated by a single rule: `%` wraps any role-prefix, or a Set prefix in brackets, to produce a REF-to-that-role.

**Facts about the link do not go on a REF.** A REF's children are about its target (Core Spec §6.16 R3). A `role` written under `<%OBJ database : @primary-db>` would say that `primary-db` itself is read-write. To say that this server uses it for reading and writing, use an @-edge:

```
<OBJ &ServerConfig
    <@OBJ #acme:usesDatabase database : @primary-db
        <STR role : "read-write">
    >
>
```

Or keep the REF and put it in a Record with the other fact:

```
<OBJ &ServerConfig
    <REC database
        <%OBJ server : @primary-db>
        <STR role : "read-write">
    >
>
```

**REF or @-edge?** A REF says what a field contains; an @-edge says how two entities are connected. Pattern 38 has the questions to ask and worked examples.

**Many references.** When one slot holds a list of handles, use a Set of REFs. When the list lives in another element, point at it with a bracketed REF:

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

`%OBJ*` is a Set of REFs to Objects. `%[%OBJ*]` is one REF, to a Set of that kind. The `*` always applies last, and brackets hold the Set a REF points at (Core Spec §5.5).

**Many edges.** Several edges can be siblings or members of a Set, and the choice decides who the statements are about:

```
<OBJ &ex:run-7
    <@OBJ #ex:uses : @ex:hopper>
    <@OBJ #ex:uses : @ex:press>
    <@OBJ* #ex:actionsNotTaken notTaken
        <@OBJ #ex:empties does : @ex:hopper>
        <@OBJ #ex:changes does : @ex:binder>
    >
>
```

The siblings say that `ex:run-7` uses the hopper and the press. The members of `notTaken` have the Set as their subject, so nothing here says that the run emptied the hopper (Core Spec §6.13.3). Use siblings for ordinary relationships of the parent, however many there are; use `@OBJ*` when the collection itself is what the edges are about.

**Reification — REF to an @-edge.** When an @-edge carries identity (per Core Spec §6.4 axiom E6), it becomes addressable as a persistent substance. A REF prefixed `%@OBJ`, `%@REL` or `%@HEAD` is a handle to such an edge:

```
<OBJ &alice
    <@OBJ &knows-bob-2024 #knows : @bob>
>

<OBJ &audit-record
    <%@OBJ source : @alice&knows-bob-2024>
    <STR confidence : "verified">
    <STR auditedBy : "SecurityTeam">
>
```

The edge inside `alice` carries the Id `knows-bob-2024`, its identity. The audit-record's REF `@alice&knows-bob-2024` is a root plus an Id: it finds the root whose Id is `alice`, then the element with Id `knows-bob-2024` inside it. An edge is never a root, so a plain `@knows-bob-2024` would be malformed under `%@OBJ`; within the same document, `&knows-bob-2024` would also reach it.

The audit-record references the specific edge by its Id; the edge itself remains owned by `alice` per axiom E2′. The fields `confidence` and `auditedBy` beside the REF are about the audit-record. To say something about the relationship itself, write it under the REF (Pattern 39). Reification lets external documents make statements *about* a relationship without disturbing the relationship itself.

The three prefixes `%@OBJ`, `%@REL` and `%@HEAD` are the reification forms: a REF whose target is an Object-edge, a REL-edge or a HEAD-edge respectively. This is the canonical mechanism for making statements about graph relationships — the alternative (replicating an edge to make claims about it) loses the identity that makes the assertion specific.

## 23. Reference to a Non-Identified Element via Path

When the target of a reference is not a globally identifiable Object — when it's a Record inside an Object, a specific item in a list, or a Qualifier hanging off a Property — the root form (`@id`) cannot reach it. If the element carries an Id, the Id form reaches it (Pattern 24); if it does not, the path form addresses it by its structural location.

```
<OBJ &orders/2026 order2026
    <REC shipping
        <STR street : "123 Main St">
        <STR city : "Oakland">
    >
    <REC billing
        <STR street : "PO Box 9">
        <STR city : "Berkeley">
    >
>

<OBJ &orders/2026/preferences
    <%REC defaultShippingTo : $/order2026/shipping>
>
```

The Resource `$/order2026/shipping` is a path-mode target literal (`PathRef`). The `$` introduces path mode; the `/order2026/shipping` traverses from the document root into the root Object whose Name is `order2026` and then into its `shipping` Record. The reference resolves to that Record element. A path stays within the current document.

A path is the one place a Name takes part in addressing, and a path segment cannot contain `/` (it is the separator). That is why the root carries the Name `order2026` for the path to step through, and its durable identity on its Id, `orders/2026`. The same Record is reached from the root's Id with a root plus a path, `@orders/2026$/shipping`, which also works from another document and does not depend on the root's Name.

Targets inside another root compose the root form with a path:

```
<OBJ &orders/2026/gift-note
    <%REC alicesPreferredAddress : @people/alice$/addresses/[1]>
>
```

This `RootPathRef` is a root plus a path. The `@people/alice` portion resolves the root Object whose Id is `people/alice` (the root form never matches a Name); the `$/addresses/[1]` portion then traverses from that Object to its `addresses` child and then to that child's first element by document order.

Path segments select by different fields depending on the segment's first character:

- A bareword (`shipping`, `addresses`) matches by `Name`. It cannot contain `/`.
- A `#`-prefixed token (`#gdx:knows`) matches by `Predicate`.
- A bracketed numeral (`[1]`, `[3]`) matches the *N*-th child in document order, 1-based.
- A bareword followed by a bracketed numeral (`para[2]`) matches the *N*-th child carrying that `Name`, 1-based. It is the way to select one of several Node siblings that share a Name (Pattern 18); a bare `para` that matches more than one of them is unresolved.

A path used as a REF's Resource MUST resolve to exactly one element of the matching role; zero matches, multiple matches, and matches of the wrong role all leave the target unresolved. The GDX Path Expressions Specification (`GDX-Path.md`) gives the full grammar and resolution rules.

Id-based addressing — for elements that carry an `Id` field (their durable machine identity) — is covered in Pattern 24; it provides location-stable references that survive document restructuring.

## 24. Reference to an Id-Bearing Element via Base

When an element carries an `Id` field, that Id is its **durable machine identity** — a fixed handle independent of the element's Name and of where it sits in the document tree, and the thing persistence and durable graph links bind to. Because it is location-stable, it is the recommended target for references that must survive document restructuring: long-lived archival references, cross-document audit links, and references into Sets of similar elements (log entries, transactions, events). (An element's `Name`, by contrast, is a *descriptive* label used for alignment, path segments and display; no reference resolves by it. Renaming an element does not change its identity, but changing its Id does.) When the id-bearing element is a **root-level entity** (a top-level Object, REL, or HEAD), its Id is a *root id*: the root form (`@bob-id`) reaches it from any document, and it may be the target of an `@`-edge — `<@OBJ #knows : @bob-id>` — as well as of a `%`-reference; an Id on an interior element is REF-addressable only, by `&id` within its document or `@root&id` from anywhere (Core Specification §4.2.6, §4.4.5, §6.4).

```
<OBJ &system/audit-log
    <REC* entries
        <REC &entry-12345 #log:event
            <STR severity : "warn">
            <STR message : "auth failure">
            <STR timestamp : "2026-05-20T08:14:33Z">
        >
        <REC &entry-12346 #log:event
            <STR severity : "info">
            <STR message : "session start">
            <STR timestamp : "2026-05-20T08:15:01Z">
        >
    >
>

<OBJ &compliance/incident-7
    <%REC originatingEvent : @system/audit-log&entry-12345>
>
```

The target literal `@system/audit-log&entry-12345` is a `RootIdRef`. The `@system/audit-log` portion resolves the audit-log root Object by its Id; the `&entry-12345` portion then looks up the id-bearing element within that Object's scope. The reference resolves to the Record with that Id.

If the audit log is later restructured — entries archived into nested categories, reorganized by severity, etc. — the reference continues to resolve as long as the Id is preserved. A path-based equivalent like `@system/audit-log$/entries/[1]` would break under any such change.

When the referencing element shares a document with the id-bearing target, the `@Base` portion may be omitted; bare `&entry-12345` is an `IdRef` that searches outward from the reference to the document root (Core Specification §4.4.5). It never leaves its document. Placed in the same document as the audit log above, this root reaches the same Record:

```
<OBJ &compliance/internal-incident
    <%REC originating : &entry-12345>
>
```

Id uniqueness is scoped to the enclosing Object (or to the document for transport-layer elements); see Core Specification §4.4.5. Two different audit-log Objects MAY each have their own `&entry-12345` without collision. A bare `&entry-12345` searches outward region by region and the first region holding the Id decides; if that region holds it twice — two such logs in one document, referenced from outside both — the reference is ambiguous and is left unresolved. A `RootIdRef` such as `@system/audit-log&entry-12345` pins the scope to one root.

The base of a composed form need not be an Object. An unmarked base matches a root of any root-eligible role — Object, REL, HEAD, Template, Package or Group — since root Ids are unique within a document and the Id alone picks the root. For an id-bearing annotation on a REL declaration, or an id-bearing slot-documentation inside a Template, an explicit base role marker MAY be added as a check. The marker is one of the closed prefix-vocabulary keywords (`OBJ`, `REL`, `HEAD`, `DEFOBJ`, `PKG`, `GRP`, etc.) followed by `:`:

```
<REL &gdx:knows
    <STR &description : "Asserts that the subject knows the object.">
>

<OBJ &vocabulary/docs
    <%STR knowsDoc : @REL:gdx:knows&description>
>
```

The `@REL:gdx:knows` base resolves to the root whose Id is `gdx:knows` and checks that it is a REL; without the marker, `@gdx:knows&description` resolves to the same element, and a mismatch between marker and root leaves the target unresolved (Core Spec §4.2.6, §4.4.5).

XML practitioners may recognize this pattern as the equivalent of `xml:id`. Convention: when converting GDX ↔ XML, GDX's `Id` corresponds to XML's `xml:id` attribute.

## 25. Vocabulary Metadata Link

REL declarations may reference other RELs to express vocabulary relationships — inverse, sameAs, subPropertyOf, and similar predicates that describe how predicates relate to each other.

```
<REL &gdx:manages
    <@REL #gdx:inverse : @gdx:reportsTo>
>

<REL &gdx:reportsTo>
```

The `@REL` child of `gdx:manages` declares that its inverse predicate is `gdx:reportsTo`. A consumer that understands the `gdx:inverse` vocabulary can traverse a "manages" edge in reverse by following this link.

Schema cross-references between predicates and Templates use the same mechanism:

```
<REL &gdx:hasAuthor
    <%DEFOBJ #gdx:range : @Person>
>

<DEFOBJ &Person
    <STR name>
>
```

The `%DEFOBJ` child of `gdx:hasAuthor` declares that the predicate's range is the `Person` Template — instances reached through `gdx:hasAuthor` edges should conform to the `Person` contract. The Template is a root, so the REF names it with the root form, `@Person`, which resolves to the Template's Id. This is a REF because an @-edge reaches only Objects, REL declarations and HEADs, and a Template is none of these. The `#gdx:range` predicate means the same on either. For domain/range pointing at *concept-Objects* (which are Objects and therefore graph-entities), use `@OBJ` instead: `<@OBJ #gdx:domain : @acme:Person>`.

## 26. Complete Vocabulary Document

A GDX vocabulary document defines the predicates, concepts, and schemas of a domain as a single self-contained document. Predicates are REL declarations; concepts are Objects with conceptual Ids; schemas are Templates. Because all three are GDX, the entire vocabulary is parseable and queryable with the same tools as the instance data it describes.

```
<OBJ &acme:Concept
    <STR rdfs:label : "Concept">
    <STR rdfs:comment : "Top-level concept in the acme: vocabulary.">
>

<OBJ &acme:Person
    <STR rdfs:label : "Person">
    <@OBJ #rdfs:subClassOf : @acme:Concept>
>

<OBJ &acme:Organization
    <STR rdfs:label : "Organization">
    <@OBJ #rdfs:subClassOf : @acme:Concept>
>

<REL &acme:knows
    <STR rdfs:label : "knows">
    <STR rdfs:comment : "Asserts an acquaintance or social relationship.">
    <@OBJ #acme:domain : @acme:Person>
    <@OBJ #acme:range  : @acme:Person>
    <_BOOL acme:symmetric : true>
>

<REL &acme:employs
    <STR rdfs:label : "employs">
    <@OBJ #acme:domain : @acme:Organization>
    <@OBJ #acme:range  : @acme:Person>
    <@REL #acme:inverse : @acme:employedBy>
>

<REL &acme:employedBy
    <STR rdfs:label : "employed by">
    <@OBJ #acme:domain : @acme:Person>
    <@OBJ #acme:range  : @acme:Organization>
>

<DEFOBJ &acme:PersonShape
    <STR #acme:givenName given>
    <STR #acme:familyName family>
    <REC* #acme:knows knowsList>
>

<DEFOBJ &acme:OrganizationShape
    <STR #acme:legalName name>
    <REC* #acme:employs employees>
>
```

Every root carries an Id, and the @-edges resolve to those Ids. Root Ids share one document scope, so the Templates take their own Ids (`acme:PersonShape`, `acme:OrganizationShape`) rather than reusing the concept Objects' Ids; two roots with the Id `acme:Person` would make the document malformed (Core Spec §4.4.5).

This vocabulary document defines:

- **Three concept Objects** (`acme:Concept`, `acme:Person`, `acme:Organization`), each addressable by its Id from other vocabularies and instances. The `acme:Concept` Object plays the role a Class or top-of-hierarchy would in OWL; `rdfs:subClassOf` links subordinate concepts to it.
- **Three REL declarations** (`acme:knows`, `acme:employs`, `acme:employedBy`) carrying a mix of metadata kinds: Properties for human-facing labels and descriptions (`<STR rdfs:label …>`, `<STR rdfs:comment …>`), @-edges for predicate-axiom statements (`<@OBJ #acme:domain …>`, `<@REL #acme:inverse …>`), and Extensions for primitive-valued semantic axioms (`<_BOOL acme:symmetric …>`). The choice between Property and Extension follows the "data vs axiom" rule (Pattern 17).
- **Two Templates** (`acme:PersonShape`, `acme:OrganizationShape`) that bind instance shape to the concepts. The Template slots carry predicate tokens aligning slot semantics to the vocabulary's predicates.

The document is one GDX file. A consumer reading it gets the predicates, the concept taxonomy, the schemas, and the alignment between them in a single parse. An instance document claiming `--acme:PersonShape` can be validated against the Template, traversed through `acme:knows` edges, and aligned to other vocabularies through `#rdfs:subClassOf` and similar cross-references.

This pattern combines the smaller patterns (17 Predicate Declaration, 25 Vocabulary Metadata Link, schema patterns) into a coherent unit. The vocabulary itself is data; nothing in this document requires a separate schema language or external metadata layer.

## 27. Template Version Chain

Templates can reference other Templates to declare version succession, supersession, or compatibility. This makes vocabulary evolution self-describing.

```
<DEFOBJ &CustomerV1
    <STR firstName>
    <STR lastName>
>

<DEFOBJ &CustomerV2
    <STR firstName>
    <STR lastName>
    <STR email>
    <_%DEFOBJ gdx:supersedes : @CustomerV1>
>
```

The `_%DEFOBJ` Extension inside `CustomerV2` says that `CustomerV2` supersedes `CustomerV1`, the root Template with that Id. A migration tool consuming both documents can follow the chain to understand which Templates are predecessors and which are successors.

The same mechanism works for marking deprecation:

```
<DEFOBJ &Customer
    <_%DEFOBJ gdx:supersededBy : @CustomerV2>
    <STR firstName>
    <STR lastName>
>
```

**Why an Extension.** Every other child of a Template declares a slot. A plain `<%DEFOBJ supersedes : @CustomerV1>` would ask each customer to carry a `supersedes` field. An Extension is said about the Template itself, and instances are not affected (Core Spec §6.10).

**A new version is not a subtype.** `gdx:supersedes` records history. It does not let a `CustomerV2` fill a slot typed `--CustomerV1`. If every V2 customer really is a V1 customer, `CustomerV2` can also declare that with a `--type` (Pattern 41), and GDX then checks it.

These are vocabulary patterns — the specific terms (`gdx:supersedes`, `gdx:supersededBy`) are defined by the GDX Common Vocabulary or application-specific vocabularies, not by the core specification. What the core specification provides is the `_%DEFOBJ` form; the vocabulary provides the terms and defines what follows from them.

## 28. Null, Absent, and Present

A Property may exist in three distinct states with different meanings.

**Property absent** — not part of this instance:

```
<OBJ Customer
    <STR firstName : "Alice">
    <STR lastName : "Smith">
>
```

**Property null** — present but no value (analogous to SQL `NULL`):

```
<OBJ Customer
    <STR firstName : "Alice">
    <STR middleName>
    <STR lastName : "Smith">
>
```

The empty-value form is equivalent and accepted on input:

```
<OBJ Customer
    <STR firstName : "Alice">
    <STR middleName : >
    <STR lastName : "Smith">
>
```

Both forms denote null. The bare form (no `:`) is canonical for serialization; the empty-value form (`: ` with no value) is supported because it arises naturally during editing — when a user removes a value from a present element by deleting the literal but leaving the separator. Conforming serializers normalize the empty-value form to the bare form on output.

**Property present with value** — has an explicit value:

```
<OBJ Customer
    <STR firstName : "Alice">
    <STR middleName : "Marie">
    <STR lastName : "Smith">
>
```

A consumer reading the absent form knows nothing about middleName — it may not apply, may not have been collected, or may not exist in the source data.

A consumer reading the null form knows that middleName was *considered* and is *unknown*.

A consumer reading the present form knows the value of middleName.

The three-state distinction applies to all Resource-bearing kinds. For an integer, `quantity` absent:

```
<OBJ Order123 <STR customer : "ACME">>
```

`quantity` null — it is unknown:

```
<OBJ Order123 <STR customer : "ACME"> <INT quantity>>
```

`quantity` present with a value (zero is a value, not empty):

```
<OBJ Order123 <STR customer : "ACME"> <INT quantity : 0>>
```

For string-typed Properties only, there is a fourth conceptual state — present with empty value:

```
<OBJ Customer
    <STR firstName : "Alice">
    <STR middleName : "">
    <STR lastName : "Smith">
>
```

The empty string is a legitimate string value, distinct from null. A consumer reading this form knows that middleName was considered and is known to be empty (the customer has no middle name, or has an empty middle name in their record). This empty state applies only to strings; for integers, floats, bools, bytes, and targets, there is no "empty value" concept — `<INT count : 0>` is the integer zero (a value), not "empty integer".

## 29. Transport Wrapper for Multiple Objects

When transporting multiple Objects together with metadata about the transport, wrap them in a Package.

```
<PKG customer-import-2026-04-29
    <STR source : "crm-v3">
    <STR contentType : "customer-batch">
    <INT count : 3>
    
    <OBJ &customers/alice Alice
        <STR name : "Alice">
        <STR email : "alice@example.com">
    >
    <OBJ &customers/bob Bob
        <STR name : "Bob">
        <STR email : "bob@example.com">
    >
    <OBJ &customers/carol Carol
        <STR name : "Carol">
        <STR email : "carol@example.com">
    >
>
```

The Package metadata (source, contentType, count) describes the transport; the contained Objects are extracted and stored individually by the receiver. The Package itself is discarded after unpacking. Each payload Object carries an Id, the durable identity it is stored under and that links to it bind to once it is at rest; the Names are labels only. While in transit the payload Objects are sibling roots, so an edge or REF inside one reaches another by `@customers/bob` at the first resolution tier (Core Spec §6.4.1).

## 30. Transport Partitioning with Groups

When a Package conveys multiple distinct collections, partition them with named Groups.

```
<PKG color-libraries-2026-04-29
    <STR source : "color-management-system">
    <STR exportType : "full">
    
    <GRP pantone
        <STR libraryName : "Pantone Solid Coated">
        <STR version : "2023">
        <OBJ &Pantone-485-C
            <FLOAT l : 47.2>
            <FLOAT a : 67.8>
            <FLOAT b : 54.1>
        >
        <OBJ &Pantone-186-C>
    >
    
    <GRP ral
        <STR libraryName : "RAL Classic">
        <STR version : "2022">
        <OBJ &RAL-3020>
        <OBJ &RAL-9010>
    >
>
```

The colours after the first are shown without their properties to keep the example short. Each Group carries its own metadata (libraryName, version) describing the partition. Groups are unpacked alongside the Package; the contained Objects retain their independent identity and lifecycle.

## 31. Vocabulary Export with Groups

Vocabularies that contain many Templates and RELs can use Groups to organize related declarations.

```
<PKG gdx-standard-vocab-v1
    <STR vocabName : "gdx-standard">
    <STR version : "1.0.0">
    <REM : "GDX Common Vocabulary export">
    
    <GRP numerics
        <REM : "Width-bounded numeric types">
        <DEFINT &gdx:i8
            <_INT gdx:min : -128>
            <_INT gdx:max : 127>
        >
        <DEFINT &gdx:i16
            <_INT gdx:min : -32768>
            <_INT gdx:max : 32767>
        >
        <DEFFLOAT &gdx:f64>
    >
    
    <GRP predicates
        <REM : "Common relational predicates">
        <REL &gdx:knows>
        <REL &gdx:manages
            <@REL #gdx:inverse : @gdx:reportsTo>
        >
        <REL &gdx:reportsTo>
    >
>
```

The receiver imports the vocabulary by extracting all contained Templates and RELs; the Group organization is informational and does not affect how the receiver stores or uses the imported items. Each Template and REL carries the Id that `--type`, `#predicate` and `@REL` resolve to. The inverse is an `@REL` edge, as in Pattern 17, and it resolves to `gdx:reportsTo` because roots carried in the same Package or Group are checked first (Core Spec §6.4.1). The vocabulary metadata is illustrative; `gdx:min` and `gdx:max` stand for whatever constraint vocabulary the export uses.

## 32. Use as Typed Configuration

GDX at its simplest is typed key-value configuration. Use Properties as the direct children of a single root Object; no nesting, no schema, no predicates. Comparable in shape to YAML or TOML configuration but with explicit types and no inference traps. (Properties cannot stand at the document root themselves; a root must be root-eligible, Core Spec §7.2 rule 1.)

```
<OBJ &config/app
    <STR databaseHost : "db.internal">
    <INT databasePort : 5432>
    <BOOL tlsEnabled : true>
    <STR logLevel : "info">
    <FLOAT timeoutSeconds : 30.0>
>
```

A team using GDX at this level gets explicit typing (no inference about whether `5432` is an integer or a string) and round-trip stability without learning anything beyond the primitive Property prefixes.

The Compact Form (§11.2) is line-oriented and indentation-based, similar in shape to YAML, and serves the same role with even less syntactic noise.

## 33. Use as Structured Application Data

Adding Records and Sets to Properties yields nested structured data, comparable in shape to JSON.

```
<OBJ Server
    <STR name : "web-01">
    <REC network
        <STR host : "10.0.1.42">
        <INT port : 8080>
        <BOOL tlsEnabled : true>
    >
    <STR* allowedOrigins
        <STR : "https://app.example.com">
        <STR : "https://admin.example.com">
    >
>
```

This level uses Objects, Records, and Sets but nothing beyond the structural data-layer kinds. No predicates, no schemas, no graphs. Familiar nested-object shape with explicit types throughout.

## 34. Use as Semantically-Aligned Interchange

Adding `#predicate` fields to Properties enables cross-system semantic alignment without committing to a triple model.

```
<OBJ Server
    <STR #vocab:hostName name : "web-01">
    <STR #vocab:ipAddress address : "10.0.1.42">
    <INT #vocab:portNumber port : 8080>
>
```

Two systems can exchange data even when they use different local field names because the predicate identifies the shared meaning. This is RDF-style semantics layered onto a document-friendly format — no separate triple store, no SPARQL, no ontology stack required.

## 35. Use as Schema-Validated Contracts

Adding Templates declares the shape an instance is expected to satisfy. Templates are themselves GDX elements, with the same syntax and parsing as data.

```
<DEFOBJ &vocab:Server
    <STR name>
    <STR address>
    <INT port>
>

<OBJ &servers/web01 web01 --vocab:Server
    <STR name : "web-01">
    <STR address : "10.0.1.42">
    <INT port : 8080>
>
```

The server is an Object, so its Template is a `DEFOBJ` (Core Spec §8.2.2), and `--vocab:Server` resolves to the Template's Id. Templates declare the contract; instances claim to satisfy it; validators check. The Template can travel in the same document as the instances it describes, or in a separate vocabulary file that consumers resolve by the Template's Id.

## 36. Use as Graph-Structured Data

Adding @-edges and IRI-form Object Ids yields fully graph-structured data with relationships, attributes on relationships, and external resolvability.

```
<OBJ &https://infra.acme.com/server/web01
    <STR name : "web-01">
    <@OBJ #vocab:dependsOn : @https://infra.acme.com/db/primary
        <STR since : "2024-01-15">
    >
    <@OBJ #vocab:routesTo : @https://infra.acme.com/cache/edge>
>
```

Relationships are explicit, traversable, and queryable. The Object Ids are full IRIs — globally resolvable and interoperable with RDF-aware systems: each `@https://…` edge target is found by its Id, in a loaded document or, where the implementation supports it, by network resolution (Core Spec §6.4.1). The same document can be parsed as a tree, stored as relational rows, traversed as a graph, or exchanged with any RDF-aware system that resolves the IRIs.

The progression across Patterns 32 through 36 demonstrates that the same format scales from typed configuration to graph-structured data without changing parsers, tooling, or syntax. Applications use the level of feature engagement that fits their problem.

## 37. Persistent Aggregate (HEAD)

When a document is one persistent thing that needs metadata about the thing as a whole — a status, a revision, a retention class — wrap its principal content in a `HEAD` (Core Spec §6.17). A HEAD holds at most one **Body**, an Object or a REL declaration, together with named typed **slots** (Properties and Records) and adjuncts (Extensions and Annotations).

```
<HEAD &reports/2026-q3
    <STR status : "draft">
    <INT revision : 3>
    <REC retention
        <STR class : "finance">
        <INT years : 7>
    >
    <REM : "Awaiting sign-off">
    <OBJ report
        <STR title : "Quarterly report">
        <STR period : "2026-Q3">
    >
>

<OBJ &teams/finance
    <@HEAD #acme:publishes : @reports/2026-q3>
>
```

The Body is the `report` Object: it is the HEAD's only child of an entity role, so it needs no marker, Name or position to be found (H3). `status`, `revision` and `retention` are slots describing the aggregate; the `REM` is an adjunct. A HEAD with two is malformed.

The HEAD's Id, `reports/2026-q3`, is a root Id. It identifies the aggregate, not the report it carries, and it is what the `@HEAD` edge from `teams/finance` resolves to. The Body is owned interior content: while it sits in the HEAD it is not an @-edge target (H4, H7), and Ids inside the HEAD are interior Ids, reached by a REF (`@reports/2026-q3&id`, or `@reports/2026-q3$/report/title` by path). The Body is replaceable — a new revision of the report can take its place without changing the HEAD's identity (H9).

A HEAD may be written before its Body exists. An empty HEAD says that the aggregate exists and that no Body is present; a slot can say why:

```
<HEAD &reports/2026-q4
    <STR status : "planned">
>
```

Edges can already point at `@reports/2026-q4`, and they still resolve when the report is added.

Choose between the three wrappers by what the boundary is for. A Package wraps any number of roots for transport and is discarded on receipt; a HEAD wraps at most one entity as a persistent aggregate and is retained; an Object on its own has children but no division between an envelope and a body. Wrapping is never required: an unwrapped root Object stays targetable by `@OBJ` (H8). A HEAD MAY claim a `DEFHEAD` Template, which aligns its slots by Name and validates its Body structurally rather than by Name (Core Spec §6.14); a HEAD never contains another HEAD and appears only at the document root, as Package or Group payload, or as a VAL occupant.

## 38. Choosing Between a REF and an @-Edge

Both point at something that lives elsewhere, and either can often be made to work. The difference is what you are telling the reader:

- A **REF** (`%`) says *what a field contains*: "The order's customer **is** Bob."
- An **@-edge** (`@`) says *how two things are connected*: "Alice **knows** Bob."

**The quick test.** Go through these in order and stop at the first yes.

1. *Is the target something other than a whole Object, REL or HEAD?* An address inside a customer, a single string and a Template are examples. Use a **REF**; an edge cannot reach it.
2. *Is there anything to say about the connection itself?* Since when, how many, in what role, according to whom. Use an **edge**.
3. *Would you want to follow the connection, count it, or refer to it from elsewhere?* Use an **edge**.
4. *Would the parent be incomplete without it, like a form with a blank box?* Use a **REF**.
5. *Still unsure?* Use an **edge**. Changing a REF into an edge later means changing every Template and query that expects the REF. An edge has room for more from the start.

### Two people: an edge

```
<OBJ &people/alice
    <STR name : "Alice">
    <@OBJ #ex:knows : @people/bob>
    <@OBJ #ex:knows : @people/carol>
>
```

Alice is complete without Bob. That she knows him is a fact about the two of them, so it is an edge, even if nothing more is ever said about it. Knowing a second person is simply a second edge.

### An order and its customer: a REF

```
<OBJ &orders/1001
    <STR placed : "2026-12-29">
    <%OBJ customer : @people/bob>
    <%REC shipTo : @people/bob&home>
>
```

An order has a box marked "customer", and Bob goes in it. Whoever reads the order expects to see him there. `shipTo` could only be a REF, because it points at one address inside Bob's Object.

### A job: an edge, because the job has facts of its own

```
<OBJ &people/alice
    <@OBJ #ex:worksFor : @com.acme
        <STR title : "Engineer">
        <INT since : 2019>
    >
>
```

The title and the year belong to neither Alice nor Acme. They belong to the job. To decide what goes on an edge, imagine an Object that stood for the connection, here "Alice's job at Acme", and ask what fields it would have.

These are ordinary Properties. A Qualifier (`.STR`) is for something that changes how the whole is read, as it is on any Object (Pattern 8).

### An order line: the usual mistake

You want to say that three of a product were ordered.

```
<OBJ &orders/1001
    <%OBJ item : @products/7
        <INT quantity : 3>
    >
>
```

This is well-formed and says the wrong thing. What stands under a REF is about the target, so it says that *the product* has a quantity of 3. Either of these says what was meant:

```
<OBJ &orders/1001
    <@OBJ #ex:orders : @products/7
        <INT quantity : 3>
    >
>
```

```
<OBJ &orders/1001
    <REC* lines
        <REC
            <%OBJ item : @products/7>
            <INT quantity : 3>
        >
    >
>
```

In the first, the quantity belongs to the ordering. In the second, it belongs to the line, which has two fields: an item and a quantity. The first suits data that is read as a graph, the second data that is read as a document.

**Read it aloud to check.** Say each child as a sentence about what it describes. Under a REF, start with the target: "*The product* has a quantity of 3." Under an edge, start with the connection: "*This ordering* has a quantity of 3." The sentence that is true tells you which form to use.

### When there is nothing to say about the connection

`<@OBJ #ex:knows : @people/bob>` and `<%OBJ #ex:knows friend : @people/bob>` on Alice both say that Alice knows Bob: a `#predicate` means the same wherever it stands. What differs is what software will do:

| | @-edge | REF |
|---|---|---|
| Showing Alice | Bob appears as a link | Bob may be shown in the field, as a value would be |
| "Who is connected to Alice?" | found | missed by a query that follows edges |
| A second one | write another edge | the field is taken; use a Set of REFs (`%OBJ*`) |
| Later adding `since` | add a Property to the edge | replace the REF with an edge |
| Pointing at the connection from elsewhere | give the edge an Id | not possible |

## 39. Recording What Someone Says About an Element

Sometimes a document needs to say something about an element it does not own: a claim to be checked, a proposed correction, a note from another system. Point at the element with a REF, and write what is claimed under it.

```
<OBJ &statements/1
    <STR text : "Bob has lived in Iowa since 1995">
    <%OBJ #ex:subject sub : @people/bob
        <@OBJ #ex:livesIn : @places/iowa
            <INT #ex:since since : 1995>
        >
    >
    <@OBJ #ex:assertedBy : @people/alice>
>
```

The line under `sub` is exactly what could be written on Bob's own Object, and it means the same: Bob lives in Iowa. What differs is who says it. Here it is a claim made by `statements/1`, and Bob's Object is not changed. To accept the claim, write the line on Bob's Object.

Each part has the form it does for a reason:

- `sub` is a REF. It says which element the statement is about.
- `livesIn` is an edge, because Iowa is an entity and there is something to say about living there: `since`.
- `assertedBy` is an edge of the statement, because it is about the statement and not about Bob.

**When a value is only a string,** use a Property:

```
<OBJ &statements/2
    <%OBJ #ex:subject sub : @people/bob
        <STR #ex:livesIn home : "Iowa">
    >
>
```

**When the subject is not in the system,** use a Record in place of the REF. The claim under it does not change:

```
<OBJ &statements/3
    <REC #ex:subject sub
        <STR name : "Bob">
        <STR #ex:livesIn home : "Iowa">
    >
>
```

**A correction** may use a field name that the target already has:

```
<OBJ &corrections/12
    <%OBJ #ex:corrects target : @people/bob
        <STR name : "Robert">
    >
    <@OBJ #ex:proposedBy : @people/alice>
>
```

Nothing has to be looked up before writing this, and Bob's `name` stays as it is. A reader sees two values from two sources: Bob's record, and a proposal.

**A claim about a relationship** points at the edge, which needs an Id:

```
<OBJ &people/alice
    <@OBJ &job-1 #ex:worksFor : @com.acme>
>

<OBJ &corrections/13
    <%@OBJ #ex:corrects target : @people/alice&job-1
        <INT since : 2019>
    >
>
```

`corrections/13` says that Alice's job at Acme began in 2019.

**Reading the data back.** What Bob's Object holds is his record. What stands under a REF to Bob is somebody's claim. A query for what is said about Bob can return both, and must say which document each claim comes from (Core Spec §6.16 R3, §10.2).

**REF or VAL?** What is under a REF is a claim about an element that exists. A `VAL` (Pattern 11) holds a copy of some GDX and claims nothing. Use a VAL to keep what a record looked like at some time.

## 40. Restricting a Slot to Certain Types

**One type: use `--type`.** On a slot that holds the value, it types the value. On a REF, it types the target (Core Spec §6.16 R7):

```
<DEFOBJ &acme:Invoice
    <REC billTo --acme:Address>
    <%OBJ customer --acme:Person>
    <%OBJ* approvers --acme:Person>
>
```

`customer` points at a Person, and so does every member of `approvers`. A type that is declared as a kind of Person also counts (Pattern 41). GDX checks this without a vocabulary.

**Several unrelated types, or an @-edge.** A `--type` names one Template, and an @-edge takes none. Put an Extension that carries REFs on the slot (Core Spec §6.10, §8.4):

```
<DEFOBJ &acme:Order
    <%OBJ customer
        <_%DEFOBJ* acme:targetType
            <_%DEFOBJ : @acme:Person>
            <_%DEFOBJ : @acme:Company>
        >
    >
    <@OBJ #acme:shipsFrom
        <_%DEFOBJ acme:targetType : @acme:Warehouse>
    >
    <STR contact
        <_%DEFSTR* acme:anyOf
            <_%DEFSTR : @acme:email>
            <_%DEFSTR : @acme:phone>
        >
    >
>
```

- `customer` may point at a Person or a Company.
- A `shipsFrom` edge may point at a Warehouse. One type needs no Set.
- `contact` may hold an email address or a phone number.

An instance looks as it always does. The Extensions stay on the Template:

```
<OBJ &orders/9 --acme:Order
    <%OBJ customer : @com.acme>
    <@OBJ #acme:shipsFrom : @warehouses/reno>
    <STR contact : "orders@example.com" --acme:email>
>
```

`acme:targetType` and `acme:anyOf` are made up for this example. GDX checks that the Extensions are well formed. A validator that knows the vocabulary checks the restriction, and the vocabulary says the rest, such as whether a subtype of `acme:Person` counts as one.

**The same form lists elements that are not types.** A list of permitted Objects is a `_%OBJ*`, and a list of strings kept in one place is reached by one REF to the Set:

```
<OBJ &acme:lists
    <STR* &countries countries
        <STR : "CA">
        <STR : "US">
    >
>

<DEFOBJ &acme:Shipment
    <%OBJ status
        <_%OBJ* acme:oneOf
            <_%OBJ : @acme:packed>
            <_%OBJ : @acme:sent>
        >
    >
    <STR country
        <_%[STR*] acme:valuesFrom : @acme:lists&countries>
    >
>
```

**Without the `_`**, a `<%DEFOBJ …>` inside a Template is a slot that every instance has to fill.

## 41. A Type That Is a Kind of Another Type

Give the more specific Template a `--type` of its own. It names the more general one (Core Spec §8.2.5):

```
<DEFOBJ &acme:Person
    <STR name>
    <STR email>
>

<DEFOBJ &acme:Employee --acme:Person
    <STR name>
    <STR email>
    <STR badge>
>

<DEFOBJ &acme:Ticket
    <%OBJ reportedBy --acme:Person>
>

<OBJ &people/bob --acme:Employee
    <STR name : "Bob">
    <STR email : "bob@example.com">
    <STR badge : "E-104">
>

<OBJ &tickets/7 --acme:Ticket
    <%OBJ reportedBy : @people/bob>
>
```

`reportedBy` asks for a Person. Bob is an Employee, every Employee is a Person, so the ticket conforms. Bob's type is still `acme:Employee`.

**Write out every slot.** `name` and `email` appear in both Templates, because nothing is inherited. A validator reports `acme:Employee` if it lacks one of Person's slots, or if a slot has another prefix, `#Predicate` or type. A slot's type may be narrower: where Person has `<REC home --acme:Address>`, Employee may have `<REC home --acme:USAddress>` if a US address is declared as a kind of address.

**It works in one direction.** A slot typed `--acme:Employee` does not accept a Person.

**One of several kinds.** A field that holds one of several shapes is a general type with one Template for each shape. The general type may have no slots at all:

```
<DEFREC &acme:Block>

<DEFREC &acme:Paragraph --acme:Block
    <STR text>
>

<DEFREC &acme:Figure --acme:Block
    <STR src>
    <STR caption>
>

<DEFOBJ &acme:Article
    <REC lead --acme:Block>
    <REC* blocks --acme:Block>
>

<OBJ &articles/12 --acme:Article
    <REC lead --acme:Paragraph <STR text : "GDX is a graph format.">>
    <REC* blocks
        <REC --acme:Paragraph <STR text : "It has Templates.">>
        <REC --acme:Figure <STR src : "fig1.svg"> <STR caption : "A Template">>
    >
>
```

The `--type` on each Record says which kind it is, and a reader sees it without loading a Template. In `blocks`, each member carries its own type, so the Set carries none (Core Spec §8.2.1).

Anyone may declare another kind of `acme:Block`. To close the list, or to refuse a plain `acme:Block`, put an Extension from your vocabulary on the Template (Core Spec §8.4).

**A Template has one supertype.** To accept two unrelated types, list them (Pattern 40).
