# Python Study & Reference Notes

Incremental practice notes covering `CH-1-Intro` through `CH-9-OOPS-2` and mini-projects `01`–`10`.

## Python-Mini-Project(01) Pythonic idioms review

- **Date:** 2026-08-18
- **Topic:** `python-mini-project(01)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(01)` (CLI input validation and clean prompts).

## Streaming data with yield generators

- **Date:** 2026-08-19
- **Topic:** `generators`
- **Note:** Yield items lazily so large file scans stay O(1) memory instead of materializing full intermediate lists.

## CH-3-Tuples-Lists edge-case checklist

- **Date:** 2026-08-19
- **Topic:** `ch-3-tuples-lists-edges`
- **Note:** Listed boundary inputs to verify for `CH-3-Tuples-Lists`: empty input, duplicates, invalid types, and exception paths.

## CH-6-Functions edge-case checklist

- **Date:** 2026-08-19
- **Topic:** `ch-6-functions-edges`
- **Note:** Listed boundary inputs to verify for `CH-6-Functions`: empty input, duplicates, invalid types, and exception paths.

## Short-circuit checks with any and all

- **Date:** 2026-08-19
- **Topic:** `any-all`
- **Note:** Pass generator expressions like `any(p(x) for x in xs)` so evaluation stops on the first matching item.

## Distinguishing is from ==

- **Date:** 2026-09-10
- **Topic:** `identity-vs-eq`
- **Note:** Reserve `is`/`is not` for singletons (`None`, sentinels) and use `==` for value equality checks.

## CH-9-OOPS-2 edge-case checklist

- **Date:** 2026-09-10
- **Topic:** `ch-9-oops-2-edges`
- **Note:** Listed boundary inputs to verify for `CH-9-OOPS-2`: empty input, duplicates, invalid types, and exception paths.

## Shallow vs deep copying cost

- **Date:** 2026-09-11
- **Topic:** `copy-deepcopy`
- **Note:** Only call `copy.deepcopy` when nested mutable containers must be fully isolated; prefer explicit immutable rebuilds.

## CH-1-Intro Pythonic idioms review

- **Date:** 2026-09-11
- **Topic:** `ch-1-intro-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-1-Intro` (expressions, print formatting, and REPL checks).

## Custom sorting with key and Timsort

- **Date:** 2026-09-20
- **Topic:** `sort-key`
- **Note:** Python's Timsort is stable—sort by secondary key first, then primary key, or return tuples from `key=`.

## Insertion-ordered dictionaries

- **Date:** 2026-09-20
- **Topic:** `insertion-order`
- **Note:** Standard `dict` preserves insertion order since Python 3.7; use `collections.OrderedDict` only for `move_to_end`.

## Python-Mini-Project(08) Pythonic idioms review

- **Date:** 2026-09-25
- **Topic:** `python-mini-project(08)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(08)` (handling missing files gracefully).

## Python-Mini-Project(04) walkthrough: splitting helpers for readability

- **Date:** 2026-09-27
- **Topic:** `python-mini-project(04)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(04)` covering splitting helpers for readability.

## Python-Mini-Project(02) walkthrough: edge-case handling on invalid entries

- **Date:** 2026-09-27
- **Topic:** `python-mini-project(02)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(02)` covering edge-case handling on invalid entries.

## Keeping __eq__ and __hash__ consistent

- **Date:** 2026-09-27
- **Topic:** `equality-hash`
- **Note:** Objects comparing equal must produce equal hashes; avoid hashing mutable fields used in sets or dict keys.

## Binary search with bisect module

- **Date:** 2026-09-30
- **Topic:** `bisect-search`
- **Note:** Use `bisect_left`/`bisect_right` on sorted lists for clean boundary lookups and insertion indices.

## Late binding inside closures

- **Date:** 2026-09-30
- **Topic:** `closures`
- **Note:** Loop lambdas capture the variable cell; bind `lambda x, i=i: ...` or use `functools.partial` to snapshot values.

## Python-Mini-Project(07) time and space notes

- **Date:** 2026-10-02
- **Topic:** `python-mini-project(07)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(07)`.

## Strict JSON serialization options

- **Date:** 2026-10-03
- **Topic:** `json-strict`
- **Note:** Use `json.dumps(obj, indent=2, sort_keys=True, ensure_ascii=False)` for readable, deterministic UTF-8 dumps.

## CH-6-Functions time and space notes

- **Date:** 2026-10-05
- **Topic:** `ch-6-functions-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-6-Functions`.

## Python-Mini-Project(01) edge-case checklist

- **Date:** 2026-10-06
- **Topic:** `python-mini-project(01)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(01)`: empty input, duplicates, invalid types, and exception paths.

## CH-4-Dicts-Sets Pythonic idioms review

- **Date:** 2026-10-07
- **Topic:** `ch-4-dicts-sets-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-4-Dicts-Sets` (hashing semantics and frequency maps).

## Star unpacking in assignments and calls

- **Date:** 2026-10-08
- **Topic:** `unpacking`
- **Note:** Split sequences cleanly with `head, *middle, tail = seq` and forward options using `**kwargs`.

## Python-Mini-Project(09) Pythonic idioms review

- **Date:** 2026-10-08
- **Topic:** `python-mini-project(09)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(09)` (improving output formatting clarity).

## O(1) membership checks with sets

- **Date:** 2026-10-13
- **Topic:** `set-lookup`
- **Note:** Convert reference collections to `set`/`frozenset` before running repeated `in` checks inside hot loops.

## Preserving metadata with functools.wraps

- **Date:** 2026-10-13
- **Topic:** `decorators`
- **Note:** Always decorate wrapper functions with `@functools.wraps(fn)` so `__name__` and docstrings stay intact.

## Python-Mini-Project(03) time and space notes

- **Date:** 2026-10-13
- **Topic:** `python-mini-project(03)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(03)`.

## CH-3-Tuples-Lists Pythonic idioms review

- **Date:** 2026-10-15
- **Topic:** `ch-3-tuples-lists-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-3-Tuples-Lists` (mutability rules and unpacking idioms).

## Keyword-only API boundaries

- **Date:** 2026-10-17
- **Topic:** `kw-only`
- **Note:** Place `*` before boolean/config parameters so callers write `run(data, strict=True)` unambiguously.

## CH-8-File-IO edge-case checklist

- **Date:** 2026-10-24
- **Topic:** `ch-8-file-io-edges`
- **Note:** Listed boundary inputs to verify for `CH-8-File-IO`: empty input, duplicates, invalid types, and exception paths.

## Writing informative __repr__ methods

- **Date:** 2026-10-24
- **Topic:** `dunder-repr`
- **Note:** Return unambiguous representations from `__repr__` for debugging and human-readable summaries from `__str__`.

## Python-Mini-Project(03) Pythonic idioms review

- **Date:** 2026-10-24
- **Topic:** `python-mini-project(03)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(03)` (data serialization and round-trip checks).

## Frequency analysis with Counter

- **Date:** 2026-10-25
- **Topic:** `counter-freq`
- **Note:** Use `collections.Counter(items).most_common(k)` for clean histogram counting and top-k queries.

## CH-9-OOPS-1 edge-case checklist

- **Date:** 2026-10-26
- **Topic:** `ch-9-oops-1-edges`
- **Note:** Listed boundary inputs to verify for `CH-9-OOPS-1`: empty input, duplicates, invalid types, and exception paths.

## Python-Mini-Project(04) Pythonic idioms review

- **Date:** 2026-10-27
- **Topic:** `python-mini-project(04)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(04)` (splitting helpers for readability).

## CH-3-Tuples-Lists walkthrough: mutability rules and unpacking idioms

- **Date:** 2026-10-27
- **Topic:** `ch-3-tuples-lists-walkthrough`
- **Note:** Documented revision notes for `CH-3-Tuples-Lists` covering mutability rules and unpacking idioms.

## Python-Mini-Project(01) time and space notes

- **Date:** 2026-10-28
- **Topic:** `python-mini-project(01)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(01)`.

## CH-9-OOPS-2 Pythonic idioms review

- **Date:** 2026-10-28
- **Topic:** `ch-9-oops-2-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-9-OOPS-2` (inheritance, super(), and properties).

## Python-Mini-Project(02) edge-case checklist

- **Date:** 2026-10-28
- **Topic:** `python-mini-project(02)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(02)`: empty input, duplicates, invalid types, and exception paths.

## Python-Mini-Project(05) time and space notes

- **Date:** 2026-10-28
- **Topic:** `python-mini-project(05)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(05)`.

## CH-2-Strings edge-case checklist

- **Date:** 2026-10-28
- **Topic:** `ch-2-strings-edges`
- **Note:** Listed boundary inputs to verify for `CH-2-Strings`: empty input, duplicates, invalid types, and exception paths.

## CH-5-Loops Pythonic idioms review

- **Date:** 2026-11-03
- **Topic:** `ch-5-loops-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-5-Loops` (iteration patterns and early exits).

## Python-Mini-Project(05) walkthrough: deterministic error reporting

- **Date:** 2026-11-04
- **Topic:** `python-mini-project(05)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(05)` covering deterministic error reporting.

## Python-Mini-Project(06) time and space notes

- **Date:** 2026-11-04
- **Topic:** `python-mini-project(06)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(06)`.

## Building strings with join

- **Date:** 2026-11-04
- **Topic:** `join-perf`
- **Note:** Accumulate chunks in a list and finish with `"".join(parts)` rather than repeated `+=` concatenation inside loops.

## Undo state cleanly in backtracking

- **Date:** 2026-11-05
- **Topic:** `backtracking`
- **Note:** Pair append/pop mutations around recursive calls or pass immutable tuples to isolate sibling branches.

## CH-9-OOPS-1 walkthrough: classes, instance state, and __repr__

- **Date:** 2026-11-05
- **Topic:** `ch-9-oops-1-walkthrough`
- **Note:** Documented revision notes for `CH-9-OOPS-1` covering classes, instance state, and __repr__.

## CH-9-OOPS-1 time and space notes

- **Date:** 2026-11-05
- **Topic:** `ch-9-oops-1-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-9-OOPS-1`.

## Python-Mini-Project(08) walkthrough: handling missing files gracefully

- **Date:** 2026-11-05
- **Topic:** `python-mini-project(08)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(08)` covering handling missing files gracefully.

## Deterministic cleanup with with-blocks

- **Date:** 2026-11-08
- **Topic:** `context-mgr`
- **Note:** Wrap files, locks, and HTTP clients in `with` statements so descriptors close even when exceptions occur.

## Python-Mini-Project(10) walkthrough: summary notes and complexity review

- **Date:** 2026-11-08
- **Topic:** `python-mini-project(10)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(10)` covering summary notes and complexity review.

## Python-Mini-Project(06) edge-case checklist

- **Date:** 2026-11-08
- **Topic:** `python-mini-project(06)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(06)`: empty input, duplicates, invalid types, and exception paths.

## CH-7-Recursion walkthrough: base cases and memoization tradeoffs

- **Date:** 2026-11-08
- **Topic:** `ch-7-recursion-walkthrough`
- **Note:** Documented revision notes for `CH-7-Recursion` covering base cases and memoization tradeoffs.

## CH-8-File-IO time and space notes

- **Date:** 2026-11-09
- **Topic:** `ch-8-file-io-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-8-File-IO`.

## Controlled parsing with maxsplit

- **Date:** 2026-11-09
- **Topic:** `split-maxsplit`
- **Note:** Pass `maxsplit=1` to `str.split()` or use `str.partition()` when separating key-value headers safely.

## CH-4-Dicts-Sets edge-case checklist

- **Date:** 2026-11-12
- **Topic:** `ch-4-dicts-sets-edges`
- **Note:** Listed boundary inputs to verify for `CH-4-Dicts-Sets`: empty input, duplicates, invalid types, and exception paths.

## Lightweight static typing annotations

- **Date:** 2026-11-12
- **Topic:** `type-hints`
- **Note:** Annotate public functions with `list[str]`, `dict[str, int]`, and `X | None` for clearer IDE and reviewer checks.

## CH-9-OOPS-2 walkthrough: inheritance, super(), and properties

- **Date:** 2026-11-12
- **Topic:** `ch-9-oops-2-walkthrough`
- **Note:** Documented revision notes for `CH-9-OOPS-2` covering inheritance, super(), and properties.

## CH-8-File-IO walkthrough: UTF-8 encoding, pathlib, and context managers

- **Date:** 2026-11-14
- **Topic:** `ch-8-file-io-walkthrough`
- **Note:** Documented revision notes for `CH-8-File-IO` covering UTF-8 encoding, pathlib, and context managers.

## CH-2-Strings walkthrough: normalization, slicing, and parsing tasks

- **Date:** 2026-11-15
- **Topic:** `ch-2-strings-walkthrough`
- **Note:** Documented revision notes for `CH-2-Strings` covering normalization, slicing, and parsing tasks.

## Python-Mini-Project(03) walkthrough: data serialization and round-trip checks

- **Date:** 2026-11-15
- **Topic:** `python-mini-project(03)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(03)` covering data serialization and round-trip checks.

## Favoring composition over deep inheritance

- **Date:** 2026-11-15
- **Topic:** `composition`
- **Note:** Inject collaborator objects into constructors so behaviors stay testable and decoupled.

## Parametrized edge-case tests

- **Date:** 2026-11-16
- **Topic:** `pytest-params`
- **Note:** Test empty inputs, singletons, Unicode strings, and negative numbers cleanly with `@pytest.mark.parametrize`.

## CH-8-File-IO Pythonic idioms review

- **Date:** 2026-11-16
- **Topic:** `ch-8-file-io-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-8-File-IO` (UTF-8 encoding, pathlib, and context managers).

## Eliminating boilerplate with dataclass

- **Date:** 2026-11-16
- **Topic:** `dataclasses`
- **Note:** Use `@dataclass(frozen=True, slots=True)` for immutable value objects with automatic `__eq__` and `__repr__`.

## Catching specific exceptions only

- **Date:** 2026-11-17
- **Topic:** `exception-scope`
- **Note:** Avoid bare `except:`; catch concrete classes (`ValueError`, `KeyError`, `OSError`) and chain context with `raise ... from err`.

## CH-4-Dicts-Sets time and space notes

- **Date:** 2026-11-17
- **Topic:** `ch-4-dicts-sets-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-4-Dicts-Sets`.

## CH-4-Dicts-Sets walkthrough: hashing semantics and frequency maps

- **Date:** 2026-11-18
- **Topic:** `ch-4-dicts-sets-walkthrough`
- **Note:** Documented revision notes for `CH-4-Dicts-Sets` covering hashing semantics and frequency maps.

## Python-Mini-Project(07) edge-case checklist

- **Date:** 2026-11-18
- **Topic:** `python-mini-project(07)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(07)`: empty input, duplicates, invalid types, and exception paths.

## Python-Mini-Project(04) edge-case checklist

- **Date:** 2026-11-18
- **Topic:** `python-mini-project(04)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(04)`: empty input, duplicates, invalid types, and exception paths.

## Slicing without IndexError

- **Date:** 2026-11-18
- **Topic:** `slice-bounds`
- **Note:** Python slices clamp cleanly at sequence ends; `[::-1]` reverses and `s[::2]` steps cleanly without manual bounds.

## CH-9-OOPS-2 time and space notes

- **Date:** 2026-11-18
- **Topic:** `ch-9-oops-2-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-9-OOPS-2`.

## Python call-stack limits

- **Date:** 2026-11-19
- **Topic:** `recursion-limit`
- **Note:** CPython defaults near 1000 frames; convert deep graph/tree DFS loops to explicit list stacks when inputs scale.

## Assignment expressions in loops

- **Date:** 2026-11-20
- **Topic:** `walrus`
- **Note:** Use `while chunk := f.read(8192):` for clean streaming reads without repeating priming statements.

## Formatted string literals and specs

- **Date:** 2026-11-21
- **Topic:** `fstrings`
- **Note:** Use f-strings with debug syntax `f"{x=}"` and precision specifiers like `f"{val:,.2f}"` for crisp logging.

## CH-9-OOPS-1 Pythonic idioms review

- **Date:** 2026-11-21
- **Topic:** `ch-9-oops-1-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-9-OOPS-1` (classes, instance state, and __repr__).

## CH-2-Strings time and space notes

- **Date:** 2026-11-24
- **Topic:** `ch-2-strings-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-2-Strings`.

## Python-Mini-Project(08) edge-case checklist

- **Date:** 2026-11-25
- **Topic:** `python-mini-project(08)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(08)`: empty input, duplicates, invalid types, and exception paths.

## CH-5-Loops walkthrough: iteration patterns and early exits

- **Date:** 2026-11-25
- **Topic:** `ch-5-loops-walkthrough`
- **Note:** Documented revision notes for `CH-5-Loops` covering iteration patterns and early exits.

## Python-Mini-Project(02) time and space notes

- **Date:** 2026-11-25
- **Topic:** `python-mini-project(02)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(02)`.

## Python truthiness conventions

- **Date:** 2026-11-25
- **Topic:** `truthiness`
- **Note:** Empty containers (`[]`, `{}`, `set()`, `""`), `0`, and `None` evaluate falsy; check `is None` explicitly when `0` is valid.

## CH-7-Recursion time and space notes

- **Date:** 2026-11-25
- **Topic:** `ch-7-recursion-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-7-Recursion`.

## Computed attributes with @property

- **Date:** 2026-11-30
- **Topic:** `properties`
- **Note:** Expose validated read/write state via `@property` without forcing callers to switch to getter/setter method calls.

## Python-Mini-Project(03) edge-case checklist

- **Date:** 2026-11-30
- **Topic:** `python-mini-project(03)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(03)`: empty input, duplicates, invalid types, and exception paths.

## Python-Mini-Project(02) Pythonic idioms review

- **Date:** 2026-11-30
- **Topic:** `python-mini-project(02)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(02)` (edge-case handling on invalid entries).

## Safe lookups with get and setdefault

- **Date:** 2026-12-01
- **Topic:** `dict-get`
- **Note:** Prefer `d.get(k, default)` for reads and `collections.defaultdict` for grouping instead of manual key checks.

## CH-3-Tuples-Lists time and space notes

- **Date:** 2026-12-01
- **Topic:** `ch-3-tuples-lists-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-3-Tuples-Lists`.

## Readable list comprehensions

- **Date:** 2026-12-01
- **Topic:** `list-comp`
- **Note:** Keep comprehensions to one clear transform and optional filter; drop to explicit `for` loops when logic branches deeply.

## Shallow list copies and aliasing

- **Date:** 2026-12-01
- **Topic:** `aliasing`
- **Note:** Avoid `[[0]*n]*m` for 2D grids because rows alias the same list; write `[[0]*n for _ in range(m)]`.

## CH-6-Functions Pythonic idioms review

- **Date:** 2026-12-02
- **Topic:** `ch-6-functions-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-6-Functions` (pure helpers, defaults, and scope).

## CH-6-Functions walkthrough: pure helpers, defaults, and scope

- **Date:** 2026-12-02
- **Topic:** `ch-6-functions-walkthrough`
- **Note:** Documented revision notes for `CH-6-Functions` covering pure helpers, defaults, and scope.

## Python-Mini-Project(08) time and space notes

- **Date:** 2026-12-03
- **Topic:** `python-mini-project(08)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(08)`.

## strip vs removeprefix/removesuffix

- **Date:** 2026-12-03
- **Topic:** `strip-chars`
- **Note:** Use `removeprefix`/`removesuffix` (Python 3.9+) instead of `lstrip`/`rstrip`, which strip character sets rather than substrings.

## Python-Mini-Project(04) time and space notes

- **Date:** 2026-12-04
- **Topic:** `python-mini-project(04)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(04)`.

## Understanding for-else search loops

- **Date:** 2026-12-04
- **Topic:** `for-else`
- **Note:** The `else` block runs only if the loop completes without `break`—handy for clean search-and-fallback logic.

## Python-Mini-Project(09) time and space notes

- **Date:** 2026-12-05
- **Topic:** `python-mini-project(09)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(09)`.

## Python-Mini-Project(01) walkthrough: CLI input validation and clean prompts

- **Date:** 2026-12-05
- **Topic:** `python-mini-project(01)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(01)` covering CLI input validation and clean prompts.

## Iterating with enumerate and zip

- **Date:** 2026-12-06
- **Topic:** `enumerate-zip`
- **Note:** Use `enumerate(items, start=1)` and `zip(a, b, strict=True)` instead of manual index counters.

## Python-Mini-Project(09) walkthrough: improving output formatting clarity

- **Date:** 2026-12-06
- **Topic:** `python-mini-project(09)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(09)` covering improving output formatting clarity.

## Memoizing pure functions with cache

- **Date:** 2026-12-06
- **Topic:** `lru-cache`
- **Note:** Use `@functools.lru_cache(maxsize=None)` for overlapping recursive subproblems over hashable arguments.

## Python-Mini-Project(05) Pythonic idioms review

- **Date:** 2026-12-07
- **Topic:** `python-mini-project(05)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(05)` (deterministic error reporting).

## CH-7-Recursion Pythonic idioms review

- **Date:** 2026-12-08
- **Topic:** `ch-7-recursion-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-7-Recursion` (base cases and memoization tradeoffs).

## Python-Mini-Project(10) edge-case checklist

- **Date:** 2026-12-08
- **Topic:** `python-mini-project(10)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(10)`: empty input, duplicates, invalid types, and exception paths.

## Python-Mini-Project(06) Pythonic idioms review

- **Date:** 2026-12-09
- **Topic:** `python-mini-project(06)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(06)` (testing boundary inputs cleanly).

## Keeping try blocks narrow

- **Date:** 2026-12-12
- **Topic:** `try-else`
- **Note:** Move post-success logic into the `else:` block so unrelated bugs aren't swallowed by the `except:` handler.

## CH-5-Loops edge-case checklist

- **Date:** 2026-12-12
- **Topic:** `ch-5-loops-edges`
- **Note:** Listed boundary inputs to verify for `CH-5-Loops`: empty input, duplicates, invalid types, and exception paths.

## Python-Mini-Project(10) Pythonic idioms review

- **Date:** 2026-12-12
- **Topic:** `python-mini-project(10)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(10)` (summary notes and complexity review).

## Modern filesystem paths with pathlib

- **Date:** 2026-12-12
- **Topic:** `pathlib`
- **Note:** Prefer `Path(__file__).resolve().parent / 'data'` over string concatenation and `os.path.join`.

## CH-2-Strings Pythonic idioms review

- **Date:** 2026-12-16
- **Topic:** `ch-2-strings-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `CH-2-Strings` (normalization, slicing, and parsing tasks).

## Python-Mini-Project(07) Pythonic idioms review

- **Date:** 2026-12-16
- **Topic:** `python-mini-project(07)-idioms`
- **Note:** Captured cleaner stdlib alternatives and readability refinements applicable to `Python-Mini-Project(07)` (avoiding duplicated lookup logic).

## Structural typing with Protocol

- **Date:** 2026-12-16
- **Topic:** `abc-protocol`
- **Note:** Define `typing.Protocol` interfaces when duck-typed collaborators shouldn't share a base class.

## Priority queues with heapq

- **Date:** 2026-12-17
- **Topic:** `heapq-topk`
- **Note:** Use `heapq.heappush`/`heappop` or `heapq.nlargest` for streaming top-k selection in O(n log k).

## Safe CSV handling in Python

- **Date:** 2026-12-17
- **Topic:** `csv-newline`
- **Note:** Always open CSV files with `encoding='utf-8', newline=''` so `csv.reader`/`csv.DictWriter` handle line endings cleanly.

## Python-Mini-Project(05) edge-case checklist

- **Date:** 2026-12-17
- **Topic:** `python-mini-project(05)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(05)`: empty input, duplicates, invalid types, and exception paths.

## Avoiding mutable default arguments

- **Date:** 2026-12-18
- **Topic:** `mutable-default`
- **Note:** Default parameters bind once at definition time; accept `items=None` and initialize `[]` inside the function.

## Python-Mini-Project(09) edge-case checklist

- **Date:** 2026-12-19
- **Topic:** `python-mini-project(09)-edges`
- **Note:** Listed boundary inputs to verify for `Python-Mini-Project(09)`: empty input, duplicates, invalid types, and exception paths.

## Python-Mini-Project(10) time and space notes

- **Date:** 2026-12-22
- **Topic:** `python-mini-project(10)-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `Python-Mini-Project(10)`.

## CH-1-Intro walkthrough: expressions, print formatting, and REPL checks

- **Date:** 2026-12-22
- **Topic:** `ch-1-intro-walkthrough`
- **Note:** Documented revision notes for `CH-1-Intro` covering expressions, print formatting, and REPL checks.

## O(1) queue pops with collections.deque

- **Date:** 2026-12-22
- **Topic:** `deque-bfs`
- **Note:** Use `deque.popleft()` in BFS traversals because `list.pop(0)` shifts every remaining element in O(n).

## Pipelines with itertools helpers

- **Date:** 2026-12-23
- **Topic:** `itertools`
- **Note:** Use `islice`, `chain`, `groupby`, and `pairwise` for fast lazy iteration without extra allocations.

## Structured CLIs with argparse

- **Date:** 2026-12-23
- **Topic:** `argparse-cli`
- **Note:** Parse flags with `argparse.ArgumentParser`, validate file paths early, and return non-zero exit codes on errors.

## Merging dicts with union operator

- **Date:** 2026-12-23
- **Topic:** `dict-merge`
- **Note:** Combine configuration mappings non-destructively via `merged = defaults | overrides` (Python 3.9+).

## CH-5-Loops time and space notes

- **Date:** 2026-12-23
- **Topic:** `ch-5-loops-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-5-Loops`.

## CH-1-Intro time and space notes

- **Date:** 2026-12-24
- **Topic:** `ch-1-intro-complexity`
- **Note:** Reviewed list/dict/set operation costs and memory footprint across `CH-1-Intro`.

## Python-Mini-Project(07) walkthrough: avoiding duplicated lookup logic

- **Date:** 2026-12-26
- **Topic:** `python-mini-project(07)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(07)` covering avoiding duplicated lookup logic.

## CH-1-Intro edge-case checklist

- **Date:** 2026-12-26
- **Topic:** `ch-1-intro-edges`
- **Note:** Listed boundary inputs to verify for `CH-1-Intro`: empty input, duplicates, invalid types, and exception paths.

## Python-Mini-Project(06) walkthrough: testing boundary inputs cleanly

- **Date:** 2026-12-26
- **Topic:** `python-mini-project(06)-walkthrough`
- **Note:** Documented revision notes for `Python-Mini-Project(06)` covering testing boundary inputs cleanly.

## CH-7-Recursion edge-case checklist

- **Date:** 2026-12-29
- **Topic:** `ch-7-recursion-edges`
- **Note:** Listed boundary inputs to verify for `CH-7-Recursion`: empty input, duplicates, invalid types, and exception paths.

### Pathlib traversal & safe writes (concise reference)

- **Date:** 2026-08-19
- **Area:** `io/pathlib`
- **Focus:** Applied concise reference review covering pathlib traversal & safe writes.

### Set algebra & O(1) lookups (traceback reading notes)

- **Date:** 2026-08-19
- **Area:** `core/sets`
- **Focus:** Applied traceback reading notes review covering set algebra & o(1) lookups.

### Set algebra & O(1) lookups (Pythonic idiom notes)

- **Date:** 2026-08-19
- **Area:** `core/sets`
- **Focus:** Applied Pythonic idiom notes review covering set algebra & o(1) lookups.

### Specific exception handling & chaining (edge-case matrix)

- **Date:** 2026-08-19
- **Area:** `io/errors`
- **Focus:** Applied edge-case matrix review covering specific exception handling & chaining.

### List comprehension & aliasing (decomposition notes)

- **Date:** 2026-08-20
- **Area:** `core/lists`
- **Focus:** Applied decomposition notes review covering list comprehension & aliasing.

### Set algebra & O(1) lookups (concise reference)

- **Date:** 2026-08-20
- **Area:** `core/sets`
- **Focus:** Applied concise reference review covering set algebra & o(1) lookups.

### Deque BFS & defaultdict grouping (decomposition notes)

- **Date:** 2026-08-20
- **Area:** `stdlib/collections`
- **Focus:** Applied decomposition notes review covering deque bfs & defaultdict grouping.

### Dataclasses, __repr__ & slots (common bug checklist)

- **Date:** 2026-08-20
- **Area:** `oop/classes`
- **Focus:** Applied common bug checklist review covering dataclasses, __repr__ & slots.

### Static type-hint annotations (Pythonic idiom notes)

- **Date:** 2026-08-20
- **Area:** `qa/typing`
- **Focus:** Applied Pythonic idiom notes review covering static type-hint annotations.

### Lazy itertools & generator pipelines (stdlib helper review)

- **Date:** 2026-08-20
- **Area:** `stdlib/itertools`
- **Focus:** Applied stdlib helper review review covering lazy itertools & generator pipelines.

### Pathlib traversal & safe writes (Pythonic idiom notes)

- **Date:** 2026-08-20
- **Area:** `io/pathlib`
- **Focus:** Applied Pythonic idiom notes review covering pathlib traversal & safe writes.

### Static type-hint annotations (concise reference)

- **Date:** 2026-08-24
- **Area:** `qa/typing`
- **Focus:** Applied concise reference review covering static type-hint annotations.

### List comprehension & aliasing (stdlib helper review)

- **Date:** 2026-08-24
- **Area:** `core/lists`
- **Focus:** Applied stdlib helper review review covering list comprehension & aliasing.

### Static type-hint annotations (lazy vs eager memory notes)

- **Date:** 2026-08-24
- **Area:** `qa/typing`
- **Focus:** Applied lazy vs eager memory notes review covering static type-hint annotations.

### List comprehension & aliasing (Pythonic idiom notes)

- **Date:** 2026-08-24
- **Area:** `core/lists`
- **Focus:** Applied Pythonic idiom notes review covering list comprehension & aliasing.

### Deque BFS & defaultdict grouping (lazy vs eager memory notes)

- **Date:** 2026-08-24
- **Area:** `stdlib/collections`
- **Focus:** Applied lazy vs eager memory notes review covering deque bfs & defaultdict grouping.

### Closures, *args & keyword-only APIs (Big-O runtime check)

- **Date:** 2026-08-24
- **Area:** `core/functions`
- **Focus:** Applied Big-O runtime check review covering closures, *args & keyword-only apis.

### Parametrized pytest case design (concise reference)

- **Date:** 2026-08-24
- **Area:** `qa/pytest`
- **Focus:** Applied concise reference review covering parametrized pytest case design.

### Static type-hint annotations (Big-O runtime check)

- **Date:** 2026-08-24
- **Area:** `qa/typing`
- **Focus:** Applied Big-O runtime check review covering static type-hint annotations.

### Pathlib traversal & safe writes (common bug checklist)

- **Date:** 2026-08-24
- **Area:** `io/pathlib`
- **Focus:** Applied common bug checklist review covering pathlib traversal & safe writes.

### Parametrized pytest case design (Pythonic idiom notes)

- **Date:** 2026-08-30
- **Area:** `qa/pytest`
- **Focus:** Applied Pythonic idiom notes review covering parametrized pytest case design.

### Dict grouping & Counter workflows (stdlib helper review)

- **Date:** 2026-08-30
- **Area:** `core/dicts`
- **Focus:** Applied stdlib helper review review covering dict grouping & counter workflows.

### Recursion base cases & memoization (edge-case matrix)

- **Date:** 2026-08-30
- **Area:** `core/recursion`
- **Focus:** Applied edge-case matrix review covering recursion base cases & memoization.

### Composition & Protocol typing (lazy vs eager memory notes)

- **Date:** 2026-08-30
- **Area:** `oop/design`
- **Focus:** Applied lazy vs eager memory notes review covering composition & protocol typing.

### Composition & Protocol typing (edge-case matrix)

- **Date:** 2026-08-31
- **Area:** `oop/design`
- **Focus:** Applied edge-case matrix review covering composition & protocol typing.

### bisect & heapq top-k patterns (Pythonic idiom notes)

- **Date:** 2026-08-31
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied Pythonic idiom notes review covering bisect & heapq top-k patterns.

### List comprehension & aliasing (common bug checklist)

- **Date:** 2026-08-31
- **Area:** `core/lists`
- **Focus:** Applied common bug checklist review covering list comprehension & aliasing.

### Lazy itertools & generator pipelines (lazy vs eager memory notes)

- **Date:** 2026-08-31
- **Area:** `stdlib/itertools`
- **Focus:** Applied lazy vs eager memory notes review covering lazy itertools & generator pipelines.

### Composition & Protocol typing (traceback reading notes)

- **Date:** 2026-08-31
- **Area:** `oop/design`
- **Focus:** Applied traceback reading notes review covering composition & protocol typing.

### bisect & heapq top-k patterns (lazy vs eager memory notes)

- **Date:** 2026-09-10
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied lazy vs eager memory notes review covering bisect & heapq top-k patterns.

### Recursion base cases & memoization (quick revision points)

- **Date:** 2026-09-10
- **Area:** `core/recursion`
- **Focus:** Applied quick revision points review covering recursion base cases & memoization.

### Specific exception handling & chaining (lazy vs eager memory notes)

- **Date:** 2026-09-10
- **Area:** `io/errors`
- **Focus:** Applied lazy vs eager memory notes review covering specific exception handling & chaining.

### String slicing & normalization (edge-case matrix)

- **Date:** 2026-09-10
- **Area:** `core/strings`
- **Focus:** Applied edge-case matrix review covering string slicing & normalization.

### List comprehension & aliasing (lazy vs eager memory notes)

- **Date:** 2026-09-10
- **Area:** `core/lists`
- **Focus:** Applied lazy vs eager memory notes review covering list comprehension & aliasing.

### bisect & heapq top-k patterns (edge-case matrix)

- **Date:** 2026-09-15
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied edge-case matrix review covering bisect & heapq top-k patterns.

### Specific exception handling & chaining (common bug checklist)

- **Date:** 2026-09-15
- **Area:** `io/errors`
- **Focus:** Applied common bug checklist review covering specific exception handling & chaining.

### Recursion base cases & memoization (common bug checklist)

- **Date:** 2026-09-15
- **Area:** `core/recursion`
- **Focus:** Applied common bug checklist review covering recursion base cases & memoization.

### String slicing & normalization (snippet walkthrough)

- **Date:** 2026-09-20
- **Area:** `core/strings`
- **Focus:** Applied snippet walkthrough review covering string slicing & normalization.

### Closures, *args & keyword-only APIs (Pythonic idiom notes)

- **Date:** 2026-09-20
- **Area:** `core/functions`
- **Focus:** Applied Pythonic idiom notes review covering closures, *args & keyword-only apis.

### List comprehension & aliasing (snippet walkthrough)

- **Date:** 2026-09-20
- **Area:** `core/lists`
- **Focus:** Applied snippet walkthrough review covering list comprehension & aliasing.

### Deque BFS & defaultdict grouping (stdlib helper review)

- **Date:** 2026-09-20
- **Area:** `stdlib/collections`
- **Focus:** Applied stdlib helper review review covering deque bfs & defaultdict grouping.

### Composition & Protocol typing (Pythonic idiom notes)

- **Date:** 2026-09-25
- **Area:** `oop/design`
- **Focus:** Applied Pythonic idiom notes review covering composition & protocol typing.

### Closures, *args & keyword-only APIs (edge-case matrix)

- **Date:** 2026-09-25
- **Area:** `core/functions`
- **Focus:** Applied edge-case matrix review covering closures, *args & keyword-only apis.

### UTF-8 CSV/JSON round-trip checks (invalid-input handling)

- **Date:** 2026-09-25
- **Area:** `io/csv-json`
- **Focus:** Applied invalid-input handling review covering utf-8 csv/json round-trip checks.

### Dict grouping & Counter workflows (snippet walkthrough)

- **Date:** 2026-09-25
- **Area:** `core/dicts`
- **Focus:** Applied snippet walkthrough review covering dict grouping & counter workflows.

### Closures, *args & keyword-only APIs (snippet walkthrough)

- **Date:** 2026-09-26
- **Area:** `core/functions`
- **Focus:** Applied snippet walkthrough review covering closures, *args & keyword-only apis.

### Dict grouping & Counter workflows (common bug checklist)

- **Date:** 2026-09-26
- **Area:** `core/dicts`
- **Focus:** Applied common bug checklist review covering dict grouping & counter workflows.

### Set algebra & O(1) lookups (decomposition notes)

- **Date:** 2026-09-26
- **Area:** `core/sets`
- **Focus:** Applied decomposition notes review covering set algebra & o(1) lookups.

### Set algebra & O(1) lookups (lazy vs eager memory notes)

- **Date:** 2026-09-26
- **Area:** `core/sets`
- **Focus:** Applied lazy vs eager memory notes review covering set algebra & o(1) lookups.

### Closures, *args & keyword-only APIs (quick revision points)

- **Date:** 2026-09-26
- **Area:** `core/functions`
- **Focus:** Applied quick revision points review covering closures, *args & keyword-only apis.

### UTF-8 CSV/JSON round-trip checks (stdlib helper review)

- **Date:** 2026-09-26
- **Area:** `io/csv-json`
- **Focus:** Applied stdlib helper review review covering utf-8 csv/json round-trip checks.

### Composition & Protocol typing (stdlib helper review)

- **Date:** 2026-10-03
- **Area:** `oop/design`
- **Focus:** Applied stdlib helper review review covering composition & protocol typing.

### List comprehension & aliasing (invalid-input handling)

- **Date:** 2026-10-03
- **Area:** `core/lists`
- **Focus:** Applied invalid-input handling review covering list comprehension & aliasing.

### String slicing & normalization (lazy vs eager memory notes)

- **Date:** 2026-10-03
- **Area:** `core/strings`
- **Focus:** Applied lazy vs eager memory notes review covering string slicing & normalization.

### List comprehension & aliasing (traceback reading notes)

- **Date:** 2026-10-03
- **Area:** `core/lists`
- **Focus:** Applied traceback reading notes review covering list comprehension & aliasing.

### Dataclasses, __repr__ & slots (Pythonic idiom notes)

- **Date:** 2026-10-03
- **Area:** `oop/classes`
- **Focus:** Applied Pythonic idiom notes review covering dataclasses, __repr__ & slots.

### Specific exception handling & chaining (invalid-input handling)

- **Date:** 2026-10-03
- **Area:** `io/errors`
- **Focus:** Applied invalid-input handling review covering specific exception handling & chaining.

### Specific exception handling & chaining (stdlib helper review)

- **Date:** 2026-10-03
- **Area:** `io/errors`
- **Focus:** Applied stdlib helper review review covering specific exception handling & chaining.

### Dataclasses, __repr__ & slots (traceback reading notes)

- **Date:** 2026-10-03
- **Area:** `oop/classes`
- **Focus:** Applied traceback reading notes review covering dataclasses, __repr__ & slots.

### UTF-8 CSV/JSON round-trip checks (edge-case matrix)

- **Date:** 2026-10-03
- **Area:** `io/csv-json`
- **Focus:** Applied edge-case matrix review covering utf-8 csv/json round-trip checks.

### Dataclasses, __repr__ & slots (snippet walkthrough)

- **Date:** 2026-10-03
- **Area:** `oop/classes`
- **Focus:** Applied snippet walkthrough review covering dataclasses, __repr__ & slots.

### Lazy itertools & generator pipelines (Pythonic idiom notes)

- **Date:** 2026-10-03
- **Area:** `stdlib/itertools`
- **Focus:** Applied Pythonic idiom notes review covering lazy itertools & generator pipelines.

### List comprehension & aliasing (quick revision points)

- **Date:** 2026-10-03
- **Area:** `core/lists`
- **Focus:** Applied quick revision points review covering list comprehension & aliasing.

### Deque BFS & defaultdict grouping (traceback reading notes)

- **Date:** 2026-10-03
- **Area:** `stdlib/collections`
- **Focus:** Applied traceback reading notes review covering deque bfs & defaultdict grouping.

### Lazy itertools & generator pipelines (common bug checklist)

- **Date:** 2026-10-03
- **Area:** `stdlib/itertools`
- **Focus:** Applied common bug checklist review covering lazy itertools & generator pipelines.

### List comprehension & aliasing (concise reference)

- **Date:** 2026-10-03
- **Area:** `core/lists`
- **Focus:** Applied concise reference review covering list comprehension & aliasing.

### Static type-hint annotations (invalid-input handling)

- **Date:** 2026-10-03
- **Area:** `qa/typing`
- **Focus:** Applied invalid-input handling review covering static type-hint annotations.

### UTF-8 CSV/JSON round-trip checks (lazy vs eager memory notes)

- **Date:** 2026-10-08
- **Area:** `io/csv-json`
- **Focus:** Applied lazy vs eager memory notes review covering utf-8 csv/json round-trip checks.

### Dataclasses, __repr__ & slots (Big-O runtime check)

- **Date:** 2026-10-08
- **Area:** `oop/classes`
- **Focus:** Applied Big-O runtime check review covering dataclasses, __repr__ & slots.

### Lazy itertools & generator pipelines (decomposition notes)

- **Date:** 2026-10-08
- **Area:** `stdlib/itertools`
- **Focus:** Applied decomposition notes review covering lazy itertools & generator pipelines.

### Lazy itertools & generator pipelines (concise reference)

- **Date:** 2026-10-08
- **Area:** `stdlib/itertools`
- **Focus:** Applied concise reference review covering lazy itertools & generator pipelines.

### Closures, *args & keyword-only APIs (lazy vs eager memory notes)

- **Date:** 2026-10-08
- **Area:** `core/functions`
- **Focus:** Applied lazy vs eager memory notes review covering closures, *args & keyword-only apis.

### String slicing & normalization (invalid-input handling)

- **Date:** 2026-10-08
- **Area:** `core/strings`
- **Focus:** Applied invalid-input handling review covering string slicing & normalization.

### Closures, *args & keyword-only APIs (traceback reading notes)

- **Date:** 2026-10-08
- **Area:** `core/functions`
- **Focus:** Applied traceback reading notes review covering closures, *args & keyword-only apis.

### Lazy itertools & generator pipelines (Big-O runtime check)

- **Date:** 2026-10-08
- **Area:** `stdlib/itertools`
- **Focus:** Applied Big-O runtime check review covering lazy itertools & generator pipelines.

### Deque BFS & defaultdict grouping (quick revision points)

- **Date:** 2026-10-08
- **Area:** `stdlib/collections`
- **Focus:** Applied quick revision points review covering deque bfs & defaultdict grouping.

### String slicing & normalization (decomposition notes)

- **Date:** 2026-10-08
- **Area:** `core/strings`
- **Focus:** Applied decomposition notes review covering string slicing & normalization.

### Dict grouping & Counter workflows (lazy vs eager memory notes)

- **Date:** 2026-10-08
- **Area:** `core/dicts`
- **Focus:** Applied lazy vs eager memory notes review covering dict grouping & counter workflows.

### Parametrized pytest case design (lazy vs eager memory notes)

- **Date:** 2026-10-09
- **Area:** `qa/pytest`
- **Focus:** Applied lazy vs eager memory notes review covering parametrized pytest case design.

### Static type-hint annotations (common bug checklist)

- **Date:** 2026-10-09
- **Area:** `qa/typing`
- **Focus:** Applied common bug checklist review covering static type-hint annotations.

### Set algebra & O(1) lookups (common bug checklist)

- **Date:** 2026-10-09
- **Area:** `core/sets`
- **Focus:** Applied common bug checklist review covering set algebra & o(1) lookups.

### Dataclasses, __repr__ & slots (lazy vs eager memory notes)

- **Date:** 2026-10-10
- **Area:** `oop/classes`
- **Focus:** Applied lazy vs eager memory notes review covering dataclasses, __repr__ & slots.

### Dict grouping & Counter workflows (Big-O runtime check)

- **Date:** 2026-10-10
- **Area:** `core/dicts`
- **Focus:** Applied Big-O runtime check review covering dict grouping & counter workflows.

### Static type-hint annotations (stdlib helper review)

- **Date:** 2026-10-10
- **Area:** `qa/typing`
- **Focus:** Applied stdlib helper review review covering static type-hint annotations.

### String slicing & normalization (Big-O runtime check)

- **Date:** 2026-10-10
- **Area:** `core/strings`
- **Focus:** Applied Big-O runtime check review covering string slicing & normalization.

### Specific exception handling & chaining (Big-O runtime check)

- **Date:** 2026-10-10
- **Area:** `io/errors`
- **Focus:** Applied Big-O runtime check review covering specific exception handling & chaining.

### bisect & heapq top-k patterns (traceback reading notes)

- **Date:** 2026-10-10
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied traceback reading notes review covering bisect & heapq top-k patterns.

### bisect & heapq top-k patterns (concise reference)

- **Date:** 2026-10-10
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied concise reference review covering bisect & heapq top-k patterns.

### Dataclasses, __repr__ & slots (edge-case matrix)

- **Date:** 2026-10-10
- **Area:** `oop/classes`
- **Focus:** Applied edge-case matrix review covering dataclasses, __repr__ & slots.

### Dict grouping & Counter workflows (edge-case matrix)

- **Date:** 2026-10-10
- **Area:** `core/dicts`
- **Focus:** Applied edge-case matrix review covering dict grouping & counter workflows.

### Composition & Protocol typing (quick revision points)

- **Date:** 2026-10-12
- **Area:** `oop/design`
- **Focus:** Applied quick revision points review covering composition & protocol typing.

### bisect & heapq top-k patterns (invalid-input handling)

- **Date:** 2026-10-12
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied invalid-input handling review covering bisect & heapq top-k patterns.

### Specific exception handling & chaining (concise reference)

- **Date:** 2026-10-12
- **Area:** `io/errors`
- **Focus:** Applied concise reference review covering specific exception handling & chaining.

### Set algebra & O(1) lookups (edge-case matrix)

- **Date:** 2026-10-12
- **Area:** `core/sets`
- **Focus:** Applied edge-case matrix review covering set algebra & o(1) lookups.

### Composition & Protocol typing (decomposition notes)

- **Date:** 2026-10-12
- **Area:** `oop/design`
- **Focus:** Applied decomposition notes review covering composition & protocol typing.

### Pathlib traversal & safe writes (traceback reading notes)

- **Date:** 2026-10-12
- **Area:** `io/pathlib`
- **Focus:** Applied traceback reading notes review covering pathlib traversal & safe writes.

### Specific exception handling & chaining (snippet walkthrough)

- **Date:** 2026-10-15
- **Area:** `io/errors`
- **Focus:** Applied snippet walkthrough review covering specific exception handling & chaining.

### UTF-8 CSV/JSON round-trip checks (traceback reading notes)

- **Date:** 2026-10-15
- **Area:** `io/csv-json`
- **Focus:** Applied traceback reading notes review covering utf-8 csv/json round-trip checks.

### Closures, *args & keyword-only APIs (stdlib helper review)

- **Date:** 2026-10-15
- **Area:** `core/functions`
- **Focus:** Applied stdlib helper review review covering closures, *args & keyword-only apis.

### Recursion base cases & memoization (snippet walkthrough)

- **Date:** 2026-10-15
- **Area:** `core/recursion`
- **Focus:** Applied snippet walkthrough review covering recursion base cases & memoization.

### Static type-hint annotations (traceback reading notes)

- **Date:** 2026-10-15
- **Area:** `qa/typing`
- **Focus:** Applied traceback reading notes review covering static type-hint annotations.

### Composition & Protocol typing (Big-O runtime check)

- **Date:** 2026-10-15
- **Area:** `oop/design`
- **Focus:** Applied Big-O runtime check review covering composition & protocol typing.

### Dict grouping & Counter workflows (decomposition notes)

- **Date:** 2026-10-15
- **Area:** `core/dicts`
- **Focus:** Applied decomposition notes review covering dict grouping & counter workflows.

### UTF-8 CSV/JSON round-trip checks (concise reference)

- **Date:** 2026-10-20
- **Area:** `io/csv-json`
- **Focus:** Applied concise reference review covering utf-8 csv/json round-trip checks.

### Lazy itertools & generator pipelines (traceback reading notes)

- **Date:** 2026-10-20
- **Area:** `stdlib/itertools`
- **Focus:** Applied traceback reading notes review covering lazy itertools & generator pipelines.

### String slicing & normalization (quick revision points)

- **Date:** 2026-10-20
- **Area:** `core/strings`
- **Focus:** Applied quick revision points review covering string slicing & normalization.

### Static type-hint annotations (decomposition notes)

- **Date:** 2026-10-20
- **Area:** `qa/typing`
- **Focus:** Applied decomposition notes review covering static type-hint annotations.

### Lazy itertools & generator pipelines (invalid-input handling)

- **Date:** 2026-10-20
- **Area:** `stdlib/itertools`
- **Focus:** Applied invalid-input handling review covering lazy itertools & generator pipelines.

### Pathlib traversal & safe writes (edge-case matrix)

- **Date:** 2026-10-20
- **Area:** `io/pathlib`
- **Focus:** Applied edge-case matrix review covering pathlib traversal & safe writes.

### Recursion base cases & memoization (traceback reading notes)

- **Date:** 2026-10-20
- **Area:** `core/recursion`
- **Focus:** Applied traceback reading notes review covering recursion base cases & memoization.

### Closures, *args & keyword-only APIs (concise reference)

- **Date:** 2026-10-20
- **Area:** `core/functions`
- **Focus:** Applied concise reference review covering closures, *args & keyword-only apis.

### Dict grouping & Counter workflows (Pythonic idiom notes)

- **Date:** 2026-10-20
- **Area:** `core/dicts`
- **Focus:** Applied Pythonic idiom notes review covering dict grouping & counter workflows.

### Recursion base cases & memoization (concise reference)

- **Date:** 2026-10-20
- **Area:** `core/recursion`
- **Focus:** Applied concise reference review covering recursion base cases & memoization.

### UTF-8 CSV/JSON round-trip checks (quick revision points)

- **Date:** 2026-10-20
- **Area:** `io/csv-json`
- **Focus:** Applied quick revision points review covering utf-8 csv/json round-trip checks.

### Parametrized pytest case design (snippet walkthrough)

- **Date:** 2026-10-20
- **Area:** `qa/pytest`
- **Focus:** Applied snippet walkthrough review covering parametrized pytest case design.

### Static type-hint annotations (edge-case matrix)

- **Date:** 2026-10-20
- **Area:** `qa/typing`
- **Focus:** Applied edge-case matrix review covering static type-hint annotations.

### Dict grouping & Counter workflows (traceback reading notes)

- **Date:** 2026-10-20
- **Area:** `core/dicts`
- **Focus:** Applied traceback reading notes review covering dict grouping & counter workflows.

### Set algebra & O(1) lookups (invalid-input handling)

- **Date:** 2026-11-05
- **Area:** `core/sets`
- **Focus:** Applied invalid-input handling review covering set algebra & o(1) lookups.

### UTF-8 CSV/JSON round-trip checks (Pythonic idiom notes)

- **Date:** 2026-11-05
- **Area:** `io/csv-json`
- **Focus:** Applied Pythonic idiom notes review covering utf-8 csv/json round-trip checks.

### Pathlib traversal & safe writes (lazy vs eager memory notes)

- **Date:** 2026-11-05
- **Area:** `io/pathlib`
- **Focus:** Applied lazy vs eager memory notes review covering pathlib traversal & safe writes.

### Parametrized pytest case design (invalid-input handling)

- **Date:** 2026-11-05
- **Area:** `qa/pytest`
- **Focus:** Applied invalid-input handling review covering parametrized pytest case design.

### Composition & Protocol typing (snippet walkthrough)

- **Date:** 2026-11-05
- **Area:** `oop/design`
- **Focus:** Applied snippet walkthrough review covering composition & protocol typing.

### Static type-hint annotations (snippet walkthrough)

- **Date:** 2026-11-05
- **Area:** `qa/typing`
- **Focus:** Applied snippet walkthrough review covering static type-hint annotations.

### Specific exception handling & chaining (Pythonic idiom notes)

- **Date:** 2026-11-05
- **Area:** `io/errors`
- **Focus:** Applied Pythonic idiom notes review covering specific exception handling & chaining.

### Deque BFS & defaultdict grouping (common bug checklist)

- **Date:** 2026-11-05
- **Area:** `stdlib/collections`
- **Focus:** Applied common bug checklist review covering deque bfs & defaultdict grouping.

### Parametrized pytest case design (edge-case matrix)

- **Date:** 2026-11-09
- **Area:** `qa/pytest`
- **Focus:** Applied edge-case matrix review covering parametrized pytest case design.

### Recursion base cases & memoization (Big-O runtime check)

- **Date:** 2026-11-09
- **Area:** `core/recursion`
- **Focus:** Applied Big-O runtime check review covering recursion base cases & memoization.

### Deque BFS & defaultdict grouping (edge-case matrix)

- **Date:** 2026-11-09
- **Area:** `stdlib/collections`
- **Focus:** Applied edge-case matrix review covering deque bfs & defaultdict grouping.

### String slicing & normalization (common bug checklist)

- **Date:** 2026-11-09
- **Area:** `core/strings`
- **Focus:** Applied common bug checklist review covering string slicing & normalization.

### bisect & heapq top-k patterns (Big-O runtime check)

- **Date:** 2026-11-09
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied Big-O runtime check review covering bisect & heapq top-k patterns.

### Pathlib traversal & safe writes (stdlib helper review)

- **Date:** 2026-11-09
- **Area:** `io/pathlib`
- **Focus:** Applied stdlib helper review review covering pathlib traversal & safe writes.

### Recursion base cases & memoization (lazy vs eager memory notes)

- **Date:** 2026-11-09
- **Area:** `core/recursion`
- **Focus:** Applied lazy vs eager memory notes review covering recursion base cases & memoization.

### List comprehension & aliasing (edge-case matrix)

- **Date:** 2026-11-09
- **Area:** `core/lists`
- **Focus:** Applied edge-case matrix review covering list comprehension & aliasing.

### bisect & heapq top-k patterns (quick revision points)

- **Date:** 2026-11-09
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied quick revision points review covering bisect & heapq top-k patterns.

### Set algebra & O(1) lookups (Big-O runtime check)

- **Date:** 2026-11-09
- **Area:** `core/sets`
- **Focus:** Applied Big-O runtime check review covering set algebra & o(1) lookups.

### Static type-hint annotations (quick revision points)

- **Date:** 2026-11-11
- **Area:** `qa/typing`
- **Focus:** Applied quick revision points review covering static type-hint annotations.

### Parametrized pytest case design (common bug checklist)

- **Date:** 2026-11-11
- **Area:** `qa/pytest`
- **Focus:** Applied common bug checklist review covering parametrized pytest case design.

### Set algebra & O(1) lookups (snippet walkthrough)

- **Date:** 2026-11-11
- **Area:** `core/sets`
- **Focus:** Applied snippet walkthrough review covering set algebra & o(1) lookups.

### bisect & heapq top-k patterns (decomposition notes)

- **Date:** 2026-11-11
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied decomposition notes review covering bisect & heapq top-k patterns.

### Lazy itertools & generator pipelines (snippet walkthrough)

- **Date:** 2026-11-14
- **Area:** `stdlib/itertools`
- **Focus:** Applied snippet walkthrough review covering lazy itertools & generator pipelines.

### Dict grouping & Counter workflows (invalid-input handling)

- **Date:** 2026-11-14
- **Area:** `core/dicts`
- **Focus:** Applied invalid-input handling review covering dict grouping & counter workflows.

### Recursion base cases & memoization (decomposition notes)

- **Date:** 2026-11-14
- **Area:** `core/recursion`
- **Focus:** Applied decomposition notes review covering recursion base cases & memoization.

### Parametrized pytest case design (quick revision points)

- **Date:** 2026-11-14
- **Area:** `qa/pytest`
- **Focus:** Applied quick revision points review covering parametrized pytest case design.

### Parametrized pytest case design (traceback reading notes)

- **Date:** 2026-11-14
- **Area:** `qa/pytest`
- **Focus:** Applied traceback reading notes review covering parametrized pytest case design.

### Pathlib traversal & safe writes (quick revision points)

- **Date:** 2026-11-14
- **Area:** `io/pathlib`
- **Focus:** Applied quick revision points review covering pathlib traversal & safe writes.

### UTF-8 CSV/JSON round-trip checks (Big-O runtime check)

- **Date:** 2026-11-14
- **Area:** `io/csv-json`
- **Focus:** Applied Big-O runtime check review covering utf-8 csv/json round-trip checks.

### Deque BFS & defaultdict grouping (Pythonic idiom notes)

- **Date:** 2026-11-16
- **Area:** `stdlib/collections`
- **Focus:** Applied Pythonic idiom notes review covering deque bfs & defaultdict grouping.

### Pathlib traversal & safe writes (snippet walkthrough)

- **Date:** 2026-11-16
- **Area:** `io/pathlib`
- **Focus:** Applied snippet walkthrough review covering pathlib traversal & safe writes.

### Specific exception handling & chaining (quick revision points)

- **Date:** 2026-11-16
- **Area:** `io/errors`
- **Focus:** Applied quick revision points review covering specific exception handling & chaining.

### Specific exception handling & chaining (decomposition notes)

- **Date:** 2026-11-17
- **Area:** `io/errors`
- **Focus:** Applied decomposition notes review covering specific exception handling & chaining.

### UTF-8 CSV/JSON round-trip checks (common bug checklist)

- **Date:** 2026-11-17
- **Area:** `io/csv-json`
- **Focus:** Applied common bug checklist review covering utf-8 csv/json round-trip checks.

### Lazy itertools & generator pipelines (quick revision points)

- **Date:** 2026-11-17
- **Area:** `stdlib/itertools`
- **Focus:** Applied quick revision points review covering lazy itertools & generator pipelines.

### Recursion base cases & memoization (invalid-input handling)

- **Date:** 2026-11-17
- **Area:** `core/recursion`
- **Focus:** Applied invalid-input handling review covering recursion base cases & memoization.

### Closures, *args & keyword-only APIs (decomposition notes)

- **Date:** 2026-11-17
- **Area:** `core/functions`
- **Focus:** Applied decomposition notes review covering closures, *args & keyword-only apis.

### Recursion base cases & memoization (Pythonic idiom notes)

- **Date:** 2026-11-17
- **Area:** `core/recursion`
- **Focus:** Applied Pythonic idiom notes review covering recursion base cases & memoization.

### bisect & heapq top-k patterns (snippet walkthrough)

- **Date:** 2026-11-17
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied snippet walkthrough review covering bisect & heapq top-k patterns.

### Closures, *args & keyword-only APIs (common bug checklist)

- **Date:** 2026-11-17
- **Area:** `core/functions`
- **Focus:** Applied common bug checklist review covering closures, *args & keyword-only apis.

### String slicing & normalization (Pythonic idiom notes)

- **Date:** 2026-11-17
- **Area:** `core/strings`
- **Focus:** Applied Pythonic idiom notes review covering string slicing & normalization.

### List comprehension & aliasing (Big-O runtime check)

- **Date:** 2026-11-17
- **Area:** `core/lists`
- **Focus:** Applied Big-O runtime check review covering list comprehension & aliasing.

### Set algebra & O(1) lookups (stdlib helper review)

- **Date:** 2026-11-17
- **Area:** `core/sets`
- **Focus:** Applied stdlib helper review review covering set algebra & o(1) lookups.

### UTF-8 CSV/JSON round-trip checks (decomposition notes)

- **Date:** 2026-11-17
- **Area:** `io/csv-json`
- **Focus:** Applied decomposition notes review covering utf-8 csv/json round-trip checks.

### bisect & heapq top-k patterns (stdlib helper review)

- **Date:** 2026-11-17
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied stdlib helper review review covering bisect & heapq top-k patterns.

### Composition & Protocol typing (invalid-input handling)

- **Date:** 2026-11-23
- **Area:** `oop/design`
- **Focus:** Applied invalid-input handling review covering composition & protocol typing.

### Dataclasses, __repr__ & slots (invalid-input handling)

- **Date:** 2026-11-23
- **Area:** `oop/classes`
- **Focus:** Applied invalid-input handling review covering dataclasses, __repr__ & slots.

### Dataclasses, __repr__ & slots (decomposition notes)

- **Date:** 2026-11-23
- **Area:** `oop/classes`
- **Focus:** Applied decomposition notes review covering dataclasses, __repr__ & slots.

### Composition & Protocol typing (common bug checklist)

- **Date:** 2026-11-23
- **Area:** `oop/design`
- **Focus:** Applied common bug checklist review covering composition & protocol typing.

### Parametrized pytest case design (stdlib helper review)

- **Date:** 2026-11-23
- **Area:** `qa/pytest`
- **Focus:** Applied stdlib helper review review covering parametrized pytest case design.

### Dict grouping & Counter workflows (quick revision points)

- **Date:** 2026-11-23
- **Area:** `core/dicts`
- **Focus:** Applied quick revision points review covering dict grouping & counter workflows.

### Deque BFS & defaultdict grouping (Big-O runtime check)

- **Date:** 2026-11-23
- **Area:** `stdlib/collections`
- **Focus:** Applied Big-O runtime check review covering deque bfs & defaultdict grouping.

### Specific exception handling & chaining (traceback reading notes)

- **Date:** 2026-11-26
- **Area:** `io/errors`
- **Focus:** Applied traceback reading notes review covering specific exception handling & chaining.

### Deque BFS & defaultdict grouping (concise reference)

- **Date:** 2026-11-26
- **Area:** `stdlib/collections`
- **Focus:** Applied concise reference review covering deque bfs & defaultdict grouping.

### Parametrized pytest case design (decomposition notes)

- **Date:** 2026-11-30
- **Area:** `qa/pytest`
- **Focus:** Applied decomposition notes review covering parametrized pytest case design.

### String slicing & normalization (stdlib helper review)

- **Date:** 2026-11-30
- **Area:** `core/strings`
- **Focus:** Applied stdlib helper review review covering string slicing & normalization.

### Dataclasses, __repr__ & slots (concise reference)

- **Date:** 2026-11-30
- **Area:** `oop/classes`
- **Focus:** Applied concise reference review covering dataclasses, __repr__ & slots.

### Composition & Protocol typing (concise reference)

- **Date:** 2026-11-30
- **Area:** `oop/design`
- **Focus:** Applied concise reference review covering composition & protocol typing.

### Set algebra & O(1) lookups (quick revision points)

- **Date:** 2026-11-30
- **Area:** `core/sets`
- **Focus:** Applied quick revision points review covering set algebra & o(1) lookups.

### Pathlib traversal & safe writes (decomposition notes)

- **Date:** 2026-11-30
- **Area:** `io/pathlib`
- **Focus:** Applied decomposition notes review covering pathlib traversal & safe writes.

### Pathlib traversal & safe writes (Big-O runtime check)

- **Date:** 2026-11-30
- **Area:** `io/pathlib`
- **Focus:** Applied Big-O runtime check review covering pathlib traversal & safe writes.

### UTF-8 CSV/JSON round-trip checks (snippet walkthrough)

- **Date:** 2026-11-30
- **Area:** `io/csv-json`
- **Focus:** Applied snippet walkthrough review covering utf-8 csv/json round-trip checks.

### Deque BFS & defaultdict grouping (invalid-input handling)

- **Date:** 2026-12-01
- **Area:** `stdlib/collections`
- **Focus:** Applied invalid-input handling review covering deque bfs & defaultdict grouping.

### Dataclasses, __repr__ & slots (quick revision points)

- **Date:** 2026-12-04
- **Area:** `oop/classes`
- **Focus:** Applied quick revision points review covering dataclasses, __repr__ & slots.

### Closures, *args & keyword-only APIs (invalid-input handling)

- **Date:** 2026-12-04
- **Area:** `core/functions`
- **Focus:** Applied invalid-input handling review covering closures, *args & keyword-only apis.

### Deque BFS & defaultdict grouping (snippet walkthrough)

- **Date:** 2026-12-04
- **Area:** `stdlib/collections`
- **Focus:** Applied snippet walkthrough review covering deque bfs & defaultdict grouping.

### Parametrized pytest case design (Big-O runtime check)

- **Date:** 2026-12-14
- **Area:** `qa/pytest`
- **Focus:** Applied Big-O runtime check review covering parametrized pytest case design.

### String slicing & normalization (concise reference)

- **Date:** 2026-12-14
- **Area:** `core/strings`
- **Focus:** Applied concise reference review covering string slicing & normalization.

### Dict grouping & Counter workflows (concise reference)

- **Date:** 2026-12-15
- **Area:** `core/dicts`
- **Focus:** Applied concise reference review covering dict grouping & counter workflows.

### Recursion base cases & memoization (stdlib helper review)

- **Date:** 2026-12-15
- **Area:** `core/recursion`
- **Focus:** Applied stdlib helper review review covering recursion base cases & memoization.

### Dataclasses, __repr__ & slots (stdlib helper review)

- **Date:** 2026-12-15
- **Area:** `oop/classes`
- **Focus:** Applied stdlib helper review review covering dataclasses, __repr__ & slots.

### bisect & heapq top-k patterns (common bug checklist)

- **Date:** 2026-12-15
- **Area:** `dsa/bisect-heap`
- **Focus:** Applied common bug checklist review covering bisect & heapq top-k patterns.

### String slicing & normalization (traceback reading notes)

- **Date:** 2026-12-15
- **Area:** `core/strings`
- **Focus:** Applied traceback reading notes review covering string slicing & normalization.

### Pathlib traversal & safe writes (invalid-input handling)

- **Date:** 2026-12-22
- **Area:** `io/pathlib`
- **Focus:** Applied invalid-input handling review covering pathlib traversal & safe writes.

### Lazy itertools & generator pipelines (edge-case matrix)

- **Date:** 2026-12-22
- **Area:** `stdlib/itertools`
- **Focus:** Applied edge-case matrix review covering lazy itertools & generator pipelines.

### Pathlib traversal & safe writes (concise reference)

- **Date:** 2026-12-26
- **Area:** `io/pathlib`
- **Focus:** Applied concise reference review covering pathlib traversal & safe writes.

### Set algebra & O(1) lookups (traceback reading notes)

- **Date:** 2026-12-26
- **Area:** `core/sets`
- **Focus:** Applied traceback reading notes review covering set algebra & o(1) lookups.

### Set algebra & O(1) lookups (Pythonic idiom notes)

- **Date:** 2026-12-26
- **Area:** `core/sets`
- **Focus:** Applied Pythonic idiom notes review covering set algebra & o(1) lookups.

