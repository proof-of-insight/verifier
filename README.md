# Proof of Insight — Reference Verifier

**Status:** Scaffold pending. This repository will hold the reference implementation of the Proof of Insight verification algorithm (§3 of the [specification](https://github.com/proof-of-insight/spec)).

## Planned scope

- Implementation of `STRUCTURAL_VALIDATE` and `TYPE_VERIFY` per §3
- Conformance-level checking (L1, L2, L3, L4A, L4R)
- Profile loading and predicate evaluation
- CLI and library interfaces
- Diagnostic output meeting the §3 reporting requirements

The reference verifier is not the *only* possible verifier; per §3 of the specification, conformant verifiers MUST produce the same accept/reject decision on the same inputs, but MAY differ in diagnostics. The reference verifier is the implementation against which the conformance test suite is calibrated.

## Contributing

Substantive contributions wait on the implementation drafting phase. Until then, please file issues on the [spec repository](https://github.com/proof-of-insight/spec) for any verifier-related questions.

## License

[Apache 2.0](LICENSE)
