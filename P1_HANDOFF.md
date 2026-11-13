# P1 Handoff: "Q-Day Vault" (Post-Quantum dApp + Q-Day Drill entry)

> **For the next Claude agent working on P1.** Copy this file into the P1 repo as `CLAUDE.md`.
> Written 14 Nov 2026. Full hackathon research and the overall strategy are in `~/Documents/GitHub/Qore_Project/HACKATHON_SUMMARY.md` (read §0 first).
> Facts marked **(verified)** were read from official QoreChain code or docs source. Facts marked **(unverified)** must be tested.

---

## 1. Context in 60 seconds

- **Hackathon:** "Build Before Q-Day: The QoreChain Developer Fest" (build.qorechain.io), online, QoreChain **testnet**. Prizes are paid in stablecoin.
- **User:** solo student (IIT Delhi, India), builds with Claude. **End-sem exams 19–26 Nov: almost no availability then**, so P1 must be done or drill-ready **before 18 Nov**.
- **Overall plan (4 projects, one repo each):** P1 PQ vault (this one) → P2 Quantum Pass mini-app → P3 Encrypted App (flagship) → P4 "Leash-Q" AI agent with spending limits.
- **P1 has two jobs:**
  1. **Q-Day Drill entry** (Q-Day Survivor award, top 5 × $200). Registration closes **17 Nov 23:59 UTC = 18 Nov 05:29 IST**. 🔴 This is the first hard deadline.
  2. **Post-Quantum dApp category entry**: $1,500 / $750 / $500 (3 places).
- Every project also targets these special awards: Best AI-Native Build (needs `AI_USAGE.md`), Quantum Campus (solo student, so eligible), Regional Asia-Pacific (choose India), Top-Quality (jury score ≥70/100).

## 2. Deadlines that matter for P1 (UTC → IST)

| When (UTC) | IST | What |
|---|---|---|
| 14 Nov 12:00 | 14 Nov 17:30 | Workshop 2 "PQ dApps & AI agents" (https://luma.com/2m9pgcp2). Watch it, or its recording. |
| **target 16 Nov** | | Contracts deployed, project page created, drill registered (keeps a buffer) |
| **17 Nov 23:59** | **18 Nov 05:29** | 🔴 **Drill registration closes** |
| 18 Nov 00:00–23:59 | 18 Nov 05:30 → 19 Nov 05:29 | Drill runs. Send **≥1 normal tx** from the drill account and submit its hash (the `/start` page says by 19 Nov). |
| 19–26 Nov | | User in exams. Nothing required. |
| **2 Dec 23:59** | **3 Dec 05:29** | 🔴 Final submission. The project page locks read-only (no submit button). |

## 3. P1 category requirements (Post-Quantum dApp, teams of 1–3)

From the official category description:

| Requirement | Plan |
|---|---|
| **Scoped EVM window** | Users interact through an EVM window scoped with `allowed_targets = [vault]` and small `max_value`/`max_txs`. Show this in the README and video. |
| **`pqcVerify`** | Every value-moving vault function verifies an ML-DSA-87 signature through the precompile at `0x…0A01`. |
| **Two-stage QCAI audit** | The QCAIA **AI Contract Auditor** at dashboard.qorechain.io/audit (first audit each UTC day is free). Interpretation, not confirmed: stage 1 = audit → fix the findings → stage 2 = re-audit. Make both reports public and link them, plus a before/after table, in the README. **Ask on Discord what exactly "two-stage" means.** |
| **Foundry or Hardhat tests** | Hardhat 3 + viem (matches the official examples). Foundry isn't installed. |

**Judging:** the jury scores against a per-category rubric that isn't published. Assume completeness, real PQ security value, code quality, UX/demo and docs all count.

## 4. Product idea (the agreed direction; refine if needed)

**Q-Day Vault:** a vault where moving funds needs a **post-quantum (ML-DSA-87) signature**, so a leaked or quantum-broken ECDSA key cannot drain it.

- `deposit()`: anyone can call it (payable, QOR). ERC-20 test tokens (fUSD/fETH/fBTC) are a stretch goal.
- `withdraw(to, amount, deadline, pqSig)`: valid only with an ML-DSA-87 signature by the **owner's on-chain registered PQC key** over a domain-separated message. Because the authorisation is the PQ signature, `msg.sender` is irrelevant, so anyone/a relayer can submit.
- Get the key from `pqcKeyStatus(owner)` (precompile `0x…0A02`). Require `registered && algorithmId == 1 && possessionProven`. Optionally pin `keccak256(pubkey)` at setup so a key rotation must be explicit.
- Message to sign (proposal): `abi.encode("QDAY-VAULT-v1", block.chainid, address(this), action, to, amount, nonce, deadline)`. Use an incrementing nonce to stop replays and a deadline to stop stale signatures.
- **Extras that strengthen the dApp-category story (pick some after the drill):** a time-delay / cancel window for large withdrawals; a second PQ "guardian" key; a daily limit; an emergency freeze that also needs a PQ signature; an events feed; a small React UI (QoreX wallet via `@qorechain/wallet-adapter` or `qorex-integrations`) showing "classical key compromised? funds still safe".
- **Avoid overlapping** the existing public entry "QoreWitness" (PQ dApp category). Check the project feed on build.qorechain.io.

## 5. Q-Day Drill (rules + defence plan)

**Rules (verified from the rules/start pages, 13 Nov):**
- Register on the project page **before 17 Nov 23:59 UTC**:
  - a **fresh** testnet account the project uses (never held mainnet funds) **with its ML-DSA-87 key already registered**;
  - that account's **ECDSA private key** (it is given to the attacker bot and published afterwards, so use a **throwaway**);
  - up to **5 contract addresses** to attack.
- The bot tries "everything that key alone can do": native transfers, opening EVM windows, EVM transfers, token approvals, drain calls on our contracts.
- Ranking: valid proof (≥1 normal tx, hash submitted) → fewest successful attacks → most value kept → jury tiebreak on the **threat model**.

**Defence facts (verified from docs source):**
- Once a key is bound, every native tx needs a hybrid signature. ECDSA-only → refused with **pqc code 20**.
- The classical key alone **cannot open an EVM window**. With no live window, EVM txs fail (code 26).
- ⚠️ **Any EVM window still open during the drill can be used by the bot.** Make sure all windows on the drill account are expired or used up before 18 Nov 00:00 UTC. Never leave a window open with a vault in `allowed_targets`.
- Contracts must not trust `msg.sender`/ECDSA alone for anything that moves value or changes config (owner change, key change, approvals). Everything privileged = PQ signature.
- Our "normal tx" on drill day should be a **hybrid-signed native tx** (e.g. a small self-transfer, or a PQ-signed vault deposit/withdraw).
- Write `THREAT_MODEL.md`: attacker capabilities, each attack vector → why it fails, residual risks. It doubles as the jury tiebreak and as dApp-category documentation.

**Drill account setup sequence:** new mnemonic → fund it from the faucet → register its ML-DSA-87 key **with proof of possession** → deploy or link the vault with this account as PQ owner → deposit funds → do a test PQ withdraw → let all windows expire → register for the drill on the project page.

## 6. Verified technical reference

### Network
| | Testnet `qorechain-diana` |
|---|---|
| EVM RPC | `https://evm-testnet.qore.host` (chain id **9800**) ✅ reachable from the user's network |
| Cosmos REST | `https://api-testnet.qore.host` ⚠️ blocked on the user's network |
| CometBFT RPC | `https://rpc-testnet.qore.host` ⚠️ blocked on the user's network |
| Explorer | `https://explore.qore.network` ✅ |
| Faucet | `https://dashboard.qorechain.io/faucet` (QOR + fUSD/fETH/fBTC every 24 h) ⚠️ blocked |
| Fee denom | `uqor` (native). EVM side uses 18-decimal QOR. Native fee floor is gas × 0.1 uqor. |

### 🚧 NETWORK BLOCKER (found 14 Nov). **Fixed by the user's VPN (confirmed 14 Nov: all hosts reachable).** If something fails with TLS errors or timeouts, check the VPN first.
The user's current network (probably the campus network, which uses **Cisco Umbrella**) intercepts TLS for `build.qorechain.io`, `docs.qorechain.io` and `dashboard.qorechain.io`, and times out on `api-testnet` / `rpc-testnet`. GitHub, npm, the explorer and the EVM RPC work.
**Effect:** registering the PQC key and opening an EVM window (native-lane hybrid txs through the REST/RPC endpoints) will fail on that network. WebFetch also fails.
**Fix:** the user switches to a **mobile hotspot / VPN** for the native-lane steps and for the website (project page, drill registration, faucet, audit). **Never use `curl -k`** or disable TLS checks to get around it.
**Offline docs:** clone `https://github.com/qorechain/qorechain-docs` and read `docs/` (Docusaurus source of docs.qorechain.io).

### Useful official repos (all on github.com/qorechain)
- `build-before-qday`: workshop examples. **`workshop-1/01-qday-counter` is the template to start from**: Hardhat 3 + viem + `scripts/window.ts` (PQC key status/register/open window). `02-qday-guestbook` has a viem client script and a React/wagmi web app.
- `qorechain-docs`: docs source. Key pages: `docs/developer-guide/evm-precompiles.md`, `post-quantum-signing.md`, `evm-window-reference.md`, `account-abstraction.md`, `docs/sdk/concepts/accounts-pqc.md`, `docs/sdk/guides/evm.md`, `docs/dashboard/contract-auditor.md`, `docs/build-before-qday/*`.
- `qorechain-sdk` (`@qorechain/sdk`, `@qorechain/evm`), `qorechain-pqc`, `qoresign`, `qorechain-wallet-adapter`, `qorex-integrations`, `qorechain-asset-kit` (contains a Solidity "post-quantum holder check", worth reading as a reference).

### SDK (from the `01-qday-counter` source; the template pins `^0.13.0`, while the kits page lists 0.14.0, so try 0.14)
```ts
import { EthNativeSigner, buildRegisterPqcKeyMsg, deriveUnifiedAccount, fetchPqcStatus,
  generatePqcRecoveryCode, isRegisteredPqcKey, isValidRecoveryCode, openEvmWindowMsg,
  signProofOfPossession, unifiedAccountFromSeed, pqcSign, pqcVerify, generatePqcKeypair,
  ML_DSA_87_PUBLIC_KEY_LENGTH, ML_DSA_87_SIGNATURE_LENGTH } from "@qorechain/sdk";
import { evmWindowCost, evmWindowStatus, precompiles, PRECOMPILE_ADDRESSES, IQORE_PQC_ABI } from "@qorechain/evm";
```
- Account: `deriveUnifiedAccount(mnemonic, 0)` → `{ evm, cosmos, pqc: {publicKey, secretKey} }` (ML-DSA key derived from the mnemonic). Or `unifiedAccountFromSeed(privKeyBytes, { recoveryCode })`, where a QRC1 recovery code is a second secret.
- Register the key: `signProofOfPossession({chainId, account: acc.cosmos, keypair: acc.pqc})` → `buildRegisterPqcKeyMsg(acc.cosmos, {pqcKeypair, proofOfPossession})` → broadcast with signMode **"classical"** (the only message allowed classically).
- Open a window: `openEvmWindowMsg({ sender, blocks, maxTxs, maxValue })`, broadcast **"hybrid"** through `new EthNativeSigner(acc, {signMode, rest}).signAndBroadcast(StargateClient.connect(rpc), {chainId, accountNumber, sequence, fee:{amount:[{denom:"uqor",amount:"100000"}],gas:"800000"}, messages})`. Size it with `evmWindowCost({gas, maxFeePerGas})`. Opening advances the nonce, so deploy right after.
- Scoped window: `allowed_targets` (≤16 addresses) / `native_only`. **A scoped window refuses contract creation**, so deploy with an unscoped window first, then use scoped windows for interaction. Bounds: 1–17,280 blocks, 1–1,000 txs, `max_value` in uqor including fees. Base fee is ~100 gwei; the template sizes txs at a 250 gwei cap.
- Hardhat network: `{type:"http", chainType:"l1", chainId:9800, url:"https://evm-testnet.qore.host", accounts:[configVariable("PRIVATE_KEY")]}`, solc 0.8.28.

### Precompiles (verified, `docs/developer-guide/evm-precompiles.md`)
```solidity
interface IQorePQC {
  function pqcVerify(bytes calldata pubkey, bytes calldata signature, bytes calldata message) external view returns (bool valid); // at 0x…0A01
  function pqcKeyStatus(address account) external view returns (bool registered, uint8 algorithmId, bytes memory pubkey, bool possessionProven); // at 0x…0A02
}
```
- Active on **testnet only** (since 27 Oct 2026). On mainnet, or any inactive address, a call **succeeds with empty data**. Typed interface calls then revert, which is the safe outcome. For low-level calls, check `ret.length`.
- ML-DSA-87: public key **2,592 bytes**, signature **4,627 bytes**. `algorithmId` 1 = ML-DSA-87.
- Gas: 25,000 + 8/byte of input, so ≈85–90k per verify. Calldata is ~7.3 KB per withdraw, so set a generous gas limit.
- **Check `possessionProven`.** Proof of possession is optional at registration, so `registered` alone isn't enough.
- Don't send value to precompile addresses.
- **(unverified) Exact bytes verified:** the docs show `pqcVerify(pubkey, sig, message)` over raw message bytes. `qorechain-pqc/DESIGN.md` suggests pure FIPS-204 ML-DSA with an empty context. **First task:** sign `abi.encode(...)` bytes with SDK `pqcSign(secretKey, msg)` and `eth_call` the precompile on testnet (the EVM RPC works from here) to confirm it returns `true`. Then decide whether to sign the raw encoded bytes or their keccak256 hash. Hash = smaller calldata; it's fine as long as both sides agree.
- **Local tests:** Hardhat's simulated network has no QoreChain precompiles. Use `hardhat_setCode` to put a **mock** at `0x…0A01`/`0x…0A02` for unit tests (verifying with a test vector or returning a configurable result). Also run a small integration script/test against testnet (fork, or real calls).

### Other gotchas
- Every EVM tx (deploys included) needs (1) a registered ML-DSA-87 key and (2) a live EVM window.
- Hybrid native txs are big, so use gas ≈800k for native messages.
- Viem errors are short; reuse `explain()` from `guestbook/scripts/sign.ts`.

## 7. Submission checklist (P1)
- [ ] Public GitHub repo, **MIT or Apache-2.0** `LICENSE` that GitHub detects, README (what it is, how to run it, architecture, **credits for kits/templates used**, e.g. "based on qorechain/build-before-qday workshop-1 template, Apache-2.0").
- [ ] Commits spread across the fest (they're checked). Commit early and often.
- [ ] **QoreChain Build GitHub App** installed on the repo (from "My space").
- [ ] Hardhat tests (unit tests with a mocked precompile + a testnet integration test). `THREAT_MODEL.md`.
- [ ] QCAI audit stage 1 + stage 2 reports (public links) and a fixes table.
- [ ] Deployed on testnet. Contract address(es) and a `qor1...` address in the README.
- [ ] Cover image 16:9, ≥1200×675, ≤5 MB. Demo video ≤3 min.
- [ ] `AI_USAGE.md`: AI workflow, which parts were AI-generated, and the human contribution (for Best AI-Native Build).
- [ ] Kits/features ticked on the project page only if they're really in the code (the site verifies from dependencies and code).
- [ ] Country = India on the project form.
- [ ] Drill: registered by 17 Nov 23:59 UTC; drill-day tx hash submitted.

## 8. Rules to respect
- Original work built during the event; kits, templates and libraries allowed **with credit**. Copied projects are disqualified.
- **One account per person.** Never create alt accounts. No vote manipulation.
- The repo can't be shared with another project (P2–P4 each get their own repo).
- Never commit private keys, mnemonics or recovery codes. Keep `.env` in `.gitignore`. The drill key is a throwaway, but it still must not end up in git.

## 9. Open questions (ask on Discord: https://discord.gg/qorechain)
1. What exactly is the "two-stage QCAI audit"?
2. Is the 19 Nov drill-hash deadline (only on `/start`) official?
3. Can one person enter the drill with more than one project?
4. Is the judging rubric published?

## 10. Suggested order of work for the agent
1. Scaffold the repo from `build-before-qday/workshop-1/01-qday-counter` (credit it). Install deps, `hardhat build`.
2. **De-risk `pqcVerify`:** a script that signs with the SDK and `eth_call`s the testnet precompile. Confirm the message format.
3. Write `QDayVault.sol` + Hardhat tests with a mocked precompile.
4. *(User on hotspot/VPN)* Create the drill account, fund it, register its PQC key with PoP, open an unscoped window, deploy, deposit, do a test PQ withdraw.
5. Create the project page on build.qorechain.io and **register for the drill (target 16 Nov)**. Let windows expire before 18 Nov 00:00 UTC.
6. Write `THREAT_MODEL.md`. Run QCAI audit stage 1.
7. After the exams (27 Nov+): fixes → QCAI stage 2, UI, extras, README, video, cover, `AI_USAGE.md`.
