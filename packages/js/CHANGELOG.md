# @common-fns/js

## 0.2.2

### Patch Changes

- [#61](https://github.com/ruben-omh/common-fns/pull/61) [`1231cdd`](https://github.com/ruben-omh/common-fns/commit/1231cdd7cd16995cdd484d7e94af0f895011132c) Thanks [@ruben-omh](https://github.com/ruben-omh)! - `range()` now rejects non-finite `start`, `end` or `step` as documented. Previously a `NaN` argument returned an empty array and an infinite argument threw an unclear "Invalid array length" error; both now throw a `RangeError` explaining that the arguments must be finite numbers.

## 0.2.1

### Patch Changes

- [`1d1bd45`](https://github.com/ruben-omh/common-fns/commit/1d1bd45cadfaa646e3caaefcb315d368d8358082) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Fix the single-unit-grapheme fast-path regex used by `getGraphemeLength`
  and `truncate`. Its second character range started at U+0020, which
  overlapped the printable-ASCII range and wrongly matched DEL and the C1
  control characters (U+007F–U+009F). The range now starts at U+00A0, so
  those control characters correctly fall through to `Intl.Segmenter`.
  Output is unchanged for all previously-handled text.

## 0.2.0

### Minor Changes

- [`cefcd4a`](https://github.com/ruben-omh/common-fns/commit/cefcd4a5a2ad9f3e1409ce4a8f27e307c0f82f52) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Add four functions.

  - `object/isKeyOf(obj, key)` - type guard that returns `true` when `key` is an OWN property key of `obj`, narrowing `key` to `keyof T`. Inherited keys do not match.
  - `object/getOwnValueOr(obj, key, fallback)` - returns `obj[key]` when `key` is an own key, otherwise `fallback`; safe for keys from untrusted input (e.g. `"toString"`, `"__proto__"` yield the fallback).
  - `date/isMonthInRange(year, monthIndex, bounds)` - `true` when any part of the given calendar month overlaps the `min`/`max` bounds, compared in local time.
  - `date/isYearInRange(year, bounds)` - `true` when any part of the given calendar year overlaps the `min`/`max` bounds, compared in local time.

  All four are exported from the root barrel and their domain subpaths (`@common-fns/js/object`, `@common-fns/js/date`).

### Patch Changes

- [`cefcd4a`](https://github.com/ruben-omh/common-fns/commit/cefcd4a5a2ad9f3e1409ce4a8f27e307c0f82f52) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Fix type resolution for subpath imports. Each `exports` subpath no longer carries a top-level `types` entry that shadowed the per-condition `import`/`require` type declarations, and a `typesVersions` map now points legacy (`node10`-style) module resolution at the correct `.d.ts` for every subpath (`./array`, `./date`, `./object`, ...). Consumers on both modern and classic `moduleResolution` now resolve the right types; no runtime or API change.

  Also renames the second parameter of `date/getDaysInMonth` from `month` to `monthIndex` in its public type declaration and docs, for clarity. Calls are positional and unchanged.

## 0.1.0

### Minor Changes

- [`a11a6e6`](https://github.com/ruben-omh/common-fns/commit/a11a6e6934e4a2cc2b8cc5719e587c9a7309e9e6) Thanks [@ruben-omh](https://github.com/ruben-omh)! - Initial release of @common-fns/js: a collection of small, focused, tree-shakeable utility functions for JavaScript and TypeScript across eight domains (array, date, map, number, object, set, string, and value), plus the BoundedMap class. Ships per-domain subpath exports with dual ESM/CJS output and matching type declarations.
