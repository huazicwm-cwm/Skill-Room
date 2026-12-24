# qs changelog — verbatim history (6.17.2–6.14.0)

Verbatim upstream entries for `qs` 6.17.2–6.14.0, from the copy bundled under `app/node_modules/qs/` (version 6.17.2). Index: `qs-changelog-history.md`. Condensed summary: `app/node_modules/qs/CHANGELOG.md`. Entries are in descending version order and include backport, dev-dependency, test, and CI notes.

## **6.17.2**
- [Fix] `parse`: `interpretNumericEntities`: decode a lone surrogate-half entity to U+FFFD
- [Fix] `parse`: append `[]` values to an array that overflowed `arrayLimit` (#670)
- [Fix] `parse`: object input: respect `plainObjects` when copying containers (#666)
- [Fix] `parse`: split on the first `=` when encoded brackets come after it
- [Fix] `parse`: object input: merge cyclic values that meet without recursing forever
- [Fix] `stringify`: `arrayFormat: comma`: write a Symbol entry with `encode: false` or in a nested array
- [Fix] `parse`: `charsetSentinel`: recognize the `utf8` sentinel in lowercase hex
- [Fix] `stringify`: treat `commaRoundTrip: undefined` as absent
- [Fix] `stringify`: skip `null` and `undefined` `filter` array entries below the top level, too
- [Fix] `parse`: `duplicates`: keys that differ only in the hex case of an escape that `decodeDotInKeys` or `decodeBracketsInKeys` decodes are the same key
- [Fix] `stringify`: `arrayFormat: comma`: serialize a Date in a nested array with `serializeDate`
- [Fix] `stringify`: `arrayFormat: comma`: do not treat an array of only an empty string as `null`
- [Fix] `parse`: object input: convert a `comma`-split value past `arrayLimit` to an object, as string input does
- [Fix] `parse`: keep an index past `arrayLimit` as the key when a plain value comes first
- [Fix] `parse`: `comma`: flatten an oversized comma group appended to an existing value
- [Fix] `parse`/`utils`: `merge`: with `strictMerge`, a conflict that starts with the primitive also appends later conflicts
- [Fix] `parse`: object input: keep a Date, RegExp, or other built-in object as a value when it shares a key with a bracket key
- [Fix] `parse`: do not reuse a stale value after a decoder returns null for a key (#657)
- [Fix] `parse`: a `[]` key with no `=` always combines, regardless of `duplicates`
- [Fix] `parse`: preserve a falsy value colliding with an object (#651)
- [Fix] `parse`: count sparse elements after a scalar (#649)
- [Fix] `utils`: `encode`: write one numeric entity per code point in iso-8859-1 mode (#645)
- [Fix] `parse`: `interpretNumericEntities`: decode numbers above U+10FFFF as U+FFFD (#642)
- [Fix] `stringify`: `arrayFormat: comma`: encode each item, and keep the separator a literal comma (#338)
- [Fix] `utils`: `encode`: only return empty strings and arrays as-is
- [Perf] `utils`: `encode`: copy the leading run of unreserved characters as-is (#662)
- [Perf] `parse`, `utils`: `combine`: skip `concat` when there is nothing to spread (#189)
- [Perf] `utils`: walk the elements of sparse arrays, not their holes (#653)
- [Perf] `parse`: avoid quadratic copying when combining duplicate keys (#652)
- [Perf] `stringify`: skip the cycle lookup for a primitive value when there is no `filter` function (#650)
- [Perf] `parse`: store keys without structure directly, skipping `parseKeys` and `merge` (#552)
- [Perf] `stringify`: track cycles in one side channel instead of one per key
- [Perf] `utils.encode`: skip the array and `join` for strings under the chunk limit
- [Perf] `utils`: `merge`: build indexed arrays in linear time
- [Refactor] `parse`: move `topLevelDotsToBrackets` above `parseValues`
- [Dev Deps] update `eslint`
- [Dev Deps] update `tape`
- [Tests] `parse`: surrogate-pair numeric entities decode wherever they appear
- [Tests] `utils`: `encode`: pin unreserved-character output across formats (#662)
- [Tests] `parse`: values past `arrayLimit` keep the indices and objects they would have in an array
- [Tests] `stringify`: RFC1738 and WHATWG write a `%20` in unencoded text as `+`
- [Tests] `utils`: `encode`: every ASCII character in each format, and chunk boundaries after a reserved character
- [Tests] `parse`: a bracket group that opens before the first `=` ends the key at its `]=`
- [Tests] pin the intended behaviors that #647 asked about
- [Tests] `parse`: object input: a value merged into a cyclic value
- [Tests] `stringify`: `arrayFormat: comma` writes a Symbol entry
- [Tests] `stringify`: `commaRoundTrip: null` throws
- [Tests] pin the boundary and default cases that #647 proposed
- [Tests] `stringify`: `filter` array entries select nested keys and indices
- [Tests] `parse`: `duplicates` with keys whose escapes are decoded later
- [Tests] `utils`: `encode`: a cyclic array joins its cycle as empty
- [Tests] `stringify`: `arrayFormat: comma`: single-entry arrays
- [Tests] `parse`: object-input `comma` values and `arrayLimit`
- [Tests] `parse`: a plain value and an index past `arrayLimit`
- [Tests] `parse`: `comma` groups that already flatten past `arrayLimit`
- [Tests] `parse`/`utils`: `merge`: `strictMerge` conflicts in either order
- [Tests] `parse`: object input wraps a primitive that shares a key with a bracket key
- [Tests] `parse`/`stringify`: ignore a `strictNullHandling` or `skipNulls` that is not a boolean
- [Tests] `parse`: `+` decodes to a space in keys and values
- [Tests] `parse`: a decoder that returns null for a key without a value drops the parameter (#657)
- [Tests] `utils`/`parse`: `combine` with primitives, empty arrays, and unspreadable arrays (#189)
- [Tests] `parse`: object input whose arrays have non-index properties or `undefined` elements (#653)
- [Tests] `parse`: holes in a decoder's sparse arrays survive combining duplicates (#652)
- [Tests] `parse`: with `strictMerge: false`, an empty or `null` value does not add a key (#651)
- [Tests] `parse`: three values merged into an array after a scalar still exceed `arrayLimit` (#649)
- [Tests] Document explicit `allowDots` precedence for dot options (#646)
- [Tests] `utils`: `encode`: BMP characters outside latin1 and the surrogate range each become one numeric entity in iso-8859-1 (#645)
- [Tests] `parse`: surrogate-half numeric entities decode as code units, so iso-8859-1 `stringify` output round-trips (#642)
- [Tests] `parse`: pin top-level `__proto__` keys, `undefined` decoder results, and depth-0 object input
- [Tests] `stringify`/`parse`: brackets already in keys stay structural by default (#547)
- [Tests] `parse`: `duplicates` with mixed plain and bracket notation
- [Tests] `stringify`: a cycle that a filter cuts off does not throw
- [Tests] `parse`: literal `[]` inside a bracket group with object input (#494)
- [Tests] `parse`: `duplicates` does not affect distinct indices or comma-joined values (#329)
- [Tests] `parse`: add `strictMerge` coverage for strings mixed with dotted objects (#123)

## **6.17.1**
- [Fix] `parse`: `interpretNumericEntities`: decode code points above U+FFFF as surrogate pairs (#640)
- [Fix] `parse`: respect `plainObjects` for `[]` with `parseArrays: false` (#639)
- [Fix] `utils`: `merge`: count the elements of a sparse array against `arrayLimit`, not its holes
- [Fix] `parse`: guard bracket-wrapped prototype keys at depth 0 (#638)
- [Refactor] `parse`: extract wrapping-bracket stripping helper
- [readme] document that `depth: 0` and `depth: false` keep keys flat
- [Tests] `parse`: pin depth-0 bracket stripping and prototype keys kept by `allowPrototypes`/`plainObjects`

## **6.17.0**
- [New] `stringify`: add `WHATWG` format (#623)
- [Fix] `stringify`: do not sort the caller's `filter` array in place (#637)
- [Fix] `parse`: copy an own `__proto__` key as data (#636)
- [Fix] `parse`: decode percent-encoded dots case-insensitively (#635)
- [Fix] `stringify`: encode keys when `allowEmptyArrays` is set (#561)
- [Fix] `parse`: preserve comma arrays when interpreting numeric entities (#630)
- [Fix] `parse`: allow scalar fields with a zero array limit (#627)
- [Fix] `parse`: do not count an existing comma array toward `arrayLimit` when `duplicates` discards or replaces it
- [Fix] `utils`: `encode`: encode lone surrogates as U+FFFD instead of consuming the next code unit (#624)
- [eslint] fix indentation
- [readme] document the encoder's `format` argument
- [meta] add changelog acknowledgement
- [meta] fix changelog indents
- [Dev Deps] update `eslint`, `evalmd`, `npmignore`
- [Tests] `stringify`: pin `allowEmptyArrays` output for keys that need no encoding
- [Tests] `stringify`: pin `sort` order for nested keys selected by an array `filter`
- [Tests] `parse`: cover `interpretNumericEntities` across value shapes, keys, and the charset sentinel
- [Tests] `parse`: cover more input that builds no array at a zero or negative `arrayLimit`
- [Tests] `parse`: cover `comma` with a zero or negative `arrayLimit`, and combining a full comma array
- [Tests] `parse`: pin the behavior of a zero or negative `arrayLimit`
- [Tests] `utils`/`stringify`: pin `~`, `*`, and parens encoding in RFC3986 and RFC1738

## **6.16.2**
- [Fix] `stringify`: encode keys when `allowEmptyArrays` is set (#561)
- [meta] use double quotes for better OS support
- [Dev Deps] update `evalmd`, `npmignore`
- [Tests] `stringify`: pin `allowEmptyArrays` output for keys that need no encoding

## **6.16.1**
- [Fix] `parse`: do not mutate an object input
- [Fix] `stringify`: stop re-encoding structural separator dots when `encodeDotInKeys` is set (#564)
- [Fix] `stringify`: `arrayFormat: 'comma'`: pass the full encoder arguments with `encodeValuesOnly`
- [Fix] `utils`: encode `+` as `%2B` in iso-8859-1 mode so values round-trip (#565)
- [Fix] parse: only convert top-level dots to brackets when allowDots is on (#621)
- [Fix] `stringify`: ignore inherited array format names (#622)
- [Fix] `stringify`: `arrayFormat: 'comma'`: do not throw on elements with no callable `toString`
- [Fix] `utils`: `merge`: seed an overflow container's index from its own keys, not just the source
- [Fix] `utils`: `merge`: keep a `strictMerge` conflict container's index and `arrayLimit` correct
- [Fix] `parse`: only treat `[]` as array syntax when it ends the key
- [Perf] `decode`: skip decoders when there is no percent sign (#583)
- [Robustness] `utils`: `merge`: apply `arrayLimit` to the two-element array built for colliding values
- [Robustness] `parse`: bound the nesting added by repeated `strictMerge` conflicts (credit @Yeaseen)
- [Docs] document that `qs` and flat parsers disagree about parameter names
- [Docs] clarify that `throwOnLimitExceeded` limits each array, not the total number of values
- [Docs] clarify 6.14.1/6.15.2 parse bracket behavior change (#567, #568)
- [meta] fix changelog indents
- [actions] set least-privilege `cache-mode`
- [Tests] `utils`: `decode`: add missing cases
- [Tests] `parse`: characterize the `]=` split when an `=` precedes any bracket group (#620)
- [Tests] `parse`: `allowDots`: cover stray close brackets before a dot
- [Dev Deps] update `@ljharb/eslint-config`, `eslint`, `tape`

## **6.16.0**
- [New] `stringify`: add a `depth` option to bound recursion depth (default `Infinity`)
- [Fix] stringify: serialize Date values when a filter is provided
- [Fix] `parse`: enforce `arrayLimit` on comma groups under `[]=` when `throwOnLimitExceeded` is set
- [Fix] `parse`: flatten a collection appended to an overflowed array (#571)
- [Fix] `utils`: `isBuffer`: do not invoke a non-callable `constructor.isBuffer`
- [Fix] `stringify`: do not let `allowEmptyArrays` skip cycle detection (or drop own keys) on an empty array with own properties
- [Fix] `stringify`: encode dots in a top-level key with a primitive value when encodeDotInKeys is set (#562)
- [Docs] threat model: clarify `stringify` deep-nesting DoS is caller-bounded
- [Docs] clarify `arrayLimit` is a representation threshold, not an element-count cap
- [Tests] `parse`: remove a test that pinned `[]=` comma groups escaping `arrayLimit`
- [Tests] `stringify`: pin current `encodeDotInKeys` separator-dot behavior
- [Dev Deps] update `@ljharb/eslint-config`, `eslint`
- [Dev Deps] update `eslint`, `evalmd`

## **6.15.4**
- [Fix] `stringify`: encode keys when `allowEmptyArrays` is set (#561)
- [meta] use double quotes for better OS support
- [Dev Deps] update `@ljharb/eslint-config`, `evalmd`, `npmignore`, `tape`
- [Tests] `stringify`: pin `allowEmptyArrays` output for keys that need no encoding

## **6.15.3**
- [Fix] `parse`: enforce `throwOnLimitExceeded` for cumulative array growth via `combine`/`merge`
- [Fix] `utils`: respect encoding of surrogate pairs across chunks (#559)
- [Robustness] `parse`: throw the `arrayLimit` error before splitting oversized comma values
- [Robustness] `utils.merge` / `utils.assign`: avoid invoking `__proto__` setter when copying own properties
- [Robustness] `utils`: enforce `arrayLimit` consistently across `merge`'s array paths
- [Perf] `utils`: make `compact` O(n) via a side-channel visited-set instead of `Array.indexOf`
- [Deps] update `side-channel`
- [Dev Deps] update `eslint`, `mock-property`, `tape`
- [Tests] `parse`: characterize current lenient handling of unbalanced bracket keys (#558)

## **6.15.2**
- [Fix] `stringify`: skip null/undefined entries in `arrayFormat: 'comma'` + `encodeValuesOnly` instead of crashing in `encoder`
- [Fix] `stringify`: use configured `delimiter` after `charsetSentinel` (#555)
- [Fix] `stringify`: apply `formatter` to encoded key under `strictNullHandling` (#554)
- [Fix] `stringify`: skip null/undefined filter-array entries instead of crashing in `encoder` (#551)
- [Fix] `parse`: handle nested bracket groups and add regression tests (#530); changes output for some unbalanced bracket keys (see #558)
- [readme] fix grammar (#550)
- [Dev Deps] update `@ljharb/eslint-config`
- [Tests] add regression tests for keys containing percent-encoded bracket text

## **6.15.1**
- [Fix] `parse`: `parameterLimit: Infinity` with `throwOnLimitExceeded: true` silently drops all parameters
- [Deps] update `@ljharb/eslint-config`
- [Dev Deps] update `@ljharb/eslint-config`, `iconv-lite`
- [Tests] increase coverage

## **6.15.0**
- [New] `parse`: add `strictMerge` option to wrap object/primitive conflicts in an array (#425, #122)
- [Fix] `duplicates` option should not apply to bracket notation keys (#514)

## **6.14.3**
- [Fix] `stringify`: encode keys when `allowEmptyArrays` is set (#561)
- [meta] use double quotes for better OS support
- [Deps] update `side-channel`
- [Dev Deps] update `@ljharb/eslint-config`, `es-value-fixtures`, `eslint`, `evalmd`, `mock-property`, `npmignore`, `tape`
- [Tests] `stringify`: pin `allowEmptyArrays` output for keys that need no encoding

## **6.14.2**
- [Fix] `parse`: mark overflow objects for indexed notation exceeding `arrayLimit` (#546)
- [Fix] `arrayLimit` means max count, not max index, in `combine`/`merge`/`parseArrayValue`
- [Fix] `parse`: throw on `arrayLimit` exceeded with indexed notation when `throwOnLimitExceeded` is true (#529)
- [Fix] `parse`: enforce `arrayLimit` on `comma`-parsed values
- [Fix] `parse`: fix error message to reflect arrayLimit as max index; remove extraneous comments (#545)
- [Robustness] avoid `.push`, use `void`
- [readme] document that `addQueryPrefix` does not add `?` to empty output (#418)
- [readme] clarify `parseArrays` and `arrayLimit` documentation (#543)
- [readme] replace runkit CI badge with shields.io check-runs badge
- [meta] fix changelog typo (`arrayLength` → `arrayLimit`)
- [actions] fix rebase workflow permissions

## **6.14.1**
- [Fix] ensure `arrayLimit` applies to `[]` notation as well
- [Fix] `parse`: when a custom decoder returns `null` for a key, ignore that key
- [Refactor] `parse`: extract key segment splitting helper
- [meta] add threat model
- [actions] add workflow permissions
- [Tests] `stringify`: increase coverage
- [Dev Deps] update `eslint`, `@ljharb/eslint-config`, `npmignore`, `es-value-fixtures`, `for-each`, `object-inspect`

## **6.14.0**
- [New] `parse`: add `throwOnParameterLimitExceeded` option (#517)
- [Refactor] `parse`: use `utils.combine` more
- [patch] `parse`: add explicit `throwOnLimitExceeded` default
- [actions] use shared action; re-add finishers
- [meta] Fix changelog formatting bug
- [Deps] update `side-channel`
- [Dev Deps] update `es-value-fixtures`, `has-bigints`, `has-proto`, `has-symbols`
- [Tests] increase coverage

