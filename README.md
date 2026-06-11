# Trustline Onboarder

Receive any Stellar asset in one step. No manual trustline, no XLM held by the user.

Trustline Onboarder is an open standard plus a production reference implementation that lets any exchange, broker, wallet, or issuer put a Stellar asset into a brand-new user's hands in a single, sponsored action. It is being submitted to the Stellar Community Fund (SCF #44, RFP track) against the Trustline Onboarder RFP.

## The problem

On Stellar, an account cannot hold or receive a non-native asset until it has a trustline for that asset, and each trustline locks a 0.5 XLM reserve. For a first-time user this is a hard stop: a withdrawal from an exchange, or a payout from an app, fails or stalls until the user separately funds an account and manually adds a trustline per asset. For regulated and RWA issuers, classic assets also need an authorization layer to be MiCA-compliant. Point tools exist (Stellar Light, eurcv.theaha.co) but there is no shared standard, so every team re-solves the same friction.

## What this delivers

1. **A standard** (submitted as a CAP/SEP, built on CAP-73) for trustline-free, sponsored asset onboarding that custodians, wallets, exchanges, and issuers can implement predictably.
2. **A reference implementation**: issuer-side authorization tooling plus a recipient-side "Welcome to Stellar" activation page.
3. **An SDK** (`activate`, `getActivationStatus`, `authorizeTrustline`) that builds the sponsored, batched transactions client-side.
4. **Adapter integrations** with at least one wallet and one exchange/broker.
5. **A Claude Code integration skill** (adoption multiplier, beyond RFP scope) that lets an AI coding agent wire the SDK, the sponsorship flow, and the activation page into any integrator codebase in minutes.

## Properties

- **Non-custodial.** Keys are signed client-side or by the integrator's own issuer service. The Onboarder never holds keys.
- **Permissionless.** Any integrator runs its own sponsor account and (optionally) its own RPC node. No central service is required for the standard to function.
- **Stellar-native.** The whole deliverable is Stellar protocol mechanics (CAP-73, CAP-33, claimable balances). There is no off-chain equivalent.
- **MiCA-aware.** The authorization layer makes compliant classic-asset issuance practical.

## Status

| | |
|---|---|
| Stage | Architecture complete; implementation begins on award |
| Track | SCF #44, RFP (Developer Tooling) |
| License | Apache-2.0 / MIT (planned), built in the open |
| Standard | to be filed as a SEP referencing CAP-73 |
| Traction | operator's record: https://dune.com/token_tails/token-tails |

---

The rest of this page is the full architecture, in enough detail to implement against. It assumes familiarity with Stellar accounts, trustlines, reserves, fee-bump transactions, and the Soroban Asset Contract (SAC).

## 1. Architecture overview

![System architecture](diagrams/system.svg)

Trustline Onboarder has three layers:

- **The standard (a SEP).** A vocabulary and a set of flows for trustline-free, sponsored asset onboarding, referencing CAP-73 for programmatic trustline creation. The spec defines the issuer-side authorization flow, the recipient-side activation flow, and the canonical transaction shapes for three mechanisms.
- **The reference implementation.** Issuer authorization tooling (a thin, self-hostable service), a customizable "Welcome to Stellar" activation page, and the SDK that integrators embed.
- **The integrators.** Exchanges and brokers (MEXC as the launch partner), wallets and dApps (the Token Tails apps), and asset issuers (regulated / RWA).

Nothing in the data path is custodial: signing happens client-side or inside the integrator's own issuer service, and every integrator operates its own sponsor account.

## 2. The onboarding mechanisms

A recipient can be brought from "no account / no trustline / no XLM" to "holding the asset" by three protocol paths. The SDK selects one based on what the integrator can pre-sign and what the asset supports.

| Mechanism | How | When to use | Trade-off |
|---|---|---|---|
| **A. SAC trustline create (primary)** | The Soroban Asset Contract creates the trustline for the recipient programmatically via `trust()` (CAP-73), in a sponsor-funded Soroban transaction the recipient authorizes once | Default when the asset has a SAC and the integrator can fund the sponsor transaction | One signed authorization; cleanest UX; requires Protocol 26 (live) |
| **B. Temporary intermediate account** | A throwaway account pre-configured with the trustline receives the asset, then merges to the recipient | Asset has no usable SAC, or the recipient account does not exist yet | Extra account churn; reserves reclaimed on merge |
| **C. Claimable balance** | A claimable balance is created for the recipient; claimed when their account is ready | Integrator cannot pre-sign sponsorship at send time | Recipient still needs a trustline to claim a non-native asset; deferred, not eliminated |

The standard specifies the canonical operation order for each so that any wallet, exchange, or issuer produces interoperable transactions.

## 3. Sponsorship model

The recipient holds no XLM, so a sponsor covers both the new trustline's 0.5 XLM reserve and the fee. How depends on the mechanism:

- **SAC path (primary).** The trustline is created by a single Soroban invocation of the SAC `trust()` function, so it cannot be wrapped in classic sponsorship operations (a Soroban transaction carries one host-function operation). Instead the **sponsor is the transaction source** and fee-bump payer, covering the fee and the new trustline's reserve, while the recipient authorizes the call with a Soroban authorization entry (`require_auth`). The exact reserve accounting follows the CAP-73 spec.
- **Classic path (Mechanism B, intermediate account).** Here the per-trustline reserve is covered with **CAP-33 sponsored reserves**, wrapping the classic `ChangeTrust` operation between `beginSponsoringFutureReserves(sponsor)` and `endSponsoringFutureReserves`, with the fee covered by a fee-bump.

Reserves are returned to the sponsor when a sponsored entry is removed (for example when an intermediate account is merged). The reference implementation tracks sponsored entries per recipient and exposes a reclaim path.

To prevent a sponsor account from being drained, the issuer service enforces a per-sponsor rate limit and a configurable `maxSponsoredReserve` cap per recipient and per window.

## 4. Canonical transaction (primary path)

The SDK constructs a single transaction for mechanism A:

```
feeBump(feeSource = sponsor) {
  sorobanTx(source = sponsor) {                         // one host-function op per Soroban tx
    invokeHostFunction -> SAC(asset).trust(recipient)   // CAP-73: unlimited trustline, recipient require_auth
    // optional, same SAC: transfer(to = recipient, amount) to deliver the asset
    auth: recipient authorizes trust() via a Soroban authorization entry
  }
}
```

The recipient signs only the Soroban authorization entry (one tap, passkey or wallet); the sponsor is the transaction source and fee-bump payer, so it funds the fee and the new trustline reserve and the recipient needs no XLM. Multi-asset activation batches one `trust()` (plus optional `transfer()`) authorization per asset under a single recipient signature. The classic intermediate-account path (Mechanism B) instead uses `ChangeTrust` wrapped in `beginSponsoringFutureReserves` / `endSponsoringFutureReserves` (CAP-33).

## 5. SDK surface

```ts
// @trustline-onboarder/sdk
type Asset = { code: string; issuer: string };       // or "native"
type Mechanism = "sac" | "intermediate" | "claimable";

interface ActivateOptions {
  recipient: string;            // G-address (may be unfunded)
  assets: Asset[];              // one or many; batched in a single signature
  sponsor: SponsorRef;          // pubkey + signing callback or issuer-service URL
  mechanism?: Mechanism;        // default: auto-select
  network: "testnet" | "mainnet";
}

function activate(opts: ActivateOptions): Promise<ActivationResult>;
function getActivationStatus(account: string, asset: Asset): Promise<"none" | "pending" | "active">;
function authorizeTrustline(asset: Asset, account: string, opts: { sponsor: SponsorRef }): Promise<TxResult>;
```

`activate()` returns the submitted transaction hash and the per-asset status. `getActivationStatus()` reads account + trustline state from Horizon / Soroban RPC. The SDK never sees a private key: signing is delegated through a callback (wallet, passkey, or the issuer service).

### Packaging: sender and recipient modules

The SDK ships as two consumable halves so wallets can adopt only what they need:

- **`@trustline-onboarder/sender`**, used by exchanges, brokers, and issuers (and the "Welcome to Stellar" page). Holds `authorizeTrustline`, sponsor signing, the SAC `trust` builder, and the rate / reserve caps, and talks to the issuer authorization service (section 7).
- **`@trustline-onboarder/recipient`**, the **wallet-contributable** half. Headless and framework-agnostic (plain TypeScript, no React or Angular lock-in), client-side only (Horizon / Soroban RPC, no backend), signing through the host wallet's existing signer callback. It exposes `activate()`, `getActivationStatus()`, and the accept-flow state so a wallet renders its own UI, and it feature-detects the mechanism (SAC → intermediate → claimable) behind one API.

This split is what makes the recipient half mergeable into non-custodial wallets such as Freighter (React / TypeScript) and xBull (Angular / Ionic): the headless core carries no framework or backend assumptions, thin per-framework adapters sit on top, and a small dependency footprint plus a permissive license (Apache-2.0 / MIT) keep the PR review-friendly. The Claude Code integration skill (section 5.1) wires this recipient module into a target wallet, and we validate it by producing the wallet PRs with it.

## 5.1 Claude Code integration skill (adoption multiplier)

This is beyond the RFP's required scope. It exists because the RFP's goal is real adoption across exchanges, wallets, and issuers, and a standard plus SDK spreads fastest when integrating it is executable rather than read-and-hand-applied.

The skill is a packaged Claude Code skill: a `SKILL.md` plus reference patterns and code templates, derived directly from the SDK surface and the activation flow. Run by an AI coding agent against a target integrator repository (an exchange, wallet, or issuer), it:

1. detects the framework and the existing withdrawal / payout / account setup in the repo,
2. installs the SDK and wires an `activate()` call plus `getActivationStatus()` polling,
3. drops in the "Welcome to Stellar" activation page, customized to the project,
4. configures the sponsor reference and the issuer-service endpoint, with the rate and reserve caps,
5. leaves a working sponsored-onboarding integration plus a short report of what was wired and which mechanism (SAC / intermediate / claimable) applies.

Two properties keep it honest rather than a crutch:

- **It encodes verified patterns, it does not invent them.** The hard work (the standard, the reference implementation, the adversarial testing, and the partner integrations) is unchanged. The skill only applies patterns those deliverables already establish, which is why it is scoped at a fraction of the budget.
- **It is versioned with the SDK and the SEP**, so it cannot drift from the standard. When the SEP or the SDK changes, the skill's templates update with it.

The skill is not a substitute for the required deliverables; it is the downstream on-ramp that turns the standard and SDK into fast, repeatable adoption for every integrator beyond the two committed partners.

## 6. Activation sequence

![Activation sequence](diagrams/activate-sequence.svg)

The happy path is a single signed transaction: the SDK obtains a sponsor reference and issuer authorization from the issuer service, builds the Soroban transaction that invokes SAC `trust()` (and the asset transfer), has the recipient authorize it once, has the sponsor fund and fee-bump it, submits, and reports `active`.

## 7. Issuer authorization service

A thin, self-hostable component (no proprietary backend) owned by each integrator. Responsibilities:

- Hold (or proxy to an HSM/KMS) the sponsor key and, for regulated assets, the issuer authorization key.
- Expose `POST /sponsorship` returning the sponsor pubkey plus a signed authorization envelope for a given recipient and asset, subject to rate and reserve caps.
- Optionally pre-authorize trustlines for `AUTH_REQUIRED` assets so regulated issuers can gate who may hold the asset (the MiCA authorization layer).

It is stateless beyond rate-limit counters and an audit log; it can run as a single container or a serverless function.

## 8. Failure modes

| Condition | Detection | Handling |
|---|---|---|
| Sponsor out of funds | pre-submit balance check + tx error `op_no_account` / `tx_insufficient_balance` | surface a typed `SponsorFunding` error; do not show a raw Horizon code |
| Recipient already trustlined | `getActivationStatus = active` before build | skip trustline op, go straight to payment |
| Account does not exist | account-not-found on read | route to mechanism B (intermediate) or create-account-on-send |
| Sequence number collision (concurrent activations) | `tx_bad_seq` | rebuild with fresh seq, bounded retry |
| Timebounds expiry | `tx_too_late` | rebuild with new timebounds |
| Rate / reserve cap exceeded | issuer service rejects | `RateLimited` error; integrator backs off |
| Asset has no SAC | capability probe | fall back to mechanism B or C |

## 9. Security model

- **Non-custodial.** The recipient signs their own inner transaction; the sponsor signs only sponsorship + fee-bump. The Onboarder holds no recipient keys.
- **Sponsorship abuse.** Per-sponsor rate limits and a `maxSponsoredReserve` cap bound the cost of a hostile or buggy integrator; reserves are reclaimed on merge.
- **Replay / hijack.** Inner transactions carry tight timebounds and a single-use memo; the issuer service signs authorizations scoped to a specific recipient and asset.
- **Regulated assets.** For `AUTH_REQUIRED` assets, only the issuer service can authorize a trustline, so the issuer keeps control of who holds the asset.
- **Audit.** Audit is handled through Audit Bank; the grant budgets remediation and adversarial test development, not the audit fee.

## 10. Decentralization and infrastructure

The standard is permissionless: any party can implement it without our involvement. The activation page and SDK are static and self-hostable (the integrator's hosting or a CDN). The issuer service is a thin component the integrator runs. Transactions are constructed client-side and submitted via public Horizon / Soroban RPC, where integrators may run their own nodes. There is no proprietary backend dependency.

## 11. Conformance and testing

- A conformance suite that asserts the canonical operation order and signatures for all three mechanisms on testnet.
- Adversarial tests for the failure modes in section 8 (sponsor exhaustion, seq collisions, timebounds, double-activation).
- Reference integrations: a Token Tails app (wallet side) and MEXC (exchange side), each exercised end to end on testnet then mainnet.

## 12. Spec coordination

The SEP will be authored and opened in `stellar/stellar-protocol`, with design-phase coordination through the public CAP/SEP review thread, the Stellar Dev Discord, and direct outreach to custodians, wallets, exchanges, issuers, and DeFi protocols. CAP-73 is the protocol primitive the standard builds on; the SEP standardizes the vocabulary and flows above it.
