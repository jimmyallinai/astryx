---
'@astryxdesign/cli': patch
---

[fix] `astryx build` no longer keeps the app shell for a page its word weights choose just because the request names none of that template's own words: that check sent more whole pages to the empty shell than it saved from a wrong page.

@josephfarina
