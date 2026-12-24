# object-inspect — changelog history

`object-inspect` renders string representations of objects in Node and the browser. The copy vendored under `app/node_modules/object-inspect/` in this skill is **v1.14.0 (2026-11-18)**, from [inspect-js/object-inspect](https://github.com/inspect-js/object-inspect); upstream follows Keep a Changelog and Semantic Versioning, and the package declares `engines.node >= 0.4` and `sideEffects: false` (the latter since v1.11.1).

This file is the behavior history, v0.0.0 (2013-07-26) through v1.14.0: what each release added or fixed, including the few releases with no behavior change. For current options, defaults, and rendering rules, read the condensed `app/node_modules/object-inspect/CHANGELOG.md` instead of reconstructing them from this timeline. Dev-dependency bumps, CI and test-matrix changes, badges, and other meta churn from the upstream changelog are omitted here; they remain in the upstream compare view linked from each version in the detail file below.

## v1.14.0 – v1.11.0: formatting options and global handling

- **v1.14.0 — 2026-11-18.** Added `breakLength` (single-line output; array entries measured by display width, like `util.inspect`), `maxCollectionLength`, and `multilineStrings` options. Fixed `toStringTag` guarding, reporting a null prototype only when the immediate prototype is `null`, quadratic time when inspecting collections, and the `maxStringLength` error message ("non-negative", since `0` is allowed).
- **v1.13.4 — 2025-02-04.** Avoid being fooled by a `Symbol.toStringTag`.
- **v1.13.3 — 2024-11-09.** `quoteStyle` escapes only the containing quotes.
- **v1.13.2 — 2024-06-21.** Do not throw when `global` is not defined.
- **v1.13.1 — 2023-10-19.** IE 8 case where `global !== window` despite them being prototypes of each other.
- **v1.13.0 — 2023-10-14.** Special handling for the global object.
- **v1.12.3 — 2023-01-12.** Collections without `forEach`, as in Firefox 24.
- **v1.12.2 — 2022-05-26.** A custom inspection symbol method runs through `util.inspect`; Error `cause` is ignored on Node v16.9/v16.10, where it is buggy.
- **v1.12.1 — 2022-05-21.** Callable regexes in older engines.
- **v1.12.0 — 2021-12-18.** Added the `numericSeparator` boolean option; an Error's `cause` is displayed; more prototype methods cached, including `RegExp.prototype.test`.
- **v1.11.1 — 2021-12-05.** `has-tostringtag` adopted so symbol shams behave correctly.
- **v1.11.0 — 2021-07-12.** `customInspect` gained a `symbol` option, mimicking modern `util.inspect`.

## v1.10.0 – v1.5.0: modern types and options

- **v1.10.3 — 2021-05-07.** Core-js Symbol shams handled.
- **v1.10.2 — 2021-04-17.** Robust check for a boxed Symbol.
- **v1.10.1 — 2021-04-17.** Robust check for a boxed bigint.
- **v1.10.0 — 2021-04-17.** `Symbol.toStringTag` respected on objects but not allowed to masquerade as builtins; `WeakRef` support.
- **v1.9.0 — 2020-11-30.** Enumerable own Symbols in plain-object output; enumerable properties on Function results, per Node's `assert`; hex escapes in strings uppercased to match Node `assert`; `Symbol.prototype.toString` cached.
- **v1.8.0 — 2020-06-18.** Added `indent`, `maxStringLength`, and `customInspect` (to disable custom inspect methods) options. A truncated deep array is noted as `[Array]`, not `[Object]`; a function's own `toString` cannot fool inspection; anonymous functions are indicated explicitly, matching Node.
- **v1.7.0 — 2019-11-10.** `WeakMap` and `WeakSet` support.
- **v1.6.0 — 2018-05-02.** `BigInt` and boxed BigInt support.
- **v1.5.0 — 2017-12-25.** Added the `quoteStyle` option.

## v1.4.1 – v1.1.0: wrappers, Map/Set, custom inspect

- **v1.4.1 — 2017-12-19.** `inspect(Object(-0))` is `Object(-0)`, not `Object(0)`.
- **v1.4.0 — 2017-10-24.** `util.inspect.custom` support, in Node only.
- **v1.3.0 — 2017-07-31.** Arrays with additional object keys; Map/Set workaround for the core-js bug before v2.5.0.
- **v1.2.2 — 2017-03-24.** `-0` differentiated from `0`; primitive types checked early; `typeof` used instead of comparing to a literal `undefined`; `Object.prototype.toString` cached.
- **v1.2.1 — 2016-04-09.** Boolean `false` object inspection fixed.
- **v1.2.0 — 2016-04-09.** String/Number/Boolean wrapper objects inspectable.
- **v1.1.0 — 2015-12-14.** ES6 Map/Set support.

## 1.0.2 – 0.0.0: origins

- **1.0.2 — 2015-08-07.** `Object.prototype.hasOwnProperty` cached in case it is deleted later.
- **1.0.1 — 2015-07-19.** Symbol primitives and objects work, including on Node 0.11 and 0.12.
- **1.0.0 — 2014-08-05.** Recorded entries are test coverage: errors, depth, HTML elements, function names, and a custom inspect function.
- **0.4.0 — 2014-03-21.** Lowbyte interpolation tests only; no behavior entry recorded.
- **0.3.1 — 2014-03-04.** Key sorting added. Historical only: the vendored v1.14.0 `index.js` contains no sorting, so do not cite this as current behavior.
- **0.3.0 — 2014-03-04.** Empty containers print as `[]`/`{}`, not `[ ]`/`{ }`.
- **0.2.0 — 2014-03-04.** Array holes and null handling fixed; `.inspect()` checked, fixing the Buffer use-case.
- **0.1.3 — 2013-07-26.** Special `isElement()` check; old IE lacks `indexOf`.
- **0.1.1 — 2013-07-26.** IE<9 fixes: no `hasOwnProperty`, no `f.name` on functions.
- **0.1.0 — 2013-07-26.** `[Function]` for functions.
- **0.0.0 — 2013-07-26.** Initial release, with circular-reference and string representations.

## Recurring robustness theme

Across releases the same defensive pattern repeats, and it explains much of the vendored code's shape: prototype methods are cached before user code can delete or replace them (`hasOwnProperty` in 1.0.2, `Object.prototype.toString` in v1.2.2, `Symbol.prototype.toString` in v1.9.0, `RegExp.prototype.test` and more in v1.12.0), and forged or shimmed identities are distrusted (`Symbol.toStringTag` masquerade in v1.10.0, core-js Symbol shams in v1.10.3/v1.11.1, forged tag in v1.13.4/v1.14.0, a function's own `toString` in v1.8.0). When debugging odd output from the vendored copy, check these guards before assuming the inspected object is at fault.

## Detail Files

- `~/workspace/custom-skills/makemyclip-editor/object-inspect-commit-index.md` — exact commit (short hash, linked) and issue lookup for every behavior, robustness, and performance entry above, grouped by version with upstream compare links. Open it with `muse.read` only when a specific commit hash, issue number, or upstream compare view is needed; this file is enough for what changed and when.
- `~/workspace/custom-skills/makemyclip-editor/app/node_modules/object-inspect/CHANGELOG.md` — condensed current-state summary: options and defaults, what v1.14.0 renders, and robustness guarantees. Open it with `muse.read` for current behavior rather than this history.
