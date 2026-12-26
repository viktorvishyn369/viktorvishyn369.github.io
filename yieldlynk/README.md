# YieldLynk — Self-Custodial Solana Yield Orchestrator

<img src="icon.png" alt="YieldLynk" width="120">

Self-custodial Solana yield orchestration. Answer five questions, get an audited allocation plan across staking and lending — deploy through your own wallet or a biometric-gated session vault. Your keys never leave your device.

## Strategies

- **Liquid & Native Staking** — route SOL into verified liquid staking tokens (JitoSOL, mSOL, JupSOL, INF) or delegate natively to validators, weighted by your risk profile and horizon
- **Kamino Earn Vaults** — stablecoin legs deposit into farm-free Kamino vaults; share tokens stay in your wallet, share-price floors monitored every 15 minutes
- **Leverage Loops** — collateralized borrow-and-restake on Kamino with LTV caps, health-factor buffers, and auto-deleverage guards — only deployed on positive spread

## Safety

- Dual-RPC consistency verification on every route before signing
- Transaction simulation + on-chain policy checks before any spend
- Biometric-gated session vault with user-configured caps
- Native anti-tamper and post-quantum transport on all data endpoints
- Remote config Ed25519 signature verification
- SIM mode replays the real pipeline on paper funds — nothing deploys without explicit activation

## Subscription

- **Free for now** — YieldLynk ships without a paywall; the ecosystem slot is reserved for a future $1.75 USD/month plan
- **Ecosystem**: once live, one paid subscription in any StealthLynk app unlocks every linked app at equivalent value — a YieldLynk sub will include PhotoLynk storage, PaceSeeker and Blipp, and any paid plan in those apps will unlock YieldLynk. Apps link automatically by verifying the same Solana wallet.

## Availability

- **Android**: coming to [Google Play](https://play.google.com/store/apps/details?id=com.stealthlynk.yieldlynk)
- **Solana Mobile**: `solanadappstore://details?id=com.stealthlynk.yieldlynk` (deep link — opens the listing on Seeker devices)
- **iOS**: App Store listing in preparation

## Legal

- [Terms of Use](terms.html)
- [Privacy Policy](privacy.html)
- [Risk Disclosure](risk.html)

**Packages**: `com.stealthlynk.yieldlynk` (Google Play) · `com.stealthlynk.yieldlynk` (Solana dApp Store)
