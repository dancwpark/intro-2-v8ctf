# Past Examples

Let's look at any v8CTF submissions that are publically available to see what we can learn.


## Review 1
Fuzzing to Zero-Day: Pwning V8CTF with TurboFan Type Confusion, CVE-2025-2135
`https://www.zellic.io/blog/pwning-v8ctf/`
Author: Sakura

Our goal: set up testing infrastructure locally and walkthrough the writeup.

### V8 milestone version
The vulnerability was assigned `https://nvd.nist.gov/vuln/detail/cve-2025-2135`.
The report was here: `https://issues.chromium.org/issues/400052777`.

We can follow the reproduction case in the issue.
```
REPRODUCTION CASE
1. Download debug v8 from: gs://v8-asan/linux-debug/d8-linux-debug-v8-component-99019.zip
2. Run: `d8 --allow-natives-syntax poc.js`
```

We will study the vulnerability [here](./CVE-2025-2135/README.md)
