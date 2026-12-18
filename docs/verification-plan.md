# Next milestone — deterministic verification

**Start here.** Implement one phase-contract test end to end before adding
new gates. The goal is for a developer to check a quantum function against
ordinary Python without constructing a matrix, choosing shot counts or
importing Qiskit. This file describes future work. The [implementation
guide](implementation.md) describes what currently runs.

Read the [proposed API and examples](verification-api.md) for the public
behaviour and the [research and benchmarks](verification-research.md) for
the evidence behind the choices. The [language proposal](exqueri-api.md)
remains the reference for the semantics of the gates.

## Baseline

At `7248e56`, the locked environment passed all 98 tests on Windows. Use
the repository's normal commands from the project root.

```console
uv run --locked pytest -q
uv run --locked python examples/grover_four.py
```

The example should print `{2: 100}`. If a local environment imports ExQueri
but fails the package metadata check, try `uv run --isolated --locked pytest -q`.
The investigation found an old editable install named `exquerium` on one
machine. Do not weaken [the installation test](../tests/test_environment.py).

| Existing code | Reuse or inspect |
| --- | --- |
| [core.py](../src/exqueri/core.py) | `Program.build`, immutable `BuiltProgram` and `Operation`, register allocation and terminal measurement validation |
| [unitary.py](../src/exqueri/unitary.py) | `Unitary` records into an active builder, returns `None` and cannot allocate or measure internally |
| [runtime.py](../src/exqueri/runtime.py) | `to_qiskit`, global phase handling, explicit measurement destinations and `_decode` |
| [expressions.py](../src/exqueri/expressions.py) | Actual expression semantics and classical memory layout. Keep the expected values independent |
| [test_expression_phase.py](../tests/test_expression_phase.py), [test_unitary.py](../tests/test_unitary.py), [test_runtime.py](../tests/test_runtime.py) | Existing complex matrix, adjoint and amplitude assertions to retain as independent regression checks |

## 1. First change — verify a phase oracle

- [ ] Start with the public `mark` example in [the API proposal](verification-api.md).
  Use an explicit test-side contract first. Make the correct oracle pass and
  the same oracle with an additional constant π phase fail. The two have
  identical standalone measurement distributions.
- [ ] Add plain contract values and register descriptors. Suggested locations
  are `src/exqueri/contracts.py` and `src/exqueri/verification.py`. Export
  `contract`, `spec` and `verify` via [the public package](../src/exqueri/__init__.py).
  Keep the contract module independent of Qiskit. If production code imports
  NumPy directly, declare it in [pyproject.toml](../pyproject.toml) and update
  the lockfile. Qiskit and Aer are already dependencies.
- [ ] Bind parameters, check limits and build a fresh temporary program.
  Allocate zero-initialized arguments **outside** the captured unitary.
  Invoke the candidate once with those handles. For a full operator check,
  adding X gates for each input would change the operator being tested.
  All input columns are already present in a single full matrix.
- [ ] Derive the reference directly from the Python callback for each packed
  basis label. Require the expected diagonal multiplier and check all
  off-diagonal entries for leakage. Keep the reference diagonal compact.
- [ ] On a fresh export, use Aer method `unitary` with `save_unitary()`.
  Check backend success before reading the saved matrix. Preserve global
  phase. Cross-check a few small cases against raw Qiskit `Operator` entries.
  Verify support for both the controlled-phase path and the general
  `DiagonalGate` path. If a gate needs decomposition, preserve wire order
  and phase and test the resulting operator.
- [ ] Add the structured report and deterministic mismatch witness. Add
  decorator support using the same contract object. Confirm that nested
  calls, adjoints, repeated builds and ordinary `.run()` still work. Avoid
  mutating the original program during inspection.

**First review point.** Ship the phase path independently once both forms
of the public example work and each faulty implementation below fails for
the intended reason. Avoid building a general strategy engine first.

## 2. Add state preparation

- [ ] Prepare the specified basis labels before the unitary in a fresh
  wrapper, then inspect the resulting joint statevector from zero.
  Compare a normalized sparse reference up to one common phase.
- [ ] Test |+⟩ versus |−⟩, a common sign, imaginary amplitudes from
  `rx`, a nonzero input and a multi-register example. Reject unnormalized
  references and out-of-range labels. Report coverage as one input.
- [ ] Reuse the statevector path for terminal output probabilities below.
  An unmeasured `.run()` yields classical outputs only and cannot substitute
  for simulator state inspection.

## 3. Add ideal program distributions

- [ ] Build the program once. Separate the terminal measurement suffix from
  a copy of the coherent prefix, preserving the original output tree and
  wire-to-classical-bit mapping. Reject unsupported intermediate measurement
  or feedback explicitly if those operations appear later.
- [ ] For each basis label, take the squared amplitude magnitude, copy the
  measured wire bits into their declared classical positions, decode the
  entire return value and sum probabilities for equal outputs. This handles
  unobserved wires, repeated reads, reordered tuples and classical expressions.
  Reuse the runtime decoder for actual outputs. Test it against independently
  supplied joint distributions.
- [ ] Cover all four marks in [grover_four.py](../examples/grover_four.py)
  with mass 1 on the mark. For all eight marks in
  [grover_eight.py](../examples/grover_eight.py), require 121/128 on the mark
  and 1/128 on **each** other item. Reject a deliberately wrong distribution.
  Keep the sampled end-to-end tests for backend execution and decoding.

## Acceptance checklist across the milestone

| Case | Required observation |
| --- | --- |
| Equality, inequality, overlapping predicate sources, non-π angles | Correct implementations pass, including the global term for inequality |
| Missing mark, wrong mark, extra global sign, X leakage | Each fails the full phase contract with a reproducible input and output label |
| Two-bit word followed by one flag, keywords supplied in reverse | Word 1 and flag 1 still pack to 5 |
| Inverse of a non-π oracle | Passes with negated reference angle. Forward contract is never inherited implicitly |
| Common sign on a physical preparation | Passes preparation, fails an otherwise identical phase contract with the wrong sign |
| Repeated fair bit and an unrelated unmeasured wire | Only correlated joint outcomes occur and probabilities sum to one |
| Invalid callback value, missing contract, incompatible target, failed backend | Distinct errors, never reported as a successful check |
| Nine total qubits at the proposed default operator limit | Refuse before dense allocation or export. No silent sampling |
| Existing public API, construction failures and program reuse | Existing tests pass alongside the new tests on Windows and Linux |

Run the new tests in isolation while developing, then the full locked suite.
Update [implementation.md](implementation.md) with working examples and mark
only delivered proposal sections as implemented. Performance is a local
benchmark, not a CI assertion. Record method, widths and tolerances when
comparing results.

## What comes next

1. Implement XOR updates and modular addition with permutation contracts.
   Check wraparound, nonzero targets, unchanged source registers and +1 phase.
2. Add `qif` with both control subspaces and interference tests. Add
   `computed` with joint scratch restoration tests. Use the proposed walk
   as an integration check. At three steps the coherent probabilities on
   positions 5, 7, 9 and 11 are (1, 5, 1, 1)/8.
3. Add predicate measurement and feedback with checks of both the classical
   outcome and remaining coherence. Use the parity and recovery examples.
4. Revisit symbolic verification, Lean, generated cases and hardware tests
   after these contracts expose concrete scaling or assurance needs.
