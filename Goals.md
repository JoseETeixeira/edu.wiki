# EDU product goals

These are direction, not current support claims. Current status and executable
evidence are generated in
[FEATURE_STATUS.md](https://github.com/JoseETeixeira/edu/blob/main/docs/FEATURE_STATUS.md).

EDU aims to provide:

- deterministic generated C++20 Production Execution;
- a fast Reference Execution surface with the same typed HIR semantics;
- explicit types, nullable types, structural interfaces, classes, inheritance,
  generic declarations, modules, and controlled asynchronous work;
- automatic memory management with stable reference identity;
- immutable, versioned package and native artifact stores;
- an ABI-stable C native extension boundary;
- offline, manifest-driven release validation on declared Windows and Linux
  toolchains.

All ten tracked feature groups are implemented. Declared target rows still need
accepted clean matrix evidence before they are release-supported. Do not treat
syntax examples, parser tests, old `.kiro` tasks, or accepted ADRs as target
release evidence.

Major architecture decisions are recorded under
[`docs/adr/`](https://github.com/JoseETeixeira/edu/tree/main/docs/adr).
