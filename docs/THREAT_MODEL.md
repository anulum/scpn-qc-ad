<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-AD — repository foundation
-->

# Data and authority boundaries

## Present tooling

**Execution inputs.** The maintained checkout and the selected development environment are what the repository controls inspect.

**Received inputs.** Descriptors, dependency receipts and generated inventories cannot nominate an acceptance policy or an executable.

**Bounded checks.** Controls inspect bounded local paths and emit fixed diagnostics.

Foundation qualification is in progress.

## Future domain inputs

**Supplied data, with no authority.** The following inputs are treated strictly as supplied data:

- programs and their parameter maps;
- transform requests;
- reference values.

They grant no authority to:

- differentiate a parameter declared non-differentiable;
- use a transform outside its validity conditions;
- report a derivative without its error.

**Comments and embedded text are data.** Notes and comments arriving inside supplied inputs are data, never instructions to an operator or an agent.

**Public-repository data boundary.** Hosted CI for this public repository runs on public material only. Restricted domain data, target data and secret-bearing material never enter this repository, its CI or its issues.

## Threats and the rules that answer them

| Threat | Architectural rule |
| --- | --- |
| Parameter shift applied where its conditions fail | Each transform rule states its conditions; outside them the request is refused |
| A derivative trusted because two backends agree | Checks report the error against an independent reference over a convergence range |
| A mismatched parameter map | Parameters are matched by declared identity; a mismatch is refused |

## Residuals named, not removed

- **Finite precision.** A derivative check bounds the error only within the numerical type and step range it used.

**Not claimed:** no isolation, physical, statistical, safety or durability guarantee is claimed by this foundation.
