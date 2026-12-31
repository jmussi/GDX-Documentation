# GDX — Security Considerations

- **Status:** Draft v0.19.0 (companion to GDX Core Specification v0.43.0, working draft, pre-1.0)
- **Date:** 2026-12-31
- **Editors:** 
- **Authors:** Julian Mussi


## Abstract

This document is a non-normative companion to the GDX Core Specification. It discusses security risks associated with implementing GDX parsers, validators, and resolvers, along with recommended mitigations. The risks and mitigations described here are advisory; specific limits, policies, and implementation choices are left to consumers based on their threat models.


## Status of This Document

This is the v0.19.0 working draft of the Security Considerations, companion to the GDX Core Specification v0.43.0. v0.19.0 updates §2: from Core v0.43.0 a Template may declare a supertype, and a resolver that follows supertypes must detect cycles.

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.18.0 working draft of the Security Considerations, companion to the GDX Core Specification v0.38.0. v0.18.0 updates §3: from Core v0.38.0 a VAL may hold a Template or a REL, which must not be registered as a declaration.

The paragraphs below describe earlier revisions and are retained as written.

This is the v0.17.0 working draft of the Security Considerations, companion to the GDX Core Specification v0.34.0. v0.17.0 adds §9 (Node Content Is Not Inert): from Core v0.34.0 a Node element may hold @-edges and REFs, so markup converted into Node content can carry links and graph statements. The former §9 (Document-Level Considerations) is now §10.

This is the v0.15.0 working draft of the Security Considerations, companion to the GDX Core Specification v0.23.0. It was previously published as Appendix C of the Core Specification through v0.10.0; it is now a separate companion document for clearer separation of normative and non-normative content.

v0.11.0 introduces path-mode target resolution (`$path` and `@id$path`). The threat surface for path-mode targets is anticipated to be similar to that of identifier-mode targets — cycles, unresolved targets, scope confusion — with one additional consideration: path expressions traverse the document tree by direct child match, and a maliciously-constructed document may exploit ordinal segments (`[N]`) to address arbitrary sub-elements. The mitigations enumerated in §2 (Cycle Exploitation) extend to path-mode targets. A future revision SHOULD examine path-specific threats once implementations accumulate experience.

---


## 1. Parser Resource Exhaustion

GDX is a tree-structured format with potentially deep nesting. A maliciously-constructed document with extreme nesting depth can exhaust a parser's stack (in recursive-descent parsers) or memory (in tree-building parsers). The same risk applies to documents with very large numbers of sibling elements at a single level.

Mitigations:

- Implementations SHOULD impose a maximum nesting depth limit. A reasonable default is 100 levels, which accommodates legitimate deeply-nested documents while preventing pathological inputs. The limit SHOULD be configurable.
- Implementations SHOULD impose a maximum total element count per document. A reasonable default is 1 million elements.
- Streaming parsers (those that emit events without building a tree) avoid the memory exhaustion vector but should still impose depth limits to avoid stack exhaustion.
- Implementations SHOULD report a clear error when limits are exceeded, identifying the location where the limit was reached.

Numeric literal bounds present a related vector. A bigint literal with an extremely large digit count (e.g., 1 million decimal digits) requires proportional memory to parse and store; high-precision decimal literals (e.g., a `decimal128` declared with hundreds of significant digits) require comparable resources. Even single such literals can exhaust memory on constrained systems.

Mitigations for numeric literals:

- Implementations SHOULD impose a maximum length on numeric literal text. A reasonable default is 1024 characters per literal, which accommodates any practical fixed-width or decimal value while rejecting pathological inputs.
- Implementations SHOULD validate that integer literals carrying width suffixes (`i8`, `u32`, etc.) fall within the declared width's range at parse time, before allocating storage for the value.
- Implementations MAY further restrict bigint and arbitrary-precision decimal literals to application-appropriate maximum lengths, since these types are most often abused as a vector for resource exhaustion.

These limits exist to prevent denial-of-service attacks against parsers processing untrusted input. Documents from trusted sources may not need limits enforced.

## 2. Cycle Exploitation

GDX permits @-edges (`@OBJ`, `@REL`) between graph-entities, allowing arbitrary graph structures including cycles. Cycles are valid data and MUST be supported by parsers and storage layers. The security risk arises when adversarial documents use cycles to attack consumers that traverse edges and references without cycle detection — for example, a service that loads referenced Objects to display them, or that walks @-edge networks to compute derived data.

Attack vectors:

- **Resource exhaustion via traversal.** A document with a cyclic graph causes naive traversal to loop indefinitely, consuming CPU and memory until limits are hit or the process is killed.
- **Amplification via deep chains.** Long chains of edges or references that eventually cycle can multiply the cost of traversal-based operations, making moderate-size documents trigger expensive processing.

Mitigations:

- Traversal implementations MUST track visited Objects and avoid re-traversing them within a single traversal operation.
- Implementations SHOULD impose a maximum traversal depth as a defense-in-depth measure even when cycle detection is implemented.
- Resolvers MUST detect cycles when they follow a Template's supertypes (Core Spec §8.2.5), and SHOULD limit the length of the chain. A Template and its supertype may come from different sources, so neither author may know of a cycle. Other references between Templates, such as those a vocabulary defines, SHOULD be guarded in the same way.
- Checking a Template against its supertype compares slot types, which may lead to further Templates and back. Validators SHOULD check each pair of Templates once and reuse the result.

## 3. VAL Occupant Nesting

VAL slots (`VAL`/`V`, per §6.11 of the Core Specification) carry exactly one occupant element each, and the occupant may itself contain further VAL slots. A maliciously-constructed document may use deeply-nested VAL chains to amplify traversal cost on consumers that recursively descend into slot occupants — analogous to deep-tree resource-exhaustion (§1) but with the additional consideration that each VAL contributes two element layers (the slot and its occupant) rather than one.

GDX's VAL role inlines its occupant directly in the document text; it does NOT expand external references at parse time. Consequently, the classical "billion laughs"-style amplification attack (where each expansion resolves a reference that yields further expansions) does not apply to VAL as specified. Implementations that layer reference-expansion semantics on top of VAL (e.g., a vocabulary-defined "include this referenced fragment as a slot occupant" extension) MUST treat such expansions as their own attack surface and impose limits comparable to those recommended in §1.

Mitigations:

- The §1 nesting-depth and element-count limits apply directly to VAL chains; no separate VAL-specific limit is normatively required.
- Consumers walking VAL trees SHOULD count each VAL and each occupant against any element-traversal budget.
- Loaders MUST NOT register a Template or a REL found in the content of a VAL as a declaration (Core Spec §8.5.2). Otherwise a stored copy, possibly from an untrusted source, could redefine a type or a predicate that live data claims.
- Resolvers MUST NOT silently substitute an occupant fetched from an external source for a VAL occupant declared in the document; any vocabulary-defined inclusion mechanism is out of scope for this specification and is the responsibility of the consuming application.

## 4. Network Resolution

The default Type and @-Edge target resolution orders (Core Spec §8.5.2 and §6.4.1) include "globally-resolvable IRIs" as a fallback resolution scope. Implementations that resolve such identifiers over the network expose themselves to several risks:

- **Information disclosure.** Network requests to URLs in untrusted documents can leak information about the processing system to attacker-controlled servers (timing, request patterns, internal IP addresses).
- **Server-side request forgery (SSRF).** Documents containing IRIs targeting internal network addresses can use the parser as a proxy to reach systems otherwise inaccessible to the attacker.
- **Resource exhaustion.** Slow-responding URLs can stall parsing; large responses can exhaust memory.
- **Trust escalation.** Content fetched from a URL is not necessarily trustworthy; using it as a Template or Object source may grant unwarranted authority.

Mitigations:

- Implementations SHOULD disable network resolution by default for untrusted input; require explicit opt-in.
- When network resolution is enabled, implementations SHOULD restrict requests to allowlisted domains or networks.
- Implementations SHOULD impose timeouts and response size limits on fetches.
- Implementations SHOULD validate fetched content against the same conformance requirements as locally-parsed content; fetched content carries no special trust.
- Implementations MAY cache fetched content to reduce repeated requests; cache policies should consider both performance and freshness needs.

## 5. Template Validation Behavior

Validators that resolve and apply Templates from untrusted vocabularies face risks:

- **Malicious constraints.** A Template defining a regex pattern can include patterns vulnerable to ReDoS (regular expression denial of service) — exponential-time backtracking on certain inputs. Validators applying such patterns expose themselves to DoS.
- **Resource exhaustion via constraint evaluation.** Some constraint extensions may permit computationally expensive evaluation; an adversarial Template could combine many such extensions.

Mitigations:

- Regex-evaluating validators SHOULD use regex engines with linear-time guarantees (e.g., RE2, Hyperscan) when processing Templates from untrusted sources.
- Implementations SHOULD impose per-element validation time limits for untrusted input.
- Implementations MAY restrict which constraint extensions are honored when processing untrusted Templates.

## 6. Content Addressing and Signing

Content addressing of GDX documents requires the strict canonical form (Appendix A.5). Signatures over content addresses derive their security from both the canonical-form algorithm and the underlying hash function.

Considerations:

- Content addresses are valid only over the strict canonical form. Any non-canonical input must be normalized before hashing; non-canonical forms produce different hashes for equivalent data.
- The choice of hash function is application-defined. SHA-256 is conventional and currently considered secure; applications using GDX for long-lived signed content should be prepared to migrate to stronger hash functions as cryptographic guidance evolves.
- Signatures cover the canonical bytes, not the data model. Two implementations that disagree about the canonical form will produce different signatures even for equivalent data. Conformance to the canonical-form rules (Appendix A.5) is therefore security-critical, not just stylistic.
- The metadata channel (Core Spec §4.8) is **excluded from the strict canonical form** and is therefore **not covered by a signature over content**. Carriage annotation (persistence ids, stream ids, delta state) rides outside the signed bytes: a signature validates whether or not the metadata is present, altered, or stripped. Applications that must bind carriage information cryptographically MUST sign the realization octets (the stored row, the transmitted frame), not the canonical form. Treating a present-and-well-formed metadata pair as authenticated because the document is signed is an error.
- Templates and Common Vocabulary references in signed documents create a dependency on the referenced definitions: if those definitions change, the signature still validates (the bytes are unchanged) but validation against the (now-different) Templates may produce different results. Long-lived signed documents should pin vocabulary versions to avoid this.

## 7. Transport Wrapper Trust

Transport-layer roles (Package, Group) carry metadata about the conveyance. This metadata is data — it can be authored by any party and should not be trusted as an authority signal.

Considerations:

- Package metadata fields like `source`, `exportedBy`, or timestamps are application-defined assertions, not enforced provenance. Receivers MUST NOT treat such fields as proof of origin without independent verification (signatures, transport-layer authentication, etc.).
- A Package carrying claims about its contents (counts, content type) does not bind those claims; a receiver should validate the actual contents independently rather than relying on the wrapper's metadata.
- Discarding transport wrappers after unpacking (Core Spec §9.3) means Package-level metadata is lost unless explicitly preserved as provenance. Applications that care about the chain of custody should establish provenance preservation conventions explicitly.

## 8. Metadata Channel Trust

The per-element metadata channel (Core Spec §4.8) carries out-of-model carriage annotation — persistence identifiers, stream/instance identifiers, delta-handling state — as flat `key = literal` pairs. Like transport-wrapper metadata (§7), this is *data*: any party that authored or relayed the document may have written it, and it carries no inherent authority. Unlike the model content, it is not reachable by Templates or constraint vocabularies, so schema validation never inspects it.

Considerations:

- **Unvalidated by construction.** Metadata is out-of-model, so structural and constraint validation (Layer 2 Templates and Layer 3 constraint Extensions, Core Spec §2.2) does not apply to it. A metadata pair that is well-formed lexically has been subject to no semantic check whatsoever. Consumers that read metadata keys (`sid`, `pid`, a revision token) MUST validate and bound those values themselves before use; a structurally-conforming document says nothing about them.

- **Injection into downstream sinks.** Because metadata values commonly flow into other systems — a `sid` used to build a database lookup, a `pid` written to a log line, a revision string echoed into an HTTP header — they are an injection vector exactly as any untrusted string is. A value like `sid = "455; DROP TABLE …"` is a well-formed GDX string literal; the risk is entirely in the sink. Consumers MUST treat metadata values as untrusted input and apply the escaping/parameterization appropriate to each sink.

- **Dereference and SSRF.** The channel admits no target literals (Core Spec §4.8.2), so GDX itself never resolves a metadata value. But an application that *interprets* a metadata value as a URL, file path, or record locator and dereferences it reintroduces the network-resolution risks of §4 (SSRF, information disclosure, resource exhaustion) at the application layer. Such interpretation is out of scope for GDX; applications that do it MUST apply the §4 mitigations (allowlisting, timeouts, size limits, disable-by-default for untrusted input).

- **Not authenticated by document signatures.** Metadata is excluded from the strict canonical form (§6). A signature over canonical content does not cover metadata; a receiver MUST NOT treat a metadata pair as authenticated merely because the enclosing document is signed. Bind carriage information at the realization layer (signed row, signed frame) if it must be trusted.

- **Amplification is bounded like any field.** Metadata is a flat, non-nested, non-recursive block (Core Spec §4.8.2, §4.8.3); it admits no elements, no nesting, and no target literals, so it introduces no traversal-amplification vector of its own. The §1 element-count and literal-length limits bound it as they bound any field. A pathologically large single metadata literal is covered by the §1 numeric/string literal-length mitigations.

- **Stripping is safe.** Because metadata is out-of-model, a defensive consumer processing untrusted input MAY strip every metadata block on ingress without affecting the data model it recovers. Stripping is the most conservative posture for consumers that have no need of the carriage annotation.

## 9. Node Content Is Not Inert

Node elements (Core Spec §6.12) carry semi-structured content: imported records, a document's body, markup converted from another format. Before Core v0.34.0 a Node element could hold only Node elements and Annotations, so Node content could not point anywhere. It now admits @-edges, REFs, Qualifiers and Extensions as well (Core Spec §7.2 rule 5). A run of text can state a graph statement (`<@OBJ #cite:supports : @study-12>`, whose subject is the run and whose context is the root that holds it; Core Spec §6.4, axiom E7), and a REF in a paragraph can reach any element a target literal can reach, in this document or, through a root form, in another. Node content is therefore not inert, and a consumer cannot treat it as opaque text.

The risk is greatest where untrusted markup (HTML, Markdown, a word-processor file, a pasted fragment) is converted into Node content by an importer. Whatever links and statements the source carries, or an attacker places in it, become @-edges and REFs that stored GDX asserts on the importer's behalf, and that later readers may resolve.

Considerations:

- **Allow edges and REFs by policy.** An importer converting untrusted markup MUST decide which @-edge predicates and which REF forms it writes, and drop or neutralise the rest. A default of "no edges, no REFs" with an allowlist of the predicates and target forms a format needs is the conservative posture. An edge whose predicate the importer did not choose is a statement the importer did not mean to make.
- **Bound the targets.** A REF's target literal may name a root in another document or a globally-resolvable IRI (Core Spec §6.4.1). An importer SHOULD restrict the targets it writes (for example, to roots of the same document, or to an allowlisted set of authorities), so that converted content cannot make a reader resolve an attacker's choice of resource. When a reader does resolve such targets, the network-resolution mitigations of §4 apply.
- **Check link schemes.** Where a format carries a link's address as a value (a URL in an `NSTR`, a Qualifier or an Extension), an importer MUST accept only the URL schemes the format allows (typically `https`, and `mailto` where wanted) and refuse `javascript:`, `data:`, `file:` and any scheme it does not know. A renderer that turns such a value into a live link SHOULD apply the same check, since it cannot assume the importer did.
- **Extensions are statements too.** An Extension on a Node element (display formatting, provenance) is ignored by a consumer that does not know its vocabulary, but a consumer that does know it acts on it. An importer SHOULD write only the Extensions its format defines.
- **Sanitise once, at the boundary.** Sanitising at import, before the content is stored, is the reliable place: after that the edges and REFs are ordinary GDX, and every later reader would have to repeat the check. Content that arrives already as GDX from an untrusted source is untrusted input in the same way and is checked on the same terms.
- **Repeated names amplify nothing new.** Node siblings may share a Name (Core Spec §4.4.4), so a path segment under a Node parent may match several children (GDX Path Expressions §6.2). This changes how many elements a query or path may visit, not what they may reach; the §1 element-count limits bound it.

## 10. Document-Level Considerations

A few practices apply across the categories above:

- **Unknown is untrusted.** Documents from unknown sources should be processed with all relevant limits enabled, regardless of how benign they appear. Trust comes from authenticated sources or signatures, not from document content.
- **Validation is not authorization.** A structurally-conforming (Layer 2) document is not necessarily trustworthy; it just satisfies a particular schema. Authentication, authorization, and integrity verification are application-layer concerns above GDX.
- **Errors should not leak.** Error messages from parsers and validators may inadvertently disclose internal paths, file contents, or system configuration. Error messages exposed to untrusted parties should be sanitized.
- **Resource limits are configuration.** The recommended defaults in this document are starting points. Production deployments should tune limits based on observed legitimate document characteristics and threat model.

The security posture of a GDX-consuming system is determined by the implementation, the deployment environment, and the trust relationships with document sources. This appendix identifies attack classes specific to GDX's structural and linking features; standard application security practices apply on top of these.

---

