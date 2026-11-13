# P2 Handoff: Quantum Pass mini-app

> **For the next Claude agent working on P2.** Copy this file into the P2 repo as `CLAUDE.md`.
> Written 14 Nov 2026. Full research and strategy: `~/Documents/GitHub/Qore_Project/HACKATHON_SUMMARY.md` (read §0). The sibling handoffs (`P1_HANDOFF.md` etc.) are in the same folder and have more chain detail.
> **(verified)** = read from official QoreChain code/docs source; **(unverified)** = test it.

---

## 1. Context in 60 seconds
- **Hackathon:** "Build Before Q-Day: The QoreChain Developer Fest" (build.qorechain.io), online, QoreChain **testnet** `qorechain-diana`. Prizes are paid in stablecoin.
- **User:** solo student (IIT Delhi, India), builds with Claude. **End-sem exams 19–26 Nov.** P2 is a **small, fast** project: about one day of work, done **before 19 Nov** if possible.
- **Overall plan (one repo each):** P1 PQ vault + Q-Day Drill → **P2 Quantum Pass (this one)** → P3 Encrypted App (flagship) → P4 AI agent.
- **Why P2 exists:** Quantum Pass has **30 paid slots**: **10 × $150** (judged) + **20 × $50 raffle** among the other valid projects. A clean, original, working mini-app has a high chance of being paid. It's also eligible for the specials (Regional Asia-Pacific $200, Top-Quality $250 if it wins nothing else, Best AI-Native $500, Quantum Campus $500, People's Choice).

## 2. Deadlines (UTC → IST)
| When (UTC) | IST | What |
|---|---|---|
| target 15–16 Nov | | Built, deployed, project page complete (P1's drill work takes priority until it's registered) |
| **2 Dec 23:59** | **3 Dec 05:29** | 🔴 Final. The project page locks read-only (no submit button). Edits are allowed until then. |
| 3–5 Dec / 6–15 Dec / 16 Dec | | Checks / judging + People's Choice vote / winners |

## 3. Category rules: Quantum Pass (teams of 1–2) (verified)
Build a **small original app, tool, game or bot**. Hard requirements:
1. **Use `create-qorechain-dapp`** (the site verifies kits from the repo's dependency files, so the scaffold must really be in the repo).
2. **Connect the QoreX wallet.**
3. **Deploy on testnet.**
4. **Complete ≥1 hybrid-signed transaction** (secp256k1 + ML-DSA-87).
Docs framing: "a small app that sends a hybrid post-quantum transaction and **reads it back from the chain**". Show both halves.

## 4. Existing Quantum Pass entries: don't duplicate them (checked 14 Nov)
- *Q-Day Readiness Audit*: address scanner, A–F grade, attest tx.
- *Quantum-Safe Certificate*: checks PQC status, mints a certificate.
- *qorechain-pq-check*: CLI that says why an account can't send EVM txs.
- *Harvest-Proof Time Capsule*: hash-sealed letter that opens on a date.

So **avoid** "PQ status checkers/certificates/time capsules". Check the feed again (https://build.qorechain.io/feed.json) before building.

## 5. Recommended idea (fun, visual, People's-Choice-friendly)

**"Q-Pixel": a shared post-quantum pixel canvas.** Every pixel someone places is a **hybrid-signed native transaction** sent through QoreX (`window.qorex.native.signAndBroadcast`): a tiny QOR send to the canvas address with a memo like `qpx1:x,y,#rrggbb`. The page **reads the canvas back from chain** (tx search by recipient), renders it, and shows each pixel's tx hash and its `shield: "shielded"` status (proof the hybrid layer is on chain).
- Why it works: a tiny scope; it uses exactly what QoreX supports *today* (see §6); it's visual, so the 3-min video and voting are easy; it's naturally multi-user and community-driven.
- **"Deploy on testnet":** the requirement's wording is ambiguous, so do both: host the web app (Vercel/Netlify) **and** deploy a tiny contract with the scaffold (e.g. a `CanvasEpochs` contract where the owner anchors the hash of each canvas snapshot) through the `evm-solidity`/`hardhat` template + `pnpm window`. **Ask on Discord** whether a contract is required.
- Fallback ideas if the user prefers: "Quantum Kudos" (a wall of PQ-signed thank-you notes to other fest builders); a small on-chain guess/riddle game with memo answers.
- **Keep it small.** The value is: original + works + polished README/video. Don't gold-plate it.

## 6. Verified technical reference
**Scaffold** (create-qorechain-dapp 0.14.0, Node ≥20):
```bash
npx -y create-qorechain-dapp q-pixel --template viem-wagmi --network testnet --package-manager npm --yes
# other templates: evm-solidity | fullstack-web | rollup-app | foundry | hardhat | cosmwasm
```
- `viem-wagmi` = wagmi + RainbowKit dApp with the QoreX wallet. `fullstack-web` = Vite/React reading balances with `@qorechain/sdk`. Both reach REST through a Vite **`/lcd` proxy**, because the public REST sends **no CORS headers**. In production you need your own proxy (Vercel rewrite/serverless function) too.
- `hardhat`/`foundry` templates include the `pnpm window` helper (status / register / open / recovery-code) for EVM deploys.

**QoreX today (verified, `docs/developer-tools/qorex-integrations.md`):**
- **EVM lane:** connect + read address/chain only. **Signing or sending EVM txs from QoreX is NOT supported yet** ("QoreX: EVM method ... not yet supported"). So a browser user can't send EVM txs with QoreX today.
- **Native lane (`window.qorex.native`, Keplr-like):** `enable`, `getKey("qorechain-diana")`, **`signAndBroadcast`** (QoreX builds, hybrid-signs and broadcasts the tx and returns `{txHash, code, height, shield}`), `listAccounts`. `shield` is one of `shielded | pending | downgraded | classical`.
- Detection: `@qorechain/qorex-types`: `discoverQorexEip1193`, `getQorexNative`, `hasCapability(native,"signAndBroadcast")`, `qorexSignAndBroadcast`. RainbowKit: `@qorechain/qorex-rainbowkit` (`qorexWallet`, `QOREX_CHAINS`). Cosmos: Interchain Kit / cosmos-kit connectors. Amino is refused by design.
- **Testing without the extension:** `@qorechain/qorex-wallet-mock` (signs for real from a mnemonic on testnet) + Playwright `qorexMockFixtures`.
- The QoreX mobile wallet uses a **coin-118 (Cosmos) key**, so its EVM address differs from a MetaMask-style key (lesson from another team).

**Network:** EVM RPC `https://evm-testnet.qore.host` (chain 9800); REST `https://api-testnet.qore.host`; RPC `https://rpc-testnet.qore.host`; explorer `https://explore.qore.network`; faucet `https://dashboard.qorechain.io/faucet`. Native fee denom `uqor`; fee ≥ gas × 0.1 uqor; hybrid txs are big (use gas ~800k for native). Tx search: Cosmos REST `/cosmos/tx/v1beta1/txs?query=...` (unverified on this chain; test it).

**Official examples:** github.com/qorechain/build-before-qday → `workshop-1/03-hybrid-inspector` (**a React page that sends QOR from QoreX and shows both signatures and the chain's verdict, the closest template for P2**) and `02-qday-guestbook/web` (wagmi). Docs source: github.com/qorechain/qorechain-docs (`docs/developer-tools/qorex-integrations.md`, `scaffolders-and-cli.md`, `docs/build-before-qday/`).

**Network blocker:** the user's campus network (Cisco Umbrella) blocks the qorechain.io sites and the testnet REST/RPC. **The user's VPN fixes it** (confirmed 14 Nov). If requests fail with TLS errors or time out, check the VPN first. Never use `curl -k`.

## 7. Submission checklist
- [ ] Public repo, **MIT or Apache-2.0** LICENSE (GitHub-detected), README: what/how to run/architecture/**credits** (create-qorechain-dapp template, hybrid-inspector example, Apache-2.0).
- [ ] Commits spread over the fest. **QoreChain Build GitHub App** installed on the repo (from "My space").
- [ ] Deployed app URL + testnet address(es) (`qor1…`) + ≥1 hybrid tx hash in the README.
- [ ] Cover image 16:9 ≥1200×675 ≤5 MB; video ≤3 min.
- [ ] `AI_USAGE.md` (AI workflow, what was generated, human contribution).
- [ ] Kits/features ticked only if really used. Country = India. Don't tick Quantum Campus unless the user confirms.

## 8. Rules
Original work during the event; kits/templates allowed **with credit**; copied = disqualified. **One account per person**: no alt accounts. One repo per project. Never commit keys, mnemonics or recovery codes (`.env` in `.gitignore`). Don't use the public test mnemonic for anything with value.

## 9. Order of work
1. Check the feed for overlap and confirm the idea with the user (5 min).
2. Scaffold with create-qorechain-dapp, commit, add the licence.
3. QoreX connect + `signAndBroadcast` a memo tx; show `shield`.
4. Read the txs back from chain and render them.
5. Tiny contract deploy (window helper) + anchor tx.
6. Host it; README, cover, video, `AI_USAGE.md`; project page.
