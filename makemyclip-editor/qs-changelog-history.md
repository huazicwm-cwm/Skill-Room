# qs changelog — full history index (1.0.2–6.17.2)

Verbatim upstream `CHANGELOG.md` history for the `qs` copy bundled under `app/node_modules/qs/`, version **6.17.2**, in the detail files below. For ordinary questions use the condensed summary at `app/node_modules/qs/CHANGELOG.md` first; open a detail file only for an exact per-version entry, a backport patch release, or a dev-dependency, test, or CI note omitted from the condensed version. Entries run in descending version order within each file.

## Routing by change

- **6.17.0–6.17.2**: `WHATWG` stringify format added in 6.17.0; 6.17.1–6.17.2 are edge-case and performance fixes (numeric entities, `arrayLimit` overflow, object input, `duplicates`, `arrayFormat: comma`) with no new options in 6.17.2.
- **6.16.0–6.16.2**: `stringify` `depth` option (default `Infinity`); object input to `parse` is no longer mutated (6.16.1); `[]` is array syntax only when it ends the key.
- **6.15.0–6.15.4**: `parse` `strictMerge` added; `duplicates` no longer applies to bracket-notation keys; nested bracket groups changed output for some unbalanced bracket keys (6.15.2).
- **6.14.0–6.14.3**: `throwOnParameterLimitExceeded` added; `arrayLimit` enforced for `[]`, indexed, and comma-parsed values, as a max count rather than a max index.
- **6.13.0–6.13.4**: `strictDepth` added (6.13.0).
- **6.12.0–6.12.6**: `decodeDotInKeys`/`encodeDotKeys`, `duplicates`, and `allowEmptyArrays` added in 6.12.0; **`decodeDotInKeys` was disabled by default in 6.12.1**, so dot decoding is opt-in.
- **6.9.0–6.11.4**: `commaRoundTrip` (6.11.0); `stringify` throws on cycles and `parse` gained `allowSparse` (6.10.0); `parse` ignores `__proto__` keys (6.10.3); extra key/value argument to `decoder` (6.9.0).
- **6.4.0–6.8.5**: `depth: false` and fixed `depth: 0` keep keys flat, Symbols and BigInts stringify (6.8.0); `comma` `arrayFormat` (6.7.0); iso-8859-1, utf8 charset sentinel, and numeric entities (6.6.0); `ignoreQueryPrefix`/`addQueryPrefix` (6.5.0, no `?` added to empty output); `encodeValuesOnly` (6.4.0).
- **1.0.2–6.3.5**: RFC1738 and `serializeDate` (6.3.0); custom `encoder`/`decoder` (6.2.0); `allowDots` for `stringify` (6.1.0); `sort` (5.2.0), `skipNulls` and optional URI encoding (5.1.0), `allowDots` defaults to false (5.0.0); `plainObjects`/`allowPrototypes` made optional (4.0.0); `filter` and RFC3986 (3.0.0); `arrayFormat` (2.4.0), RegExp delimiter (2.1.0), configurable optional parameter/array limits (2.0.0).

## Reading the verbatim entries

Fixes were repeatedly backported to older minor lines, so the same fix appears under several versions — notably #561 (`allowEmptyArrays` key encoding), #428 (ignore `__proto__` keys), #424 (comma `encodeValuesOnly`), the "avoid `.push`" robustness change, and "fix regressions from robustness refactor" patch releases. Judge the bundled 6.17.2 behavior from the highest-version entry, not from an old backport line.

## Detail Files

- `~/workspace/custom-skills/makemyclip-editor/qs-changelog-history-6.14-6.17.md` — verbatim entries 6.17.2–6.14.0. Open with `muse.read` for exact wording on the current line, `WHATWG`, `strictMerge`, `stringify` `depth`, or `arrayLimit`/`throwOnLimitExceeded` changes.
- `~/workspace/custom-skills/makemyclip-editor/qs-changelog-history-6.9-6.13.md` — verbatim entries 6.13.4–6.9.0. Open with `muse.read` for `strictDepth`, `duplicates`, `allowEmptyArrays`, dot-key options, `commaRoundTrip`, cycle throwing, or `allowSparse`.
- `~/workspace/custom-skills/makemyclip-editor/qs-changelog-history-6.4-6.8.md` — verbatim entries 6.8.5–6.4.0. Open with `muse.read` for flat `depth: 0`/`false`, comma `arrayFormat`, charset sentinel and numeric entities, query-prefix options, or `encodeValuesOnly`.
- `~/workspace/custom-skills/makemyclip-editor/qs-changelog-history-1.0-6.3.md` — verbatim entries 6.3.5–1.0.2. Open with `muse.read` for RFC1738, custom encoder/decoder, pre-6.0 defaults, or any 1.x–5.x entry.
