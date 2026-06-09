# Solana Native Subscriptions And Allowances: A Technical Deep Dive

Published for the Superteam Canada subscriptions and allowances track.

## Executive Summary

Solana native subscriptions and allowances create a programmable billing layer for SPL Token and Token-2022 assets without asking users to hand unlimited control to apps or autonomous agents.

The core idea is a **Subscription Authority** PDA for each `(user, mint)` pair. The user's token account approves that PDA as delegate, but the PDA can move funds only when a dedicated on-chain delegation or subscription account says the pull is valid. This is different from a traditional hot-wallet integration: the user can express bounded spending rules on-chain, and the app or AI agent gets only the authority those rules allow.

That makes the primitive useful for three growing markets:

- recurring SaaS payments settled in stablecoins
- capped API budgets for autonomous agents and command-line tools
- marketplace payments where many services need small, repeatable pulls

The most important design point is that subscriptions and allowances are not one feature. They are a family of composable controls:

- **Fixed delegation**: one-time allowance up to a total cap, optionally expiring.
- **Recurring delegation**: per-period allowance that resets on a schedule.
- **Subscription plan**: merchant-published terms accepted by subscribers and collected by the merchant or approved pullers.

Together, they give developers enough structure to build real billing UX while still keeping spend limits visible and enforceable.

## Architecture

The subscriptions program uses a Subscription Authority account as the shared enforcement layer.

```mermaid
flowchart LR
  User["User wallet"] -->|approves u64::MAX delegate| SA["Subscription Authority PDA"]
  SA --> Fixed["Fixed Delegation PDA"]
  SA --> Recurring["Recurring Delegation PDA"]
  SA --> Sub["Subscription Delegation PDA"]
  Merchant["Merchant"] --> Plan["Plan PDA"]
  Plan --> Sub
  Fixed -->|transfer_fixed| Receiver["Receiver ATA"]
  Recurring -->|transfer_recurring| Receiver
  Sub -->|transfer_subscription| Receiver
```

The `u64::MAX` approval can look scary in isolation, but it is not the application's spend budget. The Subscription Authority can only move tokens after the program validates the relevant delegation account:

- Is the delegation still alive?
- Is the destination allowed?
- Is the amount inside the cap?
- Is the current period eligible for another pull?
- Do the subscription terms still match the subscriber's snapshot?

This means the approval is broad at the token-program layer but narrow at the subscriptions-program layer.

## Direct Allowances

Direct allowances are best when a user knows the counterparty and wants to bound its spending.

### Fixed Delegation

A fixed delegation is the simplest safe pattern for AI agents. A user can authorize an agent to spend up to a fixed amount before a deadline.

Example:

- user authorizes a research agent
- cap is `15 USDC`
- expiry is seven days
- receiver must be the API provider treasury

If the agent is compromised, the damage is limited to the unused allowance. The user does not need to rotate their entire wallet or revoke a broad API key.

### Recurring Delegation

A recurring delegation is better for quotas:

- `2 USDC per day` for weather API calls
- `10 USDC per week` for data enrichment
- `100 USDC per month` for a warehouse connector

The key difference is accounting. Instead of one total allowance, the program tracks spending inside the current period and resets the available amount when the next period begins.

## Subscription Plans

Subscription plans add a merchant-managed billing primitive on top of the same authority model.

A merchant publishes a plan with:

- token mint
- amount
- period length
- metadata URI
- optional end timestamp
- optional pullers
- optional destination restrictions

Subscribers then accept the plan. The program snapshots the core terms into the subscriber's `SubscriptionDelegation` PDA. That snapshot matters because it prevents a "ghost account" style attack where a merchant tries to alter pricing after users have subscribed.

The merchant can update mutable plan controls such as status, end date, pullers, or metadata URI, but core billing terms are not silently mutable for existing subscriptions.

## Why This Matters For Agents

Autonomous agents need a money interface that is safer than "give the agent a funded wallet" and more flexible than "make the user approve every tiny call."

Subscriptions and allowances create that middle ground:

1. The user subscribes to a trusted service tier.
2. The user delegates a smaller budget to an agent.
3. The agent consumes service calls within that cap.
4. The merchant collects subscription fees on schedule.
5. Any abnormal spend is blocked by the program's cap or period logic.

```mermaid
sequenceDiagram
  participant User
  participant Agent
  participant API as Data API
  participant Program as Subscriptions Program

  User->>Program: subscribe(plan terms)
  User->>Program: createFixedDelegation(agent, 15 USDC, 7 days)
  Agent->>API: request enriched market report
  API->>Program: transferFixed(invoice amount)
  Program-->>API: transfer only if cap and destination are valid
  API-->>Agent: response
```

This is especially useful for command-line tools and AI workflows. A developer can let a CLI pay for one-off services without keeping a high-value signing key online.

## Tradeoffs

### Benefits

**Spend is explicit.** Users can inspect allowance caps, periods, expiry, and destinations.

**Merchants get repeatable billing.** A merchant can publish one plan and let many users subscribe.

**Agents get autonomy without custody.** The agent can act within the user's rules but cannot exceed them.

**Rent can be reclaimed.** Closing delegation and plan accounts can return rent to the payer.

**SPL Token and Token-2022 are both supported.** This matters as more stablecoin and payment assets use Token-2022 features.

### Costs And Constraints

**Users still need enough SOL for account creation and transaction fees.** The official repository lists rent costs for authority, delegation, and plan accounts. UX should make that visible.

**Merchants must design around immutable billing terms.** Changing price generally means publishing a new plan lifecycle rather than mutating old subscribers.

**Indexing matters.** Wallets and dashboards need to surface active allowances clearly, or users will forget what they authorized.

**Transfer hooks are sensitive.** The program rejects configured Token-2022 transfer hooks because a third-party hook could alter transfer semantics. That is a conservative and appropriate security choice, but builders need to know it.

**Social recovery and multisig flows need extra UX.** Teams using Squads, Swig, or other smart wallets should treat subscription approval as a treasury policy decision.

## Canadian Use Cases

Superteam Canada asked for Canadian relevance. Here are four practical examples.

### Shopify App Developers

Shopify's app ecosystem includes many usage-based SaaS tools. A Solana-native subscription can let a merchant pay for an AI catalog optimizer in stablecoins while granting the optimizer a fixed allowance for external enrichment calls.

The app gets predictable revenue. The store owner gets a visible cap.

### Lightspeed Commerce Integrations

Lightspeed serves retailers and restaurants that often pay for add-on services. A restaurant analytics plugin could use subscription plans for monthly access and recurring allowances for per-location report generation.

The destination restriction feature is useful here because payments should go only to approved service treasuries.

### Dapper Labs And Consumer Apps

Vancouver's Dapper Labs helped popularize consumer crypto UX. Consumer apps can use allowances to make small recurring pulls feel safe. For example, a fan app could authorize a fixed budget for premium data, creator drops, or agent-assisted collection recommendations.

### Figment And Infrastructure Operators

Toronto-based Figment operates staking and infrastructure services. Infrastructure dashboards could use subscriptions for recurring access tiers, while delegating limited spend to bots that buy monitoring, alerting, or data indexing tasks.

## Implementation Notes

The official TypeScript SDK exposes instruction builders such as:

- `getCreateFixedDelegationOverlayInstructionAsync`
- `getCreateRecurringDelegationOverlayInstructionAsync`
- `getCreatePlanOverlayInstructionAsync`
- `getSubscribeOverlayInstructionAsync`
- `getTransferSubscriptionOverlayInstructionAsync`

A typical merchant plan flow looks like this:

```ts
const createPlanIx = await getCreatePlanOverlayInstructionAsync({
  owner: merchantSigner,
  programAddress,
  mint: usdcMint,
  tokenProgram,
  planId,
  amount: 49_000_000n,
  periodHours: 24n * 30n,
  endTs: 0n,
  metadataUri: 'https://example.com/plan.json',
  destinations: [merchantTreasury],
  pullers: [billingWorker],
});
```

A subscriber flow then accepts expected terms:

```ts
const subscribeIx = await getSubscribeOverlayInstructionAsync({
  subscriber,
  merchant,
  programAddress,
  tokenMint: usdcMint,
  planId,
  expectedAmount: 49_000_000n,
  expectedPeriodHours: 24n * 30n,
  expectedCreatedAt,
  expectedSubscriptionAuthorityInitId,
});
```

For AI agents, a fixed allowance can be added separately:

```ts
const allowanceIx = await getCreateFixedDelegationOverlayInstructionAsync({
  delegator: subscriber,
  delegatee: agentWorker,
  programAddress,
  tokenMint: usdcMint,
  tokenProgram,
  nonce: 1n,
  amount: 15_000_000n,
  expiryTs,
});
```

This separation is the core product insight. The user's subscription relationship with the merchant does not need to be the same as the user's spend budget for the agent.

## Best Practices

1. Show users every active allowance and subscription in plain language.
2. Prefer destination restrictions for merchant billing.
3. Use short expiries for AI-agent fixed delegations.
4. Create new plan IDs for price changes instead of surprising existing subscribers.
5. Monitor stale subscriptions and closed authorities.
6. Offer a one-click revoke path.
7. Avoid asking agents to custody private keys.

## Conclusion

Solana native subscriptions and allowances are not just a recurring-payment feature. They are a programmable spending-control layer for stablecoin commerce.

The best early use cases will combine:

- merchant-published plans for predictable billing
- fixed or recurring delegations for bounded automation
- dashboards that make active spend permissions easy to audit

For AI agents, this primitive is particularly timely. It lets developers build autonomous workflows that can pay for useful work while keeping the user's maximum loss small, visible, and revocable.

## References

- Solana subscriptions announcement: <https://solana.com/news/subscriptions-and-allowances>
- Official subscriptions repository: <https://github.com/solana-foundation/subscriptions>
- Subscription plan docs: <https://solana.com/docs/payments/subscriptions/subscription-plan>
- Program ID: `De1egAFMkMWZSN5rYXRj9CAdheBamobVNubTsi9avR44`
