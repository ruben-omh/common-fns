---
"@common-fns/js": patch
---

`range()` now rejects non-finite `start`, `end` or `step` as documented. Previously a `NaN` argument returned an empty array and an infinite argument threw an unclear "Invalid array length" error; both now throw a `RangeError` explaining that the arguments must be finite numbers.
