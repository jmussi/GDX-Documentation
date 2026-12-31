# GDoc — the GDX Document Format — Specification

- **Status:** Draft v0.4.1 (companion to GDX Core Specification v0.41.0, working draft)
- **Date:** 2026-12-29
- **Companion to:** GDX Core Specification v0.41.0; GDX Path Expressions v0.13
- **Authors:** Julian Mussi


## Abstract

GDoc is a document format built from GDX Node elements (Core Spec §6.12). It is a format for **information, organised**: a GDoc document says what each piece of information is (its *kind*), how the pieces are organised (nesting), how to read them (Qualifiers), where they point (REFs) and what they assert (@-edges). How a document looks is secondary. Display formatting is kept to about what Markdown can say, and a reader that ignores it still has all the information.

A GDoc *body* is the content of one Node slot of a structured type. The format declares one such type, `document`, and any other type can hold a GDoc body by naming its Node slot with the `body` Extension. Inside a body, Node elements name their kind (`section`, `para`, `text`, `list`, …), repeat it as often as the content needs, and keep their order.

This document defines the GDoc vocabulary, the kinds of version 0.4 and the rules for which kind holds which, the reading rule that gives a body's text, *fields* (a labelled value among the content, literal or GDoc), how GDoc corresponds to Markdown, and what an importer and a renderer must check.


## Status of This Document

This is a working draft, versioned separately from the Core Specification. Version 0.4 holds what Markdown parity needs, plus fields, list titles and who and where an excerpt is from. Other kinds (notes, admonitions, transclusion, procedures, formulas), the GDoc predicates for links and definitions that say which fields a tagged element should have are reserved (§13).


## Table of Contents

1. [Notation and Conventions](#1-notation-and-conventions)
2. [Model](#2-model)
3. [The Reading Rule](#3-the-reading-rule)
4. [The Vocabulary and the Holding Type](#4-the-vocabulary-and-the-holding-type)
5. [Kinds](#5-kinds)
6. [Qualifiers and Extensions](#6-qualifiers-and-extensions)
7. [Links and Statements](#7-links-and-statements)
8. [Fields](#8-fields)
9. [Content Rules](#9-content-rules)
10. [Unknown Kinds and Extensibility](#10-unknown-kinds-and-extensibility)
11. [Correspondence with Markdown](#11-correspondence-with-markdown)
12. [Security Considerations](#12-security-considerations)
13. [Reserved for Future Revisions](#13-reserved-for-future-revisions)
14. [Conformance](#14-conformance)
15. [Appendix A — Worked Examples](#appendix-a--worked-examples)
16. [Appendix B — Revision History](#appendix-b--revision-history)


---

## 1. Notation and Conventions

The key words **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be interpreted as described in RFC 2119.

Cross-references of the form "Core Spec §X.Y" refer to the GDX Core Specification; "GDX-Path §X.Y" to GDX Path Expressions. Cross-references without a prefix refer to sections of this document.

The GDoc vocabulary's authority is `spec.gdx.doc`. Its alias is `gdoc:`, for typing and display only; stored data carries the authority, never the alias, so the examples write GDoc's terms in full (`spec.gdx.doc:document`). GDoc's kinds are Node element `Name`s, which are labels, not terms, and are written bare (`para`, `section`); see §4.3. Examples use `gdx:` for the GDX Common Vocabulary (authority `spec.gdx.vocab`) and `ex:` for an example vocabulary.

Terms used in this document:

- **Body** — the Node element that holds a GDoc document's content: the Node slot of a holding type.
- **Holding type** — a structured type with a Node slot that holds a GDoc body (§4.2). Where the word could be read otherwise, write *GDoc holding type*.
- **Kind** — a Node element's `Name`, which says what the element is (Core Spec §6.12).
- **Page** — a part of a body that a reader goes to and reads on its own (§5). A body has pages or has none; a body without pages is read as one page. Where the word could be read otherwise, write *GDoc page*.
- **Content kind** — a kind that sits in a section, a page, a body, an entry, an excerpt or a field's value: `para`, `code`, `list`, `excerpt`, `table`, `media`, `field`.
- **Run** — a piece of a paragraph's text: a `text` or a `code` element among a paragraph's children.
- **Known kind** — a kind this version of GDoc defines (§5). Any other kind is **unknown** (§10).


## 2. Model

A GDoc body is a tree of Node elements. Each element's `Name` is its kind; the Node-element children of one element may share a kind and keep their order (Core Spec §4.4.4). Whether an element carries a value (an `NSTR`, or another scalar Node element where a kind admits one), Node children, or both, is fixed by its kind (§5): a `para` is a value or runs, never both, while an `NSTR entry` carries its text and may hold fields.

Kinds share one sibling namespace with the Names of Qualifiers, REFs and @-edges (Core Spec §4.4.4), so GDoc uses none of `href`, `xref`, `src`, `syntax` and `header` as a kind, nor `role`, which is reserved (§13).

Besides its Node children, a GDoc element may carry what any Node element may (Core Spec §6.12):

| Child | What it does in GDoc |
|---|---|
| Node element | Content: the element's parts, of the kinds §9 admits |
| Qualifier (`.`) | Changes how the element is read: the language of a code block, a header row, a link's address (§6.1) |
| Extension (`_`) | Display formatting, with closed values (§6.2), or another vocabulary's adjunct statement |
| REF (`%`) | Where the element points: a link inside the document, a picture's source (§7) |
| @-edge (`@`) | A graph statement whose subject is the element (§7) |
| Annotation (`REM`) | A comment; never part of the text |

Identity follows the Core Specification. Any GDoc element MAY carry an `&Id`; an element that a REF names, or that an application addresses, SHOULD carry one. An Id is scoped as core scopes it, by the nearest enclosing Object (Core Spec §4.4.5), so a body's Ids share their scope with the holding type's other members. A path reaches an element without an Id by `name[n]` (GDX-Path §4.5).


## 3. The Reading Rule

The **text** of a GDoc body is the values of the `NSTR` elements reached from the body through Node children only, in document order. Node content below an @-edge's attributes (Core Spec §6.12) belongs to the edge, not to the body's text. GDoc puts no text anywhere else:

- a Node value of another type (an `NBOOL` or `NINT` field value) is data, not text;
- a Qualifier, Extension, REF, @-edge or Annotation is never text, whatever its value kind;
- the text of an unknown kind is its `NSTR` values, by the same rule (§10).

So a tool that knows GDX but not GDoc extracts a body's text by this rule alone, and a tool that drops every `_` child has removed all display formatting and nothing else.

How the pieces are joined is a reader's choice. A reader that writes plain text SHOULD join the runs of one paragraph with nothing between them; put each title, content kind, entry, row, attribution and citation on its own lines, with a blank line between them; join the cells of a row with a tab; write a field as its label and its values (`Status: open`); and keep a `\n` inside a value. Data values (a field's typed `val`) MAY be written as their literal.


## 4. The Vocabulary and the Holding Type

### 4.1 The `document` type

GDoc declares one holding type:

```
<DEFOBJ &spec.gdx.doc:document
    <STR title <_BOOL optional : true>>
    <N body <_BOOL spec.gdx.doc:body : true>>
>
```

A `document` has an optional title and one body. An application MAY declare its own document type instead, with whatever other members it needs (§4.2).

### 4.2 Holding a GDoc body in any type

A Template makes its type a holding type by naming one of its Node slots with the `body` Extension, `<_BOOL spec.gdx.doc:body : true>`:

```
<DEFOBJ &ex:meeting
    <STR title>
    <N notes <_BOOL spec.gdx.doc:body : true>>
>
```

The slot MUST be a bare `N`, and may have any Name the Template gives it; an instance's element in that slot, aligned by Name as any slot is (Core Spec §8.2.1), is a GDoc body. The Extension says nothing on an instance; it is defined for Template slots only (Core Spec §6.10). A Template MAY name more than one Node slot this way, and each is a body of its own. A Node element in a slot without the Extension is not GDoc, though it may look like it. A reader finds a body through its holding type's Template; one that cannot resolve the Template, and does not otherwise know the type, treats nothing in the instance as GDoc.

### 4.3 Terms and names

The GDoc vocabulary defines these terms:

| Term | What it is |
|---|---|
| `spec.gdx.doc:document` | The holding type of §4.1 (an Object Template) |
| `spec.gdx.doc:body` | The Extension of §4.2, a `_BOOL` on a Template's Node slot |
| `spec.gdx.doc:done` | The predicate of a task's field (§8.5): whether the entry that holds the field is done; its value is an `NBOOL` |
| `spec.gdx.doc:attributedTo` | The predicate of a statement that an excerpt's words are a person's or an organisation's (§7.5) |
| `spec.gdx.doc:quotedFrom` | The predicate of a statement that an excerpt's words come from a work (§7.5) |

A term is stored with its authority, as every stored type, predicate and Extension name is. GDoc's kinds (§5), Qualifiers and Extensions (§6) are `Name`s of elements inside a body, where the body's slot already says which format they belong to; they are written bare. A kind, Qualifier or Extension from another vocabulary SHOULD be written as a CURIE whose prefix names that vocabulary (`porthol.enso:sealedSection`), so it can never be mistaken for one of GDoc's. The exception is a scalar `val`'s Qualifiers, which belong to the value and are named as its vocabulary names them (`<.STR unit : "day">`, §8.2). A bare name GDoc does not define is not a break; a checker MAY note it.


## 5. Kinds

Version 0.4 defines the kinds in the table. *Value* is the element's value when it has one; *Holds* is what its Node children may be, in order (§9 states the rules normatively).

| Kind | Element | Value | Holds |
|---|---|---|---|
| (the body) | `N` | — | content kinds, then `section`s; or fields, then `page`s |
| `page` | `N` | — | an optional `title`, then content kinds, then `section`s |
| `section` | `N` | — | an optional `title`, then content kinds, then `section`s |
| `title` | `NSTR` or `N` | its text | runs (the `N` form) |
| `para` | `NSTR` or `N` | its text | runs (the `N` form) |
| `text` | `NSTR` | a run of text | nothing |
| `code` | `NSTR` | code, kept exactly | nothing |
| `list` | `N` | — | an optional `title`, then fields, then one or more `entry`s |
| `entry` | `NSTR` or `N` | its text (the `NSTR` form: one paragraph) | content kinds (the `N` form); fields only, after its text (the `NSTR` form) |
| `excerpt` | `N` | — | one or more content kinds, then an optional `attribution`, then an optional `citation` |
| `attribution` | `NSTR` or `N` | who the words are from | runs (the `N` form) |
| `citation` | `NSTR` or `N` | where the words are from | runs (the `N` form) |
| `table` | `N` | — | fields, then one or more `row`s |
| `row` | `N` | — | one or more `cell`s |
| `cell` | `NSTR` or `N` | its text | runs (the `N` form) |
| `media` | `N` | — | fields, then an optional `description`; a `src` REF (§7.3) |
| `description` | `NSTR` or `N` | its text | runs (the `N` form) |
| `field` | `N` | — | an optional `label`, then one or more `val`s (§8) |
| `label` | `NSTR` | the words a reader sees for the field | nothing |
| `val` | `NSTR`, `NINT`, `NFLOAT`, `NBOOL`, `NBYTE` or `N` | one value of the field | content kinds (the `N` form) |

The runs are `text` and `code`. A `code` element is a code block where a content kind may sit, and inline code among a paragraph's runs; the two are told apart by their parent.

**Value or runs.** A `title`, `para`, `cell`, `description`, `attribution` or `citation` is either an `NSTR`, whose value is its whole text, or an `N` holding runs; never both. `<NSTR para : "Plain words.">` and `<N para <NSTR text : "Plain words.">>` say the same; a writer SHOULD use the `NSTR` form when no part of the text is formatted, linked or the subject of a statement.

**Sections.** A body and a section hold their content before their subsections. A heading opens a `section`, and its depth is the section's depth, so the structure of a document is the nesting of its sections. A section without a `title` is allowed: it is how a document that skips a heading level, or groups content without naming it, is written.

**Pages.** A body MAY be divided into `page`s, the parts a reader goes to and reads on its own; sections are the outline inside a page. A page holds what a section holds, and pages do not nest: a body holds pages, a page holds sections, and sections nest by depth. A body without pages is read as one page, so a short document never needs one, and a writer SHOULD NOT wrap a whole body in a single page. Where a section sits is its page's position and its depth in that page, so a renderer can list the pages and outline each. A page is not a printed page: pagination is layout, which GDoc leaves to the renderer. A work larger than a body's pages (a set of manuals, a book of parts) is several documents joined by @-edges (§7.4), not a deeper structure inside one.

```
<N body
    <N &p-intro page
        <NSTR title : "Getting started">
        <NSTR para : "Install the tool.">
        <N section <NSTR title : "Requirements"> <NSTR para : "Any recent system.">>
    >
    <N &p-ref page
        <NSTR title : "Reference">
        <N section <NSTR title : "Options"> <NSTR para : "See the list.">>
    >
>
```

**Whitespace.** A value is kept exactly as written. A `\n` in the text of a `para` with `_BOOL preserve` (§6.2) is a line break, and a `code` value is always shown exactly. Anywhere else (a `para` without `preserve`, a title, cell, entry, description, label or `val`) a renderer MAY show a `\n` as a space.

**Lists and tables.** A `list`'s entries are bulleted unless `_STR numbering` says `decimal` (§6.2). A list MAY have a `title`, the words that say what its entries are (`Packing`, `Open questions`); the title belongs to the list, so it moves, folds and goes with it, and it is not a heading: it opens no section and takes no place in the document's outline. Every `row` of a `table` holds the same number of cells; a table is rectangular. A row whose `.BOOL header` is `true` is a header row; only the first row of a table may be one.

**Excerpts.** An `excerpt` holds words reproduced from outside the document, as content: a passage of a book or a paper, or what a person said. It MAY then say in words who they are from (`attribution`) and where (`citation`). Either may be there without the other, and an excerpt with neither is one whose source is not given. Both are words for a reader (`Ana, site manager`; `Notes on the Analytical Engine, Note A, 1843`); which person and which work they are, as data, is said by @-edges on the excerpt (§7.5). An `attribution` or `citation` is not part of what is reproduced: a reader that takes those words alone takes the excerpt's content kinds. A paraphrase is not an excerpt.

```
<N excerpt
    <NSTR para : "Measure twice, cut once.">
    <NSTR attribution : "Ana, site manager">
>
```


## 6. Qualifiers and Extensions

### 6.1 Qualifiers (how an element is read)

| Qualifier | On | Value | Meaning |
|---|---|---|---|
| `.STR syntax` | `code` | a language name (`sql`, `json`, `gdx`) | The formal language of the code. A language name is a lower-case word as Markdown fenced code names it; this version keeps no registry of them. |
| `.BOOL header` | `row` | `true` or `false` | The row holds the table's column headings. `false` is the same as absent. |
| `.STR href` | a run | a URL | The run links to that address (§7.1). Its scheme MUST be `http`, `https` or `mailto`. |

A Qualifier changes what its element means: a reader that drops one has changed the data (Core Spec §6.9). A Qualifier this version does not define, on a known kind, is kept by every reader and writer.

### 6.2 Extensions (display formatting)

| Extension | On | Values | Meaning |
|---|---|---|---|
| `_BOOL em` | a run | `true` | Emphasis (Markdown `*…*`) |
| `_BOOL strong` | a run | `true` | Strong emphasis (`**…**`) |
| `_BOOL del` | a run | `true` | Struck through (`~~…~~`) |
| `_STR numbering` | `list` | `decimal` or `bullet` | How entries are marked; absent means `bullet` |
| `_INT start` | `list` | an integer, 0 or more | The first number of a `decimal` list; absent means 1 |
| `_BOOL preserve` | `para` | `true` | The paragraph's line breaks are kept (§5) |

Each GDoc Extension takes only the values in its row; a `_BOOL` written `false` is the same as absent, and a writer SHOULD leave it out. An Extension is said about its element, not part of it (Core Spec §6.10): a reader that does not present the document drops every `_` child and loses no information. Extensions from another vocabulary MAY sit on any GDoc element; a GDoc reader ignores the ones it does not know and keeps them.


## 7. Links and Statements

GDoc has three ways for content to point elsewhere. Which one is used follows from what is pointed at.

### 7.1 A link to an address

A run links to an outside address with `.STR href`:

```
<NSTR text : "the standard" <.STR href : "https://example.org/std">>
```

Only `http`, `https` and `mailto` are admitted (§12).

### 7.2 A link inside the document

A run links to another element of the same document (a section, as a Markdown link to a heading does) with a Node REF named `xref` (a cross-reference) whose target is that element's `&Id`:

```
<NSTR text : "the plan" <%N xref : &s-plan>>
```

The target MUST be a Node element in the same Id scope, named by the Id form (`&Id`, GDX-Path §5). The REF is written `%N` whatever the target's Node prefix (an `NSTR para` is reached by `%N` too). Other target forms are reserved. An `xref` holds no Node children: what stands under a REF is a claim about its target (Core Spec §6.16 R3), so words written there would be claimed of the section and would not be the words of the link. Those are the run's own value.

A run has at most one link: an `href` to an address or an `xref` to an element, never both. The two have different Names because they are different things: an `href` is hypertext, an address outside the document, while an `xref` reaches inside it. The Core Specification already forbids two `href`s or two `xref`s on one run (Core Spec §4.4.4); C11 forbids one of each.

A REF named `xref` sits only on a run, and one named `src` only on a `media` element. Any other REF on a GDoc element is another vocabulary's: it is kept, and a GDoc renderer does not resolve it.

### 7.3 A picture's source

A `media` element names what it shows with a REF named `src`, whose target is the element holding the file in the same Id scope, by its `&Id`. What holds a file is the holding type's business (an attachment Record, for example); the REF's prefix is the target's role, as core requires (Core Spec §6.16):

```
<N media <%REC src : &a-0123456789abcdef> <NSTR description : "The site plan">>
```

A `media` element has exactly one `src`. A source by URL is reserved: a picture outside the document is linked, not shown.

### 7.4 Statements: @-edges

An @-edge on a GDoc element is a graph statement whose subject is that element and whose context is the root that holds the body (Core Spec §6.4, E7). A link to another document is such a statement, carried on the run whose words are the link:

```
<NSTR text : "last year's report" <@OBJ &l-1 #ex:references : @ex:report-2025>>
```

Because the edge sits on its run, removing the run removes the statement, and a link cannot drift away from its words. An edge on a section is a statement about the section (`<@OBJ #ex:about : @ex:topic>`). This version defines no predicate for links (§7.5 defines two for excerpts); a holding type's application chooses its own. An @-edge MAY sit on any GDoc element except a `label` or `val` (§8.3). Where a link's words differ in formatting, they are several runs, and each run carries the link: the same `href` or `xref`, or its own @-edge with the same predicate and target.

### 7.5 Who and where an excerpt is from

Two predicates say, as data, what an excerpt's `attribution` and `citation` say in words:

- **`spec.gdx.doc:attributedTo`**: the words are the target's, a person or an organisation.
- **`spec.gdx.doc:quotedFrom`**: the words come from the target, a work (a book, a document, a recording).

```
<N &x-1 excerpt
    <@OBJ &e-1 #spec.gdx.doc:attributedTo : @ex:ada-lovelace>
    <@OBJ &e-2 #spec.gdx.doc:quotedFrom : @ex:lovelace-1843-notes>
    <NSTR para : "The Analytical Engine weaves algebraic patterns.">
    <NSTR attribution : "Ada Lovelace">
    <N citation
        <NSTR text : "Notes on the Analytical Engine" <.STR href : "https://example.org/notes"> <_BOOL em : true>>
        <NSTR text : ", Note A, 1843">
    >
>
```

Each is an @-edge on the `excerpt`, so the excerpt is its subject (§7.4). The words and the edges are independent: an excerpt may have either, both or neither, and a checker does not compare them. The words are the text, so an excerpt that has only edges shows no source to a reader that does not know the predicates; a writer SHOULD write the words too. A renderer MAY show the target's own name for an edge whose words are absent, and MAY make the words a link to the target. An excerpt of several people's words carries an `attributedTo` for each. This version gives the two predicates no meaning on any other element.


## 8. Fields

A **field** is a piece of content with a label and a value. It sits among paragraphs and lists as they do, and differs from them in two ways: its label and its value are told apart, and it can say what it means (a predicate) and what its value is (a type).

```
<N #ex:status field
    <NSTR label : "Status">
    <NSTR val : "open">
>
```

### 8.1 Identity and label

- A field's **`Predicate`** is its identity: a REL, the shared definition of what the field means. Two fields with one predicate say the same kind of thing, whatever their labels.
- Its **`label`** is the words a reader sees for the field, and is text under the reading rule, so a reader without the vocabulary still reads "Status open".
- A field carries a predicate, a `label`, or both, and MUST carry at least one. A field with a `label` and no predicate is a field whose meaning is not yet tied to a definition, as an @-edge with an empty predicate is (Core Spec §6.4.2); the predicate is filled in later, on the same field, so such a field SHOULD carry an `&Id`.

### 8.2 Values

A field holds one or more `val`s; each is one value, and a field with several states each of them (Node siblings share a Name).

- A **scalar `val`** is an `NSTR`, `NINT`, `NFLOAT`, `NBOOL` or `NBYTE`. It is typed by its literal, and MAY also claim the Property Template of its value kind (`<NSTR val : "2026-12-09" --gdx:date>`), whose value constraints then apply (Core Spec §6.12). It MAY carry Qualifiers (`<NFLOAT val : 2.5 <.STR unit : "day">>`) and Annotations.
- An **`N val`** holds GDoc content: one or more content kinds.

An `NSTR val` is text under the reading rule; a value of another type is data.

### 8.3 What a field says

A field says what its predicate or label names, and the value, **in the context where it sits**. A writer puts it where it belongs in the text, and what comes before and after it, the section it is in and that section's title are all part of how it is read. "Decision: go with B" after the paragraph that compares A and B says more there than at the top of the section.

GDoc therefore names no subject for a field. That a field is in a section does not say it is *about* the section, and a reader MUST NOT report it as a statement whose subject is the element that holds it, unless the definition of the field's predicate says so, as `spec.gdx.doc:done` does (§8.5). A GDoc library reports a field with its predicate, label and values and the element that holds it, which is where it sits.

This agrees with core: a `#predicate` on a Node-element child of a Node element says what that content means and leaves its subject open to the format (Core Spec §3.1.1), so a core query for statements (E7) finds a body's edges and not its fields. A statement whose subject matters is made where the subject is explicit: one about the whole holding document belongs on its root, as a member of the holding type or an @-edge there; one that reaches another root is an @-edge on the element it is about (`<@OBJ #ex:attendee : @p-1>`). So a `val` holds no REF and no @-edge, and neither does a `label`.

A field matches no Template, as no Node element does (Core Spec §6.12). Whether a definition can say which fields the elements it tags should have is reserved (§13).

### 8.4 Where fields sit

A field is a content kind: it sits anywhere one may, in any position among the others, in a body, a `page`, a `section`, an `entry`, an `excerpt` or an `N val`. As for any content, it comes after a title and before the subsections, since what follows a subsection's heading is read as part of it. A field does not sit among a paragraph's runs.

```
<N section
    <NSTR title : "Launch date">
    <NSTR para : "We compared the 12th and the 19th.">
    <N #ex:decision field <NSTR label : "Decision"> <NSTR val : "the 19th">>
    <NSTR para : "The 12th leaves no time for a second test.">
>
```

Some elements hold no content kinds but MAY hold fields before what they do hold: a body divided into pages, before its first `page`; a `list`, after its title; a `table`; and a `media` element. An `entry` in its `NSTR` form MAY hold fields, which come after its text. A field in an `excerpt` is part of its content, so it comes before the `attribution` and the `citation`.

### 8.5 Tasks

A task is an `entry` with a `spec.gdx.doc:done` field among its children:

```
<NSTR entry : "Book the room" <N #spec.gdx.doc:done field <NBOOL val : true>>>
```

The predicate's definition gives the field its subject: the entry that holds it. A reader MAY show the field as the entry's box, wherever it sits in the entry, and a writer SHOULD put it first. Held by anything but an `entry`, the field makes no task.


## 9. Content Rules

A GDoc body conforms to this version when every element of a known kind follows these rules. They are checked by a GDoc library's code, not by a Template (Core Spec §6.12). Where a rule says what an element *holds*, it speaks of its **Node children**; Qualifiers, Extensions, REFs, @-edges and Annotations sit among them in any order and are governed by §6, §7 and the rules that name them. An element of an unknown kind, and everything it holds, is not checked (§10). Where a rule says what a parent holds, an unknown kind is admitted in any position and counts as none of the kinds the rule names.

- **C1.** The body holds, in order: zero or more content kinds, zero or more `section`s; or zero or more `field`s, then one or more `page`s and nothing else. A `page` sits only in a body.
- **C2.** A `page` or a `section` holds, in order: at most one `title`, zero or more content kinds, zero or more `section`s.
- **C3.** A `title`, `para`, `cell`, `description`, `attribution` or `citation` is either an `NSTR` with no Node children, or an `N` holding one or more runs (`text`, `code`).
- **C4.** A `text` is an `NSTR` with no Node children. A `code` is an `NSTR` with no Node children; it is a code block where a content kind may sit and inline code among runs.
- **C5.** A `list` holds, in order: at most one `title`, zero or more `field`s, one or more `entry`s.
- **C6.** An `entry` is either an `NSTR` holding zero or more `field`s, or an `N` holding zero or more content kinds.
- **C7.** An `excerpt` holds, in order: one or more content kinds, at most one `attribution`, at most one `citation`. An `attribution` or a `citation` sits only in an `excerpt`.
- **C8.** A `table` holds zero or more `field`s, then one or more `row`s, each holding one or more `cell`s; every row holds the same number of cells, and only the first row may carry `.BOOL header : true`.
- **C9.** A `media` holds zero or more `field`s, then at most one `description`, and carries exactly one REF named `src` whose target is an `&Id` (§7.3).
- **C10.** A `field` carries a `Predicate`, holds a `label`, or both; it holds at most one `label`, then one or more `val`s. A `label` is an `NSTR` with no Node children. A `val` is a scalar Node element with no Node children, or an `N` holding one or more content kinds. Neither a `label` nor a `val` carries a REF or an @-edge.
- **C11.** A GDoc Qualifier or Extension (§6) sits only on the kinds its row names, and takes only the values its row admits. An `xref` targets a Node element of the same root by `&Id` (§7.2) and holds no Node children, and a run carries at most one of `href` and `xref`.
- **C12.** A known kind is written only with the Node prefixes its row of §5 lists (two for `title`, `para`, `entry`, `cell`, `description`, `attribution` and `citation`, six for `val`, one for every other kind); any other prefix is a break.
- **C13.** A body is a bare `N` (§4.2).

A checker reports each break with the element's path (`$/body/section[2]/para[1]`, GDX-Path §4.5) and decides nothing: an application chooses which breaks to refuse.

Child order is kept as written. A writer SHOULD put an element's Qualifiers and Extensions before its Node children, and this specification does not require it.


## 10. Unknown Kinds and Extensibility

A reader MUST keep an element of a kind it does not know, with everything it holds, in its place, and MUST write it back as it was read. It MAY draw the element's text by the reading rule (§3), and SHOULD show that it does not know how to present it.

A kind from another vocabulary is a CURIE (`<N &s-2 porthol.enso:sealedSection>`). An application extends GDoc this way, and a newer version of GDoc adds kinds that an older reader keeps without knowing. An unknown kind is admitted in any position (§9), so a newer version may add one anywhere.

An Extension a reader does not know is ignored and kept. A Qualifier it does not know, on a known kind, is kept, and a renderer SHOULD say the element may be read differently than shown.


## 11. Correspondence with Markdown

*This section is informative.* GDoc version 0.4 holds most of what CommonMark 0.31.2 with the GFM table, strikethrough and task-list extensions can say. An importer and an exporter follow this table, and the losses listed after it.

| Markdown | GDoc |
|---|---|
| A Markdown file | a body without pages; a `page`, when a document set of several files is imported as one body |
| Heading | a `section` with a `title`; the heading's level is the section's depth, so a skipped level opens a `section` with no title |
| Paragraph | `para` of `text` runs, or `<NSTR para : "…">` when no run is formatted or linked |
| Emphasis, strong, strikethrough | `text` runs with `_BOOL em`, `_BOOL strong`, `_BOOL del` |
| Inline code | a `code` run |
| Code block | `code`, with `.STR syntax` when the fence names a language |
| Link to a URL | a `text` run with `.STR href` |
| Link to a heading of the same document | a `text` run with `%N xref : &{section id}` |
| Link to another document | a `text` run with an @-edge (§7.4), when the application has one for it |
| Image of a file the document holds, alone in its paragraph | `media` with a `src` REF and a `description` (its alt text) |
| Bullet or numbered list | `list` of `entry`s; `_STR numbering : "decimal"`, and `_INT start` when it is not 1 |
| Task list item | an `entry` with a `spec.gdx.doc:done` field |
| (no Markdown form) | a `list`'s `title`: an exporter writes it as a paragraph of strong text just before the list, and reports the change; an importer reads that paragraph as a paragraph |
| (no Markdown form) | a `field` other than a task's `done`: an exporter writes it where it sits as a paragraph, its label (or, without one, its predicate's own name) in strong text and then its values, `**Decision:** the 19th`, and reports the change; an importer reads that paragraph as a paragraph. The fields of a `list`, `table` or `media` go just before it |
| Block quote | `excerpt`, holding content kinds |
| (no Markdown form) | an `excerpt`'s `attribution` and `citation`: an exporter writes them as the block quote's last paragraph, a dash and then the words, `— Ada Lovelace, *Notes on the Analytical Engine*`, and reports the change; an importer reads that paragraph as a paragraph |
| Table | `table`, `row`, `cell`; the header row has `.BOOL header : true`; column alignment is not kept |
| Hard line break | a `\n` in a run, in a `para` with `_BOOL preserve`; the paragraph's soft breaks become spaces |
| Soft line break | a space |
| Thematic break | no kind: dropped |
| HTML | no kind: imported as the plain text of a `para`, never passed on as HTML |

What version 0.4 does not hold, and an importer turns into words:

- an image given by URL, or among a paragraph's words: its alt text, as text;
- a link whose address has no admitted scheme (a relative URL among them): its words, unlinked;
- a heading inside a block quote or a list item: a `para` with the heading's words;
- a thematic break and a table's column alignment: dropped.

For Markdown that uses only the table's constructs, exporting what was imported gives the same document up to what the dialect treats as equal. An exporter writes a body with pages as one file per page; written as one file, the pages' boundaries are lost. A GDoc body may hold what Markdown cannot say (a field other than `done`, who an excerpt is from, an @-edge without an application's link form, an unknown kind); an exporter reports what it could not write, or wrote as words only, rather than losing it silently (§14).


## 12. Security Considerations

GDoc content is Node content and is not inert (GDX Security Considerations §9). In addition:

- **An importer makes no statement the source did not ask for.** It writes an @-edge or a REF only for a link its application has decided to make one (a link to another document the person chose, a heading of the same document), and never for an address found in the source alone. So it writes no `attributedTo` or `quotedFrom` for a name it reads in a block quote: that the words are that person's is for a person to say.
- **An importer writes only GDoc's Extensions** (§6.2), and no Qualifier, Extension or kind of another vocabulary from the source.
- **Link schemes are checked twice.** An importer admits only `http`, `https` and `mailto` in `.STR href`, compared without regard to case, and drops the link (keeping its words) otherwise; a renderer applies the same check before it makes a value a live link.
- **Targets are bounded.** An `xref` and a `src` REF name an element of the same Id scope by `&Id` (§7.2, §7.3); a renderer MUST NOT resolve another form. The targets of @-edges an importer writes are bounded by its application (the documents a person chose, for example), as Security Considerations §9 says.
- **Few free strings reach a renderer.** GDoc's Extensions take closed values (§6.2); a renderer SHOULD bound `start` to what it can show. The free strings are `href`, which is checked as above, and `syntax`, a name a renderer looks up and never writes out as markup or a class name. HTML from a source is text (§11).
- **Unknown kinds are drawn as text.** A renderer draws an unknown kind's `NSTR` values as text and does not act on its Extensions.
- **GDX from outside is untrusted too.** A body that arrives as GDX from an untrusted source is checked on the same terms as one an importer wrote: its content rules (§9), its schemes and its targets.


## 13. Reserved for Future Revisions

- **GDoc predicates** for links (`mentions`, `cites`, `about`, `supports`, …) and their mapping to an application's own.
- **Kinds:** notes, description lists (a term and its definition), admonitions, transclusion, procedures, formulas, a flat `heading`.
- **Definitions that tag:** a definition naming the fields an element it tags should have, and a way for an element to say it is tagged.
- **Tables:** cells spanning rows or columns, column alignment.
- **Excerpts inside a paragraph:** a run whose words are reproduced, with who and where they are from.
- **Sources:** a `media` source by URL; `xref` and `src` target forms other than `&Id`.
- **Specialising a kind:** saying that an unknown kind is a variant of a known one, so an older reader can present it.
- **A version marker** on a body.
- **Roles:** the Qualifier name `role`, for what a page or section is about or does (an abstract, an appendix, an agenda item). This version defines no values and no rules for it, and a writer MUST NOT put a bare `role` on a GDoc element.


## 14. Conformance

A **GDoc body** conforms to version 0.4 when the document that holds it conforms to the GDX Core Specification and every element of a known kind in the body follows §5 to §9.

A **reader** conforms when it applies the reading rule (§3), keeps unknown kinds, Extensions and Qualifiers (§10), and follows §12 when it renders.

A **writer** conforms when every body it writes conforms, it writes terms with their authority (§4.3), and it writes back what it read and did not change. An **exporter** to another format (§11) MUST report what it could not write.

A **checker** conforms when it reports every break of §9 on a known kind, with the element's path, and reports nothing inside an unknown kind.


---

## Appendix A — Worked Examples

A.1 to A.3 are complete GDX documents, checked with the GDX validator, A.2 and A.3 against the declarations of A.1. The fragments of A.4 are well-formed GDX when placed in a body.

### A.1 The declarations

```
<PKG
    <DEFOBJ &spec.gdx.doc:document
        <STR title <_BOOL optional : true>>
        <N body <_BOOL spec.gdx.doc:body : true>>
    >
    <REL &spec.gdx.doc:done>
    <REL &spec.gdx.doc:attributedTo>
    <REL &spec.gdx.doc:quotedFrom>
    <DEFOBJ &ex:fieldNotes
        <STR title>
        <N body <_BOOL spec.gdx.doc:body : true>>
        <REC* attachments>
    >
    <DEFOBJ &ex:meeting
        <STR title>
        <N notes <_BOOL spec.gdx.doc:body : true>>
        <@OBJ #ex:attendee>
    >
>
```

`ex:fieldNotes` and `ex:meeting` are an application's types that hold a GDoc body (§4.2): the first beside its attachments, the second in a slot named `notes`. The `done` predicate's value is an `NBOOL` (§4.3).

### A.2 A document

```
<OBJ &d-1 notes --ex:fieldNotes
    <STR title : "Field notes">
    <N body
        <NSTR para : "Notes from the site visit.">
        <N &s-intro section
            <NSTR title : "Intro">
            <N para
                <NSTR text : "The survey is ">
                <NSTR text : "late" <_BOOL strong : true>>
                <NSTR text : "; see ">
                <NSTR text : "the plan" <%N xref : &s-plan>>
                <NSTR text : ", the ">
                <NSTR text : "standard" <.STR href : "https://example.org/std">>
                <NSTR text : " and ">
                <NSTR text : "last year's report" <@OBJ &l-1 #ex:references : @ex:report-2025>>
                <NSTR text : ". Run ">
                <NSTR code : "survey --all">
                <NSTR text : ".">
            >
            <NSTR code : "SELECT *\nFROM sites" <.STR syntax : "sql">>
            <N &s-plan section
                <NSTR title : "The plan">
                <N list <_STR numbering : "decimal"> <_INT start : 3>
                    <NSTR entry : "Walk the boundary">
                    <N entry
                        <N para <NSTR text : "Photograph the "> <NSTR text : "gate" <_BOOL em : true>>>
                        <N list
                            <NSTR entry : "north side">
                        >
                    >
                >
                <N &x-1 excerpt
                    <@OBJ &e-1 #spec.gdx.doc:attributedTo : @ex:ana>
                    <N para <_BOOL preserve : true> <NSTR text : "Measure twice,\ncut once.">>
                    <NSTR attribution : "Ana, site manager">
                    <N citation <NSTR text : "The site handbook" <_BOOL em : true>> <NSTR text : ", page 4">>
                >
            >
        >
        <N section
            <N table
                <N row <.BOOL header : true> <NSTR cell : "Site"> <NSTR cell : "Area">>
                <N row <NSTR cell : "North"> <N cell <NSTR text : "12 ha" <_BOOL del : true>>>>
            >
            <N media <%REC src : &a-0123456789abcdef> <NSTR description : "The site plan">>
        >
    >
    <REC* attachments
        <REC &a-0123456789abcdef <STR title : "plan.png">>
    >
>
```

What it shows:

- The body opens with a paragraph before any section (C1). The section `&s-intro` holds a title, content, then its subsection `&s-plan` (C2). The last section has no title: a document that went from no heading straight to a table would be written so.
- The intro paragraph's runs: strong text, a link inside the document (`%N xref`), a link to an address (`.STR href`), a statement whose subject is the run (`@OBJ #ex:references`), and inline code. The `code` after the paragraph is a code block, with its language.
- A numbered list starting at 3, an entry in the short `NSTR` form and one holding a paragraph and a nested list; an excerpt whose line break is kept, with who and where it is from in words, and who as data too (`@OBJ #spec.gdx.doc:attributedTo`, §7.5).
- A table with a header row, and a picture whose `src` names an attachment Record of the same document.

Its text by the reading rule, joined as §3 recommends (the cells of a row are a tab apart):

```
Notes from the site visit.

Intro

The survey is late; see the plan, the standard and last year's report. Run survey --all.

SELECT *
FROM sites

The plan

Walk the boundary

Photograph the gate

north side

Measure twice,
cut once.

Ana, site manager

The site handbook, page 4

Site	Area

North	12 ha

The site plan
```

### A.3 Fields in another holding type

```
<OBJ &m-1 standup --ex:meeting
    <STR title : "Standup, 2 December">
    <@OBJ #ex:attendee : @p-1>
    <N &n-1 notes
        <N #ex:status field <NSTR label : "Status"> <NSTR val : "open">>
        <N #ex:due field <NSTR label : "Due"> <NSTR val : "2026-12-09" --gdx:date>>
        <N field <NSTR label : "Mood"> <NSTR val : "calm"> <NSTR val : "focused">>
        <N #ex:estimate field <NFLOAT val : 2.5 <.STR unit : "day">>>
        <N #ex:summary field <NSTR label : "Summary">
            <N val <NSTR para : "Ship the parser."> <N list <NSTR entry : "tests"> <NSTR entry : "docs">>>
        >
        <N list
            <NSTR entry : "Book the room" <N #spec.gdx.doc:done field <NBOOL val : true>>>
            <NSTR entry : "Send the notes" <N #spec.gdx.doc:done field <NBOOL val : false>>>
        >
        <NSTR para : "We compared the 12th and the 19th.">
        <N #ex:decision field <NSTR label : "Decision"> <NSTR val : "the 19th">>
        <N &x-1 ex:poll <NSTR ex:question : "Lunch?">>
    >
>
```

What it shows:

- `notes` is a GDoc body because `ex:meeting`'s Template names it with the `body` Extension (§4.2); its Name is not `body`.
- Five fields at the top of the notes, where a writer put them: a status (predicate and label), a due date typed by the `gdx:date` Property Template, a field with a label and no predicate yet and two values, a field with a predicate and no label whose value carries a unit, and a field whose value is GDoc content.
- A sixth, the decision, after the paragraph that led to it (§8.4).
- The attendee is another root and is about the meeting, so it is an @-edge on the meeting's root, not a field (§8.3).
- Two tasks, one done (§8.5).
- An unknown kind from another vocabulary, `ex:poll`, kept where it is (§10). Its text, "Lunch?", is read by the reading rule.

A library reports the fields in document order, each with the element that holds it: from `notes`, `ex:status` "open", `ex:due` 2026-12-09, (no predicate) "calm" and "focused", `ex:estimate` 2.5 days, `ex:summary` (the content) and, after the tasks, `ex:decision` "the 19th"; from each entry, `spec.gdx.doc:done` true or false, which says that entry is done or not.

### A.4 Bodies that break the content rules

Each of these is well-formed GDX and breaks a GDoc rule:

```
<N para <NSTR text : "a"> <N list <NSTR entry : "b">>>                ← C3: a para holds only runs
<N section <NSTR para : "a"> <NSTR title : "Late">>                  ← C2: the title comes first
<N section <N section> <N #ex:x field <NSTR val : "a">>>              ← C2: content comes before the subsections
<N list <_STR numbering : "roman"> <NSTR entry : "a">>                 ← C11: not a numbering value
<N table <N row <NSTR cell : "a"> <NSTR cell : "b">> <N row <NSTR cell : "c">>>   ← C8: rows differ in length
<N section <N page>>                                                  ← C1: a page sits only in a body
<N excerpt <NSTR attribution : "Ana"> <NSTR para : "a">>              ← C7: the content comes first
<N excerpt <NSTR attribution : "Ana">>                                ← C7: an excerpt holds content
<N section <NSTR para : "a"> <NSTR citation : "b">>                   ← C7: a citation sits only in an excerpt
<N field <NSTR val : "x">>                                            ← C10: neither a predicate nor a label
<N #ex:owner field <NSTR val : "x" <%OBJ link : @p-1>>>               ← C10: a val holds no REF
<NSTR text : "x" <.STR href : "javascript:alert(1)">>                  ← C11, §12: a scheme not admitted
```


## Appendix B — Revision History

**v0.4.1 (2026-12-29).** Aligned with Core v0.41.0. The reason a field names no subject now cites Core §3.1.1 (§8.3). An `xref` holds no Node children (§7.2, C11), which core refused until v0.41.0. A body that conforms to 0.4.0 conforms to 0.4.1.

**v0.4.0 (2026-12-09).** The kind `quote` is named `excerpt`: a passage of a book or a paper is words reproduced, not a quotation of someone, and the one name covers both (§5). An `excerpt` MAY say who and where its words are from: an `attribution` and a `citation`, in that order, after its content (§5, C3, C7, C12), each words or runs; and, as data, the predicates `spec.gdx.doc:attributedTo` and `spec.gdx.doc:quotedFrom` on @-edges of the excerpt (§4.3, §7.5). They sit in the excerpt itself, as a list's title and a picture's description do. An excerpt inside a paragraph is reserved (§13). A Markdown exporter writes the words as the block quote's last paragraph and reports the change (§11). A body that conforms to 0.3 and holds no `quote` conforms to 0.4; `quote` is now an unknown kind, kept and not checked (§10), and a writer renames it.

**v0.3.0 (2026-12-09).** A `field` is a content kind: it sits anywhere among the content of a body, page, section, entry, quote or `N val`, where earlier versions had it before that content (§2, §5, §8.4, C1, C2, C6, C7). A field is read in the context where it sits and has no subject of its own, where earlier versions made it a statement about the element holding it; a predicate's definition may give it one, as `done` does (§8.3, §8.5). Fields in a paged body, a `list`, a `table` and a `media` element still come first. A Markdown exporter writes a field's words where it sits and reports the change (§11). A body that conforms to 0.2 conforms to 0.3.

**v0.2.0 (2026-12-09).** A `list` MAY hold a `title` before its fields and entries (§5, §8.4, C5), the words that say what its entries are; it belongs to the list and is not a heading. A Markdown exporter writes it as a strong paragraph before the list and reports the change (§11). A body that conforms to 0.1 conforms to 0.2. The reserved "labelled lists" is named for what it meant, description lists (§13).

**v0.1.0 (2026-12-02).** First draft. The format is built on GDX Core v0.34.0, which gave Node elements a valueless `N`, repeated kinds, REFs, @-edges, Qualifiers and Extensions, display formatting as an Extension and an edge's parent as its subject. It holds what Markdown parity needs and fields:

- the vocabulary `spec.gdx.doc`, with the `document` holding type, the `body` Extension and the `done` predicate (§4);
- the kinds `section`, `title`, `para`, `text`, `code`, `list`, `entry`, `quote`, `table`, `row`, `cell`, `media`, `description`, `field`, `label`, `val` and `page` (§5);
- the Qualifiers `syntax`, `header` and `href`, the REFs `xref` and `src`, and the Extensions `em`, `strong`, `del`, `numbering`, `start` and `preserve`, with closed values (§6);
- the reading rule (§3), content rules C1 to C13 (§9), unknown kinds kept (§10), the Markdown correspondence (§11) and the security rules (§12);
- the Qualifier name `role` reserved, with no values (§13).

It departs from the brainstorm draft (v0.4.0, 2026-12-01) where Core v0.34 settled a question: a run is a named `text`, not an unnamed `NSTR`; formatting is `_`, not `.`; an edge's subject is its parent; a run has one link, and a link inside the document is an `xref`, not a second form of `href`; `quote` stood for the draft's `aside` and `excerpt` until v0.4.0, which took the draft's name.
