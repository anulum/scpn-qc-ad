<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-AD — repository foundation
-->

<p align="center">
  <img src="docs/assets/scpn_qc_ad_header.png" width="1280" alt="SCPN QC AD — forward evaluation and reverse derivatives traverse the same computational graph">
</p>

# SCPN QC AD

[![Repository correctness](https://github.com/anulum/scpn-qc-ad/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-qc-ad/actions/workflows/ci.yml)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24981622.svg)](https://doi.org/10.5281/zenodo.24981622)

SCPN QC AD is being built as the automatic differentiation of the SCPN quantum computing repositories: derivatives of supported classical and quantum programs, with native transform rules and independent checks of every derivative. It covers:

- finite differences, parameter shift, custom and implicit derivatives and Wirtinger derivatives of complex parameters;
- vectorised evaluation and the optimisers built on these derivatives;
- the register of scenarios for which a transform is unsuitable, and why;
- independent derivative checks that report the error against a reference, not only agreement between backends.

SCPN QC AD is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

**What this checkout holds:** repository validation tooling and documentation only. Full foundation qualification is in progress.

There is no differentiate or verify command, no registered record format, and no computed derivative or derivative check.

**What does not exist yet:**

- a differentiation transform or its CI;
- a derivative result or check record;
- a register of unsuitable scenarios;
- a registered record schema;
- any source moved from SCPN Quantum Control.

## Boundary

**What this project owns:**

| Record | Scope |
|---|---|
| Differentiable program | A program with its declared parameters, their domains and which of them may be differentiated |
| Transform rule | One derivative rule: what it applies to, its assumptions and its step or shift |
| Derivative result | A computed derivative with the transform, parameters and precision it used |
| Derivative check | An independent comparison of a derivative with a reference |
| Unsuitable scenario | A case in which a transform must not be used, with the reason |

**Static imports:** only SCPN QC Core, for budgets and runtime primitives; it needs no framework beyond NumPy. A dependency between the group's repositories is a pinned local release (a wheel and its digest), never a sibling path or an editable install, and it points one way only.

**Records read without importing their code:**

| Source | Records consumed |
|---|---|
| SCPN Quantum Control releases | existing derivative outputs at a pinned release, by digest, for parity checks |

**Downstream:** SCPN QC Sim, SCPN QC QNode and SCPN QC Control import it; differentiable-programming users outside the group can use it with NumPy alone.

**Explicit non-claims and operating boundaries:**

- Parameter shift is used only where its conditions hold; elsewhere the transform is refused, not approximated silently.
- A non-differentiable or unidentifiable parameter is refused.
- Agreement between two backends is not evidence of a correct derivative; the error against a reference is.
- Source moves here from SCPN Quantum Control only through a reviewed, history-preserving extraction with a written rollback plan.

## Current tooling

Repository controls inspect:

- metadata and source attribution;
- workflows and dependency alignment;
- native documentation and repository inventory;
- preflight orchestration.

Metadata declares architecture-only maturity with empty implemented domain capability and claim inventories.

- Use the exact environment in [Contributing](CONTRIBUTING.md).
- Full CI and preflight belong in CI or in an explicitly admitted pre-push environment.
- See [Validation](VALIDATION.md) for the maintained validation scope.

## Intended evidence

Every derivative will be checked against central differences over a convergence range and, where parameter shift is valid, against parameter shift, and every check will report its error against the reference.

None of the planned record schemas is registered or qualified by this foundation.

## Documentation and support

Read [Architecture](ARCHITECTURE.md), [support](SUPPORT.md), [security reporting](SECURITY.md) and [citation metadata](CITATION.cff).

Every release's source archive is deposited on Zenodo under the concept DOI [10.5281/zenodo.24981622](https://doi.org/10.5281/zenodo.24981622), which resolves to the newest version.

**Not claimed:**

- a hosted service or a released package;
- a public CI status;
- a computed derivative, a transform rule or a derivative check.

## Licence

Source is licensed under [AGPL-3.0-or-later](LICENSE). A commercial licence is available through the contact in [NOTICE](NOTICE.md).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/brand/anulum_aaa_transparent.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-12-02. Requests for permission: contact the
rightsholder through the contact listed in this repository.
