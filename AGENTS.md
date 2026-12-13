<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Demo payment state lives in src/lib/store.ts (useSyncExternalStore + localStorage + BroadcastChannel) — simulates a WebSocket so merchant screens update across tabs without a backend.
- Share Phantom wallet state through a root provider; access the injected provider only in effects or handlers to preserve SSR safety.
- Keep the wallet context and consumer hook in a non-component module so Fast Refresh preserves context identity across wallet UI updates.
- Wallet verification uses a fresh domain- and payment-bound Ed25519 signed message verified locally; it is not an on-chain transfer, and demo records must remain labeled as simulations.
- Read SOL balances from the configured cluster RPC, never infer Phantom's selected cluster from a provider connection because injected Solana does not expose a supported network-switch API.
