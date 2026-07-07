# Knowledge Commit Protocol

A Knowledge Commit records how repository changes increase reusable knowledge.

## Required Fields

- Commit ID
- Date
- New Evidence
- Knowledge Asset ID
- Related RFC
- DNA Update
- KCL Before
- KCL After
- Impact

## Example

Knowledge Commit: KA-000031

New Evidence: EV-000044
Related RFC: RFC-000052
DNA Updated: DNA-000018
Confidence: KCL4 -> KCL5
Impact: Pattern field validated and promoted to standard candidate.

## Rule

If a change affects the architecture, workflow, standard, evidence base, or reusable knowledge, it must update DNA and KAR.
