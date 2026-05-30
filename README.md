# Real estate agency

A starter project for a residential or commercial real estate agency. Six lanes covering listings, buyer side, seller side, property management, marketing, compliance.

## What's in this template

| Directory | What lives here | Agent role |
|---|---|---|
| `listings/` | Active sales + rental listings, vendor / landlord briefs, presentation prep | Listings coordinator |
| `buyer-representation/` | Buyer database, enquiries, inspections, offers, settlement coordination | Buyer's agent |
| `seller-representation/` | Vendor relationships, marketing campaigns, negotiation log, settlement | Seller's agent |
| `property-management/` | Rental portfolio, tenancy agreements, rent collection, maintenance, inspections | Property manager |
| `marketing/` | Brand presence, social, photography, copywriting, market reports | Marketing |
| `compliance/` | Trust account, licences, training, dispute log, NCAT/CTTT matters | Compliance officer |

## Tier-based provisioning

- **Tier 1:** all 6 auto-start.
- **Basic:** `listings/` + `seller-representation/` for sales-focused, `property-management/` + `compliance/` for PM-focused.

## Jurisdictional notes

- Defaults to AU (state-licensed agency, trust accounting requirements per state, Residential Tenancies Act variants). Adapt per jurisdiction.
- **Trust money:** the agent records what the principal has already done. The trust account stays in your existing trust accounting software.

## Suggested first steps

1. `listings/` — current actives + upcoming-to-market.
2. `property-management/` — rent roll.
3. `seller-representation/` + `buyer-representation/` — current vendor + buyer pipelines.
4. `compliance/` — licence renewal calendar, trust audit cycle.

## Privacy

Vendor + buyer + tenant personal data is sensitive. Use IDs / reference numbers in this repo and store full PII in your existing CRM / PM software.

## Customising

Add: `commercial/`, `industrial/`, `auctions/`, `off-the-plan/`, `holiday-letting/`.
