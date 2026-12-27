# Security Policy

## Reporting a vulnerability

Email **security@ochk.io** with:

- A clear description of the issue and the affected component.
- Reproduction steps (proof-of-concept preferred; minimal test vector is fine).
- Your assessment of impact: what can an attacker do, under what assumptions?
- Whether you want credit when we publish the fix.

We aim to reply to every report within 30 days. We can't promise a time to a fix yet. Do not file public GitHub issues for suspected vulnerabilities.

## Scope

This document covers the **OC Pledge v3.0 protocol specification** in this repository. The reference implementation lives in [`orangecheck/oc-packages`](https://github.com/orangecheck/oc-packages); report issues in it to `security@ochk.io` too. The hosted reference web client at [pledge.ochk.io](https://pledge.ochk.io) is closed-source; report web-client security issues via `security@ochk.io`.

## Reference implementation status (2026-11-03)

The threat model below was originally written against the spec alone. Two reference implementations now exist and have been re-walked against every scenario:

- **`@orangecheck/pledge-core`** (TypeScript, npm) — full envelope-only verify path: shape + version + canonical-message reconstruction + id check + BIP-322 signature verify (with §7.3 agent-address override) + §4.4 state classification.
- **`orangecheck.pledge`** (Python sub-module of the `orangecheck` PyPI package) — same surface as the TypeScript SDK; cross-impl conformance against every vector in `test-vectors/` is enforced in CI.

Both SDKs cover **SPEC §9.1 steps 1–7 plus step 9**, since `@orangecheck/pledge-core@0.2.0` / `orangecheck@0.3.0`. On main they are `pledge-core` 3.7.0 and `orangecheck` 3.17.0; npm serves `pledge-core` 3.6.0 and PyPI `orangecheck` 3.15.0.

- **Steps 1–4** (version + shape + canonical-message reconstruction + BIP-322): in-SDK, no caller hooks needed.
- **Step 5 — bond live re-resolution against Bitcoin chain state.** SDK ships `verifyBond` / `verify_bond` as a pure algorithm with a caller-injected attestation lookup. The hosted `/verify` and `/p/<id>` surfaces on pledge.ochk.io supply this hook via `@orangecheck/sdk`'s `check()`, which does Nostr-discovery + Esplora chain query + signature verification, all browser-side. Cache TTL discipline remains the caller's.
- **Step 7 — agent §7.3 delegation chain.** When `via_delegation` is set AND a `delegationLookup` adapter is supplied, the SDK runs §7.3 steps 1–5 (resolve delegation envelope, confirm principal == swearer, agent == agent_address, scope constraints fit the pledge, expires_at > sworn_at), all as of the time of verification (`@orangecheck/pledge-core` 3.2.0). The hosted surfaces wire this via `@orangecheck/agent-core`'s `verifyDelegation`. Without the hook, the agent path falls back to step-6-only (signature against agent_address).
- **Step 9** (state classification): in-SDK, pure function.

What's still consumer-side after this revision:

- **Step 8 — deterministic mechanism re-evaluation against public state.** The six canonical `resolution.mechanism` grammars are validated at the regex level (`validate_resolution_query`), and `stamp_published` is refused however its query is written (SPEC §3.4.4); actual chain / Nostr / HTTP / DNS / Vote evaluation against the predicate is left to consumers. The hosted surfaces don't run step 8 themselves; they rely on a published outcome envelope being on Nostr (which the §4.4 state machine then incorporates) for the resolved verdict to surface.
- **`http_get_hash` majority-of-three and `dns_record` multi-resolver agreement** (SPEC §3.4.5, §3.4.6). The SDKs validate query shape only; consumers ship the resolver discipline at outcome-publication time.

Cross-impl conformance is gated in CI (`oc-packages/.github/workflows/packages.yml::conformance`): every PR runs both SDKs against the live `oc-pledge-protocol/test-vectors/` and fails if either drifts. The set holds 78 vectors.

## Threat model

### What OC Pledge protects

- **Authenticity of the swearer** against forgery. The BIP-322 signature in `sig.value` binds the pledge id to the swearer's Bitcoin address (or to a delegated agent's address, with the principal as the unit of accountability). Forging a pledge requires the corresponding private key.
- **Integrity of the canonical message.** The pledge id is `H(canonical_message_bytes)` and is committed to by `sig.value`. Any modification to the proposition, resolution mechanism, deadline, bond, counterparty, dispute mechanism, sworn_at, or nonce invalidates the id and the signature.
- **Bond claim integrity.** The `bond` block is committed to by the signed pledge id. A swearer cannot retroactively reduce the bond after committing.
- **Outcome-envelope integrity.** Outcome envelopes commit to the pledge id and the evidence; tampering invalidates the envelope's id and (where required) signature.
- **Resolution determinism.** For `chain_state`, `nostr_event_exists`, `http_get_hash`, `dns_record`, and `vote_resolves` mechanisms, two verifiers with the same public state produce byte-identical outcome envelopes.
- **State-machine consistency.** The §4.4 transition function is a pure function; two verifiers with the same inputs produce the same state classification.
- **Public-record permanence.** A pledge's outcome (kept, broken, expired_unresolved, disputed) is attached to the swearer's Bitcoin address and is observable to any verifier with Nostr access.

### What OC Pledge does not protect

- **Address linkability through pledge history.** The swearer's address is plaintext in every pledge envelope. A swearer who pledges from the same address over time exposes a public record of their commitments — by mechanism, by counterparty, by bond size, by outcome. This is a **privacy cost** of the protocol's value proposition (the public ledger is the entire teeth). Swearers who want pseudonymous pledges MUST swear from a fresh address — at the cost of losing identity continuity with prior pledges and any aggregated bond signal. See §"address linkability" in attack scenarios.
- **Off-protocol dispute escalation.** The protocol exposes a pre-named dispute mechanism (`vote_resolves` or `named_oracle`) and refuses to embed any post-hoc trust-ranking. A contradictory outcome is referred to the named mechanism and stays `disputed`; with no mechanism named, it times out to `expired_unresolved` (SPEC §4.5).
- **Recency of `sworn_at`.** The signer sets `sworn_at`; it is not forgery-proof. Verifiers MAY reject pledges whose `sworn_at` is far in the future of their wall clock. It orders a ledger but decides no authority: an agent's delegation is checked as of the time of verification (§7.3).
- **Counterparty cooperation.** A `counterparty_signs` pledge depends on the counterparty's willingness to sign. A non-signing counterparty drives the pledge to `expired_unresolved`.
- **A pledge signed while orangecheck held the key.** A verifier that checks key holders (SPEC §11 item 16) refuses a pledge by a key orangecheck holds. No pledge carries an anchored time, so it accepts one by a key since taken over from orangecheck whenever it was signed, as OC Attest KEY-HOLDER.md §10 names. Anyone, the swearer included, can cut a read of a signer's key-holder records short: that moves the state to unchecked, never to `broken` or void.
- **Bond seizure.** Bonds are commitments, not custody. The protocol cannot transfer or burn the bonded sats. Enforcement is by public-record exposure only.
- **Post-quantum confidentiality / authenticity.** secp256k1 and SHA-256 both break under a sufficiently large quantum computer. There is no PQ layer in v3.0.

### Assumptions the protocol makes

- **Bitcoin's security model holds.** ECDSA / Schnorr over secp256k1 remains unforgeable at current parameter sizes; the work-weighted longest chain is canonical.
- **BIP-322 is implemented correctly** by both signing and verifying clients across all common address types (P2WPKH, P2TR, P2WSH, P2PKH).
- **SHA-256 is collision-resistant.** A practical SHA-256 collision breaks pledge id uniqueness and downstream guarantees.
- **At least one queried Nostr relay is non-colluding** when looking up `nostr_event_exists` resolutions. Implementations MUST query at least two relays from the family default set.
- **At least one queried DNS-over-HTTPS resolver is non-colluding** for `dns_record` resolutions.
- **OrangeCheck attestations are resolvable against current chain state.** Bond verification depends on this.

## Normative compliance requirements

These are cryptographic correctness conditions that conforming implementations MUST satisfy:

1. **Reconstruct the canonical message before trusting the declared `id`.** Implementations MUST compute `H(canonical_message)` from the canonical-message inputs and compare to `envelope.id`. Accepting the declared `id` without reconstruction allows attackers to swap signed content.
2. **Verify `sig.value` before trusting envelope contents.** No exceptions in v3.0.
3. **Re-resolve every bond against live chain state** (SPEC §8) before attaching consequential weight to a pledge. Trusting a stale snapshot allows bond-draining attacks.
4. **Recompute deterministic outcome evidence on-demand.** A verifier presented with a deterministic outcome envelope SHOULD recompute the witness from public state.
5. **Verify `counterparty_signs` outcome signatures under the named counterparty's address.** An outcome envelope signed by a stranger MUST be rejected with `E_OUTCOME_RESOLVER_UNAUTHORIZED`.
6. **Treat abandonment as broken.** No client may distinguish `abandoned` from `broken` in the public ledger.
7. **Reject empty nonces.** A pledge with `nonce: ""` MUST fail at envelope construction.
8. **Reject unknown `v` values.** Preserve unknown optional fields when relaying; ignore them when verifying.
9. **Produce byte-identical canonical messages** for identical inputs across implementations.
10. **Sign the hex form of every id** (64 ASCII bytes) with BIP-322, not the raw 32 bytes.

## Known cryptographic caveats

- **Signature malleability.** BIP-322 signatures over Schnorr addresses (P2TR) are non-malleable. ECDSA signatures (legacy P2PKH, P2WPKH) are technically malleable, but the pledge id is bound into the signed message, so a malleated re-issue would still need the private key and would not change the pledge id.
- **No side-channel guarantees.** JavaScript crypto libraries (including `@noble/*`) make best-effort constant-time operations; a hostile host can time them anyway.
- **Nostr relay availability.** A pledge published to relays that all go offline is still a valid envelope (signed and id-bound); it just may not be discoverable until republished. Verifiers SHOULD treat absence-of-pledge differently from presence-of-broken-pledge.
- **DNS-over-HTTPS resolver poisoning.** Implementations MUST query at least two independent resolvers (SPEC §3.4.6). A coordinated attack on the named-resolver set is a realistic threat for high-value pledges; multi-resolver agreement mitigates.

## Attack scenarios

Each scenario is labeled **Mitigated**, **Partially mitigated**, **Accepted**, or **Out of scope**.

1. **Envelope tampering in transit.** An attacker modifies the proposition, resolution mechanism, deadline, bond reference, counterparty, or any other field. *Mitigated*: the envelope id is `H(canonical_message)` and is committed to by `sig.value`. Tampering fails signature verification.

2. **Replay of a BIP-322 signature across canonical messages.** An attacker takes a signature from a different OrangeCheck-family canonical message (a stamp, an attestation, an agent delegation, a vote ballot) and claims it covers a pledge. *Mitigated*: the pledge canonical message begins with `oc-pledge/v1` as a domain separator. A signature over a non-pledge message cannot verify against a pledge id. Same-domain replay across pledges is mitigated by the mandatory `nonce` field.

3. **Address linkability through pledge history (privacy cost).** A swearer's address is plaintext in every pledge envelope. An adversary who collects all `oc-pledge:*` envelopes can build a profile: how many pledges, which mechanisms, which counterparties, which bond sizes, which outcomes. *Accepted*: this is the architectural cost of the public-ledger value proposition. Swearers who want pseudonymous commitments swear from a fresh address per pledge — at the cost of losing the aggregated history that gives the bond signal continuity. The protocol surfaces this trade-off in WHY.md and SPEC §"What OC Pledge does not protect."

4. **Dispute-gaming via contradictory outcome envelopes.** In a `counterparty_signs` pledge, the counterparty publishes a `broken` outcome and the swearer counter-claims `kept` (or the reverse). Only the counterparty's outcome can settle the pledge; a counter-claim never does (SPEC §4.3, §4.5). Every date in an outcome or counter-claim, `resolved_at` and `dispute_window_ends_at` alike, is its signer's own claim and can be backdated, so neither party's dates bind the other: a counter-claim counts whenever it is dated before `expires_at`, whatever window the counterparty set. *Accepted*: a swearer can always turn a counterparty `broken` into `disputed`, or into `expired_unresolved` at `expires_at` when the pledge names no dispute mechanism. A counterparty_signs pledge's outcome holds in its state only while the swearer accepts it. A named dispute mechanism (e.g., a pre-named OC Vote poll) gives an answer beside the pledge, and the state stays `disputed` (SPEC §7.4).

5. **Bond-draining attack.** A swearer commits to a pledge bonding 5M sats × 90 days, then spends the bonded UTXO mid-pledge. The bond signal becomes false. *Partially mitigated*: SPEC §8 requires verifiers to re-resolve the bond against live chain state. A spent UTXO triggers `E_BOND_SPENT`; verifiers requiring an active bond at verification time treat the pledge as bond-invalid (functionally equivalent to a broken pledge in their policy). The state-machine classification (§4.4) is driven by outcome / abandonment envelopes — the protocol does not auto-classify spent-bond as `broken`. Consumer policy decides whether to count the pledge in the kept-rate denominator. *Accepted residual risk*: a swearer who spends mid-pledge AND whose counterparty colludes by signing `kept` (in a counterparty_signs pledge) gets a `kept` ledger entry alongside an invalid bond. Verifiers who care about bond integrity must check both. **Implementation note (2026-05)**: the hosted `/verify` and `/p/<id>` surfaces on pledge.ochk.io now perform live bond re-resolution against Bitcoin chain state via `@orangecheck/sdk`'s `check()` — Nostr discovery + Esplora chain query, all browser-side. The reference SDKs (`@orangecheck/pledge-core`, `orangecheck.pledge`) still ship `verifyBond` as a pure algorithm with a caller-injected attestation lookup; consumers using the SDKs directly need an adapter (the `@orangecheck/sdk`-based one is a single-file pattern documented in `oc-pledge-web/src/lib/orangecheck-bond.ts`). Cache TTL discipline remains the caller's.

6. **Forged outcome envelope by a stranger.** A non-counterparty publishes an outcome envelope claiming to resolve a `counterparty_signs` pledge. *Mitigated*: SPEC §11 item 10 requires verifiers to confirm the resolver §4.3 names: for `counterparty_signs`, the counterparty settles, and the swearer's own outcome is a counter-claim that never settles the pledge (§4.5). Strangers fail with `E_OUTCOME_RESOLVER_UNAUTHORIZED`.

7. **Race-to-abandon attack.** A swearer foreseeing a foreseeable resolution failure rushes to publish an abandonment envelope to dodge the `broken` classification. *Mitigated by design*: abandonment counts as `broken` in the public ledger (SPEC §5.4, WHY §H8). There is no honorable-exit ledger state that rewards the race.

8. **Deadline gaming via wall-clock manipulation.** A swearer claims a `time:` deadline and disputes that the verifier's clock matches. *Mitigated for high-stakes pledges*: swearers SHOULD use `block:` deadlines, which anchor to Bitcoin block headers and are non-malleable. Wall-clock deadlines are accepted for short-horizon use cases where the swearer's clock is acceptable.

9. **Replay of a pledge canonical message after resolution.** An attacker takes the canonical message of a kept pledge and tries to "swear" the same pledge again to inflate the swearer's kept-count. *Mitigated*: the mandatory `nonce` field guarantees that two pledges with otherwise-identical content have different ids. The signature commits to the id. Re-publishing the same envelope produces the same id; there is no second pledge.

10. **Malicious Nostr relay returns a manipulated envelope.** A relay serves a tampered pledge or outcome envelope. *Mitigated*: verifiers re-derive id from the canonical message and re-check BIP-322. Manipulated envelopes fail verification regardless of relay.

11. **Stale-bond presentation.** An attacker presents a verifier with a cached OrangeCheck attestation snapshot from when the bond was valid, hoping the verifier won't re-resolve. *Mitigated by SPEC §11.3*: implementations MUST re-resolve bonds against live chain state. Verifiers that cache results MUST honor a TTL and re-query before consequential decisions.

12. **HTTP-resolution geo-restriction.** A swearer's `http_get_hash` URL serves the expected content to North American IPs but 404s elsewhere. *Partially mitigated*: SPEC §3.4.5 requires majority-of-three-verifications for contested pledges. Sufficiently determined geo-fencing can produce different majorities in different regions; this is an inherent limit of HTTP resolution and is documented as a known limit.

13. **DNS resolution poisoning.** A targeted attack on a swearer's DNS authoritative records can flip `dns_record` outcomes. *Partially mitigated*: SPEC §3.4.6 requires multi-resolver agreement across at least two of (Cloudflare, Google, Quad9). A coordinated DNS attack on a swearer's records would require compromising the authoritative records themselves, not the resolvers.

14. **Counterparty refuses to sign (silent griefing).** A `counterparty_signs` pledge is delivered, but the counterparty stays silent through `expires_at` to deny the swearer a `kept` record. *Accepted*: the pledge resolves to `expired_unresolved`, whether or not a `dispute.mechanism` is named, since a mechanism hears only a contradiction and silence holds none (SPEC §4.5, vector `v51`). A swearer who cannot accept that risk uses a deterministic mechanism instead of `counterparty_signs`.

15. **Agent goes rogue under unscoped delegation.** A principal issues an OC Agent delegation with `pledge:create` scope and no constraints; the agent swears pledges the principal didn't intend. *Mitigated by scope grammar*: SPEC §7.3 supports `max_bond_sats`, `mechanism`, and `counterparty` constraints. Principals SHOULD issue narrowly-scoped delegations. *Residual risk accepted*: a principal who issues an unconstrained delegation accepted the risk; the public ledger reflects that the principal is the swearer of record, with the delegation cited. **Implementation note (2026-05)**: as of `@orangecheck/pledge-core@0.2.0` / `orangecheck@0.3.0`, `verifyPledge` accepts a `delegationLookup` hook that runs SPEC §7.3 steps 1–5 (resolve delegation + confirm principal/agent + validate `pledge:create` scope constraints + temporal). The hosted `/verify` and `/p/<id>` surfaces on pledge.ochk.io supply this hook automatically using `@orangecheck/agent-core`'s `verifyDelegation`, so agent-delegated pledges fail with `E_DELEGATION_*` codes when scope or principal/agent or expiry checks fail. SDK consumers must wire the hook themselves; a single-file Nostr-based adapter is documented in `oc-pledge-web/src/lib/orangecheck-delegation.ts`. Without the hook, the agent path falls back to envelope-shape + signature-only checks (step 6 only).

16. **Delegation forgery.** An attacker fabricates a delegation that authorizes them as agent for a target principal. *Mitigated*: the delegation is BIP-322-signed by the principal under OC Agent v1's verification rules. Fabricated delegations fail principal-signature check. **Implementation note (2026-05)**: same as scenario 15 — pledge-core 0.2.0+ runs the principal-signature check via the `delegationLookup` hook when supplied. The pledge envelope itself is sound (the agent_address claim is unsigned, but the BIP-322 sig.value verifies under agent_address — so a fabricated agent_address would also need a matching agent private key to produce a valid sig). The forgery vector exists only if a consumer skips the delegation lookup; the hosted web surfaces don't.

17. **Same-block resolution race.** A pledge resolves at a block height N; a transaction satisfying the predicate lands in block N+1 and the verifier classifies it as broken; another verifier sees the transaction in block N (different chain tip) and classifies it as kept. *Mitigated for confirmed transactions*: SPEC §3.4.1 grammar supports `>= confirmations` and `AT block(N)` predicates that pin evaluation to a specific block height. Fluctuation around the chain tip during evaluation is an inherent property of Bitcoin; verifiers SHOULD use a confirmation depth ≥ 6 for high-stakes pledges.

18. **Empty-nonce attack on pledge id uniqueness.** An attacker produces two pledges with identical content and (illegally) empty nonces, producing identical ids. *Mitigated*: SPEC §3.6 and §11.6 require non-empty nonces; envelope construction MUST reject. Test vector `v72-empty-nonce-rejected.json` pins this.

19. **Vote-poll manipulation in `vote_resolves` dispute.** A swearer pre-names an `vote_resolves` dispute with a poll the swearer secretly controls. *Accepted with named recourse*: the dispute mechanism is named **at swear time** in plain text. The counterparty (or the verifier) sees the named poll and can refuse to engage with the pledge. The protocol does not embed any judgment about poll legitimacy; consumers ship the policy.

20. **Side-channel leakage of BIP-322 signing.** A hostile host measures signing time to extract the private key. *Out of scope*: this is a wallet-implementation concern. OC Pledge assumes the swearer's wallet is not hostile.

21. **Collision of SHA-256 used for `pledge_id` or `bond.attestation_id`.** *Accepted*: SHA-256 collision resistance is a load-bearing assumption. A practical collision attack would break far more than OC Pledge; no protocol-level mitigation is meaningful.

22. **Key compromise of the swearer's Bitcoin private key.** An attacker with the key can forge arbitrary pledges indistinguishable from legitimate ones. *Accepted*: this is the same trust model as BIP-322 everywhere. Key rotation to a new address mitigates future risk; past pledges remain attached to the compromised address.

23. **URL-id mismatch via relay manipulation.** A pledge resolver (`/p/<id>` or any consumer building a similar surface) fetches a Nostr event for a given `<id>` URL slug; a malicious relay returns an event whose embedded envelope has `id != <slug>`. If the resolver renders the relay's envelope without re-checking the URL, a sharer's link to one pledge silently displays a different pledge to the recipient. *Mitigated by reference impl*: the hosted `/p/<id>` resolver hard-fails (parse-error panel) when the relay-returned envelope's `id` does not equal the URL slug, even if BIP-322 verifies for the substituted envelope. The same defense applies to share-link fragments (`#<base64url>`): the fragment-decoded envelope is rejected if its `id` differs from the URL. Surfaced during the `oc-pledge-web` resolver build (commit `584de0d`); not anticipated in the original spec but documented here for downstream implementers. *Implementation requirement*: any consumer-built deep-link resolver SHOULD reject relay-returned envelopes whose embedded `id` does not match the URL identifier.

24. **Wrong-target BIP-322 sign-target bug.** A swearer's wallet adapter receives the canonical-message bytes (or any other artifact) instead of the lowercase-hex pledge id, and signs that. SPEC §3.5 requires `sig.value := BIP322(swearer.address, hex(pledge_id))` — any other target produces signatures that no conforming verifier will accept, breaking the swearer's pledge's `kept`-record permanently. *Mitigated by spec*: `verify_pledge` reconstructs the id from the canonical message and runs BIP-322 against `hex(id)`; mis-targeted signatures fail with `E_PLEDGE_BAD_SIG`. *Surfaced during reference-impl build*: this exact bug existed in the pre-migration `oc-pledge-web` composer (signed `preview.canonical` rather than `preview.id`); fixed in commit `584de0d`. *Implementation requirement*: implementers wiring a wallet adapter SHOULD test that re-loading a freshly-signed envelope through `verify_pledge` returns `ok: true` before shipping the integration. If verification fails on a known-good wallet, the most likely explanation is the wrong sign target.

25. **Backdating under a lapsed delegation.** An agent whose delegation has expired, or been revoked, signs a new pledge and writes a `sworn_at` from inside the delegation's window. *Mitigated*: SPEC §7.3 checks the delegation as of the time of verification, so a delegation that is not in force then authorises nothing, whatever `sworn_at` says. The cost: an agent pledge stops counting once its delegation lapses, because v1 has no anchored time to show it was sworn earlier. A history MAY still show it as of its `sworn_at`, labelled as the signer's claim (`verifyPledgeAsOfSwornAt`). Checking as of `sworn_at` was the behaviour of `@orangecheck/pledge-core` before 3.2.0.

26. **Outcome published before its date.** Anyone can publish a deterministic outcome envelope, and a resolver chooses `resolved_at`. An outcome dated after `now` would let a pledge read `broken` before it could have been resolved. *Mitigated*: SPEC §4.4 leaves such an outcome out of classification until `now` reaches its `resolved_at` (vector `v31`). A signed outcome dated at or after `expires_at` is likewise left out (§3.4.2, vector `v32`). *Residual*: a `resolved_at` backdated inside the window cannot be told from a true one without an anchored time.

27. **Copies under one pledge id.** `via_delegation`, `agent_address` and `sig` are outside the pledge id, so anyone can republish a pledge under its id with them changed. *Mitigated*: a reader chooses among copies by full verification, delegation included (SPEC §11.11), and every verifier refuses an `agent_address` equal to `swearer.address` (§7.3, vector `v33`).

28. **A stamp dated before the deadline it missed.** A `stamp_published` pledge resolves on an OC Stamp whose `signed_at` comes before `resolves_at`, and `signed_at` is the stamp signer's claim. A swearer who misses the deadline signs a stamp afterwards with an earlier `signed_at`. *Mitigated*: `stamp_published` is refused until OC Stamp defines an anchor over the signed stamp (SPEC §3.4.4); every verifier refuses a pledge or an outcome that names it (vectors `v67`, `v68`). When that anchor exists, a stamp signed by the swearer or its agent still does not resolve the pledge, and copies of a stamp are verified one by one before they are grouped.

29. **A time that names no real second.** A signer writes `2026-02-30` or `T24:00:00`. One implementation rolls it over to the next real instant, another refuses it, and two verifiers classify the same pledge differently. *Mitigated*: SPEC §0 requires a real UTC second, with no leap second, and refuses any other time by name (vectors `v73`–`v77`).

## Counterparty-specific risks

A `counterparty_signs` pledge depends on the counterparty's good faith for liveness:

- **Counterparty refuses to sign** → pledge resolves to `expired_unresolved`, whether or not a `dispute.mechanism` was named: a mechanism hears only a contradiction (SPEC §4.5, vector `v51`). Plan accordingly.
- **Counterparty signs falsely (broken when actually kept, or vice versa)** → swearer counter-claims, at any time before `expires_at` (dates are self-asserted, so the counterparty's window cannot shut the swearer out) → pledge is `disputed` → the dispute is referred to the named mechanism (SPEC §7.4) and the state stays `disputed` (§4.4, vector `v50`), or with none the pledge times out to `expired_unresolved`. The same path lets a swearer dispute a true `broken`: with a mechanism named, the state stays `disputed` too.
- **Counterparty's address is compromised** → the attacker can sign arbitrary outcome envelopes. The counterparty should rotate keys and re-engage; pledges in flight are at risk.

Bilateral pledges are inherently fragile under counterparty malice. Use `dispute.mechanism` to provide recourse, or prefer deterministic mechanisms when possible.

## Dependency posture

`@orangecheck/pledge-core` depends on one library, `@noble/hashes` (SHA-256). Everything else comes in through hooks the caller supplies:

| Hook | What it does | What pledge.ochk.io supplies |
|---|---|---|
| `verifyBip322` | BIP-322 signature verification | a BIP-322 verifier |
| `verifyBond`'s `lookup` | OrangeCheck bond resolution (§9.1 step 5) | `@orangecheck/sdk`'s `check()` |
| `delegationLookup` | OC Agent delegation resolution (§7.3) | `@orangecheck/agent-core`'s `verifyDelegation` |

Mechanism evaluation (`http_get_hash`, `vote_resolves` and the rest, §9.1 step 8) is not in the SDK at all. Implementations SHOULD pin the libraries behind their hooks to audited versions.

## Report a protocol-level concern

If you believe a clause of the specification itself is unsound (as opposed to a bug in an implementation), email security@ochk.io with subject line prefix `[protocol]`. Protocol-level concerns may trigger a spec revision; we version the spec strictly (SPEC §13).
