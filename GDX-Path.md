# GDX Path Expressions — Specification

- **Status:** Draft v0.19 (companion to GDX Core Specification v0.42.0, working draft)
- **Date:** 2026-12-31
- **Companion to:** GDX Core Specification v0.42.0
- **Authors:** Julian Mussi


## Abstract

This document defines the GDX Path Expression — a syntax and resolution model for addressing individual elements within a GDX document by their structural location. Path expressions complement the root form (`@Base`, a root element by its Id) and the Id form (`&Id`) of the target literal defined in the GDX Core Specification by providing access to elements that carry no Id, including Records, Blocks, value Properties, Qualifiers, and Extensions.

The path grammar is uniform across all consuming contexts. This specification defines the syntax and per-segment selection semantics; the cardinality and failure semantics for any given consumer (target literals, delta operations, queries) are specified by the consuming layer. This document normatively defines address-mode behavior — the cardinality contract used by `%KIND` REF elements (Core Specification §6.16). Query-mode and delta-mode behaviors are reserved for future companion specifications.

This specification resolves the `$PathExpression` reservation in Core Specification §11.4 (Path-Mode Target Resolution). It defines the five target-literal forms recognized in `%KIND` REF resources and `@OBJ`/`@REL`/`@HEAD` @-Edge resources: `RootRef` (`@Base`), `PathRef` (`$PathExpression`), `IdRef` (`&Id`), `RootPathRef` (`@Base$PathExpression`), and `RootIdRef` (`@Base&Id`). An @-Edge resource is always a `RootRef` (Core Specification §6.4). The composed forms `RootPathRef` and `RootIdRef` reach inside a root element, in this document or another, by structural path or by durable id respectively. The `Base` production carries an optional role marker (`@OBJ:id`, `@REL:id`, `@DEFOBJ:id`, etc.) drawn from the closed prefix vocabulary; when omitted, the base matches a root of any root-eligible role carrying the Id, and when present the marker is checked.

This document does not address query-mode semantics (wildcards, filters, descendant axis, projections), delta/patch operations, or filter expression languages. The syntactic territory those features require is enumerated as reserved (§9) so that v1 path expressions remain forward-compatible.


## Table of Contents

1. [Notation](#1-notation)
2. [Scope and Modes](#2-scope-and-modes)
3. [Path Expression Syntax](#3-path-expression-syntax)
4. [Segment Kinds](#4-segment-kinds)
5. [Composition with the Root and Id Forms](#5-composition-with-the-root-and-id-forms)
6. [Resolution Algorithm](#6-resolution-algorithm)
7. [Address-Mode Singularity](#7-address-mode-singularity)
8. [Required Changes to GDX Core Specification](#8-required-changes-to-gdx-core-specification)
9. [Reserved Syntax for Future Revisions](#9-reserved-syntax-for-future-revisions)
10. [Open Items](#10-open-items)
11. [Appendix A — Complete Grammar](#appendix-a--complete-grammar)
12. [Appendix B — Worked Examples](#appendix-b--worked-examples)
13. [Appendix C — Migration Notes](#appendix-c--migration-notes)


---

## 1. Notation

This document uses Extended Backus-Naur Form with the conventions established in the GDX Standard Form — Grammar Specification §1:

| Symbol  | Meaning                                       |
|---------|-----------------------------------------------|
| `::=`   | Production definition                         |
| `\|`    | Alternation                                   |
| `*`     | Zero or more repetitions                      |
| `+`     | One or more repetitions                       |
| `?`     | Optional (zero or one occurrence)             |
| `(...)` | Grouping                                      |
| `"..."` | Literal terminal (exact characters)           |
| `[a-z]` | Character class (single character in range)   |

Productions are case-sensitive. Whitespace within a `PathExpression` is restricted normatively (§3.4); productions in this document do not show whitespace explicitly.

Cross-references of the form "Core Spec §X.Y" refer to the GDX Core Specification. Cross-references without prefix refer to sections of this document.

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be interpreted as described in RFC 2119.


---

## 2. Scope and Modes

A *path expression* is a textual selector that, when evaluated against a defined starting element, yields a (possibly empty) set of elements drawn from the GDX document tree. The same grammar serves multiple consuming contexts, each of which imposes its own cardinality requirement on the result.

| Mode     | Consumer                                              | Cardinality required | Failure semantics                |
|----------|-------------------------------------------------------|----------------------|----------------------------------|
| Address  | `%KIND` REF elements; future delta operations         | Exactly one          | Unresolved target / op fails     |
| Query    | Future query / projection contexts                    | Any (0..many)        | Empty result is valid            |
| Test     | Future existence-test operations                      | Any (0..1 as boolean)| Path absence is a defined outcome|

The grammar defined in this specification is identical across all modes. Cardinality enforcement is a property of the consuming specification, not of the path expression itself. Address mode is normatively defined here (§7); query and test modes are reserved for future revisions.

A v1 path expression — using only the segment kinds and separators defined in §3 and §4 — is forward-compatible with any future query-mode or delta-mode extension. The syntactic slots reserved for those future modes (§9) do not appear in v1 paths.


---

## 3. Path Expression Syntax

### 3.1 Overall Form

A `PathExpression` is introduced by the `$` sigil in textual contexts that accept a target literal (Core Spec §4.2.6). The path begins with a `/` segment separator and consists of one or more path segments, each separated by `/`:

```ebnf
PathExpression ::= "/" Segment ("/" Segment)*
```

The leading `/` is REQUIRED; bare `$` followed by a segment without an intervening `/` is malformed. This requirement reserves the `$./` and `$../` forms for a future relative-path extension (§9).

A `PathExpression` MUST contain at least one segment. The following are malformed:

- `$` alone (no path body).
- `$/` (leading separator with no segment).
- `$/foo/` (trailing separator).
- `$/foo//bar` (empty segment between separators).

The leading slash of the `PathExpression` is the path-mode marker, not a segment. Subsequent slashes are segment separators.

### 3.2 Segments

Each segment is exactly one of four selector forms:

```ebnf
Segment ::= NameSegment | NameOrdinalSegment | PredicateSegment | OrdinalSegment
```

Segment kind is determined by the segment's first character and, for a segment that begins with a Name, by whether the Name is followed by `[`:

| First character    | Segment kind     |
|--------------------|------------------|
| `#`                | `PredicateSegment`     |
| `[`                | `OrdinalSegment` |
| otherwise (letter or `_`), no `[` after the Name | `NameSegment` |
| otherwise (letter or `_`), `[` after the Name    | `NameOrdinalSegment` |

A segment carries one selector, with one exception: the `NameOrdinalSegment` (`name[n]`, §4.5) combines a Name with an ordinal counted among the children that carry that Name. It is the only compound segment. Other compound segments — those combining selector forms in other ways within a single step (for example, a Name combined with a Predicate constraint) — remain reserved for a future revision (§9).

Id-based addressing does not appear as a path segment. The `Id` field is a in-document id mechanism (Core Spec §3.2, §5.4.3) and is addressed via the `&Id` target literal forms (§5) rather than by path traversal. A path expression that walks structurally to an id-bearing element is permissible (matching the element by Name, Predicate, or position) but inefficient compared to the direct Id form; the path syntax intentionally does not provide an Id-matching segment kind.

### 3.3 Lexical Alphabet

The character set within a `NameSegment`, the Name of a `NameOrdinalSegment`, and a `PredicateSegment` is governed by the `SegmentName` production (§4.1). The `SegContChar` alphabet is a narrowing of the Core Spec §4.4.1 `NameContChar` alphabet: within a path segment, the `/` character is **not** a valid continuation character. This narrowing applies only inside a path expression; in other identifier-bearing positions, identifiers continue to admit `/` as a continuation character so that IRIs remain valid identifiers.

A `SegmentName` ends at the first character outside `SegContChar`. When that character is `[`, the segment continues with an ordinal subscript (`[` `Ordinal` `]`) and is a `NameOrdinalSegment` (§4.5): `para[2]` is the Name `para` with the ordinal 2, never a Name spelled `para[2]`. After the closing `]` the segment ends, and the next character is a `/` separator or a character that ends the path. A `SegmentName` not followed by `[` is a `NameSegment`.

A `PathExpression` terminates when the lexer encounters a character outside the segment-internal alphabet, other than a `[` that opens a `NameOrdinalSegment`'s subscript. In practice, this is typically a whitespace character, a `>` closing-bracket, or another sigil character.

### 3.4 Whitespace Rules

No whitespace is permitted anywhere within a `PathExpression`. The path is a single contiguous token bounded by:

- The `$` introducer (or the `$` following the `@Base` portion of a composed form, §5) on the left.
- The first character outside the segment-internal alphabet on the right.

The whitespace tightness rule for `$` and `@` (no whitespace between sigil and content) is established by Core Spec §4.1.1.


---

## 4. Segment Kinds

### 4.1 NameSegment

```ebnf
NameSegment    ::= SegmentName

SegmentName  ::= SegStartChar SegContChar*
SegStartChar ::= ALPHA | "_"
SegContChar  ::= ALPHA | DIGIT | "_" | "-" | "." | ":"

ALPHA        ::= "A".."Z" | "a".."z"
DIGIT        ::= "0".."9"
```

A `NameSegment` is a bareword. It matches each child element whose `Name` field is string-equal to the segment text, using the case-sensitive ordinal comparison defined in Core Spec §3.2. A **structured parent** is a parent that is not a Node element, a Set, a Package or a Group. Under a structured parent a `NameSegment` matches at most one child, because every named child there carries a Name no sibling shares, Node elements included (Core Spec §4.4.4). Under a Set, a Package or a Group, the members or payload are not compared with each other, so a `NameSegment` may match several of them; the parent's other named children (a Set's Qualifiers, a Package's metadata Properties) are compared with each other and are unique. Under a Node parent it may match several, because two Node elements whose parent is a Node element may share a Name; a `NameOrdinalSegment` (§4.5) then selects one of them. The other named children of a Node parent (Qualifiers, Sets of Qualifiers, REFs, @-edges) are still unique. Under any parent, Extensions, Sets of Extensions and Annotations are not compared, so a `NameSegment` that names one may match several.

Examples:

- `addr` matches a child with `Name` `addr`.
- `gdx:Person` matches a child with `Name` `gdx:Person` (a CURIE; `:` is in `SegContChar`).
- `com.acme.Address` matches a child with that dotted Name.

The `SegContChar` alphabet excludes `/` (cf. Core Spec §4.4.1 `NameContChar`). To address an element whose `Name` itself contains `/`, give the element an Id (Core Spec §3.2, §5.4.3) and address it via the `&Id` target literal (§5.1), or, if it is a root element, via the root form (`@Base`).

### 4.2 PredicateSegment

```ebnf
PredicateSegment ::= "#" SegmentName
```

A `PredicateSegment` matches a child element whose `Predicate` field is string-equal to `SegmentName`. CURIEs and other identifier forms admitted by `SegmentName` are valid as the Predicate value. An element whose Predicate field is empty — for example, an @-edge whose relationship is undefined as to nature (Core Spec §6.4.2, added in Core v0.20.0) — is matched by no `PredicateSegment`; only a named Predicate can be selected by `#SegmentName`. To address such an element, use an `OrdinalSegment` or, when it carries an `Id`, the `&Id` target literal.

Examples:

- `#gdx:knows` matches a child with `Predicate` `gdx:knows`.
- `#schema:givenName` matches a child with that Predicate.

The Predicate field is not constrained to be unique among the children of an element. Multiple Properties, Edges, or other elements MAY share the same Predicate value (Core Spec §6.4 explicitly allows multiple Edges of the same Predicate between the same source/target pair). A `PredicateSegment` therefore may match zero, one, or many child elements at the data layer.

Address-mode consumers (§7) require exactly one match. Authors writing paths in address-mode contexts SHOULD select segments such that the terminal step matches a single child; this typically means using an `NameSegment` or `OrdinalSegment` at any step where multiple siblings could share a Predicate. Alternatively, when the target element carries an `Id`, the `&Id` target literal (§5.1) addresses it directly without requiring path traversal at all.

### 4.3 OrdinalSegment

```ebnf
OrdinalSegment ::= "[" Ordinal "]"
Ordinal        ::= NONZERO_DIGIT DIGIT*
NONZERO_DIGIT  ::= "1".."9"
```

An `OrdinalSegment` matches the *N*-th child of the parent in document order, where *N* is the bracketed numeral. Ordinals are **1-based**: `[1]` is the first child by document order.

The following forms are malformed:

- `[0]` — no zero ordinal.
- `[01]`, `[007]` — no leading-zero ordinals.
- `[-1]` — no negative ordinals (the negative form is reserved for a future "last-N" extension).
- `[]` — empty brackets.
- `[ 3 ]`, `[3 ]` — no whitespace inside brackets.

The ordinal counts all child elements of the parent in document order, regardless of role or modifier. It is a positional selector based purely on document order; it does not consult the `Id` field or Set-membership ordering.

The contents of `[ ]` are restricted to a base-10 numeral in v1. Wildcards (`[*]`), ranges (`[1:5]`, `[1..3]`), filter expressions (`[?(…)]`), unions (`[1,3]`), and named subscripts (`[name]`) are reserved (§9).

### 4.4 Selector Semantics Summary

| Selector              | Matches against         | Uniqueness guarantee at data layer                                  |
|-----------------------|-------------------------|---------------------------------------------------------------------|
| `NameSegment` (bareword)| `Name` field              | Unique under a structured parent (Core Spec §4.4.4: two Node elements may share a Name only when their parent is a Node element); not unique among the Node children of a Node parent |
| `NameOrdinalSegment` (`name[N]`) | `Name` field, then position among the children carrying that Name | Unique by construction |
| `PredicateSegment` (`#R`)   | `Predicate` field             | Not unique — multiple siblings may share a Predicate                       |
| `OrdinalSegment` (`[N]`) | Position in document order | Unique by construction                                          |

The uniqueness column indicates the data-layer guarantee per Core Specification. Under a structured parent, every named child in named-attribute position carries a Name no sibling shares, Node elements included (Core Spec §4.4.4), so a `NameSegment` matches at most one such child; a document that breaks this is malformed. Extensions, Sets of Extensions and Annotations are not compared (one term may be stated several times, such as one `enum` Extension per permitted value), so a `NameSegment` that names one may match several. Under a Node parent, two Node children MAY share a Name (its other named children may not), and a `NameSegment` that matches several of them yields a multi-element match set (§6.2), which is unresolved in address mode (§7). Set members and the payload of a Package or Group are in positional position and are not compared with each other for sibling names, while the parent's other named children are (Core Spec §4.4.4); a `NameSegment` among the members or payload may also match several children.

Id-based addressing — matching an element by its `Id` field — is not a path segment kind in v1. Ids are addressed directly via the `&Id` and `@Base&Id` target literal forms (§5). The rationale is that Ids provide location-stable targets (Core Spec §3.2); folding Id matching into path segments would couple Ids to the very location they are designed to be independent of. A path expression that matches by Name, Predicate, or ordinal at each step composes naturally with an Id lookup at the start; a path that uses Id matching mid-way is redundant with the direct Id form.

### 4.5 NameOrdinalSegment

```ebnf
NameOrdinalSegment ::= SegmentName "[" Ordinal "]"
```

A `NameOrdinalSegment` matches the *N*-th child, in document order, among the children of the parent whose `Name` field is string-equal to `SegmentName` (the comparison of §4.1). Ordinals are **1-based**, as for the `OrdinalSegment`: `para[1]` is the first child named `para`, `para[2]` the second. The count includes every child that carries the Name, whatever its role or prefix; the segment does not filter by role. (Under a Node parent only Node children can repeat a Name; among Set members or Package and Group payload, which are not compared for sibling names, children of any prefix may share one and all are counted.) The match set is empty if fewer than *N* children carry the Name.

The `Ordinal` follows the rules of §4.3: `para[0]`, `para[01]`, `para[]`, `para[-1]` and whitespace inside the brackets are malformed, and there is no whitespace between the Name and `[`.

The segment exists for Node content, where Node elements whose parent is a Node element may share a Name (Core Spec §4.4.4). In this document the Node element `body` holds two children named `para`:

```
<OBJ &guide
    <N body
        <NSTR para : "First paragraph.">
        <NSTR para : "Second paragraph.">
    >
>
```

A REF elsewhere selects the second one with `para[2]`. The REF `any` names `para` alone, which matches both children, so it is unresolved:

```
<OBJ &notes
    <%NSTR second : @guide$/body/para[2]>
    <%NSTR any : @guide$/body/para>
>
```

The bare `OrdinalSegment` keeps counting all children (§4.3): `$/body/[2]` is the second child of `body` whatever its Name. Under a structured parent, where a Name is unique among siblings, `name[1]` selects the same child as `name`, and any higher ordinal matches nothing.


---

## 5. Composition with the Root and Id Forms

The `$PathExpression` syntax composes with the root form (`@Base`, Core Spec §4.2.6) and the Id form (`&Id`, Core Spec §4.2.6) to express targets that combine root lookup, structural traversal, and id lookup. Every form binds to an Id except a path, whose `NameSegment`s match Names; a path is the only place a Name takes part in addressing. Five target-literal forms are recognized:

```ebnf
TargetLiteral ::= RootRef | PathRef | IdRef | RootPathRef | RootIdRef

RootRef          ::= "@" Base
PathRef          ::= "$" PathExpression
IdRef        ::= "&" IdToken
RootPathRef      ::= "@" Base "$" PathExpression
RootIdRef        ::= "@" Base "&" IdToken

Base             ::= (BaseRole ":")? IdToken
BaseRole         ::= "OBJ"  | "REL"  | "PKG"  | "GRP"  | "HEAD"
                   | "DEFOBJ" | "DEFREC" | "DEFSTR"
                   | "DEFINT" | "DEFFLOAT" | "DEFBOOL" | "DEFBYTE" | "DEFHEAD" | "DEFREL"

IdToken      ::= IdStartChar NameContChar*   (* Core Spec §4.4.3 — authoritative *)
IdStartChar  ::= ALPHA | DIGIT | "_"
```

The `IdToken` production above is reproduced for reference only; Core Spec §4.4.3 is authoritative for it (a single grammar permitting a leading digit, replacing the earlier `SegmentName | DIGIT+` split). The `Base` production is the Id of a root element, with an optional role marker. The marker is a closed-vocabulary keyword drawn from §5.2 of the Core Specification, followed by `:`, followed by the Id. The marker is lexically distinguished from a CURIE prefix (`gdx:Person`, `schema:givenName`) by lookup against the closed `BaseRole` set: only the keywords listed above are recognized as role markers; anything else parses as part of the Id.

### 5.1 Form Semantics

- **`RootRef`** — root lookup. The `@Base` resolves to the root element whose Id equals it, in the order of Core Spec §6.4.1 (this document's roots, loaded document context, then globally-resolvable Ids). A root's Name is never consulted. When the base carries no role marker, the role is the one the enclosing `@KIND` or `%KIND` prefix declares. When the base carries a role marker, the resolver looks for a root of the named role with the matching Id.
- **`PathRef`** — structural traversal rooted at the document containing the target literal.
- **`IdRef`** — id lookup, searching outward from the reference to the document root (Core Spec §4.4.5). It never leaves the document, and it finds an element in the content of a VAL only from within that content (Core Spec §6.11 axiom 7).
- **`RootPathRef`** — composed root + path. The `@Base` portion resolves to a root element, as for `RootRef`; the `$PathExpression` portion is then evaluated rooted at that root.
- **`RootIdRef`** — composed root + id. The `@Base` portion resolves to a root element, as for `RootRef`; the `&Id` portion is then looked up within that root's scope.

Each sigil retains its independent meaning under composition. The `@` operator finds a root by its Id (with optional role disambiguation); the `$` operator performs structural traversal; the `&` operator performs id lookup. Composition reads left-to-right.

### 5.2 Base Role Markers

The optional `BaseRole` prefix on the `Base` of a target literal makes the role of the resolved element explicit:

```
@bob                    // the root with Id bob, of whatever root-eligible role it has
@OBJ:bob                // explicit Object
@REL:my-rel             // explicit REL
@DEFOBJ:Customer        // explicit Object Template
@PKG:vendor-pack        // explicit Package
```

The role marker is most useful in composed forms, where the base's role differs from the terminal target's role:

```
<%STR description : @REL:my-rel&annotation-3>
```

Here the enclosing `%STR` says the terminal target is a string Property. The `@REL:my-rel` portion says the base is the REL whose Id is `my-rel`. The `&annotation-3` portion looks up an id-bearing element within the REL's subtree. Without the role marker the reference resolves the same way, since the Id `my-rel` alone picks the root; the marker adds a check that the root is a REL.

**Parse-time validation.** A role marker is recognized by lookup: when the bareword before the first `:` is one of the keywords in the closed set above, it is the marker, and the parser MUST reject it if no Id token follows its `:` (`@OBJ:`). Any other bareword before `:` is not a role keyword at all but a CURIE prefix and part of the Id (§5.3), whether or not the prefix is declared: `@FOO:bar` is the root whose Id is `FOO:bar` (Core Spec v0.32.0, entry 81).

**Resolution-time validation.** The resolver verifies that the resolved element actually has the claimed role. A mismatch — for example, `@REL:foo` where `foo` resolves to an Object — leaves the target unresolved. This deferred validation means the parser does not need access to the data; only the resolver does.

**Marker is optional.** A root Id is unique within its document (Core Spec §4.4.5), so the Id alone picks the root and the marker MAY be omitted. An unmarked base matches a root of any root-eligible role; a marked base matches only a root of the named role. The terse form `@bob` and the explicit form `@OBJ:bob` resolve to the same root when that root is an Object.

### 5.3 Whitespace and Boundaries

No whitespace is permitted between `@`, the `Base`, `$`, `&`, the path segments, or the Id token. The entire `TargetLiteral` is one contiguous token.

In a `RootPathRef`, the `Base` following `@` is consumed up to the first `$`. In a `RootIdRef`, the `Base` is consumed up to the first `&`. Because `$` and `&` are not members of `NameContChar`, the boundaries are lexically clean.

Within an `Base`, the role marker (if present) extends from `@` up to and including `:`. The Id follows the `:`. If the bareword before `:` is in the `BaseRole` set, the `:` is interpreted as the role separator, always; if not, the bareword and `:` are part of a CURIE-style Id (e.g., `gdx:Person`). A root whose Id itself begins with a role keyword and `:` is addressed with an explicit marker in front (`@REL:REL:x`).

The `$` and `&` operators do not combine within a single target literal. The form `@Base$PathExpression&Id` is malformed; pick one of `RootPathRef` or `RootIdRef`.

### 5.4 Reaching Inside Another Root

`RootPathRef` and `RootIdRef` are the canonical forms for reaching inside a root element, in this document or another. The `@Base` portion resolves to a root by its Id, in the order of Core Spec §6.4.1:

- Local document (a root of the same document carries the Id).
- Loaded document context (a root of a document loaded alongside carries the Id).
- Globally-resolvable Id (the Id is an IRI, or a CURIE expanding to one; implementations MAY perform network resolution).

The path or id portion is then evaluated within the resolved root's scope:

```
@gdx:bob$/contact/address                       // root gdx:bob (any role), path within
@OBJ:gdx:bob&shippingAddress                    // root gdx:bob, checked to be an Object, id within
@REL:gdx:knows$/range                           // REL base, path within
@DEFOBJ:com.acme.Customer$/firstName            // Template base, path to slot
@https://acme.com/people/alice$/photo           // IRI root Id + path
@PKG:vendor-pack&main-product                   // Package base + id
```

A `PathRef` or `IdRef` with no `@Base` portion is rooted at (or scoped within) the current document. These forms cannot address elements in other documents directly.

### 5.5 Empty Composition

The forms `@Base$` (trailing `$` with no path segments), `@Base&` (trailing `&` with no Id token), `$` alone, and `&` alone are all malformed. If the resolved element itself is the desired target, omit the trailing operator and use the plain `@Base` form.

### 5.6 Forms by Element

A `%KIND` REF element (Core Spec §6.16) MAY use any of the five target literal forms as its Resource. An `@KIND` @-Edge element (Core Spec §6.4) MUST use a `RootRef`. The choice of form is governed by what the target is and how the target is most stably identified:

| Target                                                                                         | Form          |
|------------------------------------------------------------------------------------------------|---------------|
| A root element (Object, REL, HEAD, Template, transport wrapper), by its Id                       | `RootRef`     |
| An element with no Id, in this document, by structural location                                  | `PathRef`     |
| An id-bearing element anywhere in this document                                                  | `IdRef`       |
| An element with no Id inside another root, by structural location                                | `RootPathRef` |
| An id-bearing element inside a given root, in this document or another                           | `RootIdRef`   |
| A child of a non-Object root (REL, Template, transport container)                                | `RootPathRef` or `RootIdRef`; a `BaseRole` marker, if given, checks the root's role |

When both an Id and a structural path could address the target, prefer the Id form. Ids are location-stable; paths break when intervening structure changes.


---

## 6. Resolution Algorithm

Path resolution is a left-to-right traversal of the segments of a `PathExpression`, starting from a defined starting element. The starting element is determined by the consuming context:

- For `PathRef` (Core Spec §4.2.6, as revised): the root of the document containing the target literal. For documents with multiple top-level elements (Core Spec §7.2 rule 1), the document root is a notional container of the top-level elements; the first segment matches against the top-level elements as children of that container.
- For `RootPathRef`: the root element produced by resolving the `@Base` portion (Core Spec §6.4.1). If that resolution fails (no root carries the Id in any tier), the path is not evaluated and the entire target is unresolved.
- For other consumers (delta operations, queries — future): the starting element is defined by the consuming specification.

### 6.1 Per-Segment Matching

For each segment in order, the resolver computes the **match set** — the set of child elements of the current element that satisfy the segment selector:

| Segment kind             | Matches                                                                                       |
|--------------------------|-----------------------------------------------------------------------------------------------|
| `NameSegment(name)`        | Each child whose `Name` field is string-equal to `name` (case-sensitive ordinal comparison).   |
| `NameOrdinalSegment(name, n)` | The *n*-th child (1-based) among the children whose `Name` field is string-equal to `name`. Match set is empty if fewer than *n* children carry the Name. |
| `PredicateSegment(predicate)`        | Each child whose `Predicate` field is string-equal to `predicate`.                                       |
| `OrdinalSegment(n)`      | The *n*-th child by document order (1-based). Match set is empty if the parent has fewer than *n* children. |

A segment match operates only on the **direct children** of the current element. Path expressions in v1 provide no descendant-axis operator; descendant traversal is reserved (§9).

The match operates on all children regardless of their role or modifier: a segment may match a Property, a Record, a Block, an @-edge (`@OBJ`, `@REL`), a Set, a Qualifier, an Extension, a Node element, a REF, a VAL slot, an Object (in transport-layer contexts), or any other element type. The role of the matched element is checked against the consumer's role requirement (§7 for address mode); the segment match itself is role-agnostic.

Node elements are traversed like any other parent (§10.1): a path may step from a structured parent into a Node element, through Node elements, and out of a Node element into an @-edge, a REF, a Qualifier or an Extension it holds, and below those again, with the same segment semantics at every step.

### 6.2 Match Set Cardinality

After each segment, the match set may have any cardinality:

- **Zero elements.** No child of the current element satisfies the selector. Resolution halts at this segment; the path resolves to no element.
- **One element.** The single matched element becomes the current element for the next segment, or is the resolution result if no further segments remain.
- **Multiple elements.** A `PredicateSegment` may produce a multi-element match set when multiple siblings share the same Predicate. A `NameSegment` may produce one when Node siblings share the same Name under a Node parent (Core Spec §4.4.4), or among Set members or Package and Group payload, which are not compared with each other for sibling names. Resolution halts at this segment; no further segment is evaluated, and the outcome is resolved to multiple elements (§6.3). (In this revision, only these two segment kinds can produce multi-match; the `OrdinalSegment` and the `NameOrdinalSegment` match at most one child. In future query-mode extensions, wildcards and filters will introduce additional multi-match possibilities.)

In multi-match cases, the resolver does **not** select among the matches, at the last segment or at any earlier one. The outcome is passed to the consuming context; the cardinality contract of that context (§7 for address mode) determines whether the multi-match is acceptable.

### 6.3 Resolution Outcome

The path expression's outcome is one of:

- **Resolved to one element.** The path evaluation terminated successfully with a single matched element.
- **Resolved to multiple elements.** Match set is greater than one at some step; resolution halted at that step (§6.2).
- **Unresolved.** Match set is empty at some step.

The consuming specification interprets the outcome according to its cardinality contract. This specification defines address-mode behavior in §7; other modes are reserved.


---

## 7. Address-Mode Singularity

This section is **normative** for the use of path expressions as target literals in `%KIND` REF elements (Core Spec §6.16) and is anticipated to be referenced normatively by future delta-operation specifications.

A `PathRef` or `RootPathRef` appearing as the Resource of a `%KIND` REF element is **resolved** if and only if path evaluation yields exactly one element whose role matches the enclosing `%KIND` prefix.

Path evaluation yielding any of the following MUST be treated as an unresolved target:

1. **Zero elements.** No element matched the path at some segment.
2. **Multiple elements.** Match set cardinality is greater than one at any segment.
3. **One element of non-matching role.** The terminal element exists, but its role does not match the enclosing prefix. For example, `<%REC x : $/orders/123>` where the path resolves to an Object is unresolved, because the prefix declares the target as a Record.

A target may additionally be unresolved by the `@Base` portion of a `RootPathRef`: if root lookup fails (no tier yields a root carrying the Id), the path is not evaluated and the entire target is unresolved.

A path in address mode does not enter the content of a VAL (Core Spec §6.11 axiom 7): a segment that would step from a VAL to its occupant matches nothing, and the target is unresolved, unless the target literal is itself written in that content (§10.2).

### 7.1 No Implicit First-Match Selection

In address mode, a resolver MUST NOT silently select a first match (or any other deterministic choice) when any segment's match set contains more than one element. The "MUST NOT" rule forecloses silent ambiguity: an author whose path matches more than one element receives an unresolved target, not a non-deterministic or implementation-dependent selection.

### 7.2 Author Responsibility for Specificity

The grammar admits paths that may resolve ambiguously against some data shapes: paths with a `PredicateSegment` where multiple siblings share that Predicate, and paths with a `NameSegment` under a Node parent where Node siblings share that Name. Either leaves the path unresolved in address mode wherever it occurs, not only at the last segment: `$/body/para/text` is unresolved when `body` holds two `para` elements, even if each holds one `text`. Authors writing paths in address-mode contexts are responsible for making paths specific enough to resolve to exactly one element of the expected role.

When a step may have multiple matching siblings, authors SHOULD use a more specific selector:

- A `NameSegment` if the target carries a Name that no sibling shares (always so under a structured parent).
- A `NameOrdinalSegment` (`name[n]`) if the target is a Node element whose Name its siblings share.
- An `OrdinalSegment` if the target is identified by its position among children.

When a step under a Node parent names a kind that repeats (`para`), authors SHOULD write `name[n]` or address the target by its Id.

Alternatively, when the target element carries an `Id`, switch from a `PathRef`/`RootPathRef` to an `IdRef`/`RootIdRef` (§5). Id-based addressing avoids path traversal entirely and is location-stable. For Node content that is edited, where inserting a sibling shifts every later ordinal, an Id is the stable choice.

### 7.3 Resolution Determinism

For a conforming document, conforming resolvers MUST produce the same resolution outcome (resolved-to-element vs. unresolved) for the same path expression evaluated against the same starting element. Implementation-defined behavior is permitted only for the network-resolution component of root lookup (Core Spec §6.4.1 rule 3); the path-traversal component is fully determined by the document.


---

## 8. Required Changes to GDX Core Specification

The introduction of path-mode target resolution requires the following modifications to the GDX Core Specification. These changes are normative as of Core Specification v0.11.0, which incorporates path-mode in lockstep with the publication of this companion specification.

### 8.1 Identifier Grammar (Core Spec §4.4.1)

The `NameStartChar` production narrows by removing `/`:

```ebnf
NameStartChar ::= ALPHA | "_"
```

`NameContChar` is **unchanged**; `/` remains a valid continuation character so that IRIs (e.g., `https://acme.com/people/alice`) remain valid identifiers in identifier-bearing positions outside path expressions.

This narrowing makes the `$/...` form of a path expression unambiguous: the `$` introduces path mode, and the immediately-following `/` is the segment separator (since no identifier may begin with `/`). It also makes the boundary between the `@Identifier` and `$PathExpression` halves of an `NamePathRef` lexically clean: an identifier following `@` ends at the first `$`.

Migration impact is documented in Appendix C.

### 8.2 Identifier Forms Table (Core Spec §4.4.2)

The "Path" row of the conventional identifier-forms table is removed. Path-style local naming (e.g., `<OBJ /people/alice>`) is replaced by path-mode target resolution. The replacement form depends on the use case:

- For local naming, identifiers may continue to embed `/` as a continuation character; only the leading `/` is invalid.
- For targets that were path-like in spirit, use a `PathRef` or `RootPathRef`.

### 8.3 Id Field (Core Spec §3.2, §4.4.3, §4.4.5)

The `Id` field is a location-stable in-document id mechanism, not a Template-slot alignment mechanism:

- Ids are an opt-in named-id mechanism providing location-stable targets for elements that lack global identifiers. Ids play no role in Template-instance alignment, and the `Id` field is excluded from the universal claim rule (Core Spec §8.2.3). An Id on a Template's slot identifies that slot within the Template; it is never offered to the slot's instances (Core Spec v0.35.0).
- Core Spec §4.4.5 defines Id uniqueness: Ids MUST be unique within the nearest enclosing Object, Template, REL, HEAD or VAL content. Elements at transport-layer position (direct children of a Package, Group, or document root) MUST have Ids unique within the document.
- **The Id-token grammar is authored by the core, not by this document.** Core Spec §4.4.3 defines `IdToken` as a single grammar — an identifier token whose start set additionally admits a leading digit (`IdToken ::= (ALPHA | DIGIT | "_") NameContChar*`), superseding the former `SegmentName | DIGIT+` split. This admits sequential tokens (`&1`), named ids (`&shippingAddress`), and digit-leading GUID ids (`&7f3a2b9c-…`) under one rule. Id tokens carry no numeric interpretation and compare by ordinal equality (`&01` ≠ `&1`). The grammar blocks in §5 and §8.4 reference the core grammar; this specification no longer originates the `IdToken` production.

### 8.4 Target Literals (Core Spec §4.2.6)

The target-literal grammar in Core Spec §4.2.6 is replaced by the production from §5 of this specification:

```ebnf
TargetLiteral ::= RootRef | PathRef | IdRef | RootPathRef | RootIdRef
RootRef          ::= "@" Base
PathRef          ::= "$" PathExpression
IdRef        ::= "&" IdToken
RootPathRef      ::= "@" Base "$" PathExpression
RootIdRef        ::= "@" Base "&" IdToken

Base             ::= (BaseRole ":")? IdToken
BaseRole         ::= "OBJ"  | "REL"  | "PKG"  | "GRP"  | "HEAD"
                   | "DEFOBJ" | "DEFREC" | "DEFSTR"
                   | "DEFINT" | "DEFFLOAT" | "DEFBOOL" | "DEFBYTE" | "DEFHEAD" | "DEFREL"
```

The address-mode singularity requirement (§7 of this specification) is added as a normative paragraph following the production. The "reserved, grammar deferred" language for `$PathExpression` is removed.

The optional `BaseRole` marker states and checks the role of the resolved root in composed forms (`RootPathRef`, `RootIdRef`). In the absence of a marker, the base matches a root of any root-eligible role carrying the Id. Parse-time validation rejects a marker with no Id after it; a bareword before `:` that is not a `BaseRole` keyword is part of the Id. Resolution-time validation ensures the named element matches the claimed role.

### 8.5 Template-Instance Alignment (Core Spec §8.2)

Core Spec §8.2 is amended with an explicit alignment rule: an instance child satisfies a Template slot by matching the slot's `Name` field (case-sensitive ordinal comparison). A child that no slot matches by `Name` aligns, where one slot qualifies, by prefix and `Predicate` (Core Spec §8.2.1, v0.40.0). The `Id` field plays no role in Template-instance alignment.

### 8.6 Composition Matrix (Core Spec §7.1)

`%KIND` REF elements become resolvable against targets that were previously not addressable by the root form. The composition matrix expands as follows:

- `%REC`, `%BLK` — resolvable when the Resource is a `PathRef`, `IdRef`, `RootPathRef`, or `RootIdRef` whose terminal element is a Record or Block, respectively.
- `%.STR`, `%.INT`, `%.FLOAT`, `%.BOOL`, `%.BYTE` — resolvable when the path or id terminal is a Qualifier of the corresponding value-kind.
- `%_BOOL`, `%_INT`, `%_STR`, `%_FLOAT`, `%_BYTE` — resolvable when the path or id terminal is an Extension of the corresponding value-kind. An Extension that carries a REF (`_%KIND`, Core Spec §6.10) is no target, as a REF is none; a Set of them is one (`%[_%KIND*]`). The target literal such an Extension carries resolves as that of its `%KIND` does.
- `%VAL` — resolvable when the path or id terminal is a VAL slot (Core Spec §6.11). Resolution targets the VAL element itself. Its occupant is content and is not a target from outside the VAL (§10.2).
- `%STR`, `%INT`, `%FLOAT`, `%BOOL`, `%BYTE` to value Properties — resolvable when the path or id terminal is a value Property of the corresponding value-kind. (Distinct from references to Objects of those names, which is not a legal composition; `%STR` to an Object resolves to "non-matching role" and yields an unresolved reference.)
- `%N`, `%NSTR`, `%NINT`, `%NFLOAT`, `%NBOOL`, `%NBYTE` — resolvable when the path or id terminal is a Node element of the corresponding value-kind (`%N`: a Node element with no value; Core Spec §6.12). Node elements are reached by path through their parents (§10.1, §4.5) or by Id.
- `%@OBJ`, `%@REL`, `%@HEAD` — resolvable when the path or id terminal is an @-edge of the corresponding family. The @-edge MUST carry identity (Core Spec §6.4 axiom E6) to be id-addressable; path-addressable edges are reached by NameSegment/PredicateSegment/OrdinalSegment traversal from a globally-addressable element.
- `%[STR*]`, `%[VAL*]`, `%[@OBJ*]`, `%[%OBJ*]` and the other bracketed forms — resolvable when the path or id terminal is a Set whose prefix is the one in the brackets (Core Spec §6.13.3, §6.16). A path may step through any Set to a member; a member of a Set of @-edges is a `%@OBJ`, `%@REL` or `%@HEAD` target, a member of a `VAL*` is a `%VAL` target, and a member of a Set of REFs is a REF and so no target at all (Core Spec §6.16 R6).

Parent-context restrictions on where `%KIND` references may appear (Core Spec §7.1) are unchanged. Only the addressability of the **target** expands; the rules for where a reference element may sit in its parent's children are governed by the existing composition matrix.

### 8.7 Closure of Open Item §11.4

Core Spec §11.4 (Path-Mode Target Resolution) closes upon publication of this specification. Its forward reference is satisfied here; the open issue is resolved.


---

## 9. Reserved Syntax for Future Revisions

The following syntactic forms are reserved by this specification. They MUST NOT appear in v1 path expressions. Their reservation ensures that v1 paths remain forward-compatible with anticipated query-mode and delta-mode extensions.

| Form                                       | Reserved for                                                              |
|--------------------------------------------|---------------------------------------------------------------------------|
| `*` as a segment                           | Single-step wildcard (query mode).                                        |
| `..` as a segment                          | Descendant axis (query mode).                                             |
| `?` anywhere in a path expression          | Filter / predicate sigil (query mode).                                    |
| `[*]`                                      | Wildcard subscript (query mode).                                          |
| `[0]`                                      | Reserved against use; 0-based ordinals are not introduced.                |
| `[1:5]`, `[1..3]`                          | Ranges or slices within brackets (query mode).                            |
| `[?(…)]`                                   | Filter expression within brackets (query mode).                           |
| `[name]`, `["name"]`                       | Named subscripts (`NameSegment` is the v1 equivalent). The `NameOrdinalSegment` `name[N]` (§4.5) is not a named subscript and is not reserved. |
| Comma inside brackets — `[1,3]`, `[a,b]`   | Union of multiple selectors (query mode).                                 |
| `[-1]`, `[-N]`                             | Last-N-th selectors (query mode).                                         |
| `-` as a segment                           | Append-target marker for delta operations.                                |
| `$./PathExpression`                        | Relative path rooted at the referencing element (future revision).        |
| `$../PathExpression`                       | Relative path rooted at the parent of the referencing element (future).   |
| Compound segments — multiple selectors per step, other than `name[N]` | Within-segment combinator (future revision). The one compound form admitted is the `NameOrdinalSegment` (§4.5); any other combination, such as `name#pred`, `#pred[N]` or `name[N][M]`, remains reserved. |
| `&Id` as a path segment                   | Id-based addressing is provided as a target-literal form (`IdRef`, `RootIdRef`; §5), not as a path segment. The `&` sigil is reserved against use inside `PathExpression` so that a future revision MAY reintroduce Id matching as a path segment if implementer experience demonstrates a need. |

A v1 path expression that uses only the four segment kinds defined in §4 with the `/` separator is a strict syntactic subset of any future query-mode or delta-mode extension. Such a path expression will continue to parse and resolve identically when those extensions are introduced.


---

## 10. Open Items

The following items are not resolved by this specification and are expected to be addressed in a subsequent revision. They are listed here so that implementations can plan for clarifications and so that authors are aware of areas where behavior is currently underspecified.

### 10.1 Paths Through Node Elements

This item is closed; the rule below is **normative**.

Node elements (the `N` family; Core Spec §6.12) are semi-structured content. Their children are Node elements, @-edges, REFs, Qualifiers, Extensions and Annotations (Core Spec §7.2 rule 5), and each of those composes by its own row, so structured content may sit below an @-edge or a Qualifier inside a Node element. A path traverses Node elements in both directions with the same segment semantics as everywhere else:

- A path may step from a structured parent into a Node element, and through any depth of Node elements.
- A path may step from a Node element into any child it admits, and on into that child's children.
- A path written in a REF that sits inside Node content may address any element of the document, inside or outside Node content; it starts where the consuming context says (§6), never at the Node element that holds it.

Every segment kind keeps its meaning inside Node content. The one difference is the data, not the path: Node siblings may share a Name (Core Spec §4.4.4), so a `NameSegment` under a Node parent may match several children, and a path in which any segment does so is unresolved in address mode (§6.2, §7). The `NameOrdinalSegment` (§4.5) and the `OrdinalSegment` (§4.3) select one of them by position.

### 10.2 Path Behavior Across VAL Slots and Their Occupants

This item is closed; the rule below is **normative**.

What a VAL holds, its occupant and everything below it, is content: one value, not part of the structure the path walks (Core Spec §6.11 axiom 7). A path in address mode may end at a VAL, by Name, Predicate or ordinal like any other child, and it stops there:

- `$/parent/slotName` resolves to the VAL. A further segment that selects the occupant (`$/parent/slotName/[1]`) matches nothing, and the target is unresolved.
- A segment may step from a VAL to one of the VAL's own Qualifiers or Extensions; these describe the slot and are not content. Ordinals count the occupant among the VAL's children, as they count any child.
- A target literal written inside the content may reach elements of that same content, by a path that steps through the VAL or, more simply, by Id.

The rule belongs to address mode (§7). It does not limit a tool that prints a path to report where in a document an error lies.

### 10.3 Ordinal Counting and Annotations

`OrdinalSegment` is specified to count "all children in document order." It is not made explicit whether this count includes Annotations (Core Spec §6.6, REM and other annotation forms). Two interpretations are plausible:

- **Inclusive.** Annotations count as children for ordinal purposes; `[1]` may select an Annotation if it precedes other children.
- **Exclusive.** Annotations are skipped; only "structural" children are counted.

The inclusive interpretation is simpler to specify and implement; the exclusive interpretation is more useful for authors who treat Annotations as out-of-band material. A future revision SHOULD pick one normatively. In the absence of a normative ruling, conforming implementations SHOULD use the inclusive interpretation for deterministic behavior.

### 10.4 Set-Member Ordering

`OrdinalSegment` matches by document order. For Set elements (`KIND*`; Core Spec §5.3.1), the document order of Set members is the order in which they appear in the serialized form. The Set's logical semantics (unordered collection vs. ordered list) does not affect ordinal matching: `[3]` selects the third member as written, regardless of the consumer's interpretation of Set order. This SHOULD be clarified in a subsequent revision.

### 10.5 Resource Values Are Not Path Targets

A path expression's terminal element is always an element, not a Resource value. A path cannot address the value of a Property's Resource directly; the path resolves to the Property element, and the Resource is then accessed through the resolved element's value-kind machinery. This is implicit in the segment-matching rules (segments match children, which are elements) but should be stated explicitly in a subsequent revision.

### 10.6 Identifier Normalization

Per Core Spec §A.2, identifier comparison is case-sensitive ordinal. The path expression inherits this comparison rule for `NameSegment` and `PredicateSegment` matching; every target literal's `Base` and `IdToken` inherit the same comparison rule for `IdToken` matching. Unicode normalization (NFC, NFD, etc.) is not specified; conforming documents MUST use a single normalization form throughout. A future revision MAY normatively specify a Unicode normalization profile.


---

## Appendix A — Complete Grammar

```ebnf
// Target literals (§5; replaces Core Spec §4.2.6)
TargetLiteral ::= RootRef | PathRef | IdRef | RootPathRef | RootIdRef

RootRef          ::= "@" Base
PathRef          ::= "$" PathExpression
IdRef        ::= "&" IdToken
RootPathRef      ::= "@" Base "$" PathExpression
RootIdRef        ::= "@" Base "&" IdToken

Base             ::= (BaseRole ":")? IdToken
BaseRole         ::= "OBJ"  | "REL"  | "PKG"  | "GRP"  | "HEAD"
                   | "DEFOBJ" | "DEFREC" | "DEFSTR"
                   | "DEFINT" | "DEFFLOAT" | "DEFBOOL" | "DEFBYTE" | "DEFHEAD" | "DEFREL"


// Path expression (§3, §4)
PathExpression   ::= "/" Segment ("/" Segment)*

Segment          ::= NameSegment
                   | NameOrdinalSegment
                   | PredicateSegment
                   | OrdinalSegment

NameSegment        ::= SegmentName
NameOrdinalSegment ::= SegmentName "[" Ordinal "]"
PredicateSegment       ::= "#" SegmentName
OrdinalSegment   ::= "[" Ordinal "]"

IdToken      ::= IdStartChar NameContChar*   (* Core Spec §4.4.3 — authoritative *)
IdStartChar  ::= ALPHA | DIGIT | "_"
Ordinal          ::= NONZERO_DIGIT DIGIT*


// Segment-internal lexical alphabet (§3.3, §4.1)
SegmentName      ::= SegStartChar SegContChar*
SegStartChar     ::= ALPHA | "_"
SegContChar      ::= ALPHA | DIGIT | "_" | "-" | "." | ":"


// Identifier grammar (Core Spec §4.4.1, as revised by §8.1)
Identifier       ::= NameStartChar NameContChar*
NameStartChar      ::= ALPHA | "_"
NameContChar       ::= ALPHA | DIGIT | "_" | "-" | "." | "/" | ":"


// Character classes
ALPHA            ::= "A".."Z" | "a".."z"
DIGIT            ::= "0".."9"
NONZERO_DIGIT    ::= "1".."9"
```


---

## Appendix B — Worked Examples

### B.1 Intra-Document Reference to a Record

```
<OBJ people/alice
    <REC mailing
        <STR street : "123 Main St">
        <STR city : "Oakland">
    >
>

<%REC x : $/people/alice/mailing>
```

The `$` introduces a `PathRef`. The path `/people/alice/mailing` traverses from the document root through three `NameSegment` selectors. The reference resolves to the `<REC mailing>` element.

### B.2 Cross-Document Reference to a Record (Root-Resolved Start)

```
<%REC home : @gdx:bob$/contacts/[1]>
```

The `@gdx:bob` portion resolves the root Object whose Id is `gdx:bob` (Core Spec §6.4.1). The `$/contacts/[1]` portion then traverses from that Object to its `contacts` child (matched by `NameSegment`), and then to the first child of `contacts` by document order (matched by `OrdinalSegment`). The reference resolves to that first child, which must be of role Record for the `%REC` prefix to be satisfied.

### B.3 Cross-Document Reference (IRI Root Id)

```
<%.STR street : @https://acme.com/people/alice$/address/[2]>
```

The IRI `https://acme.com/people/alice` is a root Id; it resolves to the root Object carrying it, in a loaded document or (if the implementation supports network resolution) remotely. The path `/address/[2]` traverses from that Object to its `address` child (by Name), and then to the second child of `address` by document order. The reference resolves to a string Qualifier, satisfying the `%.STR` prefix.

### B.4 Predicate-Based Selection Within Current Document

```
<OBJ people/alice
    <STR #gdx:givenName name : "Alice">
>

<%STR alignedName : $/people/alice/#gdx:givenName>
```

The path resolves through two `NameSegment` selectors to `<OBJ people/alice>`, then selects its child by Predicate field. The reference resolves to the string Property.

This example assumes only one child of `<OBJ people/alice>` carries `Predicate` `gdx:givenName`. If multiple Properties shared that Predicate, the path would match multiple elements and the address-mode resolver would treat the reference as unresolved (§7).

### B.5 Mixed Selectors

```
<%REC postal : @gdx:bob$/contacts/[1]/#gdx:postalAddress>
```

The `@gdx:bob` portion resolves the root Object whose Id is `gdx:bob`. The path then applies, in order:

- `/contacts` — `NameSegment`, selecting by Name.
- `/[1]` — `OrdinalSegment`, selecting the first child of `contacts`.
- `/#gdx:postalAddress` — `PredicateSegment`, selecting the child whose Predicate field is `gdx:postalAddress`.

Each segment uses exactly one selector kind. The one compound segment, `name[N]`, is shown in B.12.

### B.6 Address-Mode Resolution Failure (Multi-Match)

```
<OBJ people/alice
    <STR #gdx:nickname casual : "Ali">
    <STR #gdx:nickname formal : "Alicia">
>

<%STR x : $/people/alice/#gdx:nickname>     // unresolved: terminal match set has cardinality 2
```

The path is syntactically well-formed and parses correctly. However, the terminal `PredicateSegment` matches two Properties. In address mode (§7), the resolver MUST NOT pick a first match; the reference is unresolved. To resolve to a specific Property, the author must refine the path — for example by Ordinal:

```
<%STR first  : $/people/alice/[1]>   // first child by order
<%STR second : $/people/alice/[2]>   // second child by order
```

### B.7 Reference to a Qualifier

```
<OBJ products/123
    <STR price : "29.99"
        <.STR currency : "USD">
    >
>

<%.STR currencyRef : $/products/123/price/currency>
```

The path traverses Object → Property → Qualifier. The terminal element is the `<.STR currency>` Qualifier; the enclosing `%.STR` prefix matches its role (string Qualifier). The reference resolves successfully.

### B.8 Reference to a VAL Slot

```
<OBJ orders/42
    <VAL delivery
        <REC <STR street : "Broadway"> <STR city : "Oakland">>
    >
>

<%VAL d : $/orders/42/delivery>
```

The path resolves to the VAL slot. The `%VAL` prefix matches the role. The Record it holds is content and is not a target from here: `<%REC r : $/orders/42/delivery/[1]>` is unresolved (§10.2). If other elements need to reach the address, write it as a Record of the order, `<REC delivery …>`, and reference it with `%REC`.

### B.9 Id-Based Reference to a Non-Identified Element

```
<OBJ &system/audit-log
    <REC* entries
        <REC &entry-12345 #log:event
            <STR severity : "warn">
            <STR message : "auth failure">
        >
        <REC &entry-12346 #log:event
            <STR severity : "info">
            <STR message : "session start">
        >
    >
>

<OBJ compliance/incident-7
    <%REC originating : @system/audit-log&entry-12345>
>
```

The target literal `@system/audit-log&entry-12345` is a `RootIdRef`. The `@system/audit-log` portion resolves the audit-log root Object by its Id; the `&entry-12345` portion then looks up the id-bearing element within that Object's scope. The reference resolves to the `<REC &entry-12345>` element regardless of its position within the Object's subtree.

The Id-based form is location-stable: if the log document is restructured (entries reorganized into nested categories, archived sections moved, etc.), the reference continues to resolve as long as the Id is preserved. A path-based equivalent such as `$/system/audit-log/entries/[1]` would break under any such restructuring.

### B.10 Id Lookup Within the Current Document

```
<OBJ system/audit-log
    <REC* entries
        <REC &entry-12345 #log:event
            <STR severity : "warn">
        >
    >
>

<OBJ compliance/internal-incident
    <%REC originating : &entry-12345>
>
```

When the referencing element and the id-bearing target share a document, the `@Base` portion may be omitted. The bare `&entry-12345` form (a `IdRef`) looks up the Id within the document, walking scopes per Core Spec §4.4.5. This form is shorter but requires that the consuming context know the document boundary; for cross-document references, use `RootIdRef`.

### B.11 Reference to a Child of a Non-Object Base

When the base of a composed form is not an Object — for example, a REL declaration with an annotation child — an explicit base role marker is required.

```
<REL &my-rel
    <STR &description : "A description annotation on the REL itself.">
>

<REL &other-rel
    <%STR descRef : @REL:my-rel&description>
>
```

The target literal `@REL:my-rel&description` is a `RootIdRef` with an explicit `BaseRole` of `REL`. The `@REL:` marker tells the resolver that the root with Id `my-rel` must be a REL. The `&description` portion then looks up the id-bearing STR within the REL's subtree. Without the marker the reference resolves to the same root; the marker only adds the role check.

The same pattern applies when the base is a Template, a Package, or a Group:

```
<%STR slotDoc : @DEFOBJ:com.acme.Customer&firstName-doc>
<%OBJ entry   : @PKG:vendor-pack&primary-product>
```

### B.12 Paths Through Node Content

The Object `article` holds a Node body with one `section` and two `para` elements; the first `para` holds an @-edge, the second a Qualifier:

```
<OBJ &article
    <N body
        <N section
            <NSTR heading : "Results">
            <NSTR para : "The first run "
                <@OBJ #cite:supports cite : @study-12>
            >
            <NSTR para : "The second run."
                <.STR lang : "en">
            >
        >
    >
>
```

Another Object refers into it. `results` names the one section, `second` the second paragraph, `lang` the Qualifier inside Node content, and `support` the @-edge inside Node content. `either` is unresolved, because two paragraphs carry the Name `para`:

```
<OBJ &review
    <%N results : @article$/body/section>
    <%NSTR second : @article$/body/section/para[2]>
    <%.STR lang : @article$/body/section/para[2]/lang>
    <%@OBJ support : @article$/body/section/para[1]/cite>
    <%NSTR either : @article$/body/section/para>
>
```

The path steps from the Object into the Node element `body`, through `section`, and out to the Qualifier and the @-edge that the paragraphs hold (§10.1). `section` is the only child of `body` with that Name, so the `NameSegment` resolves. `para` is shared by two siblings, so the `NameSegment` `para` matches two elements and the last reference is unresolved (§7); `para[1]` and `para[2]` each match one.


---

## Appendix C — Migration Notes

### C.1 Existing Path-Style Identifiers

Documents conforming to GDX Core Specification v0.10.0 or earlier may use path-style local identifiers such as `<OBJ /people/alice>`. Under the revised `NameStartChar` production (§8.1), these are no longer valid because identifiers may no longer **begin** with `/`.

Two migration patterns are available:

1. **Drop the leading slash.** Rewrite `<OBJ /people/alice>` as `<OBJ people/alice>`. The interior `/` is preserved because `NameContChar` still admits `/`. References change correspondingly: `@/people/alice` becomes `@people/alice`.
2. **Replace identifier references with path references.** Where another element used `@/people/alice` as a reference, write `$/people/alice` (if the target is in the current document) or use a CURIE/IRI form for cross-document targets. This is the recommended pattern when the reference is structurally to an element, rather than nominally to an identified resource.

### C.2 Target Literal Forms

Under Core Specification v0.30.0, `@Base` resolves a root by its Id, not by Name. A target written `@x` that carries `x` only as a Name needs the target to carry the Id `x` (Core Specification Appendix B, v0.30.0).

Existing usages of `$PathExpression` (which were previously implementation-defined under Core Spec §11.4) MUST be reviewed against the v1 grammar in this specification. Implementations that previously accepted permissive or non-conforming `$`-prefixed literals MUST be updated to reject any form not produced by the grammar in §5 and Appendix A.

### C.3 Documents Unaffected by Migration

A document that meets **all** of the following conditions is unaffected by this specification and requires no migration:

- No identifier in any element field begins with `/`.
- No target literal uses a `$`-prefixed form.

Such documents continue to be conforming under the revised Core Specification without change.

### C.4 Tooling and Parsers

Parser implementations conforming to a pre-v1 target-literal grammar MUST be updated to:

1. Reject identifiers beginning with `/` (per the revised §5.4.1).
2. Accept the three `TargetLiteral` forms defined in §5 of this specification.
3. Enforce the address-mode singularity rule (§7) for `%KIND` REF elements.

Implementations that defer path-mode resolution to an external resolver MAY continue to do so; the grammar layer is independent of the resolution layer, and parsers MAY accept syntactically valid path literals without performing resolution.


---

