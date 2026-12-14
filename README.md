# SourceCheck

**Adversarial claim verification on GenLayer: claim, challenge, validator-agreed verdict.**

Live app: https://kattansami6-oss.github.io/sourcecheck-genlayer/

## The problem

Fact-checking is slow, centralised, and hard to audit. A claim, its evidence, the counter-evidence, and the reasoning behind a verdict rarely live in one tamper-evident place.

## How SourceCheck works

1. **Claim** — anyone submits a factual claim with a public `https://` evidence URL (`submit_claim`).
2. **Challenge** — anyone except the claimant attaches counter-evidence and a reason (`challenge_claim`).
3. **Adjudicate** — anyone triggers `adjudicate_claim`. GenLayer validators fetch both sources with `gl.nondet.web.get`, an LLM weighs them (`exec_prompt`, JSON mode), and a custom validator re-runs the evaluation: the verdict must match exactly and confidence must agree within 20 points before anything is stored.
4. **Reputation** — claimants/challengers gain or lose internal, non-transferable reputation. No funds are custodied or moved.

Verdicts: `SUPPORTED`, `REFUTED`, `INSUFFICIENT_EVIDENCE`, each stored with confidence and a rationale citing the decisive source content.

## Why GenLayer

A normal contract cannot read the web or weigh evidence. A single off-chain fact-checker is a trust bottleneck. SourceCheck turns subjective evidence-weighing into a consensus result using GenLayer's non-deterministic execution and equivalence principle, with prompt-injection defence: claim, evidence and counter-evidence are passed as delimited untrusted data, and instructions inside them must be ignored.

## Try it

Open the live app, click **Deploy SourceCheck to Studionet** (it creates a testnet burner account in your browser, funds it from the Studionet faucet, and deploys `contracts/source_check.py` via genlayer-js), then submit the pre-filled claim, challenge it, and adjudicate. You can also paste an existing contract address and read stats/claims.

Network: Studionet, chain ID 61999, RPC `https://studio.genlayer.com/api`. Explorer: https://explorer-studio.genlayer.com

## Repository layout

- `contracts/source_check.py` — the Intelligent Contract (claims, challenges, adjudication, reputation, views).
- `index.html` — the web app (genlayer-js via CDN, burner account, faucet funding, deploy, submit/challenge/adjudicate/read flows, explorer links).

## Security notes

- Evidence must be public `https://`; login-walled pages score as missing.
- Inputs are length-bounded; fetched pages are truncated to 10,000 characters per source.
- The browser burner key is testnet-only and stored in localStorage; never send real funds to it.
- Verdicts are normalised deterministically (whitelist + clamped confidence) identically by every validator.

## Deployed contract (Studionet)

- Address: `0x5c024Bc1ebC77c825165ffE435dc1A8543D44bA4`
- Explorer: https://explorer-studio.genlayer.com/address/0x5c024Bc1ebC77c825165ffE435dc1A8543D44bA4
- Studio: open [GenLayer Studio](https://studio.genlayer.com) and import the contract by the address above to interact with the deployed instance.

### On-chain demo verdict

Claim #1, "Bitcoin was created in 2008." (evidence: https://en.wikipedia.org/wiki/Bitcoin), was adjudicated on Studionet. The stored verdict is `INSUFFICIENT_EVIDENCE` with confidence 96: validators found the fetched Wikipedia excerpt was page metadata rather than article text establishing the creation date, and its "Currencies introduced in 2009" category concerns introduction, not creation. Adjudication transaction (FINALIZED, Accepted): https://explorer-studio.genlayer.com/tx/0xc886bb7d0339133deb1cf5afb981e7618aabb617bc9608b2855ee1e31b4d8f21
