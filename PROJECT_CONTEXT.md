# Project context

## Objective

Develop a rigorous working note explaining how two-qubit XEB and
speckle-purity benchmarking can estimate the purity-limited fidelity
of a CZ gate.

## Established interpretation

- One XEB cycle contains a random single-qubit layer followed by CZ.
- XEB decay measures total cycle error.
- Square-root purity decay estimates the state-mixing component under
  the driven randomized circuit.
- The directly measured purity parameter applies to the complete XEB
  cycle, not CZ alone.
- A CZ-only estimate requires removing the independently characterized
  single-qubit-layer contribution.
- The result should be called a “CZ purity-limited fidelity” or
  “driven incoherent-error limit.”
- It must not automatically be identified with the fundamental T1/T2
  limit.
- Slowly varying coherent errors can appear incoherent after averaging.

## Working style

The user and agent are collaboratively reviewing the physics,
derivations, terminology, and presentation. Changes should be made
directly to `xeb-purity-limit.md` and reviewed through Git diffs.