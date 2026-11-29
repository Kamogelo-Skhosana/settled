# Settled — Judge Q&A and Demo Notes

Use this as a truthful answer sheet. Do not describe Settled as escrow, payment protection, or a multi-user product.

## One-sentence pitch

Settled gives independent freelancers and clients a clear record of the agreed scope, revision limit, deadline, review window, and payout assumptions, so changes and delays are easier to discuss before they become disputes.

## Likely judge questions

### What problem are you solving, and for whom?

Independent freelancers and clients often begin work with vague terms. Settled puts the deliverables, fee, deadline, included revisions, and client review window together in one agreement flow. The initial audience is freelancers who work directly with clients, especially across borders.

### How is this different from Upwork?

Settled is not a marketplace and does not compete on finding clients. The idea is a lightweight agreement and evidence layer for direct freelance relationships, where no platform already standardizes the terms. That positioning is the product thesis; the current demo does not yet support shared client accounts or invitations.

### What is actually on Solana?

When a draft is confirmed, Settled hashes the agreement fields and submits a Memo transaction on Solana devnet. The raw scope and personal details are not put in the Memo. A judge can inspect the devnet transaction from the agreement screen. This demonstrates a tamper-evident fingerprint, not a contract that enforces payment or proves that both parties agreed. A hash is not encryption; do not include sensitive material in agreement terms on the assumption that hashing hides it.

### Why use Solana instead of a normal database?

The demo uses Solana as a public, independently inspectable timestamped record of the fingerprint. The browser database remains the working copy. Today, the chain is evidence of what was fingerprinted; it does not enforce the agreement. A future version could add independently signed approvals and a program for optional milestone escrow, with clear dispute and refund rules.

### Does Settled protect payment or hold escrow?

No. It does not custody funds, transfer money, or guarantee payment. The current payment action records a demo status only. The product should be described as agreement clarity and workflow tracking, not escrow or payment protection.

### Can both freelancer and client approve changes?

The demo has approve and decline controls, but its data is local to one browser. It does not yet authenticate two different people or provide a shared agreement. The UI demonstrates the intended state changes; it is not evidence of independent consent. A production MVP needs authenticated invitations and party-specific signatures before treating approvals as binding.

### How does no-show protection work?

After submitted work, the app shows the review window and flags when the response deadline passes. It lets the freelancer record that a follow-up was sent. Silence is not treated as acceptance, and the app does not automatically release funds or decide a dispute.

### Are revision limits enforced?

The demo counts included revisions against the agreement and tells the user when the allowance is used up. It is a browser-side workflow rule today, not an on-chain or multi-party enforcement mechanism.

### How does cross-border payout clarity work?

The payout preview lets a freelancer enter a currency conversion rate, platform percentage, and withdrawal fee to estimate take-home pay in the agreement currency and ZAR. Rates and fees are user-entered assumptions, not live quotes or a payment-provider guarantee.

### What is working end to end?

A user can create a local agreement draft, connect Phantom, record its fingerprint on Solana devnet, propose and resolve a scope change in the demo, submit work, track the review window and revision count, and record a non-transfer payment status. Agreement data is stored in the current browser.

### What is deliberately not claimed?

- No escrow, custody, or real payment transfer.
- No shared multi-user database, invite flow, or independent client signature.
- No automatic dispute resolution or automatic acceptance when a client is silent.
- No live foreign-exchange quote or verified payout fee.
- No AI, Firecrawl, ElevenLabs, Pollar, Byte, Supabase, or Solana Mobile integration in the current app.

### Which track fits the current build?

The strongest fit among the global categories is **Best App Overall on Solana**. The app is an open-source Solana workflow prototype with a concrete use case and a real devnet Memo transaction. Based on the submitted track list, no partner prize track is currently supported by an actual integration. Do not select a partner track unless that integration is built and shown in the demo. A South Africa local track may also fit if your registration/participation meets that station's rules; confirm eligibility in the event dashboard.

### What user validation do you have?

Do not claim user interviews, customers, or traction unless you have collected them. If time permits, show the flow to at least one freelancer and one client, ask where the terms are unclear, and report their actual feedback without embellishment.

## Three-minute demo path

1. Explain the problem in one sentence: direct freelance work often lacks a shared, clear record of what was agreed.
2. Open a project and point to scope, fee, deadline, included revisions, and the review window.
3. Create or select a draft, connect Phantom, and record the agreement fingerprint on devnet. Show the resulting transaction link.
4. Propose a scope change and show that the changed fee or timeline is pending until the demo approval action.
5. Submit work, show the review deadline, request an included revision, and show the follow-up action for an overdue response. Say explicitly that silence is not acceptance.
6. Show the payout estimate and explain that rates and fees are editable assumptions.
7. Close by naming the next production milestone: a shared agreement with separate party signatures, then optional escrow only after proper dispute handling exists.

## Submission honesty checklist

- Say that current browser-local behavior is a prototype.
- Distinguish the on-chain hash from the off-chain agreement and from actual consent.
- Say no funds move in the current build.
- Show the working devnet transaction and the matching code path.
- State which code/features were added during the hackathon period, if the rules require a build-period contribution.
- Use the partner-track checkboxes only when the required sponsor integration is present.
- Avoid claims of traction or user validation without evidence.
