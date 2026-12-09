---
title: "Cheerio, _pyio!"
date: "2026-12-09T19:40:23Z"
tags: ["python", "python3.16", "pyio", "io", "stdlib"]
featureAlt:
  "Two photos of a drainpipe with cylinders of ice that have been pushed out in
  segments."
---

This likely won't affect you, but just merged in Python 3.16:
["gh-163124: Remove the `_pyio` module"](https://github.com/python/cpython/pull/163169).

- `_pyio` is the pure Python implementation of the
  [`io` module](https://docs.python.org/3/library/io.html).
- `_io` is the C implementation and is staying.

[PEP 399](https://peps.python.org/pep-0399/), "Pure Python/C Accelerator Module
Compatibility Requirements", says that standard library modules must be implemented in
Python. Faster C implementations are also allowed, but must be drop-in replacements and
must pass the same test suite as the Python one.

## Remove `_pyio`

[Cody Maloney](https://www.linkedin.com/in/codymaloney/), one of our
[newest core team members](https://devguide.python.org/core-team/team-log/), is doing a
lot of work to improve I/O in CPython. In his
[proposal](https://discuss.python.org/t/does-anyone-have-a-hard-dependency-on-pyio-proposing-pep-399-exception/110202)
to remove `_pyio`, he wrote:

> Unfortunately `_pyio` and `_io` have distinct algorithms and behavior around major
> cases. `_io` for instance has a unified `buffered` C object which is used by the
> various `Buffered*` classes while `_pyio` has distinct buffering logic implementations
> in `BufferedReader` and `BufferedWriter`.
>
> What I would like to do, at least in the short term, is to drop `_pyio` as it has no
> known users. That needs a PEP 399 exception: C `_io` would no longer have a
> pure-Python equivalent in `_pyio`. This is effectively codifying the current
> maintenance state: It sometimes gets changed with other `_io` changes but not always.
>
> With just one implementation it will be easier to land features such as free-threading
> safety as well as performance improvements. Security changes and long-standing bugs
> take fewer steps to fix.

Fortunately, exceptions to PEP 399 are allowed and one
[has been granted](https://github.com/python/steering-council/issues/372#issuecomment-7394633754)
here.

## Withdraw PEP 399?

In fact, [Jelle Zijlstra](https://www.quora.com/profile/Jelle-Zijlstra)
[wrote](https://discuss.python.org/t/does-anyone-have-a-hard-dependency-on-pyio-proposing-pep-399-exception/110202/5):

> I feel it may be time to revisit PEP 399 more broadly. It was written with good
> intentions, but the Python implementations it mandates haven’t seen much use, and its
> rule is already not consistently followed.
>
> This thread is an example of the first part: approximately nobody is using `_pyio`.
> Even PyPy uses its own implementation; the other alternative Python implementations
> that served as motivators for PEP 399 are no longer active.
>
> On the other side, we routinely add new standard library code with only a C
> implementation. For example, 3.15 added `math.integer` with only a C implementation.
> 3.14 added `concurrent.interpreters`, `compression.zstd` and `string.templatelib`.
> While all of those are in Python, they all also rely on significant amounts of custom
> C code. In fairness, the first two at least would be virtually impossible to implement
> in pure Python, but PEP 399 still requires an exemption. As far as I can tell, none of
> the PEPs adding these modules even discussed PEP 399.

So maybe we'll withdraw the PEP. Anyway, `_pyio` will be gone in
[Python 3.16.0 alpha 3](https://peps.python.org/pep-0826/), set for release on
[2026-12-15](https://hugovk.dev/next-release/).

## Please test

And you'll all remember to test out the alpha and make sure nothing breaks? As always,
let us know if you run into any big problems via the
[issue tracker](https://devguide.python.org/triage/issue-tracker/) or
[discuss.python.org](https://discuss.python.org/).

---

<small>Header photos: Icy drainpipes
(<a target="_blank" rel="noopener noreferrer" href="https://creativecommons.org/licenses/by-nc-sa/2.0/">CC
BY-NC-SA 2.0</a> [Hugo](https://www.flickr.com/photos/hugovk/4832511/)
[van](https://www.flickr.com/photos/hugovk/4832513/)
[Kemenade](https://www.flickr.com/photos/hugovk/tags/icydrainpipes)).</small>
