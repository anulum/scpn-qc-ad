<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-AD — repository foundation
-->

# SCPN QC AD

SCPN QC AD is being built as the automatic differentiation of the SCPN quantum computing repositories, with explicit transform rules and independent checks of every derivative. Its current executable surface is repository validation tooling. It has no differentiate or verify command, no registered record format and no computed derivative.

A transform is used only where its conditions hold, and a derivative is trusted by its error against a reference.

SCPN QC AD is part of the **SCPN Quantum Computing Systems** group (SCPN-QUANTUM-COMPUTING-SYSTEMS). The [group and project map](https://github.com/anulum/scpn-quantum-control/blob/main/docs/ecosystem.md) shows the group's repositories, their dependencies and where this repository sits.

Read [Architecture](ARCHITECTURE.md), [validation tooling](validation-tooling.md), [data boundaries](THREAT_MODEL.md) and the [repository boundary decision](adr/0001-repository-boundary.md).
