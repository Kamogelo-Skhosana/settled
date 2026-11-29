# Settled

**Clear agreements. Fair changes. Payments without surprises.**

Settled is an open-source freelancer agreement workspace. It makes the scope, included revisions, deadlines, client review window, scope changes, and payout assumptions visible in one workflow. The UI keeps blockchain details out of the ordinary work steps.

## MVP demo

- Create and save agreements in the browser
- Record scope, amount, currency, deadline, revision allowance, and review window
- Confirm an agreement by writing its SHA-256 fingerprint to Solana devnet using the Memo program
- Propose scope changes with additional fee and timeline; approve or decline them in the demo workspace
- Submit work and start the agreed review window
- Record included revisions and flag an overdue response window without treating silence as acceptance
- Estimate take-home pay using editable exchange rate and fee assumptions
- Record a demo payment status without moving funds

Agreement text and personal details stay in browser storage. Only a hash of the agreement terms is sent in the Solana Memo transaction. A connected Phantom wallet and a small amount of devnet SOL are needed to confirm a transaction. Use devnet only.

## Run locally

```bash
npm install
npm run dev
```

## Stack and current limits

- **Frontend:** Vite and vanilla JavaScript
- **Chain:** Solana devnet, via `@solana/web3.js`; agreement fingerprint stored as a Memo transaction
- **Storage:** browser local storage for the demo; no accounts or shared client workspace yet
- **Payments:** payout estimator only; Pollar, escrow, and actual payment transfers are not connected
- **Exchange rates:** entered by the user; estimates are not live quotes

For a real shared product, add authenticated Supabase storage and invitations, then connect a payment provider after verifying its API, fees, compliance, and hackathon requirements.

## Brand assets

Settled’s vector logo and favicon, PWA app icons, and social preview image live in `public/`.

## Hackathon notes

See [JUDGE_QA.md](JUDGE_QA.md) for the demo script, honest capability boundaries, and answers to likely judge questions. Current track fit: **Best App Overall on Solana**. The build does not currently integrate the Firecrawl, ElevenLabs, Pollar, Byte, Supabase, or Solana Mobile partner products, so do not claim those partner tracks. The Solana devnet record is an agreement fingerprint only; it is not escrow, a payment, or proof of another party's consent.
