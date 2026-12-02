<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN-QC-AD — repository construction preview
-->
# Repository boundary

Status: proposed construction profile.

Automatic differentiation of supported classical and quantum programs, native transform rules, gradient transport and independent derivative checks.

Differentiate a named device-model objective in the existing native and Python profiles. Keep the residual and the derivative in the same unit and frame.

Acceptance requires this independent check: Use central differences across a convergence range and parameter shift only where valid. Refuse unidentifiable or non-differentiable parameters; expose reference error, not just backend agreement.
