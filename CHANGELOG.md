# Changelog

All notable changes to the OC Pledge protocol specification.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed — 2026-12-27

- **Test vectors: the shared `counterparty_signs` pledge names its dispute poll in the 64-hex form** that §7.4 and REGISTRY give `poll_id`. Nine ids that cover those bytes move with it: the pledge id, the 7 outcome ids built on it (v13, v15, v16, v36, v40, v41, v58), and v57's envelope id, in 21 vectors and `examples/sla-commitment.json`. No expected state, code or verdict changes.
- **§7.4, §4.5's finality sentence, the §4.4 `expired_unresolved` line; REGISTRY `named_oracle`; SECURITY attack 4.** A dispute mechanism's answer stays outside the pledge's state, as §4.4's `state()` and vector `v50` already have it: a `vote_resolves` tally is an answer a reader MAY show beside the pledge, and the state stays `disputed`. A `named_oracle` answer, the oracle's signed envelope, stays outside the state the same way, and REGISTRY says so. §7.4 is now titled Dispute mechanisms, and a provisional tally gives at most a provisional answer. §7.4 had said the dispute "resolves", which `state()` never reads. No change to `state()` or any vector.
- **PROTOCOL's mental model and Flows 2, 3 and 5; SECURITY's caveats, attacks 5 and 6 and counterparty risks; WHY H3; the §17 acknowledgement.** Wording only. A silent counterparty leaves the pledge `expired_unresolved`, named mechanism or not: a mechanism hears only a contradiction, and a contradiction it hears stays `disputed` (§4.5, vectors `v49` to `v51`). The swearer's own outcome is a counter-claim and never settles (§4.3). `vote_resolves` is deterministic (§4.3). A deterministic outcome comes at or after `resolves_at` (§11 item 10). §3.4 is deterministic mechanisms plus the counterparty's signature, with `stamp_published` refused (§3.4.4). The acknowledgement names this spec's kind, 30078, not OC Stamp's.
- **LIFECYCLE §1.3 and §1.6, withdrawal of bond.** Name the bond codes SPEC §10 defines (`E_BOND_SPENT`, `E_BOND_INSUFFICIENT_SATS`, `E_BOND_INSUFFICIENT_DAYS`) and say, as SPEC §8 and SECURITY.md do, that the bond is re-resolved at each full verification and that a spent bond fails the bond check while the pledge's state still comes from its outcome and abandonment envelopes. A minimal verification still skips the bond (§9.1). No canonical-message, id, signature or vector change.

### Changed — 2026-12-18

- **§11 item 16, the key holder's read floor.** A verifier that checks key holders reads each signer's key-holder records to the read floor of OC Attest `KEY-HOLDER.md` §7, no longer item 15's. Key records carry a write quorum of their own, three (`KEY-HOLDER.md` 1.1.0 §9), so that floor is three of five. Item 15 is unchanged: a pledge's own events keep the write quorum of 2 and the floor of four of five. No canonical-message, id, signature or vector change.

### Changed — 2026-12-09

- **Reference relays** (`NIP_ORANGECHECK_PLEDGE.md`, `RUNBOOK.md`): name `nostr-01.yakihonne.com` in place of `nostr.oxtr.dev`, as `@orangecheck/nostr-core` 0.8.4 and 0.9.1's default set does and the composer now publishes to. Non-normative.

## [3.1.0] — 2026-12-02

**Minor release.** No canonical-message, id or signature change. A verifier that skips the key-holder step gives the same result as 3.0.0, and each vector's own `expected` is unchanged.

### Added — 2026-11-30

- **§9.1 steps 4, 6 and 7, §11 item 16, the key holder (optional).** A verifier MAY judge the pledge's signature, for `swearer.address` or for `agent_address` on the §7.3 path, a signed outcome's for `resolved_by` and an abandonment's for `swearer.address` under OC Attest `KEY-HOLDER.md` 1.0 §8, reading each signer's key-holder records to item 15's read floor. Each is judged with no evidence, since none carries an anchored time. A refused pledge does not verify, with the new `E_PLEDGE_KEY_HOLDER_REFUSED`. A refused outcome or abandonment fails its own check, with the new `E_OUTCOME_KEY_HOLDER_REFUSED` or `E_ABANDONMENT_KEY_HOLDER_REFUSED`, and is ignored for classification. A signature whose signer's records could not be read leaves the state unchecked, whichever envelope it is on. A minimal verification may skip the step. A verifier that skips it MUST NOT report key holders as checked, and the step becomes a MUST at 4.0.0. §4.3, §5.3, §9.2, §10, §14 and SECURITY.md say the same.
- **Vectors** v78–v83: state transitions with a `key_holder_check` block, whose `expected` is the result with key holders checked. Each vector's own `expected` is unchanged for a verifier that skips the step.

- **Prose:** PROTOCOL.md, README.md and WHY.md count the six mechanisms a pledge can resolve by. `stamp_published` stays in the §3.4 set and is refused (§3.4.4). README.md's file table counts the 72 vectors its test-vectors section does.

## [3.0.0] — 2026-11-29

**Major release.** 3.0.0 refuses these pledges and outcomes that 2.0.0's text accepted:

- a pledge whose `resolution.mechanism` is `stamp_published`, and an outcome whose `evidence.mechanism` is (§3.4.4);
- a time that names no real UTC second: a month outside `01`–`12`, a day its month does not have, hour `24`, minute `60` or second `60` (§0), in any time field or in a `nostr_event_exists` query (§3.4.3).

It also accepts a bond from a wallet linked to the swearer (§8 `linkedNow`), which a verifier that does not read wallet links may still refuse, as before. No envelope's fields or canonical message format change, so `v` stays `1` (§13).

### Added

- **§8 `linkedNow`, a linked wallet (optional).** `verifyBond` MAY accept an attestation by a wallet address linked to `swearer.address` under OC Attest `KEY-HOLDER.md` §8.1, a proposal: the link, asked about now, is to the swearer and its verdict is accept. No money is kept at an orangecheck account's identity address, so this is how its pledges carry a bond. The link is judged as of `now` in both bond checks, since `sworn_at` is the signer's claim. Additive: a verifier that does not read wallet links takes `linkedNow` as false and refuses such an attestation with `E_BOND_ADDRESS_MISMATCH`, as before. §2, §3.6, §9.2 and §10 say the same.
- **Vectors** v64 (another address's attestation, `E_BOND_ADDRESS_MISMATCH`), v65 (a linked wallet) and v66 (a wallet linked to another identity). Bond vectors may now name `inputs.swearer_address`; without it the swearer is the attestation's address, as before.
- **Vectors** v67–v77: v67 and v68 refuse a pledge and an outcome naming `stamp_published`; v69–v72 replace v12, v09, v24 and v28 on mechanisms a verifier accepts; v73–v76 refuse a time that names no real UTC second, and v77 accepts a leap day.

### Changed

- **§3.4.4 `stamp_published` is refused** until OC Stamp defines an anchor over the signed stamp. A stamp's `signed_at` is its signer's claim, so no verifier can tell whether a stamp met the deadline. A verifier refuses a pledge naming it with `E_PLEDGE_MALFORMED`, its cause `E_RESOLUTION_NONDETERMINISTIC`, and an outcome whose evidence names it with `E_OUTCOME_MALFORMED`. The value stays in the §3.4 set, so it is not `E_RESOLUTION_UNKNOWN`. §3.4.4 also states two rules for when the anchor exists: a stamp signed by the swearer or its agent does not resolve the pledge, and a verifier verifies each copy of a stamp before it groups them and counts an anchor over any verified copy by that copy's own digest. §1, §3.3, §3.6, §4.1, §4.3, §7.2, §10, §11 item 15, §12 and §14 say the same, and PROTOCOL Flow 1, RUNBOOK shape 1 and `examples/research-preregistration.json` (new id) resolve on `http_get_hash`.
- **§0 a time names a real UTC second**: a month `01`–`12`, a day its month has, an hour `00`–`23`, and a minute and a second `00`–`59`, with no leap second. A verifier refuses any other time with the envelope's `E_*_MALFORMED` and never rolls it over, so `2026-02-30` is not `2026-03-02`. The time in a `nostr_event_exists` query follows the same rule (§3.4.3).

### Removed

- **Vectors** v02 (`stamp_published` pledge), v09 (its edge case), v12 (`stamp_published` outcome), v24 (a resolvable `stamp_published` pledge) and v28 (an empty nonce on a `stamp_published` pledge, refused now for its mechanism first). v67–v72 take their place.

## [2.0.0] — 2026-11-21

**Major release.** 2.0.0 refuses, or reads differently, these pledges and outcomes that 1.0.0's text accepted:

- a bech32 address with a capital letter in `swearer.address`, `counterparty`, `agent_address` or an outcome's `resolved_by` (§2);
- the string `"null"` in `counterparty`, `dispute.mechanism` or `dispute.params`; 1.0.0's field table listed it as a `dispute.mechanism` value (§3.6);
- an `agent_address` equal to `swearer.address` (§3.2);
- a `pledge:create` scope that names a key twice, or holds a number above 2^53 - 1 (§7.3);
- a digit other than ASCII `0`–`9` where the spec writes a number, a time, a block height or a hex string (§0);
- an agent-signed pledge whose delegation was revoked after its `sworn_at`: revocation is now checked as of verification (§7.3);
- a bond whose coins covering `min_sats` are younger than `min_days`, though the address's oldest coin is not (§8);
- a signed outcome dated at or after `expires_at`, which now leaves the pledge `expired_unresolved` (§4.4);
- an outcome dated after `now`, which classifies the pledge only from its date (§4.4);
- outcomes under the new dispute rules (§4.3–§4.5): only the counterparty settles a `counterparty_signs` pledge, the swearer may publish a counter-claim, and a resolver's own contradiction counts only inside its dispute window.

No envelope's fields or canonical message format change, so `v` stays `1`. §13 now says `v` changes only with the envelope's shape or canonical bytes, and a major version that only refuses more keeps it.

SPEC.md stays Draft until its dispute rules settle.

### Added

- **Signature vectors** v59–v63: v01's pledge sworn by one disclosed burn key per address type (P2PKH in BIP-137 form; P2SH-P2WPKH, P2WPKH and P2TR in BIP-322 simple form), each MUST verify, plus v61 with one signature byte flipped, which MUST NOT (`E_PLEDGE_BAD_SIG`). Each carries a `signature_check` block; `test-vectors/generate-signatures.mjs` writes them. Non-normative; nothing a client MUST do changes.

### Changed

- **NIP event content** (2026-11-11): an event's content is the envelope as JSON, and invariant 1's MUST on byte-canonical content is now a SHOULD for publishers. A reader parses the content and recomputes the id from the fields, and does not hash the bytes of the content, so content that differs from the canonical JSON in key order, whitespace or the final LF is still the same envelope. Replaceable behavior says a replacement pledge event carries the same id, not the same bytes, and that one with a different id fails invariant 2 (its id is not the d-tag suffix). Nothing already published becomes non-conformant.
- **§6 canonical bytes** (2026-11-11): says the canonical JSON bytes, with their final LF, serialize an envelope and never feed an id. `pledge_id`, `outcome_id` and `abandonment_id` are `H` of a canonical message with no trailing LF, and a canonical JSON string without the LF is the same canonicalization. Non-normative; no id, signature or vector changes.
- **Reference relays** (`NIP_ORANGECHECK_PLEDGE.md`, `RUNBOOK.md`): name `nostr.mom` in place of `relay.damus.io`, as `@orangecheck/nostr-core` 0.8.2's default set does and the composer now publishes to. Non-normative.
- **Status: Draft.** The spec is marked Draft while the dispute rules below
  change, and returns to Stable once implementations conform to them.
- **§2 one spelling per address.** A bech32 or bech32m address (`bc1`, `tb1`,
  `bcrt1`) is written in lowercase; base58 stays as encoded. BIP-173 lets the
  same address be written in capitals, but discovery tags and every address
  comparison in a pledge are by exact string, so a capitals spelling went
  unlisted under the lowercase tag, and an agent written as the swearer's key
  in capitals passed the rule that the two differ (§7.3, v33). Signers and
  verifiers refuse a bech32 address holding a capital in `swearer.address`,
  `counterparty` and `agent_address` with `E_PLEDGE_MALFORMED`, and in an
  outcome's `resolved_by` with `E_OUTCOME_MALFORMED`. The check is on case
  only; it does not validate the address. A pledge or outcome already
  published with a capital in one of these fields is malformed under this
  revision, and its signer signs it again in lowercase. Vectors `v55`–`v58`.
- **§4.3, §4.5 the swearer's counter-claim.** §4.3 said only the counterparty
  resolves a `counterparty_signs` pledge; §4.5 let either party publish an
  outcome. Now only the counterparty settles it, and the swearer MAY publish a
  counter-claim, signed by the swearer, as recourse against a counterparty
  outcome they hold to be false. A counter-claim contradicts whenever it is
  dated before `expires_at`: every date in an outcome is its signer's own
  claim, so a window the counterparty sets cannot bound the swearer. It can
  make the pledge `disputed`, or `expired_unresolved` with no dispute
  mechanism; it never settles the pledge by itself. Only a named dispute
  mechanism gives the counterparty's outcome finality against the swearer.
  Vectors `v21` and `v22` are rebuilt on `v03`'s pledge with full outcome
  envelopes, `v51` pins a counter-claim alone, and `v52`–`v54` a zero-length
  counterparty window, its timeout and a counter-claim dated at `expires_at`.
- **§4.4, §4.5 disputes.** The resolver's own contradiction counts only when
  dated before the earliest settling outcome's `dispute_window_ends_at`; after
  it, that outcome stands, whatever order the envelopes arrive in. A dispute on a pledge with
  no dispute mechanism stays `disputed` until `expires_at` and then times out
  to `expired_unresolved`, as §4.5 already said; the §4.4 algorithm now says
  so too. One that names a dispute mechanism stays `disputed`, referred to it.
  Vectors `v47`–`v50`.
- **§3.6 the string "null".** `counterparty` and `dispute.params` MUST NOT be
  the string `"null"`: the canonical message writes null as `null`, so that
  string signs the same bytes as null. Signers and verifiers refuse it with
  `E_PLEDGE_MALFORMED`. The `dispute.mechanism` row now says null where it
  wrote the string `"null"`, which is refused for the same reason. Vectors
  `v42`, `v43`, `v45`.
- **§7.3 scope check.** A constraint value may be quoted, `N` is ASCII digits
  up to 2^53 - 1, and a scope that names a key twice fails the check. Vector
  `v46` holds 31 scope cases.
- **§0 digits.** Digits are ASCII `0`–`9` wherever the spec writes a number, a
  time, a block height or a hex string. Vector `v44`.
- **§4.1, §5.1, §5.3, §9.1, §11.13 free text in outcomes and abandonments.** A
  swearer MUST write `reason` as one non-empty line of at most 280 UTF-8
  bytes, and a resolver `evidence.result` and `evidence.witness` as one
  non-empty line each. A verifier MUST NOT refuse an outcome or abandonment
  for the length or emptiness of those fields, for a line break in `reason` or
  `evidence.witness`, or for a field the spec does not name: refusing a signed
  one leaves the pledge in its earlier state. It refuses a value that is not a
  string, and a line feed in `evidence.result`, the one place a line break
  lets another envelope produce the same bytes. Vectors `v34`–`v36`,
  `v38`–`v41`.
- **§0 lone surrogates.** JSON can carry an unpaired surrogate, which UTF-8
  cannot encode. A signer MUST NOT write one. Canonical bytes encode one as
  U+FFFD, as the WHATWG UTF-8 encoder does, so every implementation hashes the
  same bytes. Vector `v37`.
- **§7.3 delegation time.** An agent-signed pledge's delegation is resolved
  and checked as of the time of verification: unexpired then, and not revoked
  at or before then. Step 5, `expires_at > sworn_at`, still holds. A verifier
  may still audit a past pledge as of its `sworn_at`, saying the time is the
  signer's claim. §11.12 and `E_DELEGATION_EXPIRED` in §10 say the same.
- **§4.4 outcomes dated after `now`.** An outcome whose `resolved_at` is later
  than `now` does not classify the pledge, or dispute another outcome, until
  then. Vector `v31`.
- **§11.5.** States that nothing else bounds `sworn_at`.
- **§4.4 signed outcomes after `expires_at`.** A signed outcome dated at or
  after `expires_at` comes too late (§3.4.2) and leaves the pledge
  `expired_unresolved`; deterministic outcomes are exempt. `resolved_at` is the
  resolver's claim, so a late outcome dated inside the window needs an anchored
  time to catch. §11.10 says the same. Vector `v32`.
- **§3.2, §7.3, §11.11 copies of one pledge.** The pledge id does not cover
  `via_delegation`, `agent_address` or `sig`, so copies of one id can differ in
  them. `agent_address` MUST differ from `swearer.address`, and a verifier
  rejects an envelope where they are equal before resolving any delegation. A
  reader chooses among copies by full verification, delegation included, as of
  `now`; a history may fall back to a copy that passes as of its `sworn_at`.
  Vector `v33`.
- **License.** Relicensed from CC BY 4.0 to MIT, the license of the other
  OrangeCheck specifications. The root `LICENSE` now covers the specification,
  prose, examples and test vectors, so `examples/LICENSE-EXAMPLES` is removed.
  Copies obtained earlier remain under CC BY 4.0.
- **§8 bond age.** `days_unspent` is now the age of the coins covering
  `min_sats`, as in OC Attest SPEC §7 step 5.d: the attested address's
  outputs, oldest first, until they reach `min_sats`, aged by the youngest of
  them. It was the age of the oldest output at the address. §7.1 says the same
  for the `@orangecheck/sdk` path (`coverSats`). Vectors `v29` and `v30`.
  `@orangecheck/pledge-core` 3.1.2 passes `min_sats` to the attestation lookup.
- **§11 item 14.** A verifier checks each Nostr event under NIP-01 before it
  merges or deduplicates answers across relays, and drops one that fails, so a
  relay serving junk under another event's id cannot displace that pledge,
  outcome or abandonment. The Nostr signature still grants nothing;
  `NIP_ORANGECHECK_PLEDGE.md` invariant 3 and the service-signed convention
  now name this use beside relay admission.
- **§11 item 15 and `NIP_ORANGECHECK_PLEDGE.md` Relay selection.** A client
  keeps publishing a pledge, an outcome or an abandonment until at least two
  of the relays verifiers ask, each asked alone, serve back a copy that
  verifies (every one, when they ask fewer than two), and reports it as
  published only then. A state that rests on an abandonment, an outcome or a
  counter-claim not being there stands only when the read floor of the relays
  asked (the number asked, less 2, plus 1, never fewer than one: four of five)
  answered in full, with none cut off; otherwise it is unchecked.
- **§11 item 15, §3.4.3, §3.4.4 and `NIP_ORANGECHECK_PLEDGE.md` Relay
  selection.** The read floor also governs `expired_unresolved`, which rests
  on no outcome and no abandonment, and a `nostr_event_exists` or
  `stamp_published` lookup that finds no matching event. Two relays are enough
  to find an event, never to conclude that none exists.
- **§3.4.3.** A `nostr_event_exists` target is a third party's event, so the
  read floor's guarantee that it is absent holds only if its author published
  it to at least two of the relays verifiers ask.

### Clarified

No wire-format change. §11 restates verifier obligations already implied by
§4.3, §5.3 and §7.3:

- §11.4: an unrecomputed deterministic outcome is a claim; its state MUST NOT be
  presented as final.
- §11.10 (new): outcomes and abandonments bind to the pledge they name —
  recomputed `pledge_id`, matching `evidence.mechanism`, the §4.3 resolver,
  deterministic `resolved_at` no earlier than `resolves_at`, and the full §5.3
  swearer rule for abandonments.
- §11.11 (new): among several events claiming the same envelope, use one that
  verifies, not the newest.
- §11.12 (new): an agent-signed pledge verifies only once its delegation,
  including revocation, is resolved; an unqueryable revocation feed is not an
  empty one.

`@orangecheck/pledge-core` 3.0.0 enforces §11.10 and §11.12 in its verifiers.

### Corrected

- **Reference relay set** (`NIP_ORANGECHECK_PLEDGE.md` §Relay selection,
  `RUNBOOK.md`): names the five relays the reference clients now publish to,
  `@orangecheck/nostr-core`'s default set. `relay.snort.social` and
  `offchain.pub` left it on 2026-10-21: snort kept none of the family events it
  accepted, and offchain refused events signed by fresh keys. Non-normative.
- **OC Stamp kind.** §3.4.4, §7.2, PROTOCOL.md and the NIP named kind 30084
  for stamp envelopes. Stamps are kind 30083 (co-claimed with OC Agent
  delegations under the `oc-stamp:` prefix); 30084 is OC Agent actions.
- **`pledge:create` ceiling operator (§7.3, REGISTRY.md).** The bond ceiling is
  written `max_bond_sats<=<N>`, OC Agent's range operator; in OC Agent `=` is an
  exact match. The earlier `max_bond_sats=<N>` form SHOULD still be read as the
  same ceiling. Examples are in OC Agent canonical form (constraints sorted by
  key). Unrecognised keys, operators or values fail the scope check.
- **Nostr discovery tags (NIP_ORANGECHECK_PLEDGE.md).** The document listed
  multi-letter tags (`addr`, `mechanism`, `pledge`, …) that relays do not index,
  so its discovery filters returned nothing or closed the subscription. It now
  specifies the single-letter `t` tags the reference client has always
  published: the swearer (and counterparty) address on pledges, the pledge id
  on outcomes and abandonments, the resolver or swearer address, and an
  `oc-pledge*` marker. Multi-letter tags remain optional and informational.
  Events already published carry these `t` tags and need no change; pledges
  published before 2026-09-24 lack the counterparty `t` tag, so counterparty
  discovery finds only newer ones.

## [1.0.0] — 2026-05

First stable release of OC Pledge.

The wire format and canonical-message grammar are unchanged from
`v0.1.0-alpha` (2026-04). What changed between the alpha drop and the
v1.0 cut is implementation maturity:

- Two reference SDKs — `@orangecheck/pledge-core` (TypeScript, npm) and
  `orangecheck.pledge` (Python, PyPI sub-module of the `orangecheck`
  package) — reproduce every one of the 28 committed test vectors
  byte-identically. Cross-impl conformance is gated in CI on every PR.
- The hosted reference web client at [pledge.ochk.io](https://pledge.ochk.io)
  performs full SPEC §9.1 verification end-to-end:
    - Steps 1–4 (version + shape + canonical-message reconstruction +
      BIP-322) in-SDK.
    - Step 5 (live bond re-resolution against Bitcoin chain state) via
      `@orangecheck/sdk`'s `check()` — Nostr discovery + Esplora chain
      query, browser-side, no OC server in the critical path.
    - Step 7 (agent §7.3 delegation chain) via
      `@orangecheck/agent-core`'s `verifyDelegation`. Agent-delegated
      pledges with bad principal / agent / scope / expiry now fail with
      explicit `E_DELEGATION_*` codes on the live pages.
    - Step 9 (state classification) in-SDK with the §4.4 transition
      function fed pledge + outcome + abandonment envelopes from Nostr.
- The composer at `pledge.ochk.io/create`, the resolver at `/p/<id>`,
  the verifier at `/verify`, the address ledger at `/address/<addr>`,
  and the author panel for abandonment + counterparty-signed outcomes
  are all live and exercised.
- The dogfood RUNBOOK fired before this cut; the case-studies table in
  `PROTOCOL.md` carries the procedure for subsequent OC-led pledges.

What's still consumer-side after v1.0:

- SPEC §9.1 step 8 (deterministic-mechanism re-evaluation against
  public state for the seven §3.4 mechanisms). The SDKs validate query
  shape via `validate_resolution_query`; actual chain / Nostr / HTTP /
  DNS / Vote evaluation against the predicate is left to consumers.
  In practice the live `/p/<id>` resolver fetches matching outcome
  envelopes from Nostr and lets the §4.4 transition function carry the
  classification, so "kept by deterministic chain_state" surfaces
  correctly without re-running the chain query.
- `http_get_hash` majority-of-three and `dns_record` multi-resolver
  agreement (SPEC §3.4.5, §3.4.6) at outcome-publication time.

### Spec changes

None. The wire format and grammar are byte-stable from v0.1.0-alpha.
v1.0 just renames "v0.1" → "v1.0" throughout the spec body and bumps
`Status: Draft (v0.1.0-alpha)` → `Status: Stable`. Future changes that
break the wire format will increment the canonical-message domain
separator (`oc-pledge/v1` → `oc-pledge/v2`).

### Implementation versions at the cut

- `@orangecheck/pledge-core` 0.2.0 (npm) — bumps to 1.0.0 in
  oc-packages alongside this protocol cut.
- `orangecheck` 0.3.0 (PyPI) — bumps to 1.0.0 in oc-packages
  alongside this protocol cut.

## Reference implementations before 1.0.0 — 2026-05

### v0.2 cut-line cleared

Two SECURITY-flagged consumer-side responsibilities have moved into the
reference web surfaces. The protocol spec is unchanged; this entry just
records the implementation milestones for downstream readers.

- **`@orangecheck/pledge-core@0.2.0`** + **`orangecheck@0.3.0`** add a
  `delegationLookup` / `delegation_lookup` hook on `verifyPledge` /
  `verify_pledge`. When set, the SDK runs SPEC §7.3 steps 1–5 (resolve
  delegation, principal/agent/scope/expiry checks). Closes the
  implementation-note caveat on SECURITY scenarios 15 + 16.
- The hosted `/verify` and `/p/<id>` surfaces on **pledge.ochk.io** now
  perform live bond re-resolution against Bitcoin chain state via
  `@orangecheck/sdk`'s `check()` (Nostr discovery + Esplora chain query,
  browser-side; no OC server in the critical path). Closes the
  implementation-note caveat on SECURITY scenario 5.
- The same surfaces wire the §7.3 delegation chain via
  `@orangecheck/agent-core`'s `verifyDelegation`. Agent-delegated pledges
  with bad principal / agent / scope / expiry now fail with explicit
  `E_DELEGATION_*` codes on the live pages.
- Cross-impl conformance gate (oc-packages CI) extended to run both SDKs
  against every test vector in `test-vectors/` on every PR. As of
  pledge-core 0.2.0 / orangecheck 0.3.0, all 28 vectors pass on both.

What's still consumer-side: deterministic-mechanism re-evaluation
(SPEC §9.1 step 8) for the seven §3.4 mechanisms. The SDKs validate
query shape; actual chain / Nostr / HTTP / DNS / Vote evaluation remains
out of envelope-only scope. The hosted surfaces rely on published
outcome envelopes being on Nostr (which the §4.4 state machine then
incorporates) for the resolved verdict to surface.

### Added — operational

- **`RUNBOOK.md`** — turn-key dogfood sequence the OC team executes before
  the v1.0 cut. Three pledges across the deterministic /
  counterparty-signs / dispute spread (research-preregistration via
  `stamp_published`, bilateral SLA via `counterparty_signs` +
  `vote_resolves` dispute, open-source delivery via `http_get_hash`).
  Each shape has template inputs for the composer at
  pledge.ochk.io/create, which now ships real signing + Nostr publish
  end-to-end (oc-pledge-web commit `584de0d`). Until the runbook fires,
  the protocol stays at `v0.1.0-alpha` and the homepage `preview` pill
  stays in place — same honesty discipline applied to the family-vitals
  reframing on ochk.io.

- **`PROTOCOL.md` — Live case studies table.** Pre-allocated rows for
  the three RUNBOOK shapes; filled in as each pledge publishes.

### v1.0 cut checklist (gated on RUNBOOK)

When the case-studies table in `PROTOCOL.md` has live URLs for all
three shapes (and ideally at least one resolved outcome envelope):

1. Bump `SPEC.md`:
   - `# OC Pledge Protocol v0.1 — Specification` → `# OC Pledge Protocol v1.0 — Specification`
   - `**Status:** Draft (v0.1.0-alpha)` → `**Status:** Stable`
   - The line `The first stable release is v1.0; v0.1.0-alpha is the initial draft published in this repository.` → drop or rewrite past-tense.
2. Bump `README.md`'s status block (`v0.1.0-alpha — initial draft published. Spec is implementer-ready; reference SDK and web client are forthcoming.` → match SPEC).
3. Add a `## [1.0.0] — YYYY-MM` entry in this CHANGELOG referencing the live case studies and the cross-impl conformance gate that's been green continuously.
4. Tag `v1.0.0` on this repo.
5. Bump `@orangecheck/pledge-core` to `1.0.0`, push tag `pledge-core-v1.0.0` (release.yml publishes to npm). Bump `orangecheck` (Python) to `1.0.0` similarly via `sdk-py-v1.0.0`.
6. Flip the homepage pill: `oc-www/src/pages/index.tsx` PROTOCOLS array, OC Pledge entry: `status: 'preview'` → `status: 'live'`. Drop the body addendum *"Spec is v0.1-alpha — protocol design is settled enough to read, not yet stable enough to depend on."*

The cut is mechanical once the runbook fires. The reason this checklist exists in CHANGELOG and not as immediate-bump diff is that v1.0/Stable claimed without real production envelopes is the same family of dishonesty the homepage's family-vitals → relay-demo reframing was correcting.

### Updated — SECURITY.md walked against the working reference implementations

The threat model in `SECURITY.md` was originally written against the spec
alone. With both reference implementations now in place
(`@orangecheck/pledge-core` 0.1.0 + `orangecheck.pledge` 0.2.0, every test
vector reproducing byte-identically across the two), the 22 scenarios
were re-walked against running code. No protocol changes; documentation
only.

- **New "Reference implementation status (2026-05)" section.** Names the
  v0.1 SDKs, what they cover (§9.1 steps 1–4 + 9), and what they don't
  yet cover by design (steps 5 + 8: bond live re-resolution and
  deterministic-mechanism re-evaluation; OC Agent §7.3 delegation lookup
  + scope enforcement). Pins the v0.2 cut-line where consumer responsibilities
  fold back into the SDKs.
- **Scenario 5 (bond-draining)** now carries an implementation note
  describing the SDK's pure-algorithm shape and the `/verify` /
  `/p/<id>` surfaces' explicit "envelope-only verification today"
  framing. Until the v0.2 chain accessor lands, consumers attaching
  consequential weight MUST run their own bond lookup.
- **Scenarios 15 + 16 (agent rogue / delegation forgery)** carry a
  matching note: the v0.1 SDKs check the agent path's envelope shape
  and BIP-322 signature against `agent_address` per §7.3 step 6, but
  do not yet perform steps 1–5 (delegation resolution + scope
  validation). Native agent-core integration is the headline v0.2
  gate. Consumers must layer agent-core's `verifyDelegation` separately
  in the meantime.
- **New scenario 23 — "URL-id mismatch via relay manipulation."**
  Surfaced during the `oc-pledge-web` `/p/<id>` resolver build. A
  malicious relay can return an event whose embedded envelope has a
  different id than the URL slug; the reference resolver hard-fails
  this case. Documented here so downstream resolver-builders apply the
  same defense.
- **New scenario 24 — "Wrong-target BIP-322 sign-target bug."**
  Surfaced during the same web-side migration: the pre-migration
  composer signed the canonical-message bytes instead of `hex(pledge_id)`
  (SPEC §3.5). The bug was caught and fixed in `oc-pledge-web` commit
  `584de0d`; documented here as an implementation hazard so other
  implementers verify their wallet adapter's sign target before
  shipping.

### Added — specification

- **`LIFECYCLE.md`** — normative companion document specifying that pledges are non-revocable, that `oc-pledge-abandonment/v1` is the only structured pre-deadline exit and counts as `broken` per `WHY.md` §H8, that bond withdrawal (UTXO spend) is permitted by Bitcoin and is therefore a *de facto* path to `broken` if it drops below `min_sats` / `min_days`, and that dashboard-local hide flags / NIP-09 deletion-request events have no protocol force. No protocol changes; clarification only.

## [0.1.0-alpha] — 2026-04

Initial draft of the sixth and final OrangeCheck-family primitive: **OC Pledge — bond-backed forward commitments with machine-resolvable outcomes**. The family of six verbs (am, whisper, decide, declare, delegate, swear) is now complete.

### Added — specification

- **`SPEC.md`** — the normative v0.1 specification.
  - §0 Notation; §1 Actors (swearer, counterparty, resolver, verifier, directory, agent); §2 Identities and the bond.
  - §3 Pledge envelope: canonical message format with exact field order, `oc-pledge/v1` domain separator, LF endings, ISO-8601 Z timestamps, decimal integers without leading zeros, mandatory 16-byte hex nonce. `pledge_id = sha256(canonical_message_bytes)`, lowercase hex.
  - §3.4 Seven resolution mechanisms with deterministic query grammars: `chain_state`, `counterparty_signs`, `nostr_event_exists`, `stamp_published`, `http_get_hash`, `dns_record`, `vote_resolves`. `self_proof` is explicitly refused.
  - §4 Outcome envelope shape: `kept | broken | expired_unresolved | disputed`. Deterministic outcomes need no signature; `counterparty_signs` and resolved-by-non-deterministic mechanisms require BIP-322 from the resolver.
  - §4.4 Pure-function state machine: `pending → resolvable → kept | broken | disputed | expired_unresolved`.
  - §5 Abandonment envelope: counts as `broken` in the public ledger; no honorable-exit ledger state. Preempts the race-to-abandon attack.
  - §6 RFC 8785 canonicalization.
  - §7 Composition with OrangeCheck (bond), OC Stamp (`stamp_published` resolution), OC Vote (`vote_resolves` dispute), OC Agent (`pledge:create` delegation scope), OC Lock (out-of-band counterparty negotiation pattern).
  - §8 Bond verification algorithm. Bond is a re-resolvable OrangeCheck reference + `min_sats` + `min_days`. Verifier re-derives at verify time. Bond is never held in custody.
  - §9 Verification algorithm with full and minimal modes.
  - §10 Error codes (`E_PLEDGE_*`, `E_BOND_*`, `E_OUTCOME_*`, `E_ABANDONMENT_*`, `E_DELEGATION_*`).
  - §11–§17 Security-relevant requirements, registry hooks, versioning policy, future-work non-normative section, IANA / external identifiers, acknowledgements.
- **`PROTOCOL.md`** — five narrative flows: research preregistration (`chain_state` + `stamp_published`), bilateral SLA (`counterparty_signs`), open-source delivery (`http_get_hash`), agent-signed pledge (`via_delegation`), counterparty-refuses-to-sign edge case. Compare/contrast table against eight incumbents. Anti-patterns rejected.
- **`WHY.md`** — thirteen load-bearing hypotheses, each stated, stress-tested, and verdicted (KEPT / RETIRED). Explicit refusals: unrestricted free-text resolution, slashing via HTLC, aggregated reputation score, revocable pledges, trust-ranked dispute mechanisms, pledge chains, in-protocol negotiation, post-hoc juror lottery. Ed25519 substitution test. Why-not-each-incumbent section.
- **`SECURITY.md`** — threat model with twenty-two attack scenarios (status: Mitigated / Partially mitigated / Accepted / Out of scope). Includes the three brief-mandated scenarios: address linkability through pledge history (privacy cost), dispute-gaming via contradictory outcome envelopes, bond-draining via mid-pledge UTXO spend. Counterparty-specific risks documented.
- **`NIP_ORANGECHECK_PLEDGE.md`** — Nostr wire format. Three d-tag namespaces under kind 30078: `oc-pledge:<id>`, `oc-pledge-outcome:<id>`, `oc-pledge-abandonment:<id>`. Discovery query patterns, default relay set, replaceable-event behavior.
- **`REGISTRY.md`** — authoritative registry of mechanism strings, dispute mechanisms, remediation values, OC Agent `pledge:create` scope grammar. Documents twelve refused-by-design values with refusal reasons (`self_proof`, `slashing`, `revocation`, `kleros_court`, `trust_score`, etc.). Extension procedure requires working integrator code.

### Added — examples

- `examples/research-preregistration.json` — minimal `chain_state` + `stamp_published` composition.
- `examples/sla-commitment.json` — `counterparty_signs` with pre-named `vote_resolves` dispute.
- `examples/oss-delivery.json` — `http_get_hash` deterministic resolution.

Examples are dual-licensed: CC BY 4.0 (matching the spec) and MIT (matching the future reference SDK). See `examples/LICENSE-EXAMPLES`.

### Added — test vectors

Twenty-eight cross-implementation conformance fixtures in `test-vectors/`, with real SHA-256 ids and round-trip-verified canonical messages:

- **v01–v10:** Pledge envelopes covering all seven resolution mechanisms, agent-delegated pledges, and edge cases (resolves_at == expires_at, block-height resolution).
- **v11–v16:** Outcome envelopes (kept / broken / disputed / expired_unresolved) across deterministic and signed mechanisms.
- **v17:** Abandonment envelope canonical-message + id baseline.
- **v18–v20:** Bond verification (valid / insufficient sats / spent UTXO).
- **v21–v22:** Bilateral consistency (consistent / contradictory).
- **v23–v27:** State-machine transitions (pending / resolvable / kept / broken-via-abandonment / expired_unresolved).
- **v28:** Empty-nonce rejection (malformed-input fixture).

### Design principles

- **Bitcoin-load-bearing:** the combination of OrangeCheck `sats × days` bond + Bitcoin block-height time + BIP-322 swearer authentication is not substitutable on Ed25519. (WHY §H1, §H2, §H13)
- **No custody, ever:** the bond is a public commitment, never held by the protocol. Enforcement is by public-record exposure. (WHY §H7)
- **No KYC, no account, no permission:** the swearer's Bitcoin address is the identity; BIP-322 is the ceremony.
- **Content-addressed:** pledge / outcome / abandonment ids are SHA-256 of canonical bytes. Changing a field changes the id.
- **Offline-verifiable:** given the envelope plus public state (Bitcoin chain, Nostr relays, HTTPS endpoints, DNS, OrangeCheck), any verifier classifies state without trusting any service.
- **Resolution = pure function of public state:** seven mechanisms; no oracles in the critical path; `self_proof` refused.
- **Raw metrics over aggregated scores:** the protocol exposes `pledges_sworn`, `outcomes_for`, `bond_in_flight` as raw queries; consumers ship the policy. (WHY §H6)
- **Pledges cannot be revoked:** abandonment is the only graceful exit and counts as broken. No honorable-exit ledger state. (WHY §H8)
- **Trust anchors named, not hidden:** dispute mechanism is named at swear time in plaintext.

### License

- Spec, prose, and JSON test vectors: CC BY 4.0.
- Example envelopes in `examples/`: dual-licensed CC BY 4.0 and MIT.
- Reference SDK (forthcoming, in `oc-packages`): MIT.

### Acknowledgements

Stands on the discipline of OrangeCheck (bond), OC Stamp (envelope shape), OC Vote (pure-function resolution), OC Agent (delegation), and OC Lock (transport-agnostic envelopes). Credits **Bram Kanstein** for the "Bitcoin as sovereignty substrate" framing that grounds the entire family.

The six verbs of sovereign sociality — am, whisper, decide, declare, delegate, **swear** — are now complete.
