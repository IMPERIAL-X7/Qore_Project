# P3 Handoff: Encrypted App (FLAGSHIP)

> **For the next Claude agent working on P3.** Copy this file into the P3 repo as `CLAUDE.md`.
> Written 14 Nov 2026. Full research and strategy: `~/Documents/GitHub/Qore_Project/HACKATHON_SUMMARY.md` (read §0). `P1_HANDOFF.md` in the same folder has more EVM/precompile detail (pqcVerify, windows, Hardhat config).
> **(verified)** = read from official QoreChain code/docs source; **(unverified)** = test it.

---

## 1. Context in 60 seconds
- **Hackathon:** "Build Before Q-Day: The QoreChain Developer Fest" (build.qorechain.io), online, QoreChain **testnet** `qorechain-diana`. Prizes are paid in stablecoin.
- **User:** solo student (IIT Delhi, India), builds with Claude, aims for top quality. **End-sem exams 19–26 Nov.**
- **P3 is the flagship.** It must not be cut, and it gets the most polish.
- **Prizes it targets:** Encrypted Apps **$1,500 / $750** (only 2 places) + Best AI-Native Build $500 + Quantum Campus $500 + People's Choice ($500/300/200) + Q-Day-style polish. Fallbacks if it misses the podium: Top-Quality $250 (≥70/100), Regional Asia-Pacific $200.

## 2. Timeline (IST)
| When | Goal |
|---|---|
| **17–18 Nov** | **De-risk the core before exams:** derive seal keys → register the ML-KEM key on testnet → seal to an address → open in the browser, end to end. Minimal UI. Create the project page + repo with real commits. |
| 19–26 Nov | Exams. Nothing required. |
| **27–30 Nov** | Full features, contract, UI polish, tests. |
| 30 Nov – 2 Dec | README, threat model, video (≤3 min), cover, `AI_USAGE.md`. |
| **2 Dec 23:59 UTC = 3 Dec 05:29 IST** | 🔴 Final. The page locks. Aim to finish on 2 Dec evening. |

## 3. Category rules: Encrypted Apps (teams of 1–4) (verified)
"An app using PQ encryption for QoreChain-addressed recipients" (examples: private messaging, sealed-bid auction, confidential payroll, document sharing). **Hard requirements:**
1. **ML-KEM-1024 encryption**
2. **Registered recipient keys** (on-chain KEM key registry)
3. **ML-DSA key binding** (accounts with a bound ML-DSA-87 key; recipient cards signed with ML-DSA)
4. **Client-side encrypt/decrypt** (in the browser, never on a server)

The jury rubric isn't published. Assume real usefulness, correct crypto usage, completeness on testnet, UX and demo, and docs/threat model all count.

## 4. Competition (checked 14 Nov)
**"Sealed Disclosure"** (Encrypted Apps) is a strong, polished entry: a post-quantum **vulnerability-report inbox**. It has KEM registry + ML-DSA-signed recipient cards, browser sealing (hybrid ML-KEM-1024 + X25519, AES-GCM), a `SealedInbox` contract that checks the reporter's ML-DSA signature with the precompiles, decrypt-only seal keys and signed receipts. **Don't build an inbox/drop/whistleblower app.** Beat it on a different use case, more QoreSeal features and a better demo. Check https://build.qorechain.io/feed.json for new entries before choosing.

## 5. Idea options (pick with the user at kickoff)

**A. ⭐ Recommended: "Q-Day-proof Sealed-Bid Auction"**
- Story: **harvest-now-decrypt-later.** Classical-encrypted bids recorded today can be read by a future quantum attacker. Sealed bids also need privacy *and* binding.
- Flow: the seller creates an auction (contract on the EVM lane) with an auction recipient key. Each bidder (1) commits `keccak(bid, salt, bidder)` on chain and (2) seals `{bid, salt}` client-side with QoreSeal to **[auctioneer, bidder itself, optional auditor]**, using `purpose: "bid:<auctionId>"` and `aad = bidder address`. The envelope is stored on chain or IPFS with its hash on chain. The bidder signs the bid statement with ML-DSA, and the contract checks it with `pqcVerify`. After the deadline, the auctioneer decrypts in the browser and reveals the bids; the **contract checks each reveal against the commitment**, so the auctioneer can't fake or drop bids without it showing. Settle the winner (fUSD/QOR escrow as a stretch goal).
- It uses many QoreSeal features: multi-recipient, AAD, purpose binding, recipient cards, auditor key, plus `pqcVerify` on chain.
- Trust caveat to document: the auctioneer can peek early. Mitigations in the threat model: auditor co-recipient, reveal-commitment checks, and (stretch) a 2-of-N or time-lock idea.

**B. "Confidential payroll / invoices with auditor view keys"**: the employer seals payslips/invoices to the employee + a per-quarter auditor key (`deriveSealKeys` index per period); amounts are paid on chain while the details stay sealed. Strong "real business" story.

**C. "Private group rooms with epoch keys"**: an encrypted group space where removing a member rotates the epoch key (`EpochKeyManager`), so removed members can't read new messages (forward secrecy on membership). Anchor envelope hashes on chain. Technically impressive, but closer to "messaging", which is more crowded.

## 6. Verified technical reference: QoreSeal (`docs/developer-tools/qoreseal.md`)
- Package: **`@qorechain/qoreseal` 0.1.0** (Apache-2.0; Node ≥20; ESM+CJS; subpaths **`/network`** and `/testing`). Depends on `@qorechain/pqc` 0.2.3 and `@qorechain/qoresign` 0.1.0. Repo: github.com/qorechain/qoreseal, with examples **`examples/register-and-encrypt`** (the full testnet flow; **start here**) and `examples/private-rollup`.
- Primitives: ML-KEM-1024 (encap key 1,568 B, decap key 3,168 B, ciphertext 1,568 B), X25519, SHA3-256 combiner, HKDF-SHA-256, AES-256-GCM.
- **Modes:** `hybrid` (default: ML-KEM + X25519; the recipient's X25519 key comes from their **recipient card**) or `mlkem` (explicit only). Without a card you must pass `mode: "mlkem"`.
- **Context binding:** HKDF info = `"qorechain-kem-v1|" + chainId + "|" + purpose`, plus optional AAD. A wrong chainId/purpose/AAD gives `DECRYPTION_FAILED`. Chain id and purpose are **not** in the envelope, so the recipient must pass the same values.
- Envelope: magic `QSEL`; size `56 + 1,664 × recipients + plaintext` (hybrid). 1–1,024 recipients. Text form `envelopeToText` → `"qoreseal:" + base64url`. `anonymous: true` zeroes the hints.
- Offline API: `generateSealKeys()`, `deriveSealKeys({ mnemonic })` (index 0; the mnemonic is the backup), `recipientOf(keys)`, `seal({chainId, purpose, recipients, plaintext, aad?})`, `open({chainId, purpose, envelope, keys, aad?})`, `validateMlkemPublicKey`.
- **On-chain registry** (module `qorechain.pqc.v1`): `MsgRegisterKEMKey {sender, algorithm_id: 2, public_key}` / `MsgRemoveKEMKey`. Type URLs `/qorechain.pqc.v1.MsgRegisterKEMKey`, `/qorechain.pqc.v1.MsgRemoveKEMKey`. **The sender must already have a registered ML-DSA-87 key.** Sign with QoreSign **`signHybrid`**, `simulateTx`, then send with `submitWithSignBytesFallback`. Helper: `buildRegisterKemKeyMessage({ sender, mlkemPublicKey })`. One key per account; registering again replaces it **and retires every card made for the old key**.
- Query: `GET https://api-testnet.qore.host/qorechain/pqc/v1/kem/{qor1…|0x…}` → `{found, key:{address, algorithm_id, algorithm_name, public_key, registered_height}}`.
- Refusal codes (codespace `pqc`): 250 registry not enabled · 251 invalid KEM key · 252 no KEM key for the account · 253 key already published · 254 needs a registered PQ signature key. `describeKemRegistryError(codespace, code)`.
- **Recipient card:** about 6.7 KB JSON, ML-DSA-87-signed via QoreSign message signing over `QoreSeal recipient card v1` + chainId + address + SHA3-256(ML-KEM key) + X25519 key + issue time. Build it with `signRecipientCard({ chainId, address, keys, classicalKey, pqKey })`; verify with `verify_recipient_card`/TS equivalent. A forged or stale card only downgrades to ML-KEM strength.
- **Sender helper:** `sealToAddresses({ rest, chainId, purpose, recipients: [{address, card}], plaintext })` (also `fetchKemKey`, `fetchMlkemPublicKey`, `resolveRecipient`).
- **Envelopes aren't signed.** Sign them with QoreSign `signMessage` (or check an ML-DSA signature on chain with `pqcVerify`, as in P1) so the sender is authenticated.
- Groups: `EpochKeyManager` (new epoch key on each membership change), `PrivateBatchCodec`; error codes `NOT_A_RECIPIENT`, `DECRYPTION_FAILED`, `CARD_INVALID`, `RECIPIENT_NEEDS_X25519`, `UNKNOWN_EPOCH`, `MALFORMED_ENVELOPE`.
- QoreSeal protects **content only**. Addresses, timing, amounts, envelope sizes and recipient counts stay public. Say so in the threat model.

### Wallet/browser realities (verified, `docs/developer-tools/qorex-integrations.md`)
- QoreX in the browser: **native lane `signAndBroadcast` works** (QoreX hybrid-signs). **EVM signing/sending via QoreX is NOT supported yet**, and QoreX message signing (ADR-36 + ML-DSA) is only "planned". The page **cannot** access the user's ML-DSA key.
- So for a browser app that needs ML-DSA signatures, recipient cards and EVM calls, a practical design is an **in-app PQ key derived from a mnemonic/passphrase in the browser** (like `deriveSealKeys` / `deriveUnifiedAccount`), with QoreX used for connect + native payments. Another team hit the same issue ("QoreX mobile uses a coin-118 key, can't sign EVM"). Decide the key UX early; it's the main UX risk.
- The public REST sends **no CORS headers**, so use a proxy (Vite `/lcd` in dev, a serverless rewrite in prod).
- Testing: `@qorechain/qorex-wallet-mock` + Playwright fixtures.

### Chain basics (see P1_HANDOFF §6 for full detail)
EVM RPC `https://evm-testnet.qore.host` (9800) · REST `https://api-testnet.qore.host` · RPC `https://rpc-testnet.qore.host` · faucet `https://dashboard.qorechain.io/faucet` · explorer `https://explore.qore.network`. EVM txs need a registered ML-DSA-87 key + a live EVM window (`pnpm window` helper from `build-before-qday/workshop-1/01-qday-counter`). `pqcVerify(pubkey 2592B, sig 4627B, msg)` at `0x…0A01`; `pqcKeyStatus(addr)` at `0x…0A02` (check `possessionProven`). Scoped windows refuse contract creation.

**Network blocker:** the campus network (Cisco Umbrella) blocks the qorechain.io sites and testnet REST/RPC. **The user's VPN fixes it.** Never use `curl -k`. Docs source for offline reading: github.com/qorechain/qorechain-docs.

## 7. Submission checklist
- [ ] Public repo, MIT/Apache-2.0 LICENSE, README (problem, how it works, architecture diagram, how to run it, **credits**: QoreSeal examples, workshop templates).
- [ ] Commits throughout the fest. **QoreChain Build GitHub App** installed.
- [ ] Live on testnet: contract address(es), `qor1…` addresses, registered KEM key tx, sample envelope txs in the README.
- [ ] `THREAT_MODEL.md` (what's hidden and what's public; harvest-now-decrypt-later; auctioneer/key-holder trust; card downgrade; key loss).
- [ ] Tests (crypto round-trip, wrong purpose/AAD fails, contract tests).
- [ ] Hosted demo; cover 16:9 ≥1200×675 ≤5 MB; video ≤3 min (show encrypt in the browser → on chain → decrypt; show a non-recipient failing).
- [ ] `AI_USAGE.md`. Kits ticked only if really used (QoreSeal, QoreSign, SDK, qorechain-pqc, QoreX, wallet adapter...). Country = India.

## 8. Rules
Original work during the event; kits/templates credited; copied = disqualified. One account per person (no alts). One repo per project. Never commit keys, mnemonics, seal keys or recovery codes.

## 9. Order of work
1. Re-check the feed; confirm idea A/B/C with the user.
2. Clone `qorechain/qoreseal` and run `examples/register-and-encrypt` on testnet (VPN on).
3. Scaffold (create-qorechain-dapp `viem-wagmi` or `fullstack-web` + a Hardhat contracts package), commit.
4. **Before 19 Nov:** the browser seal/open round trip with on-chain KEM keys working. Push.
5. After exams: contract + full flow, UI, tests, threat model, docs, video.
