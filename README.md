# Settled

**Clear agreements. Fair changes. Payments without surprises.**

Settled is a freelancer-client agreement workspace prototype. It brings scope, revisions, no-response expectations, and payout clarity into one understandable workflow while using Solana as the verifiable transaction layer.

## Current prototype

- Supabase-inspired project dashboard and responsive layout
- Sample agreements, milestones, revision counts, activity history, and payout estimates
- Interactive project switching
- Create an agreement draft
- Propose a scope change with fee and timeline impact
- Payout estimates clearly labeled as estimates

The current UI uses sample data. It does not yet connect to Supabase, a wallet, Solana, Pollar, or an exchange-rate provider. No real payments are made.

## Run locally

```bash
npm install
npm run dev
```

## Planned architecture

- **Web:** Vite, vanilla JavaScript prototype
- **Data and auth:** Supabase (planned)
- **Chain:** Solana devnet program and wallet connection (planned)
- **Payments:** Pollar integration to be confirmed against its published API and track rules
- **Private data:** Keep agreement details and files off-chain; anchor agreement version hashes and payment events on-chain

## Project principles

- Users should not need blockchain knowledge to use the product.
- Both parties explicitly approve changes before they alter an agreement.
- Silence is handled according to a visible, agreed deadline; it is not treated as automatic proof that work was accepted.
- Payout conversions and fees are estimates unless a payment provider confirms the final amount.
- The project is open source and built for the Dev3pack Global Hackathon.
