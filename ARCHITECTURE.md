<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-AD — repository foundation
-->

# Architecture

## Current executable surface

The checkout contains:

- repository validation tooling;
- dedicated tests;
- workflow definitions;
- native documentation.

No domain component of SCPN QC AD is implemented yet. The metadata keeps domain capabilities, claims and qualified record formats empty.

## Intended data flow

1. **Declare.** A program declares its parameters, their domains and which may be differentiated.
2. **Select.** A transform is chosen only where its rule holds; an unsuitable scenario is refused with its reason.
3. **Differentiate.** The derivative is computed with its transform, step or shift and numerical type recorded.
4. **Check.** An independent reference gives the error of the derivative over a convergence range.

## Ownership

**This project owns** the planned SCPN QC AD records and their boundary rules.

**Owned elsewhere:**

| Responsibility | Owner |
|---|---|
| budgets and runtime primitives | SCPN QC Core |
| dynamics and solvers | SCPN QC Sim |
| framework bridges and quantum nodes | SCPN QC QNode |

## Interpretation

- **Error, not agreement.** A derivative is trusted by its error against a reference, never by two backends agreeing.
- **Refusal is a result.** An unsuitable transform returns a refusal with its reason, not a number.

Read [the documentation architecture](docs/ARCHITECTURE.md) for the planned records, domain rules and schema identifiers.
