<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-AD — repository foundation
-->

# Decision: keep automatic differentiation and its checks in SCPN QC AD

## Context

Derivatives are used by simulation, quantum nodes and control alike. Each computing them its own way produces results that cannot be compared or checked. One package with explicit transform rules and independent checks gives every consumer the same derivative and the same evidence of its error.

## Decision

**What SCPN QC AD owns:**

- differentiable program;
- transform rule;
- derivative result;
- derivative check;
- unsuitable scenario.

**What it imports:** only SCPN QC Core, for budgets and runtime primitives; it needs no framework beyond NumPy.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| budgets and runtime primitives | SCPN QC Core |
| dynamics and solvers | SCPN QC Sim |
| framework bridges and quantum nodes | SCPN QC QNode |

## Consequences

**What can be qualified now:** repository governance and validation tooling, before domain code exists.

**What it cannot qualify:** unimplemented schemas, checks or records.

**Architectural consequences:**

- Every derivative carries the transform and step that produced it.
- Unsuitable scenarios are recorded and tested as refusals.
- A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.
