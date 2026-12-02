# OC Pledge Protocol

**Bitcoin-bonded forward commitments. Sworn with your wallet, resolved by public state, recorded in a permissionless ledger forever.**

OC Pledge is the **swear** verb in the OrangeCheck family — a commitment primitive for forward-looking, cryptographically-signed, bond-backed declarations about future-verifiable propositions. Anyone can swear a pledge with the Bitcoin wallet they already own. Anyone can verify the outcome offline from public state.

A pledge proves four things at once:

1. **Authorship** — a specific Bitcoin address signed this exact proposition (BIP-322).
2. **Bond** — the swearer committed sats × days unspent via an [OrangeCheck](https://ochk.io/docs/attest) attestation. Funds never move; the bond is a public commitment, not custody.
3. **Resolution mechanism** — one of six mechanisms over public state (Bitcoin chain, Nostr events, HTTP hashes, DNS records, OC Vote tallies, or counterparty BIP-322 signatures). A seventh, OC Stamp envelopes (`stamp_published`), is refused until OC Stamp defines an anchor over the signed stamp (SPEC §3.4.4).
4. **Public ledger** — the kept-or-broken outcome attaches to the swearer's address forever, queryable by any verifier.

Strip any of those and the system degrades to a notary, an escrow, or a token-gated attestation. The combination is what makes OC Pledge Bitcoin-load-bearing and not substitutable on Ed25519.

OC Pledge is the **sixth and final primitive** in the [OrangeCheck](https://ochk.io) family. It composes with all five existing primitives and replaces none of them.

> *Pledge your word to Bitcoin. Swear a proposition. Bond your stake. Anyone verifies the outcome.*

## The six verbs

| Verb       | Sub-protocol  | What it does                                           |
|------------|---------------|--------------------------------------------------------|
| **am**     | OC Attest     | "I have stake now" — sybil-resistant identity         |
| **whisper**| OC Lock       | "I can receive now" — confidential envelopes          |
| **decide** | OC Vote       | "I chose now" — offline-tallyable polls               |
| **declare**| OC Stamp      | "I said this now" — block-anchored content provenance |
| **delegate**| OC Agent     | "I authorize now" — scoped delegation                 |
| **swear**  | **OC Pledge** | "I commit forward now" — bond-backed future-verifiable propositions |

Five present-state declarations. One forward commitment. The family is now complete.

## This repo

This repository is the **normative protocol specification**. No code lives here — only:

| File | What it is |
|---|---|
| [`SPEC.md`](./SPEC.md) | The normative v3.1 specification — canonical messages for pledge / outcome / abandonment, seven resolution mechanisms, state machine, bond verification, error codes, compliance checklist. |
| [`PROTOCOL.md`](./PROTOCOL.md) | Narrative walkthrough with five flows (preregistration, SLA, OSS delivery, agent-delegated pledges, edge cases). |
| [`WHY.md`](./WHY.md) | Design rationale. Thirteen load-bearing hypotheses. The explicit refusals (slashing, aggregated reputation, revocation, free-text proofs, trust-ranked dispute, pledge chains). |
| [`SECURITY.md`](./SECURITY.md) | Threat model, trust assumptions, 27 attack scenarios with status, compliance requirements, report channel. |
| [`LIFECYCLE.md`](./LIFECYCLE.md) | Normative lifecycle stance — pledges are non-revocable; abandonment is the only structured exit and counts as `broken`. |
| [`NIP_ORANGECHECK_PLEDGE.md`](./NIP_ORANGECHECK_PLEDGE.md) | The Nostr wire format. Three d-tag namespaces under kind 30078. |
| [`REGISTRY.md`](./REGISTRY.md) | Authoritative registry of mechanism strings, dispute mechanisms, scope grammar extensions. Refuses `self_proof`, `slashing`, etc. |
| [`CHANGELOG.md`](./CHANGELOG.md) | Version history. |
| [`test-vectors/`](./test-vectors/) | 78 cross-implementation conformance fixtures. Real SHA-256 ids; round-trip verified at authoring time. |
| [`examples/`](./examples/) | Three minimal envelope examples: research preregistration, SLA, OSS delivery. |

## Reference implementation

The TypeScript reference implementation is [`@orangecheck/pledge-core`](https://www.npmjs.com/package/@orangecheck/pledge-core) on npm, from the [`oc-packages`](https://github.com/orangecheck/oc-packages) monorepo; the Python one is `orangecheck.pledge` in the `orangecheck` PyPI package. There is no `@orangecheck/pledge-resolvers` package: the SDKs validate each mechanism's query, and evaluating it against public state (SPEC §9.1 step 8) is left to consumers.

## Test vectors

The [`test-vectors/`](./test-vectors/) directory holds 78 cross-implementation conformance fixtures grouped as:

- **Pledge envelopes (v01, v03–v08, v10, v70, v77):** six resolution mechanisms, agent-delegated, edge cases (resolves_at == expires_at, block-height resolution, a leap day).
- **Outcome envelopes (v11, v13–v16, v69):** kept / broken / disputed / expired_unresolved across deterministic and signed mechanisms.
- **Abandonment envelope (v17):** the canonical-message + id baseline.
- **Free text a verifier never refuses (v34–v41):** an abandonment reason past 280 bytes, an empty one, one with a line break and the broken state it gives, an outcome with empty evidence and one whose witness spans lines, a lone surrogate encoded as U+FFFD, and the one line break that is refused: a line feed in `evidence.result`.
- **Bond verification (v18–v20, v29–v30):** valid, insufficient sats, spent UTXO, and the age of the covering coins.
- **State transitions (v21–v23, v25–v27, v31–v32, v47–v54, v71):** a swearer's counter-claim agreeing with, contradicting or standing without a counterparty outcome, pending/resolvable/kept/broken/expired-unresolved transitions, outcomes dated after `now` or after `expires_at`, the resolver's own contradiction after its dispute window, a counter-claim after a zero-length window or at `expires_at`, and a dispute timing out at `expires_at` with no dispute mechanism.
- **Delegation scope check (v46):** which `pledge:create` scopes a pledge satisfies: the ceiling in both its forms, `mechanism`, `counterparty` and `null`, and the scopes a verifier refuses.
- **Malformed input (v33, v42–v45, v55–v58, v67–v68, v72–v76):** an agent address equal to the swearer, the string `"null"` where null is meant, digits outside ASCII, a bech32 address in capitals as swearer, agent, counterparty or resolver, a pledge and an outcome naming the refused `stamp_published`, empty-nonce rejection, and times that name no real UTC second.
- **Signatures (v59–v63):** v01's pledge signed by each address type, and a tampered signature.
- **Bond address (v64–v66):** another address's attestation, a linked wallet, and a wallet linked elsewhere.
- **Key holder (v78–v83):** with key holders checked, a pledge whose swearer's key orangecheck holds, one whose records could not be read, an abandonment by a key taken over, and a counterparty outcome refused, unread and taken over.

Each vector has fixed `inputs` and `expected` fields. A conforming implementation produces byte-identical canonical messages and matching SHA-256 ids for every vector. See [`test-vectors/README.md`](./test-vectors/README.md).

## Examples

The [`examples/`](./examples/) directory contains three runnable envelopes:

- `research-preregistration.json` — `http_get_hash` over content that is not public yet.
- `sla-commitment.json` — `counterparty_signs` with pre-named `vote_resolves` dispute.
- `oss-delivery.json` — `http_get_hash` deterministic resolution.

Each example file has a comment block at the top describing the flow. Actual TypeScript code shipping these examples will land in `oc-packages` after the spec stabilizes.

## How it works (one paragraph)

A swearer holds a Bitcoin address with an OrangeCheck attestation. To swear a pledge, the swearer composes a short canonical message that binds (address, proposition, resolution mechanism + query, deadline, bond reference + minimum thresholds, optional counterparty, optional dispute mechanism, sworn-at, nonce) and signs it once with BIP-322. The pledge id is the SHA-256 of those canonical bytes. The signed envelope is published to Nostr kind-30078 with d-tag `oc-pledge:<id>`. At resolution time, a paired outcome envelope (deterministic for five of the seven mechanisms, signed by the named resolver for the other two) is published with d-tag `oc-pledge-outcome:<id>`. The state machine — pending → resolvable → kept | broken | disputed | expired_unresolved — is a pure function of the envelopes plus public state. The bond never moves; enforcement is by public-record exposure.

For durable public discovery, all three envelope kinds (pledge, outcome, abandonment) share Nostr kind 30078 with disjoint d-tag namespaces. Verification needs no proprietary endpoint.

## Layers

```
┌─────────────────────────────────────────────────────────────────┐
│  oc-pledge-web        create / verify / open UI (TBD)           │
│  oc-pledge CLI        swear / resolve / classify                │
├─────────────────────────────────────────────────────────────────┤
│  @orangecheck/pledge-core         canonical msg, envelope, state│
│  @orangecheck/pledge-resolvers    7 resolution mechanisms       │
├─────────────────────────────────────────────────────────────────┤
│  OrangeCheck         bond reference (sats × days)               │
│  OC Stamp            stamp_published: refused (SPEC §3.4.4)     │
│  OC Vote             vote_resolves dispute / resolution         │
│  OC Agent            agent-signed pledges (pledge:create scope) │
│  OC Lock             out-of-band counterparty negotiation       │
│  Nostr               three d-tag namespaces under kind 30078    │
│  Bitcoin             address ownership (BIP-322), block heights │
└─────────────────────────────────────────────────────────────────┘
```

## Composition with the family

OC Pledge composes with every other family primitive by design:

- **Bond signal** ← OrangeCheck attestation, re-resolved at verify time.
- **Resolution: stamp_published** → refused until OC Stamp defines an anchor over the signed stamp (SPEC §3.4.4).
- **Resolution: vote_resolves** → OC Vote tally function.
- **Dispute: vote_resolves** → OC Vote poll outcome.
- **Agent-signed pledges** ← OC Agent delegation with `pledge:create` scope.
- **Confidential negotiation** → OC Lock envelopes, out-of-band.

None of these are extensions of this protocol — they are usage patterns made trivial by referencing existing specs.

## Related repositories

- [`orangecheck/oc-attest-protocol`](https://github.com/orangecheck/oc-attest-protocol) — the progenitor: Bitcoin-bonded identity.
- [`orangecheck/oc-lock-protocol`](https://github.com/orangecheck/oc-lock-protocol) — confidential envelopes addressed to a Bitcoin address.
- [`orangecheck/oc-vote-protocol`](https://github.com/orangecheck/oc-vote-protocol) — offline-tallyable polls.
- [`orangecheck/oc-stamp-protocol`](https://github.com/orangecheck/oc-stamp-protocol) — block-anchored content provenance.
- [`orangecheck/oc-agent-protocol`](https://github.com/orangecheck/oc-agent-protocol) — scoped delegation.
- [`orangecheck/oc-packages`](https://github.com/orangecheck/oc-packages) — TypeScript SDK monorepo (publishes `@orangecheck/*` to npm).

## Status

**v3.1.0 (2026-12-02) — Draft.** The dispute rules (SPEC §4.3–§4.5) changed on 2026-10-29 ([CHANGELOG](./CHANGELOG.md)); the spec returns to Stable once implementations conform. Cross-impl conformance is gated in CI: every PR runs both [`@orangecheck/pledge-core`](https://www.npmjs.com/package/@orangecheck/pledge-core) (TypeScript) and [`orangecheck.pledge`](https://pypi.org/project/orangecheck/) (Python, sub-module of the `orangecheck` PyPI package) against the vectors in `test-vectors/` and fails if either drifts. The hosted reference web client at [pledge.ochk.io](https://pledge.ochk.io) does full SPEC §9.1 verification end-to-end, including live bond re-resolution against Bitcoin chain state and the §7.3 agent-delegation chain.

Cut from v0.1.0-alpha (initial drop, 2026-04) → 1.0 (2026-05) after both SDKs reproduced every test vector byte-identically and the live web surfaces wired the bond + delegation accessors. 2.0.0 (2026-11-21) and 3.0.0 (2026-11-29) are major releases; the [CHANGELOG](./CHANGELOG.md) says what each changes.

## Positioning

OC Pledge is designed to **compose with, not replace**, existing commitment systems:

- **OSF / preregistration registries** are excellent for academic preregistration, but the registrar is a custodian and the resolution is free-text. OC Pledge replaces the registrar with a protocol; resolution is machine-deterministic.
- **Multi-sig escrow / HTLC** is excellent for bilateral economic instruments, but custodies the funds. OC Pledge bonds without custody.
- **EAS / Ethereum attestations** are excellent for the Ethereum ecosystem, but token-gated and RPC-dependent. OC Pledge is for the open web that isn't a token economy.
- **Kleros / arbitration courts** are excellent in their domains, but embed specific token economies. OC Pledge exposes `dispute.mechanism` as a hook the swearer chooses.
- **Snapshot / Helios** solve a different verb (group preference, not individual commitment).
- **GitHub release SLAs / npm OWNERS** are soft commitments without economic stake or machine-verifiable resolution.

See [`WHY.md`](./WHY.md) for the full design rationale and the explicit refusals.

## License

The specification, prose, examples and test vectors are MIT; see [LICENSE](./LICENSE). The reference implementation in `oc-packages` is also MIT. Copies obtained before the change on 2026-10-20 remain under CC BY 4.0; see [CHANGELOG](./CHANGELOG.md).
