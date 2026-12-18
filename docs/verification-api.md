# ExQueri verification API proposal

**Status — proposed.** None of the verification names below are exported
yet. See the [implemented language](implementation.md), [research and
benchmarks](verification-research.md) and [implementation plan](verification-plan.md).

The developer supplies an independent description of the intended behaviour.
A test chooses concrete register widths and static arguments. ExQueri builds
the candidate once, derives the expected results from the contract and reports
exactly which claim it checked. Use ordinary pytest discovery and parameterization.

The examples share the imports in the first snippet. Once implemented,
run them from the repository root with `uv run --locked python -m pytest`
so the local `examples` directory is importable.

## Start with a phase oracle

```python
from math import pi

import pytest
import exqueri as xq


def expected_mark(x, marked):
    return pi if x == marked else 0.0


mark_spec = xq.contract.phase(expected_mark)


@mark_spec
@xq.unitary
def mark(x, marked):
    xq.phase(pi * (x == marked))


@pytest.mark.parametrize("marked", range(8))
def test_mark(marked):
    xq.verify(mark, x=xq.spec.uint(3), marked=marked)
```

The reference receives ordinary Python label values. The candidate receives
a register handle and an ordinary Python integer. In each pytest case, the
verifier checks all eight input columns and all eight output rows. The
parameterization covers eight different static choices, for 64 input columns
in total. No one has to write a matrix or select a simulator.

A test can also supply the contract separately. For example, remove
`@mark_spec` from the definition and keep the reference in the test suite.

```python
def test_six():
    xq.verify(mark, contract=mark_spec, x=xq.spec.uint(3), marked=6)
```

These forms share one implementation. An explicit contract takes precedence
for that call and leaves any attached contract unchanged. Keep the independent
test form available for reviewing AI-generated code or testing third-party
operations. Attaching a contract must preserve the decorated object's identity,
signature, metadata, call behaviour and eligibility for `xq.adjoint`. An adjoint
needs its own specification. Never silently reuse the forward contract.

## Three contracts for the first milestone

| Contract | Target | Assertion |
| --- | --- | --- |
| `xq.contract.phase(expected)` | `@xq.unitary` | For every label v, the output is exactly that label times exp(i × expected(v)), within numerical tolerance |
| `xq.contract.preparation(initial=..., expected=...)` | `@xq.unitary` | From one basis input, prepare the specified joint physical state up to one overall phase |
| `xq.contract.distribution(expected)` | `@xq.program` | The probabilities of the complete declared Python outputs match the reference |

### Phase

The reference returns finite real radians. Compare complex multipliers so
angles differing by 2π agree. Require zero amplitude off the expected label.
Retain the overall phase of the block, including when the logical operation
has a constant phase. This allows later coherent control. An isolated state
comparison or a round trip through the generated adjoint would miss some bugs.

### Preparation

```python
from math import sqrt


@xq.unitary
def prepare_plus(b):
    xq.h(b)


def test_plus():
    plus = xq.contract.preparation(
        initial=(0,),
        expected={(0,): 1 / sqrt(2), (1,): 1 / sqrt(2)},
    )
    xq.verify(prepare_plus, contract=plus, b=xq.spec.bit())
```

Use tuples of register labels in declaration order, including for one register.
The mapping contains complex amplitudes. Omitted entries mean zero. Validate
tuple arity, label ranges, finite values and normalization. Reject an invalid
reference instead of normalizing it silently. Compare after aligning one
common phase using a nonzero reference component. A sign change on just one
component of the example must fail. A common sign change passes.

This test makes no claim about other inputs or the unitary's phase under
control. Use a full transformation contract for those claims.

### Distribution

For the existing [eight-item search](../examples/grover_eight.py) with two
rounds and one marked item, the final amplitudes under the proposed diffusion
convention are 11/(8√2) on the marked item and −1/(8√2) elsewhere. Squaring
their magnitudes gives a normalized distribution.

```python
from examples.grover_eight import grover_eight


def expected_search(marked):
    return {i: (121 if i == marked else 1) / 128 for i in range(8)}


def test_search():
    xq.verify(
        grover_eight,
        contract=xq.contract.distribution(expected_search),
        marked=6,
    )
```

For [four items](../examples/grover_four.py), the corresponding reference
is `lambda marked: {marked: 1.0}`. A deterministic output is a distribution
concentrated on one value. A separate `output` shorthand can wait.

The callback receives the program's static arguments. Its mapping keys are
decoded Python results, including nested tuples. Values are finite, nonnegative
probabilities summing to one within tolerance. Compare the union of actual and
expected keys, assigning zero to omitted outcomes. Preserve joint correlations
and repeated handles. If the program measures one fair bit and returns it
twice, the only valid outputs are (0, 0) and (1, 1), each with probability ½.

This contract only checks the observable output. It cannot distinguish
implementations that agree on that output but leave different quantum states.

## Binding and comparison rules

These are suggested defaults for a first implementation.

- `xq.spec.bit()` and `xq.spec.uint(width)` describe fresh, disjoint registers.
  They allocate nothing until verification. Use the same width rules as
  `xq.uint`. Bind by the original function signature and apply defaults.
  Other values, including integers like `marked`, are static. A program builds
  its own registers and accepts only static inputs.
- For a unitary, allocate registers in parameter declaration order regardless
  of keyword order. The first occupies the least significant wires. A two-bit
  word of value 1 followed by a flag of value 1 has packed index 5. Replace
  register descriptors with integer labels for the phase reference. Pass
  static parameters through unchanged. Keep bit and one-bit word descriptors
  distinct when building the actual circuit.
- Start with named parameters, including keyword-only parameters. Reject
  unsupported signatures or colliding verifier keywords such as `contract`
  explicitly. Callbacks should be deterministic and free of side effects.
  Decoration must never execute a builder or reference.
- Compare finite values elementwise with an initial absolute tolerance of
  1e−10 and relative tolerance of 1e−9, matching the benchmark. Use the
  expected value as the reference. Report tolerances and maximum absolute
  error. Exhaustive numerical agreement at one width is not a formal proof.
- Limit dense operators to eight qubits in total by default. Estimate
  working memory before export and apply a separate budget to statevectors,
  output enumeration and any exponential gate lowering. Report the requested
  size and limit when the check cannot run. Never turn an exhaustive request
  into sampled evidence without explicit agreement.

## Results and counterexamples

On success, return a small structured report. Include the function, contract
kind, bound case, verification method, covered inputs, phase convention,
tolerances and maximum error. On mismatch, raise an `AssertionError` subclass
carrying the same data plus a reproducible witness. For phase checks, inspect
packed input columns in ascending order. Identify the first failing column,
expected and observed complex entries, and any unexpected output label with
amplitude exceeding tolerance. Avoid reporting a phase for a zero amplitude.

For example, omitting the phase operation on a three-bit word with
`marked=6` would produce this diagnostic.

```text
FAIL mark  (phase, full operator, 3 qubits)
Input x = 6 (110), marked = 6
Output label 6  expected −1, observed +1
The label is correct. Its amplitude has the wrong sign.
```

Invalid specifications, incompatible targets, resource limits and simulator
errors need distinct diagnostics. None should produce a successful report.
A distribution failure should identify the decoded outcome and both probabilities.

## Future extensions

1. With reversible updates, add a permutation contract returning all output
   labels in input declaration order. For three-bit addition a classical
   reference is `lambda a, b: (a, (a + b) % 8)`. Verify bijectivity on the
   full domain and amplitude +1 on the expected output. Bind widths in
   ordinary Python closures until a metadata API is justified.
2. Add XOR, general unitary and equivalence contracts as use cases arise.
   Restricted domains must name the subspace covered. Distinguish preserving
   a computational label from preserving an entire quantum state.
3. Consider generated width/parameter domains, shrinking counterexamples,
   property testing and symbolic or formal strategies after explicit pytest
   cases work. Expose the guarantee and coverage of each strategy. Keep
   automatic discovery, hardware statistics and proof tooling out of v1.
