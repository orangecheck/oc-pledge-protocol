# OC Pledge Protocol v3.1 — Specification

**Status:** Draft (the dispute rules in §4.3–§4.5 changed on 2026-10-29, and §2 gave each address one spelling on 2026-11-03; see CHANGELOG)
**Date:** 2026-12-02 (v1.0: 2026-05)
**Related:** [OrangeCheck](https://ochk.io/docs/attest) (identity + stake), [OC Lock v2](https://github.com/orangecheck/oc-lock-protocol) (private envelopes), [OC Stamp v1](https://github.com/orangecheck/oc-stamp-protocol) (content attestation), [OC Vote v1](https://github.com/orangecheck/oc-vote-protocol) (offline-tallyable polls), [OC Agent v1](https://github.com/orangecheck/oc-agent-protocol) (delegated authority)

---

## 0. Notation

- All bytes serialized as lowercase hex unless marked `base64` or `base64url`.
- `||` denotes byte concatenation.
- `H()` = SHA-256 (RFC 6234).
- `BIP322(addr, msg)` = BIP-322 signature of `msg` by `addr`, encoded as base64.
- Canonical JSON = UTF-8 encoded JSON with lexicographically sorted object keys, no insignificant whitespace, LF-terminated. See §6.
- Canonical messages are hashed as UTF-8. JSON can carry a lone surrogate (an unpaired code unit in U+D800–U+DFFF), which UTF-8 cannot encode. A signer MUST NOT write one. An implementation building canonical bytes encodes each lone surrogate as U+FFFD (`EF BF BD`), as the WHATWG Encoding Standard's UTF-8 encoder does, so every implementation hashes the same bytes (vector `v37`).
- ISO 8601 UTC means `YYYY-MM-DDTHH:MM:SSZ` (no fractional seconds, no offsets other than `Z`). Implementations MUST reject `+00:00`, `+00`, lowercased `z`, fractional-second forms, and any offset other than the literal capital-`Z` suffix in canonical-message contexts.
- A time also names a real UTC second: a month `01`–`12`, a day its month has (February 29 only in a leap year: a year divisible by 4 and not by 100, or by 400), an hour `00`–`23`, and a minute and a second `00`–`59`. RFC 3339 allows second `60` for a leap second; this spec does not, since a verifier cannot know which minutes had one. A verifier refuses any other time with the envelope's `E_*_MALFORMED` and never rolls it over: `2026-02-30` is not `2026-03-02`, and `T24:00:00` is not the next midnight (vectors `v73`–`v77`). The time in a `nostr_event_exists` query (§3.4.3) follows the same rule.
- Digits are ASCII `0`–`9` wherever this spec writes a number, a time, a block height or a hex string. A verifier refuses any other digit, such as U+0660–U+0669, with the envelope's `E_*_MALFORMED` (vector `v44`).
- `sats` is an integer count of satoshis (100,000,000 sats = 1 BTC).
- `block(N)` denotes the Bitcoin mainnet block at height `N`.
- "Public state" = (Bitcoin chain headers + Bitcoin chain transactions + named Nostr relays + reachable HTTPS endpoints + DNS-over-HTTPS responses) at the moment of verification.

## 1. Actors

- **Swearer** — the party making a pledge. Holds a Bitcoin address capable of BIP-322 signing. Signs the pledge canonical message. May also sign abandonment envelopes.
- **Counterparty** — optional second party named in a bilateral pledge. Holds a Bitcoin address capable of BIP-322 signing. May sign outcome envelopes when `resolution.mechanism == counterparty_signs`.
- **Resolver** — the party (or pure function) that publishes the outcome envelope. For deterministic mechanisms (`chain_state`, `nostr_event_exists`, `http_get_hash`, `dns_record`), the "resolver" is the literal string `deterministic` and any verifier with access to the same public state computes a byte-identical envelope. For `counterparty_signs`, the resolver is the named counterparty. For `vote_resolves`, the resolver is the OC Vote tally function applied to the pre-specified poll.
- **Verifier** — any party reading a pledge plus its outcome envelope to confirm authenticity, evidence, and state-machine classification. Never consults a proprietary endpoint; verification is a pure function of the envelopes plus public state.
- **Directory** — a Nostr relay (or set of relays) that stores published pledge, outcome, and abandonment events for durable public discovery. Optional — envelopes MAY travel out-of-band.
- **Agent** — optional. Under an [OC Agent](https://github.com/orangecheck/oc-agent-protocol) delegation with scope `pledge:create`, an agent MAY sign pledge envelopes on behalf of a principal. The pledge counts in the principal's public ledger, not the agent's. See §7.3.

A swearer MAY be their own counterparty (a self-pledge with bilateral structure used for intent declarations). The protocol places no further constraint on actor relationships.

## 2. Identities

All actors are identified by **mainnet Bitcoin addresses** (P2WPKH, P2TR, or P2PKH). The address is the full identity: there are no usernames, keyservers, or accounts in the protocol.

An address is written in one spelling. A bech32 or bech32m address (one that starts, ignoring case, with `bc1`, `tb1` or `bcrt1`) is written in lowercase; a base58 address is case-sensitive and is written as encoded. BIP-173 lets the same bech32 address be written in capitals, but discovery (the `t` tags of the Nostr binding) and every address comparison in this protocol (`sig.pubkey` against `swearer.address`, `agent_address` against `swearer.address`, an outcome's `resolved_by` against the pledge, the bond's attestation address) are by exact string. A second spelling of one key would go unlisted under the lowercase tag, and could pass a check that two addresses differ. Signers and verifiers refuse a bech32 address that holds a capital letter (`A`–`Z`) in `swearer.address`, `counterparty`, `agent_address` or an outcome's `resolved_by`, with `E_PLEDGE_MALFORMED` or `E_OUTCOME_MALFORMED` (vectors `v55`–`v58`). The check is on case only: it needs no address decoding, and the vectors use placeholder addresses that do not decode. It does not validate the address: a lowercase address with a bad checksum passes this rule.

A pledge MUST include a **bond** referencing an OrangeCheck attestation, with two minimum thresholds: `min_sats` and `min_days`. The reference is **self-declared** and **re-verifiable**: a verifier MUST re-resolve the attestation against current chain state, confirm it is the swearer's or a wallet's linked to the swearer (§8), and confirm the bonded UTXOs still meet both thresholds at verification time. The protocol never holds the bonded sats; enforcement is by **public exposure**, not slashing. See §8 for the bond verification algorithm.

The bond is a **commitment, not custody**. A swearer who spends the bonded UTXO before resolution invalidates the bond and the verifier's bond check fails — equivalent to a broken pledge in any verifier's policy that requires a satisfied bond at verification time. No protocol actor can seize the bonded sats. This is a deliberate refusal of slashing-based designs (see WHY §H7).

## 3. The pledge envelope

A **pledge** is a single canonical JSON object referred to by file extension `.pledge` and MIME type `application/vnd.oc-pledge+json`.

### 3.1 Canonical message (swearer-signed)

The swearer's BIP-322 signature commits to this exact byte sequence:

```
oc-pledge/v1
swearer: <btc_address>
proposition: <single-line proposition string>
resolution:
  mechanism: <one of: chain_state | counterparty_signs | nostr_event_exists | stamp_published | http_get_hash | dns_record | vote_resolves>
  query: <single-line canonical query string for the mechanism>
resolves_at:
  time: <ISO 8601 UTC>
  <or>
  block: <non-negative integer, decimal>
expires_at: <ISO 8601 UTC>
bond:
  attestation_id: <64-hex SHA-256 of an OrangeCheck attestation canonical message>
  min_sats: <non-negative integer, decimal>
  min_days: <non-negative integer, decimal>
counterparty: <btc_address | "null">
dispute:
  mechanism: <"null" | "vote_resolves" | "named_oracle">
  params: <single-line canonical params string | "null">
remediation: breach_recorded
sworn_at: <ISO 8601 UTC>
nonce: <16-byte random hex (32 lowercase hex characters)>
```

Each line is terminated by a single LF (`0x0a`). There is no trailing LF after the `nonce` line. The first line is the literal 12-byte string `oc-pledge/v1` — a domain separator that prevents cross-envelope signature replay between this protocol and any other OrangeCheck family envelope.

The `resolves_at` block contains exactly **one** of `time:` or `block:`, not both. Implementations MUST emit the chosen line only. Both forms are permitted by the protocol; verifiers normalize them at the state-machine layer (§4.4).

The `proposition` string is exactly one line: it MUST NOT contain `0x0a` or `0x0d`. Length is bounded at 512 UTF-8 bytes for wallet legibility. The proposition is **informational** to a verifier — the cryptographic truth comes from the `resolution.mechanism` + `resolution.query` pair. The proposition is what the swearer reads in the signing prompt; the query is what the verifier evaluates against public state.

The `resolution.query` string is a single line in the deterministic grammar of the chosen mechanism (§3.4). It MUST NOT contain `0x0a` or `0x0d`. Length is bounded at 1024 UTF-8 bytes.

The `nonce` field is **non-optional**. It is exactly 32 lowercase hex characters (16 random bytes). Empty or missing nonces MUST be rejected at envelope-construction time with error `E_PLEDGE_MALFORMED`. The nonce prevents two identical pledges (same proposition, same swearer, same deadline) from producing the same `pledge_id`.

The literal string `breach_recorded` on the `remediation` line is fixed in v3.0. There is no `slashing` value, no `payout` value, no `escrow_release` value. The remediation is, and only is, that the broken pledge is recorded against the swearer's address in the public ledger. Future versions MAY extend this field through the registry (see [REGISTRY.md](./REGISTRY.md)).

### 3.2 Pledge id

```
pledge_id := H(canonical_message_bytes)
```

`pledge_id` is 32 bytes, serialized in the envelope as 64 lowercase hex characters. This id is:

- The Nostr `d`-tag suffix (§2.8 of NIP_ORANGECHECK_PLEDGE.md): `oc-pledge:<pledge_id>`.
- The reference target for outcome and abandonment envelopes (`outcome.pledge_id`, `abandonment.pledge_id`).
- The message signed by BIP-322 in `sig.value`, expressed as its 64-character lowercase hex string (§3.5).
- The envelope's self-referential identifier, re-derivable from the canonical-message inputs.

Any change to the canonical message — including whitespace, capitalization, line endings, or the choice between `time:` and `block:` — produces a different id. Compliant clients MUST produce byte-identical canonical messages for identical inputs.

The id covers the canonical message and nothing else. `via_delegation`, `agent_address` and `sig` are outside it, so anyone can publish a copy of a pledge under its id with those fields changed. Only the signature check (§3.5) and the delegation chain (§7.3) bind them; §11.11 says how a reader chooses among copies.

### 3.3 Envelope schema

```json
{
  "v": 1,
  "kind": "pledge",
  "id": "<64-hex>",

  "swearer": {
    "address": "bc1q…",
    "alg": "bip322"
  },

  "proposition": "I will publish a research preprint with content_hash sha256:e3b0c4… at example.org before 2026-09-01.",

  "resolution": {
    "mechanism": "http_get_hash",
    "query": "GET https://example.org/preprint.pdf body_sha256 == e3b0c4…"
  },

  "resolves_at": { "time": "2026-09-01T00:00:00Z" } | { "block": 920000 },
  "expires_at": "2026-09-08T00:00:00Z",

  "bond": {
    "attestation_id": "<64-hex>",
    "min_sats": 1000000,
    "min_days": 90
  },

  "counterparty": "bc1q…" | null,

  "dispute": {
    "mechanism": "vote_resolves" | "named_oracle" | null,
    "params": "poll_id=…;option=kept;threshold=0.66" | null
  },

  "remediation": "breach_recorded",

  "sworn_at": "2026-04-24T18:30:00Z",
  "nonce": "<32 lowercase hex chars>",

  "via_delegation": "<64-hex OC Agent delegation id>" | undefined,
  "agent_address":  "bc1q…" | undefined,

  "sig": {
    "alg": "bip322",
    "pubkey": "<swearer.address (or agent.address when via_delegation present)>",
    "value": "<base64 BIP-322 signature>"
  }
}
```

### 3.4 The resolution grammar

Fixed at v1.0. Implementations MUST refuse pledges with a mechanism string outside this set with error `E_RESOLUTION_UNKNOWN`. Extensions are governed by [REGISTRY.md](./REGISTRY.md); v3.0 explicitly refuses `self_proof`. `stamp_published` stays in the set and is refused until OC Stamp defines an anchor over the signed stamp (§3.4.4).

#### 3.4.1 `chain_state`

Queries over Bitcoin mainnet chain state. Grammar (single-line, comma-or-AND-separated atoms):

```
block(<N>).hash.startsWith(<hex_prefix>)
block(<N>).exists
tx(<txid>).confirmed
tx(<txid>).confirmations >= <N>
address(<addr>).balance >= <sats>
address(<addr>).balance < <sats>
address(<addr>).utxo_count == <N>
address(<addr>).balance >= <sats> AT block(<N>)
```

`AT block(<N>)` pins the predicate to a specific block height; without it, the query is evaluated at the verifier's chain tip. Predicates MAY be combined with the literal token ` AND ` (one space on each side). Implementations execute these against any public Bitcoin RPC; outputs MUST be byte-identical across implementations for identical chain state.

#### 3.4.2 `counterparty_signs`

Resolution requires a BIP-322 signature from the named `counterparty` over an outcome envelope declaring `kept` or `broken`. The pledge MUST have a non-null `counterparty`. The query string SHOULD be the literal:

```
counterparty(<counterparty_addr>) signs outcome over pledge_id
```

If the counterparty does not sign within `expires_at`, the pledge enters state `expired_unresolved` (§4.4) and counts as neither kept nor broken in the public ledger.

#### 3.4.3 `nostr_event_exists`

Queries the form:

```
kind=<N> author=<npub_or_hex> tag(<name>)=<value> created_at_before=<ISO 8601 UTC>
```

`created_at_before` names a real UTC second (§0); a query whose time names none is refused with `E_RESOLUTION_NONDETERMINISTIC`. Implementations MUST query at least two relays from the family default set (see NIP_ORANGECHECK_PLEDGE.md §relays). An event is considered to exist if any queried relay returns it AND its NIP-01 signature validates AND the named tag and timestamp constraint are satisfied. It is considered absent only at the read floor (§11 item 15). That floor rests on the write quorum, and the target here is a third party's event, so its guarantee holds only if that event's author published it to at least two of the relays verifiers ask.

#### 3.4.4 `stamp_published` (refused)

`stamp_published` stays in the §3.4 set and is refused until OC Stamp defines an anchor over the signed stamp. Its grammar was:

```
stamp(content_hash=<sha256:hex>, signer=<addr>)
```

and its pledge resolved `kept` if a matching OC Stamp envelope (kind 30083, [OC Stamp SPEC §7](https://github.com/orangecheck/oc-stamp-protocol/blob/main/SPEC.md#7-nostr-directory-optional)) was authentic and its `signed_at` came before `pledge.resolves_at`. A stamp's `signed_at` is its signer's claim, and OC Stamp does not yet define an anchor that shows the signed stamp existed by a given block. So no verifier can tell whether a stamp met the deadline, and the rule gives no deterministic answer from public state.

A verifier MUST refuse a pledge whose `resolution.mechanism` is `stamp_published`, however its query is written, with `E_PLEDGE_MALFORMED`, naming `E_RESOLUTION_NONDETERMINISTIC` as the cause (vector `v67`). It MUST refuse an outcome whose `evidence.mechanism` is `stamp_published` with `E_OUTCOME_MALFORMED` (vector `v68`). A signer MUST NOT make either.

When OC Stamp defines that anchor, this section will say how a stamp meets a deadline, and two rules will hold:

- A stamp signed by the swearer, or by the pledge's `agent_address`, does not resolve the pledge: it is the swearer's own assertion (§3.4.8).
- Copies of one stamp can differ in the text of their signature. A verifier verifies each copy on its own before it groups them, and counts an anchor over any verified copy by that copy's own digest.

#### 3.4.5 `http_get_hash`

Queries an HTTPS endpoint and compares SHA-256 of the response body to an expected value. Grammar:

```
GET <https-url> body_sha256 == <64-hex>
```

Implementations MUST follow at most 5 HTTP redirects, MUST set a 30-second total timeout, MUST send `User-Agent: oc-pledge/0.1`, and MUST verify TLS to a CA root bundle. Disagreements between conforming implementations on transient network conditions are not protocol bugs; pledges resolve in favor of the **majority** classification across at least three independent verifications when contested.

#### 3.4.6 `dns_record`

Queries DNS over HTTPS. Grammar:

```
<TYPE> <name> == <value>
```

Where `TYPE` is one of `A`, `AAAA`, `TXT`, `CAA`, `MX`, `CNAME`. Implementations MUST query at least two of: `https://cloudflare-dns.com/dns-query`, `https://dns.google/resolve`, `https://dns.quad9.net/dns-query`. The record is considered to match iff every queried resolver returns a value byte-identical to `<value>`.

#### 3.4.7 `vote_resolves`

Resolution delegated to an OC Vote poll whose id is named in the query:

```
poll_id=<64-hex> option=<option_id> threshold=<decimal in [0.0, 1.0]>
```

The pledge resolves `kept` iff the OC Vote tally function (per [OC Vote SPEC §7](https://github.com/orangecheck/oc-vote-protocol/blob/main/SPEC.md)) produces a result where the named `option` exceeds `threshold` of weighted votes. Otherwise `broken`.

#### 3.4.8 No `self_proof`

There is no `self_proof` mechanism. A pledge whose truth requires the swearer's own assertion as proof is not in scope for this protocol. Implementations MUST reject such pledges with `E_RESOLUTION_UNKNOWN` or `E_RESOLUTION_NONDETERMINISTIC` if encountered. See WHY §H3 and REGISTRY §Refused.

### 3.5 Signing

The BIP-322 signature commits to the **hex string** of the pledge id (64 ASCII bytes, lowercase):

```
sig.value := BIP322(swearer.address, hex(pledge_id))
```

The hex form (not raw 32 bytes) is used so wallet UIs can display the signed message to the user for confirmation. The pledge id transitively commits to the canonical message, hence every signed field.

When `via_delegation` is present (agent-signed pledge — see §7.3), the signature is produced by the **agent** address rather than the swearer. The verifier additionally resolves the named delegation, confirms its scope set includes `pledge:create` with consistent bond constraints, and confirms `agent.address == sig.pubkey`. The pledge's identity attribution remains the principal (`swearer.address`), not the agent.

### 3.6 Field rules

| Field | Rule |
|---|---|
| `v` | Integer. Current version is `1`. Verifiers MUST reject unknown versions with `E_UNSUPPORTED_VERSION`. |
| `kind` | MUST equal `"pledge"`. |
| `id` | MUST equal `H(canonical_message)` as hex (§3.2). |
| `swearer.address` | MUST match `swearer:` in the canonical message. A bech32 address MUST be lowercase (§2, vector `v55`). |
| `swearer.alg` | MUST equal `"bip322"` in v1. |
| `proposition` | MUST equal the canonical message's `proposition:` value. Single line, ≤ 512 UTF-8 bytes. |
| `resolution.mechanism` | MUST be one of the seven values in §3.4, and not `stamp_published`, which is refused (§3.4.4). |
| `resolution.query` | MUST match the grammar of the named mechanism. Single line, ≤ 1024 UTF-8 bytes. |
| `resolves_at` | Exactly one of `{time}` or `{block}`. MUST NOT be both. |
| `expires_at` | ISO 8601 UTC. MUST satisfy `expires_at >= resolves_at` when both are time-typed; for `block` resolution, MUST be a valid ISO timestamp at or after the expected wall-clock arrival of the resolves block. |
| `bond.attestation_id` | 64-hex. SHOULD be the SHA-256 of an OrangeCheck attestation canonical message signed by `swearer.address`, or by a wallet linked to it (§8). |
| `bond.min_sats` | Non-negative integer. |
| `bond.min_days` | Non-negative integer. |
| `counterparty` | Bitcoin address or null. Required non-null when `resolution.mechanism == counterparty_signs`. MUST NOT be the string `"null"`: the canonical message writes null as `null`, so that string would sign the same bytes as no counterparty, and a copy could swap one for the other under the same id. Signers and verifiers refuse it with `E_PLEDGE_MALFORMED` (vector `v42`). A bech32 address MUST be lowercase (§2, vector `v57`). |
| `dispute.mechanism` | null, `"vote_resolves"`, or `"named_oracle"`. Not the string `"null"`, for the same reason as `counterparty` (vector `v45`). |
| `dispute.params` | Single-line canonical params string for the dispute mechanism, or null. MUST NOT be the string `"null"`, for the same reason as `counterparty` (vector `v43`). |
| `remediation` | MUST equal `"breach_recorded"` in v3.0. |
| `sworn_at` | ISO 8601 UTC. The swearer's claim of signing time. Not load-bearing for resolution; the resolution mechanism's witness is. |
| `nonce` | 32 lowercase hex chars. MUST be non-empty. SHOULD be uniformly random. |
| `via_delegation` | Optional 64-hex OC Agent delegation id. If present, `sig` is produced by `agent_address`, and the verifier follows the agent-delegation verification path (§7.3). |
| `agent_address` | Optional Bitcoin address; required iff `via_delegation` is present. MUST differ from `swearer.address` (§7.3). A bech32 address MUST be lowercase (§2), so the swearer's own key in capitals is refused rather than read as a different address (vector `v56`). |
| `sig.alg` | MUST equal `"bip322"` in v1. |
| `sig.pubkey` | MUST equal `swearer.address` when `via_delegation` is absent; MUST equal `agent_address` when present. |
| `sig.value` | MUST verify under BIP-322 by `sig.pubkey` over the lowercase-hex `pledge_id`. |

### 3.7 Unknown-field tolerance

Verifiers MUST preserve unknown top-level fields when relaying envelopes but MAY ignore them when verifying. Incompatible changes increment `v` (§13).

## 4. The outcome envelope

An **outcome** is a single canonical JSON object that asserts the resolution of a pledge.

### 4.1 Canonical message (resolver-signed or deterministic)

```
oc-pledge-outcome/v1
pledge_id: <64-hex>
outcome: <kept | broken | expired_unresolved | disputed>
resolved_at: <ISO 8601 UTC>
resolved_by: <btc_address | "deterministic">
evidence:
  mechanism: <same mechanism as the referenced pledge>
  result: <single-line canonical result string>
  witness: <single-line canonical witness string>
dispute_window_ends_at: <ISO 8601 UTC>
```

Each line LF-terminated; no trailing LF after `dispute_window_ends_at`. The first line is the literal 20-byte string `oc-pledge-outcome/v1`.

`outcome_id := H(canonical_message_bytes)`.

The `evidence.witness` line is mechanism-specific. Recommended canonical forms:

| Mechanism | `witness` form |
|---|---|
| `chain_state` | `chain_height=<N> chain_hash=<64-hex>` |
| `nostr_event_exists` | `nostr_event_id=<64-hex>` |
| `stamp_published` | None: an outcome naming it is refused (§3.4.4). |
| `http_get_hash` | `http_response_hash=<64-hex>` |
| `dns_record` | `dns_response=<single-line canonical answer>` |
| `counterparty_signs` | `counterparty_sig=<base64 BIP-322>` |
| `vote_resolves` | `vote_poll_id=<64-hex>` |

A resolver MUST write `evidence.result` and `evidence.witness` each as one non-empty line. A verifier MUST NOT refuse an outcome because either is empty or long, or because `evidence.witness` holds a line break: neither grants anything, and refusing a signed outcome leaves the pledge in its earlier state (vectors `v36`, `v40`). A verifier refuses either when it is not a string, and refuses a line feed (`0x0a`) in `evidence.result`, with `E_OUTCOME_MALFORMED`. A line feed there would let another envelope produce the same bytes: `result` `"r\n  witness: a"` with `witness` `"b"` hashes exactly as `result` `"r"` with `witness` `"a\n  witness: b"` (vector `v41`). Every field after `evidence.witness` is strictly formatted, so a line break in the witness cannot move a boundary, and with `evidence.result` held to one line the bytes have one reading.

### 4.2 Envelope schema

```json
{
  "v": 1,
  "kind": "pledge-outcome",
  "id": "<64-hex outcome_id>",

  "pledge_id": "<64-hex>",
  "outcome": "kept" | "broken" | "expired_unresolved" | "disputed",
  "resolved_at": "2026-09-01T01:00:00Z",
  "resolved_by": "bc1q…" | "deterministic",

  "evidence": {
    "mechanism": "<same as pledge>",
    "result": "<canonical>",
    "witness": "<canonical>"
  },

  "dispute_window_ends_at": "2026-09-08T01:00:00Z",

  "sig": null | {
    "alg": "bip322",
    "pubkey": "<resolved_by address>",
    "value": "<base64 BIP-322>"
  }
}
```

### 4.3 Signature requirements

| Mechanism | `resolved_by` | `sig` requirement |
|---|---|---|
| `chain_state` | `"deterministic"` | `null`. Signature not required. |
| `nostr_event_exists` | `"deterministic"` | `null`. |
| `stamp_published` | — | Refused (§3.4.4). |
| `http_get_hash` | `"deterministic"` | `null`. |
| `dns_record` | `"deterministic"` | `null`. |
| `counterparty_signs` | `<counterparty.address>` | BIP-322 by counterparty over `outcome_id` (hex). |
| `vote_resolves` | `"deterministic"` | `null`. The OC Vote tally is itself a pure function. |

A `resolved_by` address is written in the one spelling of §2: a bech32 address in capitals is refused with `E_OUTCOME_MALFORMED` (vector `v58`).

A verifier that checks key holders also judges a signed outcome's signature for `resolved_by` under OC Attest KEY-HOLDER.md §8 (§9.1 step 6, §11 item 16).

Under `counterparty_signs` the swearer MAY also publish an outcome envelope, `resolved_by` the swearer's address and signed by the swearer over `outcome_id`: a **counter-claim** (§4.5). It can contradict the counterparty's outcome; it never settles the pledge by itself. An outcome envelope from anyone else is not an outcome for this pledge.

For deterministic outcomes, **any verifier with access to the same public state computes a byte-identical envelope**. Two verifiers producing different outcome envelopes for the same pledge means at least one is operating on different public state. The protocol resolves this by majority across at least three independent computations for deterministic mechanisms; see §10.

### 4.4 The state machine

A pledge is in exactly one of these states at any moment:

- `pending` — sworn (signature verified, bond verified at `sworn_at`), `now < resolves_at_normalized`.
- `resolvable` — `resolves_at_normalized <= now < expires_at`, no consistent outcome envelope, no abandonment.
- `kept` — outcome envelope present with `outcome == kept`, dispute window passed, no contradictory outcome envelope from a party authorized to dispute.
- `broken` — outcome envelope present with `outcome == broken` AND dispute window passed, OR an abandonment envelope was published before `resolves_at`.
- `disputed` — a settling outcome (§4.3) and a contradicting one: the resolver's own, dated before the earliest settling outcome's `dispute_window_ends_at`, or a swearer counter-claim in force (§4.5); while `now < expires_at`, or after it when the pledge names a dispute mechanism.
- `expired_unresolved` — `now >= expires_at` AND no consistent outcome envelope AND no abandonment AND not disputed; or a dispute on a pledge with no dispute mechanism, once `now >= expires_at` (§4.5).

`resolves_at_normalized` is `resolves_at.time` if `time:` was used, else the wall-clock timestamp of the Bitcoin block at `resolves_at.block` (or, if not yet mined, `+infinity`).

Transition algorithm (pure function of pledge envelope, outcome envelope or absence, abandonment envelope or absence, current time, current chain state):

```
state(pledge, outcome, abandonment, now, chain) :=
  if abandonment is not null and abandonment.signature_valid:
    return broken
  if outcome is not null:
    if outcome.signature_required and not outcome.signature_valid:
      raise E_OUTCOME_BAD_SIG
  first := the settling outcome (from the resolver, §4.3) with the earliest resolved_at,
           or null; a swearer counter-claim alone settles nothing
  if first is not null:
    if exists outcome o with o.outcome != first.outcome and
         (o is a swearer counter-claim or o.resolved_at < first.dispute_window_ends_at):
      if pledge.dispute.mechanism is null and now >= pledge.expires_at:
        return expired_unresolved
      return disputed
    if now < first.dispute_window_ends_at:
      return first.outcome  # provisional; verifiers may flag as "in window"
    return first.outcome   # final
  if now >= pledge.expires_at:
    return expired_unresolved
  if now >= resolves_at_normalized(pledge, chain):
    return resolvable
  return pending
```

`outcome` here is every outcome envelope in force for the pledge; the order they arrive in does not change the state. The earliest settling outcome's `dispute_window_ends_at` bounds only the resolver's own later contradictions: one dated at or after it does not dispute the pledge, and the earliest settling outcome stands (vector `v47`; within the window, `v48`). A swearer counter-claim contradicts whenever it is in force, at any time before `expires_at` (§4.5).

An outcome envelope whose `resolved_at` is later than `now` describes a resolution that has not happened yet: it does not enter the algorithm, as the outcome or as a contradicting one, until `now` reaches it.

A signed outcome (§4.3) whose `resolved_at` is at or after `pledge.expires_at` comes too late (§3.4.2): it does not enter the algorithm, and the pledge stays `expired_unresolved`. Deterministic outcomes are exempt, because anyone can compute one after `expires_at` from the public state it names. `resolved_at` is the resolver's own claim: an outcome signed after `expires_at` but dated inside the window cannot be told from a timely one without an anchored time.

Two verifiers with the same inputs MUST produce the same state classification.

### 4.5 Bilateral consistency

When `resolution.mechanism == counterparty_signs`, only the counterparty settles the pledge (§4.3). The swearer MAY publish a counter-claim, an outcome envelope signed by the swearer (§4.3), as recourse against a counterparty outcome they hold to be false. A counter-claim never settles the pledge by itself: with no counterparty outcome, the pledge stays `resolvable` and then `expired_unresolved` (vector `v51`).

- **Consistent**: the counter-claim agrees with the counterparty's outcome (both `kept`, or both `broken`). The state resolves to that outcome after the dispute window passes (§4.4).
- **Contradictory**: the swearer counter-claims `kept` and the counterparty publishes `broken` (or vice versa), the counter-claim dated before `expires_at`. The state is `disputed`. If the pledge has `dispute.mechanism != null`, the dispute is referred to that mechanism and the pledge stays `disputed` (vector `v50`); otherwise it stays `disputed` until `expires_at` and then times out to `expired_unresolved` (vector `v49`).

Every date in an outcome envelope, `resolved_at` and `dispute_window_ends_at` alike, is its signer's own claim, and either party can backdate it. A window the counterparty sets and dates therefore cannot bound the swearer: a counter-claim counts whenever it is in force, even after a counterparty outcome whose window closed the instant it was dated (vector `v52`), and only one dated at or after `expires_at` comes too late (vector `v54`). So a swearer can always turn a counterparty `broken` into `disputed`, or into `expired_unresolved` at `expires_at` when the pledge names no dispute mechanism (vector `v53`). A counter-claim never settles the pledge. Nothing in the state gives the counterparty's outcome finality against the swearer: a named dispute mechanism gives an answer beside the pledge (§7.4).

Test vectors `v21-bilateral-consistent.json`, `v22-bilateral-contradictory.json`, `v51-state-swearer-counter-claim-alone.json` and `v52`–`v54` pin these transitions.

## 5. The abandonment envelope

A swearer may admit an upcoming break by publishing an **abandonment envelope** before `resolves_at`. Abandonment counts as `broken` in the public ledger — strictly equivalent to a resolved broken pledge. There is no honorable-exit ledger state.

### 5.1 Canonical message (swearer-signed)

```
oc-pledge-abandonment/v1
pledge_id: <64-hex>
abandoned_at: <ISO 8601 UTC>
reason: <single-line string>
```

Each line LF-terminated; no trailing LF after `reason`. The first line is the literal 24-byte string `oc-pledge-abandonment/v1`.

The swearer MUST write a `reason` that is one non-empty line of at most 280 UTF-8 bytes, for wallet legibility. A verifier refuses a `reason` only when it is not a string, with `E_ABANDONMENT_MALFORMED`. It MUST NOT refuse one because it is empty, longer, or holds a line break: the reason grants nothing, and refusing a signed abandonment leaves a pledge its swearer gave up looking open (vectors `v34`, `v35`, `v38`, `v39`). A line break creates no second reading: the reason is the last line, and every field before it is strictly formatted (`pledge_id` 64-hex, `abandoned_at` ISO 8601 UTC), so no other abandonment produces the same bytes and `abandonment_id` names one statement.

`abandonment_id := H(canonical_message_bytes)`.

### 5.2 Envelope schema

```json
{
  "v": 1,
  "kind": "pledge-abandonment",
  "id": "<64-hex abandonment_id>",

  "pledge_id": "<64-hex>",
  "abandoned_at": "2026-08-01T12:00:00Z",
  "reason": "single-line informational reason",

  "sig": {
    "alg": "bip322",
    "pubkey": "<swearer.address from the referenced pledge>",
    "value": "<base64 BIP-322>"
  }
}
```

### 5.3 Field rules

| Field | Rule |
|---|---|
| `v` | Integer. `1` in this version. |
| `kind` | MUST equal `"pledge-abandonment"`. |
| `id` | MUST equal `H(canonical_message)` as hex. |
| `pledge_id` | MUST be a known, swearer-signed pledge id. |
| `abandoned_at` | ISO 8601 UTC. MUST satisfy `abandoned_at >= pledge.sworn_at` and SHOULD satisfy `abandoned_at < pledge.resolves_at_normalized` (an abandonment after `resolves_at` is still accepted but is informationally redundant — the outcome envelope path is the canonical way to record post-resolution outcomes). |
| `reason` | String. Informational only; does not change the ledger classification. A signer MUST write one non-empty line of at most 280 UTF-8 bytes; a verifier refuses only a `reason` that is not a string (§5.1). |
| `sig.pubkey` | MUST equal the original pledge's `swearer.address`. Agents MAY NOT publish abandonments under v3.0; abandonment is principal-only. |
| `sig.value` | MUST verify under BIP-322 over the hex-encoded `abandonment_id`. A verifier that checks key holders also judges it under OC Attest KEY-HOLDER.md §8 (§9.1 step 7, §11 item 16). |

### 5.4 Why no honorable exit

A pressure-tested decision: any ledger state that distinguishes "abandoned honorably" from "broken silently" creates a race condition in which swearers, foreseeing imminent failure, race to abandon and dodge the `broken` classification. The protocol refuses that escape hatch. Abandonment is informational candor — swearers admit publicly rather than hiding — and is recorded as the same outcome class as a broken pledge.

See WHY §H8.

## 6. Canonicalization

The canonical byte representation of an envelope is required for over-the-wire equality, test-vector conformance, and any future operations that need deterministic envelope serialization.

Canonical form (all three envelope kinds):

- UTF-8 JSON with keys sorted lexicographically at every level.
- No insignificant whitespace (no spaces after `:` or `,`, no leading/trailing whitespace).
- Arrays preserve order.
- Numbers serialized with no fractional zeros and no exponents for integers within IEEE 754 double range.
- Strings serialized with `\uXXXX` escapes only for control characters and `"` / `\`; all other codepoints literal.
- Final byte is LF (`0x0a`).

These bytes serialize an envelope; they never feed an id. `pledge_id`, `outcome_id` and `abandonment_id` are each `H` of a canonical message (§3.1, §4.1, §5.1), which has no trailing LF. An implementation that returns the canonical JSON as a string without the final LF has the same canonicalization; the LF belongs to the byte form.

Reference: [RFC 8785 JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785).

The pledge envelope contains no array field that requires stable per-element sorting. RFC 8785 alone is sufficient. The same applies to outcome and abandonment envelopes.

## 7. Composition with the OrangeCheck family

OC Pledge composes with every other family primitive by design. None of the compositions below are extensions of this protocol — they are usage patterns made trivial by referencing existing specs.

### 7.1 Stake bond via OrangeCheck

The `bond` block in every pledge is an OrangeCheck attestation reference plus minimum thresholds (§2). Verifiers MUST re-resolve via [`@orangecheck/sdk#verify`](https://github.com/orangecheck/oc-attest-protocol) and confirm `sats_bonded >= min_sats AND days_unspent >= min_days` at verification time, with `days_unspent` the age of the coins covering `min_sats` (§8; `verify(…, { coverSats: min_sats })`). Failure → `E_BOND_INSUFFICIENT_SATS`, `E_BOND_INSUFFICIENT_DAYS`, or `E_BOND_SPENT`.

### 7.2 Stamp_published as resolution (refused)

Pledges of the form "I will publish X by time T" were meant to resolve on an OC Stamp envelope. That composition is refused until OC Stamp defines an anchor over the signed stamp (§3.4.4). Until then, a content-publication pledge names where the content will be served and its hash, with `http_get_hash` (§3.4.5).

### 7.3 Agent-signed pledges via OC Agent delegation

A principal MAY delegate `pledge:create` scope to an agent under an [OC Agent v1](https://github.com/orangecheck/oc-agent-protocol) delegation. The pledge envelope carries:

- `via_delegation`: 64-hex OC Agent delegation id
- `agent_address`: the agent's Bitcoin address
- `sig.pubkey`: equals `agent_address`
- `sig.value`: BIP-322 by agent over the pledge id

`agent_address` MUST differ from `swearer.address`. A verifier MUST reject an envelope where they are equal with `E_PLEDGE_MALFORMED`, before it resolves any delegation (vector `v33`). A bech32 address in capitals is refused first (§2), so the swearer's key cannot pass as an agent by its case (vector `v56`). A pledge the swearer signs directly carries neither `via_delegation` nor `agent_address`.

The pledge counts in the **principal's** public ledger, not the agent's. Verifier algorithm:

1. Resolve the named delegation per OC Agent SPEC §8.1.
2. Confirm `delegation.principal.address == swearer.address`.
3. Confirm `delegation.agent.address == agent_address`.
4. Confirm `delegation.scopes[]` contains a scope of the form `pledge:create(...)` with bond ceiling, mechanism, or address constraints satisfied by the pledge.
5. Confirm `delegation.expires_at > pledge.sworn_at`.
6. Verify `sig.value` under `agent_address`.

Run steps 1–5 as of the time of verification, `now`, not as of `sworn_at`. The delegation MUST be in force at `now`: `delegation.expires_at > now`, and no valid OC Agent revocation of it in effect at or before `now`. The agent chooses `sworn_at`, so a delegation that has since expired or been revoked MUST NOT let it date a pledge back into its window. A verifier MAY audit a past pledge as of its own `sworn_at`, to show it in a history. It MUST then say that the time is the signer's claim: a v1 pledge carries nothing that anchors `sworn_at`.

Agents MUST NOT publish abandonment envelopes in v3.0. Abandonment is principal-only.

Scope grammar for `pledge:create` (extension to OC Agent's scope grammar, coordinated via REGISTRY.md):

```
pledge:create
pledge:create(max_bond_sats<=<N>)
pledge:create(mechanism=<m>)
pledge:create(counterparty=<addr>)
pledge:create(max_bond_sats<=<N>,mechanism=<m>)
```

Multiple constraints comma-separated inside the parentheses, in OC Agent canonical form (sorted by key). A pledge SHALL pass scope check iff every named constraint is satisfied.

`max_bond_sats` is a ceiling (`bond.min_sats <= N`) and uses OC Agent's range operator `<=`; in OC Agent `=` is an exact match for sub-scope checks. Delegations issued with the earlier `max_bond_sats=<N>` form SHOULD still be read as the same ceiling. `mechanism` and `counterparty` use `=`; `counterparty=null` means the pledge names no counterparty. A value may be written in double quotes, which are not part of it. `N` is a decimal integer of ASCII digits, at most 2^53 - 1. A constraint key, operator, or value the verifier does not recognise MUST fail the scope check, and so does a scope that names one key twice (vector `v46`).

### 7.4 Dispute mechanisms

When `dispute.mechanism = vote_resolves`, a contested outcome is referred to an OC Vote poll. The `dispute.params` field carries the poll id and resolution criteria:

```
poll_id=<64-hex>;option=<option_id>;threshold=<decimal>
```

The mechanism's answer is that tally: the named option above the named threshold, or not. A poll that gets no count (OC Vote §6.5) gives no answer yet; a provisional tally (OC Vote §4.6), or a poll still `awaiting_reveal`, gives at most a provisional answer, and a reader that shows it says so. A reader MAY show the answer beside the pledge. It does not enter §4.4: the pledge's state stays `disputed` (vector `v50`), so two verifiers give the same state whatever either has read of the poll. A `named_oracle` dispute's answer is the oracle's signed dispute resolution envelope ([REGISTRY.md](./REGISTRY.md)), and it stays outside §4.4 the same way.

### 7.5 Lock for confidential counterparty negotiation

This is a **usage pattern**, not a protocol feature: bilateral pledge counterparties MAY use [OC Lock v2](https://github.com/orangecheck/oc-lock-protocol) to negotiate pledge terms privately before the pledge is sworn publicly. Once sworn, the pledge envelope is plaintext and content-addressed; Lock plays no role at verification time.

## 8. Bond verification algorithm

```
verifyBond(pledge, now, chain) ->
  attestation = ocAttestResolve(pledge.bond.attestation_id, chain)
  if attestation == null:                       return E_BOND_NOT_FOUND
  if attestation.address != pledge.swearer
     and not linkedNow(attestation.address, pledge.swearer):
                                                return E_BOND_ADDRESS_MISMATCH
  if attestation.utxo_spent_at_or_before(now):  return E_BOND_SPENT
  if attestation.sats_bonded < pledge.bond.min_sats:
                                                return E_BOND_INSUFFICIENT_SATS
  if attestation.days_unspent(now, pledge.bond.min_sats) < pledge.bond.min_days:
                                                return E_BOND_INSUFFICIENT_DAYS
  return OK
```

The bond is verified at:

1. **`sworn_at`** — confirms the bond existed when the pledge was sworn.
2. **`now`** — confirms the bond still exists at the verifier's clock (the live signal).

`linkedNow(wallet, swearer)` is optional: a verifier that does not read wallet links takes it as false, and stays conformant. One that does takes it as true only when the wallet's link under OC Attest [KEY-HOLDER.md](https://github.com/orangecheck/oc-attest-protocol/blob/main/KEY-HOLDER.md) §8.1, asked about now, is to `swearer`, and its verdict is accept. The verifier reads the records under both addresses itself, and anything short of accept, a read that did not reach the floor included, is false. No money is kept at an orangecheck account's identity address, so this is how its pledges carry a bond. Only the holders of both keys can make a link. The link is judged as of `now` in both checks below: `sworn_at` is the signer's claim (§7.3), and a link judged at a claimed time would let the swearer pick which link counts. A history that shows the link as of `sworn_at` MUST say that the time is the signer's claim.

`days_unspent(now, cover)` is the age of the coins that cover `cover`, the rule of [OC Attest SPEC §7](https://github.com/orangecheck/oc-attest-protocol/blob/main/SPEC.md) step 5.d. Sort the attested address's confirmed unspent outputs oldest first by `(block_height, txid, vout)`, take them until their sum reaches `cover`, and count whole days since the youngest one taken was confirmed. With `cover = 0` that is the oldest output's age. An attestation with a `bond:` line already ages its bonded set this way (OC Attest §7 step 5.e). `sats_bonded` is unchanged: the whole confirmed balance, or the `bond:` amount.

Test vectors `v18-bond-valid.json`, `v19-bond-insufficient-sats.json`, `v20-bond-spent.json` and `v64-bond-address-mismatch.json` pin the canonical decision tree; `v65-bond-linked-wallet.json` and `v66-bond-wallet-linked-elsewhere.json` pin `linkedNow`; `v29-bond-age-of-covering-coins.json` and `v30-bond-age-stops-at-cover.json` pin `days_unspent(now, cover)`.

A swearer who spends the bonded UTXO mid-pledge has degraded their bond signal; verifiers see `E_BOND_SPENT` and treat the pledge as bond-invalid in policies that require an active bond at verification time. This is structurally equivalent to breaking the pledge from the verifier's perspective, but the state-machine classification (§4.4) remains driven by outcome / abandonment envelopes — the protocol does not seize sats and does not auto-classify spent-bond as `broken`. See SECURITY.md §"bond-draining attack" for the threat-model rationale.

## 9. Verification algorithm

A **full verification** of (pledge, outcome | abandonment | none) produces one of:

- `OK { state, pledge_id, swearer, outcome_id?, abandonment_id?, evidence }` — all checks passed.
- An error code (§10).

### 9.1 Algorithm

Given pledge envelope `P`, optional outcome envelope `O`, optional abandonment envelope `A`, current time `now`, and current chain state `chain`:

1. **Version check.** `P.v == 1` else `E_UNSUPPORTED_VERSION`. Same for `O` and `A`.
2. **Shape check.** Required fields present and typed (§3.6, §4.2, §5.3); else `E_PLEDGE_MALFORMED`, `E_OUTCOME_MALFORMED`, or `E_ABANDONMENT_MALFORMED`. Length limits apply to a pledge's `proposition` and `resolution.query` (§3.1); an outcome's evidence and an abandonment's reason are not refused for their length, for being empty, or for a line break, except a line feed in `evidence.result` (§4.1, §5.1).
3. **Pledge canonical consistency.** Reconstruct canonical message from `P`'s fields. `H(canonical) == P.id`? Else `E_PLEDGE_BAD_ID`.
4. **Pledge signature.** Verify `P.sig.value` per §3.5. Account for the agent path (§7.3) when `via_delegation` is present. Else `E_PLEDGE_BAD_SIG`. A verifier that checks key holders (§11 item 16) then judges that signature under OC Attest KEY-HOLDER.md §8 for the address it verified under, `swearer.address` or `agent_address`, with no evidence. A refusal → `E_PLEDGE_KEY_HOLDER_REFUSED`. Records that could not be read leave the state unchecked (§11 item 15).
5. **Bond.** Run §8 `verifyBond(P, now, chain)`.
6. **Outcome (if present).** Reconstruct canonical, check id, verify signature (if required by mechanism per §4.3). Else `E_OUTCOME_*`. A verifier that checks key holders judges a signed outcome's signature for `resolved_by` with no evidence: an outcome whose signature it refuses fails with `E_OUTCOME_KEY_HOLDER_REFUSED` and is ignored for classification (§11 item 10), and one whose signer's records could not be read leaves the state unchecked.
7. **Abandonment (if present).** Reconstruct canonical, check id, verify signature. Else `E_ABANDONMENT_*`. A verifier that checks key holders judges its signature for `swearer.address` with no evidence, as in step 6: refused, it fails with `E_ABANDONMENT_KEY_HOLDER_REFUSED` and is ignored for classification; unread, the state is unchecked.
8. **Mechanism re-evaluation.** For deterministic mechanisms, verifier MAY recompute the outcome envelope from public state and confirm byte-identity with `O`. Mismatch → `E_OUTCOME_EVIDENCE_MISMATCH`.
9. **State classification.** Run §4.4 transition function. Return the resulting state.

A **minimal verification** skips bond re-resolution (step 5) and mechanism re-evaluation (step 8). This is appropriate for offline previews; verifiers attaching consequential weight to the result MUST run full verification. A minimal verification MAY also skip the key-holder checks of steps 4, 6 and 7, and then MUST NOT report key holders as checked.

### 9.2 What verification guarantees

| Check clean | Guarantee |
|---|---|
| `E_PLEDGE_BAD_ID` | The canonical message reconstructs to the declared id. |
| `E_PLEDGE_BAD_SIG` | The holder of `swearer.address` (or `agent_address` under §7.3) authorized the canonical message. |
| `E_BOND_*` | The bond is the swearer's, or a wallet's linked to the swearer now, and meets `min_sats` and `min_days` at verification time. |
| `E_PLEDGE_KEY_HOLDER_REFUSED` (when checked, §11 item 16) | By the records the verifier read, the key that signed the pledge is not one orangecheck holds. A pledge carries no anchored time, so one signed by a key taken over from orangecheck is accepted whenever it was signed (KEY-HOLDER.md §10). |
| `E_OUTCOME_BAD_SIG` | The named resolver signed the outcome (where required). |
| `E_OUTCOME_EVIDENCE_MISMATCH` | The deterministic mechanism's evidence matches public state. |
| state-machine output | The pledge is in exactly one of the §4.4 states given the inputs. |

## 10. Errors

| Code | Meaning |
|---|---|
| `E_UNSUPPORTED_VERSION` | Envelope `v` is unknown. |
| `E_PLEDGE_MALFORMED` | Pledge envelope shape / field types / required fields invalid. Includes empty nonce, missing `bond`, both `time` and `block` in `resolves_at`, a bech32 address in capitals (§2). |
| `E_PLEDGE_BAD_ID` | Reconstructed canonical message does not hash to declared `id`. |
| `E_PLEDGE_BAD_SIG` | BIP-322 signature did not verify under `sig.pubkey` over hex `id`. |
| `E_PLEDGE_KEY_HOLDER_REFUSED` _(3.1.0)_ | OC Attest KEY-HOLDER.md §8 refuses the pledge's signature for the address it verified under (§9.1 step 4, §11 item 16). |
| `E_RESOLUTION_UNKNOWN` | `resolution.mechanism` not in §3.4 set. |
| `E_RESOLUTION_NONDETERMINISTIC` | The chosen mechanism cannot produce a deterministic boolean from public state (e.g., a `self_proof` attempt, a malformed query string, or `stamp_published`, §3.4.4). A verifier that refuses a pledge for it reports `E_PLEDGE_MALFORMED` and names this code as the cause (vector `v67`). |
| `E_BOND_NOT_FOUND` | The named OrangeCheck attestation cannot be resolved. |
| `E_BOND_ADDRESS_MISMATCH` | The attestation's address does not match `swearer.address`, and is not a wallet linked to it now (§8). |
| `E_BOND_SPENT` | The bonded UTXO was spent at or before the verifier's clock. |
| `E_BOND_INSUFFICIENT_SATS` | Resolved `sats_bonded < pledge.bond.min_sats`. |
| `E_BOND_INSUFFICIENT_DAYS` | Resolved `days_unspent < pledge.bond.min_days`. |
| `E_OUTCOME_MALFORMED` | Outcome envelope shape invalid. Includes a bech32 `resolved_by` in capitals (§2). |
| `E_OUTCOME_BAD_ID` | Outcome canonical-message hash mismatch. |
| `E_OUTCOME_BAD_SIG` | Outcome signature required but did not verify. |
| `E_OUTCOME_EVIDENCE_MISMATCH` | Recomputed deterministic evidence differs from declared evidence. |
| `E_OUTCOME_KEY_HOLDER_REFUSED` _(3.1.0)_ | OC Attest KEY-HOLDER.md §8 refuses a signed outcome's signature for `resolved_by` (§9.1 step 6, §11 item 16). The outcome is ignored for classification, as item 10 ignores one that fails its checks; the pledge's own result carries no code for it. |
| `E_OUTCOME_RESOLVER_UNAUTHORIZED` | An outcome envelope was signed by a party not authorized to resolve this pledge (e.g., a stranger signing a `counterparty_signs` outcome). |
| `E_ABANDONMENT_MALFORMED` | Abandonment envelope shape invalid. |
| `E_ABANDONMENT_BAD_ID` | Abandonment canonical-message hash mismatch. |
| `E_ABANDONMENT_BAD_SIG` | Abandonment signature did not verify under the original swearer. |
| `E_ABANDONMENT_KEY_HOLDER_REFUSED` _(3.1.0)_ | OC Attest KEY-HOLDER.md §8 refuses an abandonment's signature for `swearer.address` (§9.1 step 7, §11 item 16). The abandonment is ignored for classification, and the pledge's own result carries no code for it. |
| `E_DELEGATION_NOT_FOUND` | `via_delegation` references a delegation that cannot be resolved. |
| `E_DELEGATION_SCOPE_VIOLATED` | Pledge violates the delegation's `pledge:create` scope constraints. |
| `E_DELEGATION_EXPIRED` | Delegation `expires_at <= pledge.sworn_at`, or `expires_at <= now` at verification (§7.3). |

## 11. Security-relevant requirements

These restate cryptographic correctness conditions a conforming implementation MUST satisfy. SECURITY.md elaborates with attack scenarios.

1. **Reconstruct the canonical message before trusting the declared `id`.** Implementations MUST compute `H(canonical_message)` from the canonical-message inputs and compare to `envelope.id`. Accepting a declared `id` without reconstruction allows attackers to swap signed content.
2. **Verify `sig.value` before trusting envelope contents.** No exceptions in v3.0.
3. **Re-resolve every bond.** Implementations MUST run §8 `verifyBond` against live chain state. Trusting a stale OrangeCheck snapshot allows bond-draining attacks.
4. **Recompute deterministic outcome evidence on-demand.** A verifier presented with a deterministic outcome envelope SHOULD recompute the witness from public state and confirm byte-identity. Persisting only the envelope (without recomputation) is acceptable for archival; consequential decisions MUST recompute. A deterministic outcome carries no signature, so anyone can publish one: until it is recomputed it is a claim, and a verifier that has not recomputed it MUST NOT present the §4.4 state it produces as final.
5. **Reject envelopes with stale or mismatched `sworn_at`.** Verifiers MAY reject pledges whose `sworn_at` is outside their tolerance window relative to `now()`. Nothing else bounds it: `sworn_at` is the signer's claim, so it orders a ledger but decides no authority (§7.3).
6. **Reject empty nonces.** A pledge with `nonce: ""` MUST fail at envelope construction with `E_PLEDGE_MALFORMED`.
7. **Reject unknown `v` values.** Preserve unknown optional fields when relaying; ignore them when verifying.
8. **Produce byte-identical canonical messages** for identical inputs across implementations. Test-vector conformance (§14) is not optional.
9. **Sign the hex form of every id** (64 ASCII bytes) with BIP-322, not the raw 32 bytes. This applies to pledge, outcome, and abandonment envelopes alike.
10. **Bind every outcome and abandonment to the pledge it names.** Before an outcome or abandonment enters §4.4, the verifier MUST recompute the referenced pledge's id and compare it to `pledge_id`. For an outcome it MUST confirm `evidence.mechanism == pledge.resolution.mechanism` and the resolver named in §4.3; a deterministic outcome MUST satisfy `resolved_at >= resolves_at_normalized` (and `resolved_at >= expires_at` when `outcome == expired_unresolved`). A signed outcome MUST satisfy `resolved_at < expires_at`. For an abandonment it MUST apply §5.3 in full: `sig.pubkey == pledge.swearer.address`, `abandoned_at >= pledge.sworn_at`, and a BIP-322 signature that verifies under that address. An envelope failing any of these is ignored for classification.
11. **Select by verification, not by recency.** Anyone can publish under an envelope's Nostr `d` tag. When several events claim the same pledge, outcome, abandonment, or delegation, a verifier MUST consider each and use one that verifies, never simply the newest. For a pledge, "verifies" means §9.1 steps 1–4 with the §7.3 chain as of `now`: copies of one id can differ in `via_delegation`, `agent_address` and `sig` (§3.2), so a check that skips the delegation does not choose a copy. Every copy that passes is the same pledge, and any one of them will do. If none passes, a history MAY use a copy that passes §7.3 as of its own `sworn_at`, labelled as §7.3 requires. Otherwise the pledge does not verify.
12. **Resolve the delegation of every agent-signed pledge.** A pledge carrying `via_delegation` MUST NOT verify unless the §7.3 chain was resolved as of the time of verification, including the OC Agent revocation check. A revocation feed that could not be queried is not an empty feed; the verifier MUST treat the delegation as unresolved.
13. **Refuse an outcome or abandonment only for what binds it.** Refusing a signed outcome or abandonment leaves the pledge in its earlier state, so a verifier MUST NOT refuse one for a field that grants nothing: the length or emptiness of `evidence.result`, `evidence.witness` or `reason`, a line break in `evidence.witness` or `reason`, or a field the spec does not name (§3.7). It refuses a line break only where one would let another envelope produce the same bytes, which is a line feed in `evidence.result` (§4.1). Limits a signer keeps (§4.1, §5.1) are not limits a reader adds. A verifier MAY flag such a field; it still counts the envelope.
14. **Verify each event before merging relay answers.** A verifier MUST verify each Nostr event under NIP-01 (its `id` is the SHA-256 of its serialized fields, and its `sig` verifies for its `pubkey`) before it merges or deduplicates answers across relays; an event that fails is dropped and never replaces another relay's copy, though the Nostr signature still grants nothing (`NIP_ORANGECHECK_PLEDGE.md` invariant 3).
15. **Decide an absence only at the read floor.** A pledge's state can rest on an event not being there: no abandonment or no outcome keeps it pending or resolvable, or makes it `expired_unresolved` once `expires_at` passes; no counter-claim lets a counterparty's outcome stand (§4.4, §4.5); and a `nostr_event_exists` lookup that finds no matching event settles a deterministic outcome (§3.4.3). A verifier MAY conclude that such an event is absent only when at least the read floor of the relays it asked answered in full, each read paged with `until` until a page came back shorter than the `limit` asked, and none of the relays it asked was cut off. The read floor is the number asked, less the write quorum of 2 (`NIP_ORANGECHECK_PLEDGE.md`, Relay selection), plus one, and never fewer than one: four of five. Otherwise the state is unchecked, never the one the absence would give.
16. **Apply the key-holder rule (optional, 3.1.0).** A verifier MAY judge each signature that verifies under OC Attest [KEY-HOLDER.md](https://github.com/orangecheck/oc-attest-protocol/blob/main/KEY-HOLDER.md) 1.0 §8, the rule for an address whose identity key orangecheck may hold: the pledge's, for `swearer.address` or, on the §7.3 path, for `agent_address` (the delegation's own signature is OC Agent's to judge, its §8.1 step 5a); a signed outcome's, for `resolved_by`; and an abandonment's, for `swearer.address`. No pledge, outcome or abandonment carries an anchored time (§7.3), so each is judged with no evidence. The verifier reads the signer's key-holder records (KEY-HOLDER §9) from the relays it reads the pledge's events from, to the read floor of KEY-HOLDER §7, not item 15's: key records carry a write quorum of their own (KEY-HOLDER §9). A pledge it refuses does not verify (`E_PLEDGE_KEY_HOLDER_REFUSED`). An outcome or abandonment it refuses fails its own check (`E_OUTCOME_KEY_HOLDER_REFUSED`, `E_ABANDONMENT_KEY_HOLDER_REFUSED`) and is ignored for classification, as item 10 ignores one that fails its checks. A signature whose signer's records could not be read, the pledge's, an outcome's or an abandonment's, leaves the state unchecked, as item 15 does, and is never ignored: ignoring an unread abandonment would keep a pledge alive, and ignoring an unread outcome would drop a counterparty's claim. A verifier that skips the step MUST NOT report key holders as checked. From 4.0.0 the step is a MUST.

## 12. Registry for extensions

See [REGISTRY.md](./REGISTRY.md) for the authoritative registry of mechanism strings, dispute-mechanism strings, scope grammar extensions for OC Agent integration, and the formal refusal of `self_proof`.

Brief summary of v3.0 registrations:

| Field | Current values | Reserved for |
|---|---|---|
| `resolution.mechanism` | `chain_state`, `counterparty_signs`, `nostr_event_exists`, `http_get_hash`, `dns_record`, `vote_resolves`; `stamp_published` is in the set and refused (§3.4.4) | Future: extension via PR with working integrator code (REGISTRY §extension) |
| `dispute.mechanism` | `null`, `vote_resolves`, `named_oracle` | Future extensions per REGISTRY |
| `remediation` | `breach_recorded` | Reserved (no slashing in v3.0; see WHY §H7) |
| `swearer.alg` | `bip322` | Future: `bip340-schnorr-direct`, `pq-hybrid` |
| `sig.alg` | `bip322` | Same as `swearer.alg` |

## 13. Versioning policy

`envelope.v` is an integer. It changes only when the envelope's shape or canonical bytes change, and clients MUST reject envelopes whose `v` they do not support. A rule that refuses envelopes the previous text accepted, without changing their shape, is a major spec version and keeps `v`: 2.0.0 keeps `v` at `1`. Minor additions (new optional registry values, new evidence witness shapes for new mechanisms) are handled by unknown-field tolerance (§3.7).

v1.0 is the first stable release of OC Pledge. The repository's initial commit drop was published as v0.1.0-alpha (2026-04) and incremented through implementation conformance + the cross-impl test-vector battery before reaching this stable cut. v2.0.0 (2026-11-21) is a major release: it refuses, or reads differently, some envelopes 1.0.0 accepted, as the CHANGELOG lists. v3.0.0 (2026-11-29) refuses `stamp_published` (§3.4.4) and any time that names no real UTC second (§0). The dispute rules (§4.3–§4.5) changed on 2026-10-29, and the spec is marked Draft again until implementations conform to them.

## 14. Compliance checklist

A client is OC Pledge v3.0 compliant if and only if:

- [ ] Produces canonical messages byte-for-byte per §3.1, §4.1, §5.1 for identical inputs
- [ ] Computes `pledge_id`, `outcome_id`, `abandonment_id` as `H(canonical_message)` and serializes as 64 lowercase hex chars
- [ ] Produces envelopes with all required fields per §3.3, §4.2, §5.2
- [ ] Signs the hex form of every id via BIP-322
- [ ] Canonicalizes envelopes per §6 (RFC 8785)
- [ ] Refuses pledges with `resolution.mechanism` outside §3.4 with `E_RESOLUTION_UNKNOWN`
- [ ] Refuses pledges with empty nonce with `E_PLEDGE_MALFORMED`
- [ ] Refuses a pledge or outcome naming `stamp_published` (§3.4.4)
- [ ] Refuses a time that names no real UTC second (§0)
- [ ] Refuses a bech32 address in capitals in `swearer.address`, `counterparty`, `agent_address` or `resolved_by` (§2)
- [ ] Re-resolves bonds against live chain state per §8 before trusting any pledge for consequential decisions
- [ ] Implements the §4.4 state-machine transition as a pure function
- [ ] Recomputes deterministic outcome evidence on-demand for §3.4.1, §3.4.3, §3.4.5, §3.4.6 mechanisms
- [ ] Verifies signature on `counterparty_signs` outcome envelopes against the named counterparty
- [ ] Treats abandonment envelopes as `broken` in the public ledger, full stop (no honorable exit)
- [ ] Never refuses an outcome or abandonment for a field that grants nothing (§11.13)
- [ ] Resolves agent-delegated pledges (§7.3) under OC Agent v1 verification rules
- [ ] When it checks key holders, refuses a pledge, and ignores an outcome or abandonment, whose signature OC Attest KEY-HOLDER.md §8 refuses, and leaves the state unchecked when a signer's records could not be read (§11 item 16)
- [ ] Produces error codes per §10
- [ ] Rejects unknown `v` values; preserves unknown fields on relay
- [ ] Passes every committed test vector in [`test-vectors/`](./test-vectors/)

## 15. Future work (non-normative)

v3.0 explicitly does NOT solve:

- **Aggregated reputation scores.** Public-ledger queries (`pledges_sworn`, `outcomes_for`, `bond_in_flight`) ship as raw metrics; no canonical scoring function. Platforms compose their own policies. See WHY §H6.
- **Slashing-based remediation.** No HTLC, no covenant, no escrow. Bond enforcement is by public exposure only. See WHY §H7.
- **Cross-chain or L2 anchors.** Bitcoin mainnet only.
- **Pledge chains** (one pledge whose outcome is the predicate of another). Composable in principle; deferred from v1.0 to keep the state machine flat. See WHY §H10.
- **Revocation.** A sworn pledge cannot be unsworn. Abandonment (§5) is the only graceful-exit primitive. See WHY §H8.
- **Receipt-freeness for vote_resolves disputes.** Inherits OC Vote v1's posture; secret-ballot dispute resolution is feasible but deferred.
- **Extension mechanisms outside the §3.4 registry.** REGISTRY.md governs new mechanism strings; v3.0 explicitly refuses `self_proof` and any free-text "trust me" proofs.
- **Post-quantum authenticity.** secp256k1 and SHA-256 both have finite lifetimes against sufficiently large quantum computers.

## 16. IANA / external identifiers

- Nostr event kind: **30078** (NIP-78 "application-specific data" — addressable, parameter-replaceable). Reused from the OrangeCheck family transport. The three `d`-tag namespaces claimed by this spec are documented in [NIP_ORANGECHECK_PLEDGE.md](./NIP_ORANGECHECK_PLEDGE.md):
  - `oc-pledge:<pledge_id>`
  - `oc-pledge-outcome:<pledge_id>`
  - `oc-pledge-abandonment:<pledge_id>`
- File extensions: `.pledge`, `.pledge-outcome`, `.pledge-abandonment`
- MIME types:
  - `application/vnd.oc-pledge+json`
  - `application/vnd.oc-pledge-outcome+json`
  - `application/vnd.oc-pledge-abandonment+json`

(All MIME types are self-allocated and not IANA-registered as of this writing.)

## 17. Acknowledgements

OC Pledge stands on:

- **OrangeCheck** for the `sats_bonded × days_unspent` stake oracle that gives bonds their teeth without requiring custody.
- **OC Stamp** for the canonical-message + BIP-322 + Nostr envelope discipline that this spec inherits, on kind 30078 (§16) where OC Stamp uses 30083.
- **OC Vote** for the offline-tallyable poll primitive used as the dispute mechanism.
- **OC Agent** for the delegation primitive that enables agent-signed pledges.
- **OC Lock** for the confidential-coordination pattern that bilateral counterparties may use before swearing publicly.
- **Bram Kanstein** for the "Bitcoin as sovereignty substrate" framing that grounds this entire family.

The six verbs of sovereign sociality — *am, whisper, decide, declare, delegate, swear* — are now complete.

---

End of specification.
