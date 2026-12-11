---
"@tko/observable": patch
---

Fix `arrayChange` delivering a pending change to a subscriber added while that change was being delivered. A `foreach` inside an `if` on the same array (`if: items().length`) could render a new item twice when the `if` became true, if another `arrayChange` subscriber or `foreach` on the array was added after the `if`. When an `arrayChange` subscription is added while a change is pending (during a change notification, or before a rate-limited or deferred notification fires), the change is now delivered to the existing subscribers first, matching Knockout 3.5 ([knockout/knockout#2439](https://github.com/knockout/knockout/issues/2439)).
