# Architecture — Meesh & Steven wedding site

- `index.html`: standalone HTML/CSS/JavaScript entry point, including the existing access gate and responsive layout.
- `save-the-date.png`: checked-in visual asset. Keep image rights and guest privacy in mind.
- No package manifest, application server, database or test suite is present in the reviewed main tree.
- The public repository and a client-side gate are not a strong confidentiality boundary. Do not add sensitive guest details, plaintext private content or credentials. Preserve noindex behavior; it is not access control.

## Invariants

Preserve the existing password gate, encrypted content and mobile design. Never disclose passwords, private event details or guest information in public docs. Do not change DNS or publishing configuration without approval.

For current delivery status see [STATUS.md](STATUS.md). Update this page when responsibilities, data flows or dependencies materially change. Avoid treating open proposals as implemented architecture.
