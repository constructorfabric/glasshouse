# Glasshouse user stories: Signatory

## The role

1. The signatory is the person allowed to sign the NDA and IP terms for a company (glossary, section 2). It may be the company admin, or another person the company names.
2. They sign the company NDA and IP terms, re-sign when the vendor publishes a new version, and see the company's signed documents.
3. The signatory needs no Construct Browser and holds no access to repos, workspaces, stagings or code.

Priorities: P1 = Phases 0–1, the minimum for a company to deliver its first feature; P2 = Phase 2; P3 = later.

Source: Glasshouse implementation proposal (a-t-13595-implementation-proposal.md).

## Scenarios

| # | Scenario | Stage | Priority |
|---|---|---|---|
| 1 | Sign the company NDA and IP terms | Onboard | P3 |
| 2 | Re-sign when the vendor publishes a new version | Govern | P3 |
| 3 | See the company's signed documents | Govern | P3 |

## 1. Sign the company NDA and IP terms — Onboard — P3

### SG-1 Sign the company agreements outside Glasshouse

As a signatory, I want to sign the company NDA and IP terms with the vendor, so that the vendor can provision the company in Glasshouse.

Acceptance criteria:

1. The signatory signs the company NDA and IP terms outside Glasshouse.
2. The vendor's account manager receives the signed documents outside Glasshouse.
3. Glasshouse has no signing page, no agreement template and no record of the signature.
4. Signing needs no Glasshouse sign-in and no Construct Browser.
5. The company has no access to Glasshouse until the account manager, having received the signed documents, triggers the company's provisioning.

## 2. Re-sign when the vendor publishes a new version — Govern — P3

### SG-2 Re-sign a new version of the agreements

As a signatory, I want to re-sign the company NDA or IP terms when the vendor publishes a new version, so that the company's agreements with the vendor stay current.

Acceptance criteria:

1. The signatory receives the new version from the vendor outside Glasshouse.
2. The signatory signs the new version outside Glasshouse, and the vendor's account manager receives it outside Glasshouse.
3. Glasshouse has no signing page for the new version and records no re-signing.
4. Re-signing needs no Glasshouse sign-in and no Construct Browser.

Open questions:

1. Does a company that has not re-signed by the vendor's deadline lose its access in Glasshouse? If so, who suspends and restores that access in Glasshouse?

## 3. See the company's signed documents — Govern — P3

### SG-3 See the company's signed documents

As a signatory, I want to see the documents the company has signed, so that I can check which versions are in force.

Acceptance criteria:

1. The signatory sees the company's signed NDA and IP terms outside Glasshouse, with the version of each.
2. After a re-signing (SG-2), the signatory also sees the signed new version.
3. Glasshouse holds no copy of the signed documents and shows none.
4. Seeing them needs no Glasshouse sign-in and no Construct Browser.

Open questions:

1. The scenario implies the signed documents are seen somewhere. Should Glasshouse show a company its signed documents, although it records no agreements? If so, who puts them in?
2. If Glasshouse shows them, where does the signatory see them, given that the signatory has no Construct Browser and the company portal opens only in Construct Browser?
3. Outside Glasshouse, who keeps the signed copies for the signatory to see: the vendor, the company, or both?
