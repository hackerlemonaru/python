# Conformance

| | |
|---|---|
| **Spec version** | 1.4.1 |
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
