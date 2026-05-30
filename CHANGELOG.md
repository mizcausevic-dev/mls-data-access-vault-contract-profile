# Changelog

All notable changes to the MLS + Mortgage Data Access Vault Contract Profile.

## [0.1] — 2026-05-29

### Added

- Initial draft profile (`profile.json`).
- RESPA 12 CFR Part 1024 — 5 protected categories (Loan Estimate fields, Closing Disclosure fields, Settlement-Services-Provider list, Affiliated Business Arrangement disclosures, Escrow account records).
- ECOA Reg B 12 CFR Part 1002 — 6 protected categories (race/ethnicity government monitoring, sex government monitoring, credit application data, adverse action notice records, appraisal + valuation record, co-applicant information).
- Fair Housing Act 42 USC §3601 — 2 protected categories (protected-class self-identification, reasonable-accommodation request).
- MLS member access (NAR + 2024 Settlement) — 3 categories (MLS listing content, buyer-agent compensation, showing history).
- GLBA 16 CFR Parts 313 + 314 — 1 category (non-public personal information NPPI).
- Seven-doctrine `consent_basis_taxonomy` covering RESPA-required disclosure, ECOA written application, Fair Housing-required collection, MLS member-vendor access, consumer explicit opt-in, GLBA Financial Privacy Rule, judicial order or subpoena.
- Deletion-proof convention pointing at `/.well-known/keys/retention-signer.json` for ed25519-signed deletion receipts.
- Canonical example: Pacific Coast Mortgage Holdings' approval-with-conditions for VendorR LoanDecision v5.2 across CA/OR/WA/NV with quad consent basis + 10 vault targets + 6 retention envelopes + no-autonomous-adverse-action governance condition.
- Standing public-language guardrail embedded in `profile.json.language_guardrail`.

### Not yet

- State-by-state mapping — California DBO, Oregon OLO, Washington DFI, Nevada Mortgage Lenders Division, New York DFS, Texas Department of Savings + Mortgage Lending, Illinois IDFPR, etc. Currently the profile names the federal floor + NAR settlement; state-tracker repo (`state-real-estate-ai-disclosure-tracker`) carries the per-state field requirements separately.
- Non-residential / commercial real estate extensions (Phase 2 — current scope is residential mortgage + MLS).
- Title-search + chain-of-title specific extensions (planned via `title-chain-evidence-incident-card-profile` sibling).
- Spanish + multi-language disclosure-form translation references (Phase 2).
