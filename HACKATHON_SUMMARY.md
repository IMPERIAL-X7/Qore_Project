# Build Before Q-Day — QoreChain Developer Fest: Summary & Strategy

> Researched: **13 Nov 2026** from build.qorechain.io (`/`, `/rules`, `/start`, `/about`, `/terms`).
> The site says rules, prizes and dates are **"not final and may still change"**. Check the site or Discord before each big decision.
> All times are **UTC**. IST = UTC + 5:30.

---

## 0. ★ CURRENT PLAN: solo (decided 13 Nov). This replaces the team plan in §5.2 / §5.5.

**Setup:** one person (+ Claude). Solo means **Protocol Builders is out** (it needs a team of 2–4). Cross-VM is skipped (prize TBA/unfunded). Every project picks India → Asia-Pacific, includes `AI_USAGE.md`, and qualifies for Quantum Campus (a solo student is an all-student team).

### How many projects: **4 committed + 1 optional**

| Priority | Project | Category | Size | Main prizes it can win |
|---|---|---|---|---|
| 1 | **"Drill-ready" PQ vault/escrow** (this also becomes our PQ dApp entry) | Post-Quantum dApp | Medium | $1,500/$750/$500 (3 places) + **Q-Day Survivor $200** |
| 2 | Small original app/tool/game | Quantum Pass | Small (1 day) | $150 slot or $50 raffle (30 paid slots) |
| 3 | **Flagship: Encrypted App** | Encrypted Apps | Big | $1,500/$750 + AI-Native $500 + Campus $500 + People's Choice |
| 4 | **Leash-Q**: Leash rebuilt natively on QoreChain (see below) | PQ AI Agents | Medium–big | $1,500/$750 |
| 5 (optional) | 2nd Quantum Pass | Quantum Pass | Small | Only if ahead of schedule on 29 Nov |

**Why not more:** each project also needs a video, cover image, README and checklist (≈½ day each). The two specials that pay $500 have one winner each, so more projects add little there. Four solid projects beat seven weak ones: weak ones fail the 70/100 Top-Quality bar and the submission checks.
**Why not fewer:** prizes depend on the category, and competition is thin. Each extra *complete* project is another lottery ticket with a $200–250 consolation floor (Regional / Top-Quality).

### Priority by deadline (revised 13 Nov: **end-sem exams 19–26 Nov**, so front-load the work)

Available time: **13–18 Nov (6 days)** before exams, **~0 days** during exams, **27 Nov – 2 Dec (6 days)** after. Anything heavy must be done or de-risked before 19 Nov.

| Dates (IST) | Work | Hard deadline driving it |
|---|---|---|
| **13 Nov (today)** | Register (GitHub + X + QoreX testnet), faucet, tutorial. **Start P1:** repo scaffold + PQ-gated vault contract + Hardhat tests. | — |
| **14 Nov** | P1: deploy to testnet, create the project page. Attend **Workshop 2 (17:30 IST)** or watch the recording. Post the Discord questions (§6). | — |
| **15–16 Nov** | P1: build the drill account (fresh, ML-DSA-87 bound, no open EVM window, funds in the PQ-gated vault). **Register for the drill**, aiming for 16 Nov to keep a buffer. **P2 Quantum Pass**: build and submit (1 day). | 🔴 **Drill registration closes 18 Nov 05:29 IST** |
| **17–18 Nov** | **P3 Encrypted App: de-risk the core.** QoreSeal register-key → encrypt → decrypt working end to end on testnet, plus a minimal UI. On 18 Nov: make 1 normal tx from the drill account and submit its hash. | 🔴 Drill tx on 18 Nov, hash by 19 Nov |
| **19–26 Nov** | **Exams.** Nothing required. Optional, only if relaxed: let Claude draft READMEs or threat models. Workshop 3 (20 Nov): watch the recording later. | — |
| **27–29 Nov** | P3: finish features + UI. **P4 Leash-Q**: build it (reusing the design and policy logic). Workshop 4 (27 Nov 22:00 IST): submission clinic. | — |
| **30 Nov – 2 Dec** | P1 finish (QCAI audit, UI). Videos (≤3 min), covers, READMEs, `AI_USAGE.md`, GitHub App on each repo, kits ticked honestly. | 🔴 **Final: 3 Dec 05:29 IST**. Aim for **2 Dec evening**. |
| 6–15 Dec | Reply to any finalist change request within 48 h. Ask friends with QoreX mainnet wallets to vote. | — |

**If time runs short, cut in this order:** P5 (dropped by default now) → P1 polish → P4. **Go/no-go on P4: 27 Nov.** If P3 isn't more than 70% done by then, put everything into P3 + polish. P1 (drill) and P2 are done before the exams and protect a minimum payout. P3 is the flagship and must not be cut.

### Drill: how to survive (from the docs)
- Once an ML-DSA-87 key is bound, **every native tx needs a hybrid signature** (an ECDSA-only tx is refused with code 20). So the leaked ECDSA key can't send native funds.
- The classical key alone **can't open an EVM window** (code 26 with no live window). ⚠️ Any window **still open** during the drill *is* usable by the bot, so close it or let it expire before 18 Nov 00:00 UTC. Never list a drainable contract in a window's `allowed_targets`.
- Contracts we submit (max 5) must not trust `msg.sender` alone. Value-moving functions must require a `pqcVerify` ML-DSA signature over (action, amount, nonce, chainId).
- Write a short threat model; the jury uses it to break ties.
- Use a **throwaway** account. Its key gets published.

### The ETHGlobal "Leash" repo: verdict
Repo: github.com/IMPERIAL-X7/EthGlobal_Mumbai (built 5–7 Nov 2026 for ETHGlobal Mumbai).
- **Don't submit it as-is or modify that repo.** It has zero QoreChain integration: Hedera vaults, World ID and ENS are all the chain-facing parts. It is also a submission to another hackathon. QoreChain rules require "built during the event", check commits made during the fest, say "copied projects are disqualified", and don't allow a repo used by another project. Submitting it is a disqualification risk for no gain.
- **But the concept fits the AI Agents track almost exactly**, so rebuild it in a **fresh repo** as P4:
  - Agent-signed "everyday" payments → a smart-account **linked authenticator** bounded by spending rules (`per_tx_limit`, `daily_limit`, `allowed_denoms`, `allowed_evm_calls`) + a **scoped EVM window** (value/tx/duration/target limits).
  - "Only the owner can approve" → the owner's **ML-DSA (PQ) signature**, which the agent can never produce. Docs: smart-account owner keys aren't bounded by spending rules, but linked authenticators are, which is exactly Leash's split.
  - Authenticated messaging → signed agent ↔ server ↔ merchant messages (QoreSign).
  - Reusable pieces: product story, policy engine logic, agent SDK shape, escalation eval and its data, web UI design.
- In the README, say plainly: "Concept based on my earlier ETHGlobal Mumbai project Leash (link); all code here is newly written for QoreChain." Confirm with the organisers on Discord first.
- Verdict: the idea is strong, but the code is not "god level" *for this hackathon*. Port the idea, not the repo.

### Avoid overlap with existing entries
Projects already public: "Sealed Disclosure" (Encrypted Apps), "QoreWitness" (PQ dApp), "Q-Day Readiness Audit" and "Quantum-Safe Certificate" (Quantum Pass). Check the feed again before choosing ideas.

### Key tech facts (for building)
- QoreSeal (`@qorechain/qoreseal`): ML-KEM-1024 envelopes to 1–1,024 recipients. Register a key with `MsgRegisterKEMKey` (requires a bound ML-DSA-87 key). Query `GET /qorechain/pqc/v1/kem/{address}`. Examples in github.com/qorechain/qoreseal (`register-and-encrypt`, `private-rollup`). The envelope isn't signed, so sign it with QoreSign.
- `pqcVerify(bytes pubkey, bytes sig, bytes msg)` precompile at `0x…0A01` (~85–90k gas). `pqcKeyStatus(address)` at `0x…0A02`. Inactive addresses return success with empty data, so **check the return length**.
- EVM window: `MsgOpenEVMWindow`, 1–17,280 blocks, 1–1,000 txs, `max_value`, `allowed_targets` ≤16. A scoped window refuses contract creation, so deploy with an unscoped window, then use scoped ones.
- Smart accounts: `x/abstractaccount` (testnet only). Spending rules bind linked authenticators only.
- Example apps: github.com/qorechain/build-before-qday (`workshop-1`, Apache-2.0).
- **Unknown, ask organisers:** what the "two-stage QCAI audit" (PQ dApp requirement) is, and what "authenticated messaging" (Agents requirement) means exactly.

---

## 1. Overview

| Item | Detail |
|---|---|
| Name | Build Before Q-Day: The QoreChain Developer Fest (#BuildBeforeQDay) |
| Organiser | QoreChain Association |
| Format | Online, 4 weeks, build on the **QoreChain testnet** |
| Theme | Post-quantum (PQ) security: hybrid ECDSA + ML-DSA signatures, ML-KEM encryption, PQ-safe dApps/agents/rollups |
| Eligibility | **18+**, global. No country ban found (except raffle payouts under sanctions law). No KYC mentioned. Winners may be asked for payout details. |
| Prize pool | **$20,000**, paid in **stablecoin** (USD) on 17–22 Dec 2026. No vesting. |
| Follow-on grants | $30,000 in QOR from Jan 2027, paid against milestones (see §2.3) |
| Registered | "76 builders registered". About 4 public projects at the time of research, so **competition is low right now** |

---

## 2. Tracks (categories) & prizes

### 2.1 Category bounties: **each project enters exactly ONE**

| Category | Team | What to build | Hard requirements | Prizes | Pool |
|---|---|---|---|---|---|
| **Quantum Pass** (beginner) | 1–2 | Small original app, tool, game or bot | `create-qorechain-dapp`, connect QoreX wallet, deploy on testnet, **1 hybrid-signed tx** | **10 × $150** + **20 × $50 raffle** | $2,500 |
| **Post-Quantum dApp** | 1–3 | EVM dApp whose sensitive actions get PQ protection (vault, DAO, marketplace, escrow) | Scoped EVM window, `pqcVerify`, two-stage QCAI audit, **Foundry/Hardhat tests** | $1,500 / $750 / $500 | $2,750 |
| **Post-Quantum AI Agents** | 1–4 | Autonomous agent with on-chain spending/access limits (DCA bot, bill payer, arbitrage, treasury) | Scoped EVM window; tx/value/duration/target limits; smart-account spending rules; authenticated messaging | $1,500 / $750 | $2,250 |
| **Encrypted Apps** | 1–4 | PQ encryption to QoreChain-addressed recipients (private messaging, sealed-bid auction, payroll, doc sharing) | ML-KEM-1024, registered recipient keys, ML-DSA key binding, client-side encrypt/decrypt (QoreSeal) | $1,500 / $750 | $2,250 |
| **Cross-VM** | 1–4 | EVM contract atomically calls an approved Native contract (vesting, escrow, hybrid DAO) | Working atomic EVM→Native call on testnet | **"To be announced"** ⚠️ | not in the $20k |
| **Protocol Builders** (expert) | 2–4 | Rollup or sidechain with settlement verification, monitoring and confidential data | ML-DSA-signed batches, withdrawal, verified settlement receipt, watchtower, ML-KEM data protection, **threat model** | **$3,000 / $1,500** | $4,500 |

⚠️ **Cross-VM:** its prize is "TBA", and the $20k pool adds up exactly *without* it. It may end up unfunded. Avoid it unless a prize is announced.

### 2.2 Special awards: open to **every** project, on top of its category

| Award | How to win | Prize | Stacks with other prizes? |
|---|---|---|---|
| **Q-Day Survivor** | Top 5 in the Q-Day Drill (18 Nov). A bot attacks your account using its *classical* ECDSA key, and PQ protection must stop it. | 5 × $200 | Yes |
| **People's Choice** | Community vote with QoreX **mainnet** wallets (3 votes per wallet, max 1 per project, team can't vote for itself) | $500 / $300 / $200 | Yes |
| **Best AI-Native Build** | Add `AI_USAGE.md` documenting the AI workflow, the AI-generated work and the human contribution | 1 × $500 | Yes |
| **Quantum Campus** | **Every** team member is a verified student (student card or institution letter) | 1 × $500 | Yes |
| **Regional Awards** | Best in region: Europe / Americas / MEA / **Asia-Pacific** / Türkiye. Choose the country on the project form. | 5 × $200 | ❌ Only if the project wins **no other prize** |
| **Top-Quality Awards** | Jury score ≥ 70/100 + passes all checks | 7 × $250 | ❌ Only if the project wins **no other prize** |

The last two work as **consolation prizes**. A solid project that misses its category podium can still earn $200–250.

### 2.3 Follow-on grants (paid in QOR, from Jan 2027, milestone-based)
- Community Grant up to $5k (Quantum Pass, Intermediate, special-award projects)
- Association Grant up to $10k (Advanced) / $15k (Expert)

---

## 3. Deadlines & checkpoints (UTC)

| Date | Event | Action for us |
|---|---|---|
| 4 Nov | Registration + building open | — |
| 12 Nov 15:00 | Workshop 1: first hybrid-signed tx (ended) | Watch the recording if there is one |
| **14 Nov 12:00** (17:30 IST) | Workshop 2: PQ dApps & AI agents | Attend |
| **17 Nov 23:59** (18 Nov 05:29 IST) | 🔴 **Q-Day Drill registration closes** | Register a project + fresh drill account **before this** |
| **18 Nov 00:00–23:59** | 🔴 **Q-Day Drill** + mid-hack challenges | Keep the drill account alive |
| **19 Nov** | Submit the drill proof tx hash on the project page (stated only on `/start`) | Submit the hash |
| 20 Nov 16:30 | Workshop 3: Encrypted apps, cross-VM, mid-hack challenges | Attend |
| 27 Nov 16:30 | Workshop 4: Protocol building + submission clinic | Attend, ask questions |
| **2 Dec 23:59** (3 Dec 05:29 IST) | 🔴 **FINAL SUBMISSION DEADLINE.** No submit button: the project page locks read-only. | Finish everything by 2 Dec IST evening |
| 3–5 Dec | Submission checks (automatic + manual) | — |
| 6–15 Dec | Jury judging + People's Choice vote. Finalists may get a change request with **48 h to reply**. | Watch email/Discord daily. Campaign for votes. |
| 16 Dec | Winners announced at the live demo show | — |
| 17–22 Dec | Payouts (stablecoin) | Have a wallet ready |
| Jan 2027 | Grants start | Apply if a project is worth continuing |

**Time left at research date: about 19 days.**

---

## 4. Participation rules that drive our strategy

- **One GitHub account per person. Multiple accounts for one person are prohibited** and lead to removal of the project or the account. ➜ **Do NOT use alt accounts.** It is unnecessary anyway (next point).
- **One person may build more than one project** (rules + FAQ: "Yes").
- **Each project enters exactly one category** and is automatically eligible for all special awards.
- Being on several teams at once is **not stated** either way. ➜ Ask on Discord before relying on it. The safe pattern is that each project's team is a *subset* of us, e.g. A+B do project 1, C+D do project 2, and everyone can solo a Quantum Pass.
- Every team member registers individually: GitHub + X + QoreX testnet address all connected.
- The work must be original and built during the event (commits are checked). Libraries/kits are allowed but must be credited in the README. **Copied projects are disqualified**, and spam is banned, so each project must be genuinely different.
- Licence: MIT or Apache-2.0 file in the repo. One repo per project.

### Submission checklist (every project)
- [ ] Public GitHub repo, MIT/Apache-2.0 `LICENSE`, README (what it is + how to run it + credits)
- [ ] Commits made during the fest
- [ ] **QoreChain Build GitHub App** installed on the repo (from "My space")
- [ ] Cover image 16:9, ≥1200×675, JPG/PNG/WebP, ≤5 MB
- [ ] Demo video ≤ 3 min showing it working
- [ ] At least one testnet address the project uses (`qor1...`)
- [ ] Kits/features ticked **only if really in the code** (verified from dependencies and code)
- [ ] Deployed and used on testnet
- [ ] `AI_USAGE.md` (free shot at Best AI-Native Build, so add it to every project)
- [ ] Category extras: tests (PQ dApp), threat model (Protocol Builders)
- [ ] Country chosen on the project form (India → Asia-Pacific regional)

### Judging
Automatic + manual checks, then the jury scores each project against its **category rubric**. **No weights or rubric are published.** Top-Quality needs ≥ 70/100. Ask in Discord or Workshop 4 for the rubric.

---

## 5. Strategy: how to maximise total winnings

### 5.1 Key observations
1. **Competition is thin** (76 builders, about 4 public projects on 13 Nov). Most categories have only 2–3 paid places, so just submitting a *complete, passing* project in a hard category has good odds.
2. **Prizes stack per project.** One strong project can collect category + Drill + AI-Native + Campus + People's Choice.
3. **Every project has a consolation floor** (Regional $200 / Top-Quality $250) if it wins nothing else.
4. **Quantum Pass is close to free money.** 30 paid slots (10 × $150 + 20 × $50 raffle) for small projects. With a few dozen entrants, each valid entry has a high chance of something. But entries must be original and distinct, not spam.
5. **Harder categories mean fewer entrants.** Protocol Builders ($3k/$1.5k) needs a team of 2+ and a lot of work, so it may get only 1–3 entries. If we can finish it, even 2nd place pays $1,500.
6. **We're students (IIT Delhi)**, so Quantum Campus ($500, only 1 winner) is realistic if *every* member on that project is a student. Our region is Asia-Pacific.

> ⚠️ §5.2–5.5 were written assuming a team. **We're solo, so §0 is the current plan.** These sections are kept for reference.

### 5.2 Recommended portfolio (assumes a 3–4 person team; adjust to headcount)

| # | Project | Category | Who | Effort | Target prizes |
|---|---|---|---|---|---|
| **P1 (main)** | Strongest idea, all-student team | **Encrypted Apps** *or* **PQ AI Agents** (pick after Workshop 2 and a docs/kit check) | 2 people | High | Category 1st/2nd ($1,500/$750) + Drill ($200) + AI-Native ($500) + Campus ($500) + People's Choice; fallback Top-Quality/Regional |
| **P2 (secondary)** | Different idea | **Post-Quantum dApp** (3 paid places, the most forgiving category) | 1–2 people | Medium | $1,500 / $750 / $500; fallback Top-Quality $250 or APAC $200 |
| **P3, P4 (cheap)** | Small but original apps/tools/games | **Quantum Pass** (one per person, teams of 1–2) | each member | Low (1–2 days) | $150 slot or $50 raffle each; fallback Regional/Top-Quality |
| *P5 (stretch)* | Rollup/sidechain | **Protocol Builders** | only if P1 is on track by ~24 Nov and RDK kit looks usable | Very high | $3,000 / $1,500 |

**Why Encrypted Apps or AI Agents for P1:** a $1,500 top prize, a manageable scope (kits like QoreSeal and smart-account spending rules do most of the heavy lifting), and probably fewer entrants than PQ dApp. Choose by which kit works more smoothly in a 1-day spike.

- An **AI agent** makes for an impressive demo, which helps People's Choice and AI-Native.
- A **sealed-bid auction / private messaging** app is simple to explain and fits the Drill well.

**Protocol Builders option:** if your team is strong in systems/Go/Rust and the RDK kit has a working template, consider making it **P1 instead of** Encrypted/Agents. It's the highest payout with probably the fewest competitors. Decide by **16–17 Nov** after reading the RDK docs. Don't do both big projects with a small team.

**Avoid:** Cross-VM (prize TBA/unfunded), unless it's announced with money attached.

### 5.3 Must-do quick wins
1. **Q-Day Drill (5 × $200).** Register P1 (or any project) **before 17 Nov 23:59 UTC**: fresh testnet account with an ML-DSA-87 key registered, its ECDSA private key, up to 5 contract addresses, and at least 1 normal tx (submit the hash). Ranking order: proof → fewest successful attacks → most value kept → threat-model tiebreak. Make contracts that **require PQ (ML-DSA) authorisation** so a stolen ECDSA key can't move funds. **Never use a key that matters.** This needs a project page created early, so create P1's page this weekend even if it's a stub.
2. **`AI_USAGE.md` in every repo.** We'll use Claude anyway; documenting it costs 20 minutes.
3. **Quantum Campus:** keep P1's team all-student and have student IDs ready.
4. **People's Choice:** voters need QoreX **mainnet** wallets. Line up friends/classmates early (only 1 vote per wallet per project). Don't break the vote-manipulation rule: no fake wallets, no buying votes.
5. **Country = India** on every project form (Asia-Pacific).

### 5.4 Rough expected value (very rough, for later review)
| Scenario | Estimate |
|---|---|
| Conservative (P1 2nd, P2 Top-Quality, 2× QP raffle, Drill) | ~$750 + 250 + 100 + 200 + AI/Campus chance ≈ **$1.3k–2k** |
| Good (P1 1st + Campus + AI-Native + Drill, P2 2nd, 2× QP $150) | ~$1,500 + 500 + 500 + 200 + 750 + 300 ≈ **$3.7k** |
| With Protocol Builders success | +$1.5k–3k |

### 5.5 Proposed timeline (IST-friendly)
| Dates | Goal |
|---|---|
| 13–14 Nov | Everyone registers (GitHub + X + QoreX). Do the 30-min tutorial and get faucet funds. Attend Workshop 2 (14 Nov 17:30 IST). Pick P1/P2 categories. |
| 15–17 Nov | Create P1 project page. Build + register the **Drill** account/contracts (deadline 18 Nov 05:29 IST). Each member starts a Quantum Pass project. |
| 18–19 Nov | Drill day. Submit the proof hash by 19 Nov. Finish and submit the Quantum Pass projects (keep improving until the deadline). |
| 20–28 Nov | Build P1 + P2 core features. Attend Workshops 3 & 4. Ask for the judging rubric. Decide go/no-go on Protocol Builders by 24 Nov. |
| 29 Nov – 1 Dec | Polish: README, tests, threat model, `AI_USAGE.md`, cover image, ≤3-min video. |
| **2 Dec (IST evening)** | Final checklist pass. Everything done well before **3 Dec 05:29 IST**. |
| 6–15 Dec | Monitor for the 48-h change request. People's Choice outreach. |

---

## 6. Open questions to ask on Discord
- Can one person be a member of several teams/projects at once?
- Is there a cap on projects per person or per category?
- Is Cross-VM funded? How much?
- Is the judging rubric or its weights published?
- Is the 19 Nov drill-proof deadline (only on `/start`) official?
- Can one person enter the drill with more than one project (each with its own fresh chain account)?
- What is the "two-stage QCAI audit" required for the PQ dApp category?
- What counts as "authenticated messaging" for the AI Agents category?
- Is it OK to rebuild the *concept* of my ETHGlobal Mumbai project (Leash) from scratch on QoreChain, in a new repo, crediting the original?

## 7. Resources
- Hackathon: https://build.qorechain.io (rules `/rules`, start guide `/start`, FAQ & timeline `/about`, kits `/kits`, find team `/team`)
- Tutorial (~30 min): https://docs.qorechain.io/build-before-qday
- Docs: https://docs.qorechain.io · SDK quickstart: https://docs.qorechain.io/sdk/quickstart/ · MCP: https://docs.qorechain.io/developer-tools/mcp
- Starter: `npx create-qorechain-dapp my-dapp` (Node ≥ 20)
- Testnet: chain id `qorechain-diana`, EVM chain id `9800`
  - RPC https://rpc-testnet.qore.host · API https://api-testnet.qore.host · EVM https://evm-testnet.qore.host
- Faucet (QOR + fUSD/fETH/fBTC every 24 h): https://dashboard.qorechain.io/faucet
- Explorer: https://explore.qore.network · Wallet QoreX: https://qorechain.io/qorex
- Discord https://discord.gg/qorechain · Telegram https://t.me/QorechainCommunity · GitHub https://github.com/qorechain
- Workshops (Luma): W2 https://luma.com/2m9pgcp2 · W3 https://luma.com/tzxebs2b · W4 https://luma.com/rli48c3m
- Kits: create-qorechain-dapp, qorechain-pqc, QoreSign, QoreSeal, QoreX integrations, wallet adapter, RDK, MCP + qore CLI, Asset Kit, QoreScan, Custody kit, chain bridge, Handles, PQ light client

## 8. Decision log (fill in as we go)
| Date | Decision | Reason |
|---|---|---|
| 13 Nov | No alt accounts | Rules prohibit multiple accounts; multiple projects per person are allowed anyway |
| 13 Nov | Going solo; Protocol Builders dropped | Needs a team of 2+ |
| 13 Nov | 4 projects: PQ dApp (drill), Quantum Pass, Encrypted Apps (flagship), AI Agents (Leash-Q); optional 2nd QP | Thin competition; every complete project has a $200–250 consolation floor; 4 is the most one person can polish in 19 days |
| 13 Nov | Don't resubmit the ETHGlobal Leash repo; rebuild the concept on QoreChain in a new repo | No QoreChain integration; "built during event" / copied-work / repo-reuse rules |
| 13 Nov | Exams 19–26 Nov: P1 + drill + P2 + P3 core done before 19 Nov; P5 dropped by default; P4 go/no-go on 27 Nov | Only ~12 working days in total |
| 13 Nov | One public repo per project; Qore_Project = planning/notes only | Rules: a repo can't be used by another project; licence, GitHub App and commit checks are per repo |
| 14 Nov | Campus network (Cisco Umbrella) blocks build/docs/dashboard.qorechain.io + testnet REST/RPC; only the EVM RPC works. Use a hotspot/VPN for chain and site steps; read docs from github.com/qorechain/qorechain-docs | Found while checking access |
| 14 Nov | P1 handoff written: `P1_HANDOFF.md` (copy into the P1 repo as `CLAUDE.md`) | Context for the next agent |
| 14 Nov | VPN fixes network access | All qorechain hosts reachable over VPN |
| 14 Nov | Competitor **"Leashed"** (AI Agents: capped vault + window + Claude agent; also claims Campus/APAC-IN/AI-Native). P4 must differentiate: protocol-level smart-account authenticators + spending rules, PQ-signed escalation, authenticated messaging, 402 commerce, escalation eval. Don't use the name "Leash". | It's in the feed, live on testnet |
| 14 Nov | Competitor **"Sealed Disclosure"** (Encrypted Apps: PQ vuln-report inbox, strong). P3 should avoid inbox/drop ideas; recommended: sealed-bid auction | Avoid head-on overlap |
| 14 Nov | P2/P3/P4 handoffs written (`P2_HANDOFF.md`, `P3_HANDOFF.md`, `P4_HANDOFF.md`) | One per repo, as `CLAUDE.md` |
| | | |
