# Testing and verifying ExQueri programs

Research and local measurements, 18 December 2026. The baseline is `7248e56`
on `feature/QP-4-proof-of-concept`. See the [current implementation](implementation.md),
[proposed contracts](verification-api.md) and [next implementation steps](verification-plan.md).

**Recommendation.** Build a small deterministic verifier now. Start with a
phase oracle expressed as an ordinary Python predicate and test the emitted
operator. Then test state preparation and the existing Grover programs.
Develop arithmetic, control and scratch management together with checks for
their specific guarantees.

## What can a test establish?

For a fixed input and ideal unitary circuit, the vector of complex amplitudes
is deterministic. A measurement samples an outcome. More repetitions of the
same measurement cannot recover information absent from its distribution.
For example, the states (|0⟩ + |1⟩)/√2 and (|0⟩ − |1⟩)/√2 both give 50/50
counts in the computational basis. Apply a Hadamard first and the two states
give 0 and 1 respectively. See [IBM's discussion of phase](https://quantum.cloud.ibm.com/learning/en/courses/basics-of-quantum-information/quantum-circuits/limitations-on-quantum-information).

| Claim | Appropriate evidence | Limit |
| --- | --- | --- |
| Prepare this physical state from this input | Compare normalized complex vectors up to one common phase | Says nothing about other inputs |
| Implement this reusable unitary | Compare the entire complex operator, including global phase | Fixed width and parameters, subject to numerical error |
| Return these classical answers | Compute ideal probabilities of the decoded joint outputs | Cannot establish coherence or residual state |
| Preserve information after observing a predicate | Compare outcome probabilities and the conditional quantum states | Requires measurement semantics beyond terminal readout |
| Meet an experimental error target | Choose observables, shots and confidence bounds in advance | Applies to the experiment and noise conditions tested |
| Satisfy a law for every width | Prove a theorem with explicit assumptions and a semantics for the circuit family | Applies to the formal model and the implementation steps linked to it |

**Why basis checks can suffice.** For linear maps, equality of every complex
column implies equality on any superposition by linearity, even when the input
is entangled with an external reference. Checking only output labels, or
allowing an independent phase per column, loses this guarantee. The identity
and Z pass the same basis-label tests. Finite-tolerance comparisons give
numerical evidence for each column, not an exact proof or a dimension-independent
worst-case error bound.

**Why an overall sign matters.** In [the phase lowering](../src/exqueri/runtime.py),
the implementation of inequality uses
`exp(iθ[x ≠ k]) = exp(iθ) exp(−iθ[x = k])`. Dropping the first factor at θ = π
negates the entire block. An isolated call has the same output probabilities.
Under coherent control, only the enabled branch acquires that sign. A control
initially in |+⟩ distinguishes controlled I from controlled −I after a Hadamard.
[Qiskit documents this effect](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.circuit.QuantumCircuit).
[Operator.equiv](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.quantum_info.Operator)
ignores global phase. Compare complex entries directly for a reusable block.

**Why round trips are insufficient.** A broken increment that does nothing
and its generated adjoint still compose to identity. Test the forward mapping
against an independent specification as well as testing inversion.

## What other tools already provide

| Tool | Relevant precedent |
| --- | --- |
| [Q# testing](https://learn.microsoft.com/en-us/azure/quantum/test-quantum-code) and [diagnostics](https://learn.microsoft.com/en-us/qsharp/api/qsharp-lang/std.diagnostics/) | Native tests, qubit assertions, operation comparison and Python test execution |
| [Qualtran](https://qualtran.readthedocs.io/en/latest/simulation/classical_sim.html) | Compares a component's reference classical action with its decomposition. The closest precedent for arithmetic specifications |
| [Cirq](https://quantumai.google/reference/python/cirq/testing) and [PennyLane](https://docs.pennylane.ai/en/stable/code/api/pennylane.ops.functions.assert_valid.html) | Consistency checks across operator representations, decompositions and simulation paths |
| [Qrisp](https://qrisp.eu/general/tutorial/tutorial.html) | Simulator checks that qubits are ready for deletion |
| [Qiskit quantum information](https://quantum.cloud.ibm.com/docs/en/api/qiskit/quantum_info) and [local mode](https://quantum.cloud.ibm.com/docs/en/ibm-quantum-compute/local-testing-mode) | State, operator and channel math, plus integration testing with simulated backends |
| [QuCheck](https://arxiv.org/abs/2503.22641), [pytest-quantum](https://pypi.org/project/pytest-quantum/) and [QUTest](https://arxiv.org/abs/2605.19736) | Generated properties, pytest assertions and native OpenQASM tests respectively |

The opportunity for ExQueri is to combine classical reference functions, typed
registers, phase-sensitive checks and small, reproducible counterexamples in
one pytest workflow. Several ingredients already exist. This survey does not
establish that the combination is unique.

For an AI-assisted workflow, give the implementer an independently reviewed
specification and keep additional cases outside the implementation. Derive
expected results without calling the candidate, its adjoint or the same
predicate evaluator used to generate its gates. Deliberately introduce a wrong
sign, reversed wire order or missing operation to test whether the assertions
can detect it. A passing test can still encode a misunderstood requirement.

## Local performance measurements

The most useful comparison was a batch of **124 complete operator checks**.
For each width 2 through 6, check every marked value. The three batches took
0.3052, 0.3281 and 0.3021 seconds using Aer, and 2.0250, 2.3632 and 2.2877
seconds using Qiskit Operator. Medians were **0.305 s** and **2.288 s**.
These are in-process measurements including reference generation. They exclude
interpreter startup, pytest discovery and any future contract framework overhead.

| Total qubits | Statevector, one input (ms) | Operator, all inputs (ms) | Aer unitary, all inputs (ms) | Storage for one dense operator |
| ---: | ---: | ---: | ---: | ---: |
| 2 | 5.99 | 7.20 | 1.32 | 256 B |
| 3 | 6.58 | 4.70 | 1.51 | 1 KiB |
| 4 | 11.62 | 11.54 | 2.08 | 4 KiB |
| 5 | 21.43 | 21.80 | 2.35 | 16 KiB |
| 6 | 16.54 | 21.93 | 3.12 | 64 KiB |
| 7 | 11.25 | 49.36 | 4.78 | 256 KiB |
| 8 | 18.01 | 280.88 | 8.98 | 1 MiB |
| 9 | 16.16 | 1,336.39 | 23.60 | 4 MiB |
| 10 | 21.08 | 7,802.81 | 97.37 | 16 MiB |

The table gives separate warm medians with **precomputed references**.
Circuit structure matters. At ten qubits, Hadamards on all wires followed by
Z on wire 0 took 237 ms via Operator. Comparing two existing matrices for
that simpler case took 28 ms. Avoid hard timing assertions in CI.

### How to reproduce the workload

- Windows 11, Intel Core i7-11370H, Python 3.13.17, Qiskit 2.6.2,
  Qiskit Aer 0.18.4 and NumPy 2.5.5. The benchmarks ran in memory.
- For width n, let N = 2ⁿ and mark k = N/2 for individual timings. Generalize
  [grover_four](../examples/grover_four.py) to n wires. Apply H on all wires,
  phase π on equality to k, H on all wires, phase π on inequality to zero,
  then H on all wires. Omit measurement. Use **one round** at every width.
- Build the normalized tensor product of n Hadamards independently. Negate
  row k, then reflect each column about its mean by replacing each entry v
  with twice that column's mean minus v. This gives the expected matrix.
  Column zero gives the expected state from zero. The batch reused the initial
  Hadamard matrix within each width.
- Time a fresh ExQueri build, export, simulation and complex comparison
  (`numpy.allclose`, relative tolerance 1e−9, absolute tolerance 1e−10).
  Compare [Statevector.from_instruction](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.quantum_info.Statevector),
  `Operator(circuit).data` and a reused [AerSimulator](https://qiskit.github.io/qiskit-aer/stubs/qiskit_aer.AerSimulator.html)
  with method `unitary`. Append `save_unitary()` to the fresh export and run
  directly with one execution. No sampling or explicit transpilation was needed.
- For individual timings, warm up once, then take the median of five runs
  if warm-up exceeded 15 ms, otherwise fifteen. For the batch, time one
  complete sweep per run including reference generation.

At complex128 precision, an n-qubit vector takes 16 × 2ⁿ bytes and a dense
operator 16 × 4ⁿ bytes. Two eight-bit registers already need **64 GiB** for
one operator, before references and temporaries. A structurally proven
diagonal needs just 2ⁿ entries. A claimed diagonal contract alone cannot
justify ignoring off-diagonal leakage. Enforce limits before circuit export,
which can itself construct exponential diagonals.

## Beyond the first milestone

- **Scale by structure.** For reversible arithmetic, compare classical
  permutations plus phases. Explore bit-vector solvers for fixed widths,
  [Clifford tableaux](https://quantum.cloud.ibm.com/docs/en/api/qiskit/qiskit.quantum_info.Clifford),
  [path sums](https://arxiv.org/abs/2204.14205) and
  [circuit equivalence checking](https://mqt.readthedocs.io/projects/qcec/stable/equivalence_checking.html).
  Check each method's phase convention before using it for controlled blocks.
- **Scratch and measurement.** Require W(|ψ⟩|0⟩) = (U|ψ⟩)|0⟩ on the allowed
  subspace. Resetting entangled scratch can destroy coherence. For parity
  measurement, check that an even Bell state survives. Measuring both bits
  separately returns the same parity but destroys that state. Compare the
  outcome-labelled quantum maps using [measurement semantics](https://quantum.cloud.ibm.com/learning/en/courses/general-formulation-of-quantum-information/general-measurements/formulations-of-measurements)
  and, for small systems, [Choi representations](https://quantum.cloud.ibm.com/learning/en/courses/general-formulation-of-quantum-information/quantum-channels/representations-of-channels).
- **Hardware.** Test interference in suitable bases and joint observables.
  With zero failures in N independent identical trials, the one-sided 95%
  [exact binomial upper bound](https://itl.nist.gov/div898/software/dataplot/refman2/auxillar/exacbino.htm)
  is 1 − 0.05^(1/N). At 1,000 shots that is about 0.30%. Keep noisy tests
  separate from deterministic CI.
- **Formal verification.** Start with a small semantics of recorded operations
  and prove an all-width law such as XOR self-inversion. Then prove that a
  lowering preserves that semantics. A theorem about the specification alone
  leaves the Python builder, Qiskit export, transpiler and device unchecked.
  See [LeanQuantum](https://github.com/inQWIRE/LeanQuantum),
  [QEDIA](https://arxiv.org/abs/2610.17708), [Qbricks](https://arxiv.org/abs/2003.05841)
  and [SQIR/VOQC](https://arxiv.org/abs/1912.02250).
