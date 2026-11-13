# P4 Handoff: Post-Quantum AI Agent (rebuild of the "Leash" concept)

> **For the next Claude agent working on P4.** Copy this file into the P4 repo as `CLAUDE.md`.
> Written 14 Nov 2026. Full research and strategy: `~/Documents/GitHub/Qore_Project/HACKATHON_SUMMARY.md` (read §0). `P1_HANDOFF.md` has EVM/precompile/window detail; `P3_HANDOFF.md` has QoreX/browser realities.
> **(verified)** = read from official QoreChain code/docs source; **(unverified)** = test it.

---

## 1. Context in 60 seconds
- **Hackathon:** "Build Before Q-Day" (build.qorechain.io), QoreChain **testnet** `qorechain-diana`. Prizes are paid in stablecoin.
- **User:** solo student (IIT Delhi, India) + Claude. **Exams 19–26 Nov.** P4 is built **27–30 Nov**, with a **go/no-go on 27 Nov**: if P3 (flagship) isn't >70% done, P4 is dropped or reduced.
- **Prizes:** PQ AI Agents **$1,500 / $750** (2 places) + specials (AI-Native $500, Campus $500, People's Choice, Top-Quality $250, Regional APAC $200).

## 2. Category rules: Post-Quantum AI Agents (teams of 1–4) (verified)
"Autonomous agent with spending and access limits enforced on chain" (examples: DCA agent, bill payer, arbitrage agent, treasury assistant). **Hard requirements:**
1. **Scoped EVM window**
2. **Transaction, value, duration and target limits**
3. **Smart-account spending rules** (`x/abstractaccount`)
4. **Authenticated messaging** (not defined in the docs: **ask on Discord**. Working interpretation: agent ↔ owner ↔ service messages signed with ML-DSA via QoreSign and verified.)

## 3. ⚠️ Direct competitor: "Leashed" (checked 14 Nov)
https://build.qorechain.io/p/leashed (team `hackerjose25`) is **an AI treasury agent on a post-quantum leash**:
- `LeashedVault.sol` (vendor whitelist, per-payment/per-vendor/daily caps, owner approval above a threshold, pause) + scoped EVM window opened only with the owner's ML-DSA key + Claude-with-tools agent + simulate-before-send + Next.js dashboard. Live on testnet.
- It **also claims Quantum Campus, Regional IN/Asia-Pacific and AI-Native**, which are our exact specials.
- **From its feature list it does NOT appear to use `x/abstractaccount` smart-account spending rules or authenticated messaging**, both of which are category requirements. That's our opening.

**Therefore:** do **not** build "agent pays vendors from a capped vault". Don't use the name "Leash"/"Leashed" (confusing). Differentiate hard:
1. **Protocol-level limits, not contract-level:** the agent is a **linked authenticator** on the owner's PQC account, with **chain-enforced spending rules** (`per_tx_limit`, `daily_limit`, `denom_limits`, `allowed_denoms`, **`allowed_evm_calls` target/selector allowlist**), an **expiry** (duration) and instant **revoke**, executed through the **relayer model** (`MsgExecuteEVM` / `MsgExecuteCosmos`). Plus a **scoped EVM window** for the owner lane. That covers requirements 1–3 natively.
2. **Escalation the agent can't forge:** anything outside the rules (new payee, bigger amount, raising its own limits) becomes a request that only the owner's **ML-DSA-87 signature** can approve. The agent never holds a PQ key, and no inbox/OTP is involved.
3. **Authenticated messaging:** every agent request, owner approval and service receipt is a QoreSign-signed (ML-DSA) message, verified by the counterparty and optionally anchored on chain.
4. **Agent commerce angle (from Leash):** the agent buys from a **pay-per-call API** (HTTP 402-style "payment required" → pay → retry with a signed receipt). The merchant verifies the agent's authenticator status and the payment on chain before serving.
5. **Evidence:** port the **escalation experiment** from the original Leash repo (models trying to raise their own limit: typical OTP wallet 20/21 runs escalated vs 0/22 with Leash). Re-run it against the QoreChain version. This is a research-backed story no other team has.

## 4. Origin & reuse policy (IMPORTANT)
- The concept comes from the user's own **ETHGlobal Mumbai project "Leash"** (github.com/IMPERIAL-X7/EthGlobal_Mumbai, built 5–7 Nov 2026 on Hedera + World ID + ENS; **no QoreChain code**).
- QoreChain rules: projects must be built during the event, copied projects are disqualified, and a repo can't be used by another project. So: **a new repo, all chain code written fresh for QoreChain**. Reusing *ideas, design, the policy-engine logic, the escalation-eval method/data and the UI design* is fine.
- README must say: "Concept based on my earlier ETHGlobal Mumbai project Leash (link). All code in this repo is newly written for QoreChain during the fest."
- **Ask the organisers on Discord** to confirm this is OK before building.
- Useful parts of the old repo to read (not copy): `packages/policy` (policy evaluation), `packages/agent-sdk` (drop-in `fetch` that pays 402 endpoints), `apps/agent` (scripted + Claude-driven agent, MCP tools), `apps/legacy-sim` + `scripts/escalation-eval.ts` + `eval-results/` (the experiment), `apps/web` (dashboard/approval UI design), `apps/merchant` (402 merchant).

## 5. Verified technical reference: smart accounts (`docs/developer-guide/account-abstraction.md`, `docs/sdk/guides/authenticators.md`)
- `x/abstractaccount` is **enabled on testnet only** (gov proposal 18). Check `GET /qorechain/abstractaccount/v1/config` → `enabled: true`. Mainnet is disabled.
- **Relayer model:** the linked key signs a domain-separated digest; a **relayer** (a different account with its own hybrid signature) wraps it in a msg and pays fees; the chain checks permission + expiry + nonce + spending rule, then spends **from the owner's canonical account**.
- Lanes: `MsgExecuteEVM` (`/qorechain.abstractaccount.v1.MsgExecuteEVM`, signs `evmAuthSignBytes`; **v2 digest** `sha256("qorechain-evm-auth-v2" ‖ … ‖ nonce ‖ gasLimit)`; nonce = the account's current EVM nonce via `eth_getTransactionCount(owner0x,"latest")`, **no +1**; stale → code 11) · `MsgExecuteCosmos` (bank send, `cosmosAuthSignBytes`, per-authenticator nonce from `GET /qorechain/abstractaccount/v1/auth_nonce/{address}/{pubkey_hex}`; self-sends rejected) · `MsgRotatePQCKey`.
- Link a key: `msg.abstractaccount.registerAuthenticator({ owner, accountAddress, scheme: "secp256k1"|"ed25519", pubkey, permissions: ["send"|"evm"|"svm"|"deploy"], expiryUnix, label })`, then `msg.abstractaccount.updateSpendingRules({ owner, accountAddress, rules:[{ id, perTxLimit, dailyLimit, allowedDenoms, enabled:true, denomLimits?, allowedEvmCalls? }] })`. Both are owner-signed **hybrid** txs. Revoke: `msg.abstractaccount.revokeAuthenticator(...)`.
- **Since chain v3.2.8 (testnet since 12 Nov; SDK 0.14.0):** linking **requires a possession proof** (the linked key signs a 5-line plain-text link message; helpers `signAuthenticatorLinkSecp256k1`, `signAuthenticatorLinkEip191`, `signAuthenticatorLinkMetaMask`, …), and a value-moving key **must** have a spending rule bounding every denom. **Use `linkAuthenticatorMsgs`** (SDK 0.14.0 / wallet-adapter 0.6.0), which builds the rule + link in the right order for one owner-signed tx. Missing proof → codespace `abstractaccount` code 10.
- **Rule resolution:** the authenticator's own enabled rule → else the first enabled account rule → else **no limit**. `enabled:false` means no limit, not zero.
- `allowed_evm_calls`: `0x<target>` or `0x<target>/0x<selector>`. Without an entry, a rule-bound key can only send value / deploy / move listed ERC-20s. Listing a target trusts all of its arguments. ERC-20 denom in rules: `erc20/<EIP-55 address>` (slash). `denom_limits` caps 18-decimal tokens.
- **Failures inside successful txs (v3.2.8):** a failed execute returns tx code 0 with `success=false` + event `abstractaccount_execution_failed`, and the nonce is still consumed. Use `assertAuthenticatorExecutionsSucceeded`; never trust the tx code alone.
- Spending rules **don't bind the owner's own key**. The owner's EVM lane is bounded by the **EVM window** (`MsgOpenEVMWindow`: blocks 1–17,280, max_txs 1–1,000, max_value in uqor incl. fees, `allowed_targets` ≤16, `native_only`). The classical key alone can't open a window. **Window `max_value` counts native QOR only**, so token amounts need rules or contract limits.

### Other references
- QoreSign (ML-DSA message signing, Sign In With QoreChain): github.com/qorechain/qoresign. Docs `docs/qoresign/`.
- MCP server (read-only chain access for agents: blocks, txs, accounts, PQ status, fee simulation): github.com/qorechain/qorechain-mcp. Docs `docs/developer-tools/mcp.md`. Good for the agent's tools.
- AI preflight guide: `docs/sdk/guides/ai-preflight.md`.
- Wallet realities: QoreX supports **native `signAndBroadcast` only** (no EVM signing yet). See P3_HANDOFF §6.
- Chain basics, the `pnpm window` helper, Hardhat config and precompiles: see P1_HANDOFF §6. Network blocker: the campus network blocks qorechain hosts; **the user's VPN fixes it**.
- Claude API for the agent: use the latest models (e.g. `claude-sonnet-5-5` / `claude-opus-5-5`). Treat external text (invoices, API responses) as untrusted data; **the chain, not the LLM, is the security boundary**.

## 6. Submission checklist
- [ ] New public repo, MIT/Apache-2.0 LICENSE, README (problem, architecture, how to run it, **credits + Leash origin statement**).
- [ ] Commits throughout the fest. **QoreChain Build GitHub App** installed.
- [ ] Live on testnet: owner account, linked agent authenticator (link tx), spending-rule tx, scoped window tx, sample allowed spend, sample **refused** spend (`success=false` event), owner PQ approval, revoke.
- [ ] `THREAT_MODEL.md` (prompt injection, agent key theft, relayer misbehaviour, ECDSA break, rule misconfiguration).
- [ ] Escalation eval results (`eval-results/`) + method.
- [ ] Hosted dashboard; cover; video ≤3 min (agent pays → hits limit → asks → owner approves with PQ signature → revoke kills it instantly).
- [ ] `AI_USAGE.md`. Kits ticked only if really used. Country = India.

## 7. Rules
Original work during the event; credit kits/templates; copied = disqualified. One account per person. One repo per project. Never commit keys, mnemonics or API keys.

## 8. Order of work (27 Nov onward, after go/no-go)
1. Confirm the reuse question + "authenticated messaging" on Discord (ask early, ideally 15–18 Nov).
2. Script: owner account (PQC key + PoP) → `linkAuthenticatorMsgs` for the agent key with rules → relayer `MsgExecuteCosmos` spend within limits → over-limit spend shows `success=false`.
3. Agent loop (Claude + tools / MCP) + 402 demo merchant + signed messages.
4. Owner approval UI (PQ signature) + revoke + live dashboard.
5. Re-run the escalation eval; docs, threat model, video.
