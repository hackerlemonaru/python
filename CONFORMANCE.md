# Conformance

| | |
|---|---|
| **Spec version** | 1.4.0 |
| **Level** | L2 (core + batching, caches, injection, safety) |
| **Reference** | `restlesshq/node` (`@restlessai/sdk`) |
| **Driver** | `python -m restless._conformance` |

Declared in `src/restless/_version.py` (META-001).

## Verifying

The harness and vectors live in the reference SDK, so the commands below
assume it is checked out as a sibling (`../node`), which is how
`setup.sh` in the install repo arranges things. The vectors in `spec/` here
are a pinned copy, so `python -m unittest` alone works without it.


```sh
# in-process, no Node needed
PYTHONPATH=src python -m unittest discover -s tests

# the shared cross-language harness
PYTHONPATH=src node ../node/spec/harness/run-vectors.mjs \
  -- python -m restless._conformance

# differential fuzz against the reference implementation
PYTHONPATH=src node ../node/spec/harness/fuzz.mjs \
  --ref  "node ../node/spec/driver/.build/node.js" \
  --test "python -m restless._conformance" \
  --iterations 20000
```

Current status: **269 vectors, 262 passed, 0 failed, 7 skipped.** Zero
divergence across ~98,000 fuzz comparisons on five seeds (24301, 991, 70117,
8675309, 42), sampling ops included.

The 7 skips are the `fp/stack-*` cases, which feed a v8-shaped stack into
`fingerprint`. FP-044 makes frame parsing per-language and FP-046 requires
the driver to report those as an unsupported dialect rather than guess. They
are covered natively in `tests/test_stack_frames.py`.

## Python-specific decisions

Each of these is a place where the obvious Python code silently disagrees
with the reference. They are the reason this SDK is byte-compatible.

| Contract | What Python needs |
|---|---|
| PRIM-001, PRIM-003 | Every contract regex compiles with `re.ASCII`. Python's `\w`, `\d` and `\b` are Unicode-aware by default, which would change fingerprints for any non-ASCII message. |
| PRIM-002 | `WS` is enumerated in `_fingerprint._WS_CHARS`. Neither `\s` nor `re.ASCII`-`\s` is the right set. |
| PRIM-005 | `re.fullmatch` everywhere, never `^...$`. Python's `$` also matches before a trailing newline, so `"5\n"` would normalize to `:id` here and not in JS. |
