<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-AD — repository foundation
-->

# Repository architecture

## Current executable tooling

**What it contains:** the repository's metadata, source-provenance, workflow, dependency-alignment, documentation, inventory and preflight controls.

**What each control does:** it inspects its fixed, declared local scope.

**What received metadata cannot do:** select another acceptance policy or grant domain authority.

Foundation qualification is in progress.

## Intended domain boundaries

| Record | Responsibility | Required evidence |
| --- | --- | --- |
| Differentiable program | A program with its declared parameters, their domains and which of them may be differentiated | Parameter map and domains |
| Transform rule | One derivative rule: what it applies to, its assumptions and its step or shift | Validity conditions stated with the rule |
| Derivative result | A computed derivative with the transform, parameters and precision it used | Transform identity, step or shift, numerical type |
| Derivative check | An independent comparison of a derivative with a reference | Reference, error and convergence range |
| Unsuitable scenario | A case in which a transform must not be used, with the reason | Refusal case and its test |

## Isolation

- **NumPy only.** The package depends on no machine-learning framework.
- **No hidden steps.** Every step size and shift is part of the recorded result.
- **Dependencies.** A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

## Planned record schemas

- `scpn_qc_ad.differentiable_program.v1`
- `scpn_qc_ad.transform_rule.v1`
- `scpn_qc_ad.derivative_result.v1`
- `scpn_qc_ad.derivative_check.v1`
- `scpn_qc_ad.unsuitable_scenario.v1`

These are planned identifiers. None of them is registered or qualified here.

Read [validation tooling](validation-tooling.md) for the executable repository interfaces.
