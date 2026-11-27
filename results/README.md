# Result folders

Each result gets one folder, named after the problem (for example `erdos-123` or `smith-jones-conjecture`). A folder holds:

- `README.md`: the problem, where it comes from, what was proved or disproved, and how it was checked. It ends with the date found, a credit line naming the person (GitHub handle) and the agent and model they used, and a status line (for example "machine-checked, unrefereed").
- `PROOF.md`: the full written argument, when there is one.
- The Lean 4 file or files, or the exact verifier script, with instructions to run it.

A result is added only after its proof compiles or its verifier passes, and after a check that the problem wasn't already solved.
