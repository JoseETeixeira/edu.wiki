# Feature specification and status

The machine-readable source is
[`contracts/edu-contract.json`](https://github.com/JoseETeixeira/edu/blob/main/contracts/edu-contract.json).
Its generated human view is
[FEATURE_STATUS.md](https://github.com/JoseETeixeira/edu/blob/main/docs/FEATURE_STATUS.md).

Status meanings:

- `implemented`: Supported Construct with named positive and negative
  executable cases;
- `partial`: some path exists, but release coverage or semantics are
  incomplete;
- `experimental`: available for development evaluation without support
  guarantees;
- `planned`: accepted direction without a released implementation;
- `deprecated`: retained temporarily and scheduled for removal;
- `unsupported`: not part of the current release contract.

The registry separately tracks language core, Production Execution, static type
checking, structural interfaces, generics, async/await, automatic memory,
modules, package management, and native extensions. This page intentionally
does not copy their current statuses: generated output prevents prose drift.

## Evidence rule

An implemented row must name at least one positive and one negative validation
case. Case definitions live in `tests/validation-manifest.json`; accepted run
evidence determines whether a declared target is actually release-supported.

## Known boundaries

- Target vocabulary is not release evidence by itself.
- Native code is unsandboxed. Trust checks constrain identity, integrity, ABI,
  and lifecycle; they do not provide OS isolation.
- Native package finalization waits for in-flight calls and native-object pins.
  Packages must obey the ABI ownership and callback ordering rules.
- Managed-object finalization order is unspecified. Programs must not depend on
  collection timing.
- Generated output uses C++20 and one shared static EDU runtime implementation.
  Generated translation units are internal bundle details, not a stable C++
  package ABI.
- Live integrations are optional and non-authoritative. Required validation is
  offline and uses deterministic replacements.
