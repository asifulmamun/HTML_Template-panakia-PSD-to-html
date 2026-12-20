# T-004 Update vendored libraries
**Goal:** Remove known vulnerabilities.
**Context:** jQuery 3.2.1 (CVE-2019-11358, CVE-2020-11022/11023); Bootstrap 3.3.7 (CVE-2018-14040/14041/14042, CVE-2019-8331) and EOL; no CSP.
**Steps:** Minimum: jQuery 3.7.x and Bootstrap 3.4.1 (patched, drop-in). Longer term: migrate to Bootstrap 5 (layout rewrite; separate decision). Add CSP at the host.
**Acceptance criteria:** No known-vulnerable versions; navbar collapse, scrollspy and affix still work.
**Related files:** `js/jquery.min.js`, `js/bootstrap.min.js`, `css/bootstrap.min.css`
