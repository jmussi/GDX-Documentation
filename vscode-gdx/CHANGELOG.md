# Changelog

## Unreleased

- An Extension that carries a REF highlights as a prefix: `_%DEFOBJ`, `_%[STR*]`, and their Sets (Core Specification v0.42.0, Grammar v0.23).
- `DEFREL`, the Template of a REL declaration, highlights as a prefix (Core Specification v0.37.0, Grammar v0.21). It is also a role marker in a target (`@DEFREL:x`).
- Set prefixes follow Core Specification v0.36.0 (Grammar v0.20): a REF to a Set, `%[STR*]`, highlights as a prefix, and so does a Set of REFs to Node elements, `%N*`. The brackets take the new scopes `punctuation.definition.set-target.begin.gdx` and `.end.gdx`. `HEAD`, `DEFHEAD`, `@HEAD` and `%HEAD` now highlight as prefixes.
- Node family follows Core Specification v0.34.0 (Grammar v0.19): a bare `N` (and `%N`) highlights as a prefix, and `NREC`/`NR` no longer do. `NSTR` … `NBYTE` and their minified forms are unchanged. Node prefixes take no Set suffix, so `N*`, `NSTR*` and the like no longer highlight as prefixes.

## 0.2.0

- **Breaking (scope rename):** the Rel field's TextMate scopes are renamed, following the Core Specification v0.27.0 rename of the `Rel` field to `Predicate` (entry 66):
  - `keyword.operator.sigil.rel.gdx` → `keyword.operator.sigil.predicate.gdx`
  - `entity.other.attribute-name.rel.gdx` → `entity.other.attribute-name.predicate.gdx`

  Themes or extensions targeting the old scope names must retarget. The grammar rule `rel-field` is renamed `predicate-field`; its match pattern is unchanged, so highlighting behavior for `#curie` and `#scheme://uri` field content is identical. No GDX document content changes — the `#` sigil is unchanged.

## 0.1.0

- Initial release: TextMate grammar for GDX Standard Form (Grammar Specification v0.11, Core Specification v0.20.0), language configuration, and sample document.
