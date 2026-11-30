# domain/creek_vault — the vault seam

`backend/src/domain/creek_vault.py` (1,781 lines). The vocabulary, value
types, error hierarchy and client protocols adepthood uses to talk to an
optional, per-user Creek Vault over Creek's `/v1` HTTP contract. The module
holds those "and *nothing else*: no FastAPI, no SQLModel/DB, no `httpx`"
(`creek_vault.py:3-9`). The transport sits behind the injected
`CreekVaultClient` protocol, so the concrete adapter
(`services.creek_vault_client`) "can be swapped, faked, or absent entirely"
(`creek_vault.py:5-9`).

The only imports beyond the standard library are three sibling domain
modules that supply value types used in signatures here:
`domain.vault_export.VaultExportPage`,
`domain.vault_pipeline_status.VaultPipelineStatus`, and
`domain.vault_related.VaultRelatedThread` / `VaultReplyVoice`
(`creek_vault.py:48-50`).

## Custody: who can read a vault

This module does not decide custody; it is the same seam for every vault.
Custody is fixed by ADRs:

- **Self-hosted vault.** A vault the writer connects and runs themselves is
  their own; adepthood reaches it as a remote `/v1` consumer. The module
  distinguishes it only where inference differs: a "self-connected vault"
  advertises no `request_key_providers` (`creek_vault.py:766-769`), and its
  model calls may run on "an operator's cloud key on a self-hosted vault"
  (`creek_vault.py:399-400`).
- **Managed vault.** A managed vault is provisioned on demand on ordinary Fly
  Machines, and its custody is **provider-managed and operator-readable**.
  [Adepthood ADR 0007](https://github.com/Geoffe-Ga/adepthood/blob/main/docs/adr/0007-demand-provisioned-confidential-vaults.md)
  Decision 4 (`docs/adr/0007-demand-provisioned-confidential-vaults.md:102-117`
  in adepthood) states it:

```text
Fly and privileged Adepthood or Creek operators can access the stored bytes and
the service can restart unattended using provider/operator-held material.
```

[Adepthood ADR 0009](https://github.com/Geoffe-Ga/adepthood/blob/main/docs/adr/0009-privacy-custody-and-inference-architecture.md)
records the same fact as a ratified premise: "Ordinary-Fly vaults are
operator-readable by ratified decision" (`docs/adr/0009-privacy-custody-and-inference-architecture.md:120-123`
in adepthood). The upstream counterpart is
[Creek-Vault ADR-0014](https://github.com/Geoffe-Ga/Creek-Vault/blob/main/creek-tools/docs/architecture/ADR/0014-provider-managed-custody-for-ordinary-fly.md)
(provider-managed custody for ordinary Fly). The app's activation screen
says the same to the writer before they consent
(`frontend/src/features/Settings/PrivateVaultActivationScreen.tsx:60-66` in
adepthood). Recording the 2026-11-30 owner decisions on access safeguards is
tracked in [adepthood#3877](https://github.com/Geoffe-Ga/adepthood/issues/3877).

What this module *does* guarantee, for every vault, is that intimate content
cannot be put on the wire at all (see [Tiers](#tiers-and-the-wire-ceiling)).

**Stale wording in the source.** The module docstring's opening sentence
(`creek_vault.py:3-4`) and the `HandshakeResult` docstring
(`creek_vault.py:755-757`) still use the hosting vocabulary of the
superseded ADR 0002 design. That wording does not describe the managed
vault; ADR 0007 Decision 4 governs. Likewise, the `CreekVaultRateLimitedError`
docstring says `CONTRACT_VERSION` "is at `0.21`" (`creek_vault.py:427-428`),
while the constant is `0.22.0` (`creek_vault.py:117`).

## Load-bearing invariants

The governing principle is **graceful degradation**: "no feature adepthood
ships today depends on a vault being present" (`creek_vault.py:11-14`).
Three invariants are encoded in the types (`backend/src/domain/creek_vault.py:16-30`):

```text
* **Fail closed on tier.** :func:`tier_ceiling_for` raises rather than defaulting
  to :attr:`VaultTierCeiling.OPEN` for an unknown classification. Silently
  widening a tier would let sensitive content leave under a looser ceiling than
  the writer chose -- the opposite of "you choose your depth."
* **Intimate is unspellable on the wire.** :class:`VaultTierCeiling` is
  adepthood's vocabulary and carries ``INTIMATE``; :class:`WireTierCeiling` is
  the narrower one Creek's ``/v1`` publishes and cannot name it at all. Every
  request header is typed on the latter, and :func:`wire_ceiling_for` is the
  only door between them -- so intimate content leaving under a ceiling nobody
  can express is a type error rather than a review someone has to remember.
* **Privacy over debuggability.** The error hierarchy exists so the service layer
  can normalize any transport failure to :class:`CreekVaultUnavailableError`
  *without* echoing the entry body or an API key into the message.
```

The module points at `docs/creek-vault-mcp-contract.md` in the adepthood repo
for adepthood's own tier and ontology mapping, and at Creek's published
contract for the wire shapes (`creek_vault.py:32-34`).

## Contract version

```python
CONTRACT_VERSION = "0.22.0"
```

(`creek_vault.py:117`.) A major-version mismatch at handshake "degrades to
unavailable" (`creek_vault.py:52-54`). The comment block at
`creek_vault.py:56-116` records the pinning rules:

- The pin follows the **deployed** vault, not Creek's `main`: Creek refuses any
  minor its `supported_contract_minors` does not name, and declaring one the
  deployed image does not serve "fails *every* handshake with
  `incompatible_version`" (Creek-Vault#1888). It moved to 0.22 with the managed
  vault's re-image to Creek `main` at `c72f4362` (`creek_vault.py:59-66`).
- What 0.19-0.22 add and how each is consumed: `rate_limited` on reflections
  (0.19) and letters (0.21); `inference_source` (0.19), consumed on
  reflections and letters; `inference_pool` (0.19), parsed and ignored;
  `keyless_inference` (0.20), consumed by `services.vault_byok`;
  `agent-activity` (0.22), consumed by the Settings "Recent activity" list
  (`creek_vault.py:67-88`).
- Later optional minors are **declared per call, never by moving the pin**
  (`creek_vault.py:89-116`):

| Minor | Declared on | Gate |
| --- | --- | --- |
| 0.25 | `reading-recommendations` (`_READING_CALL`) | — |
| 0.26 | job status poll (`failure_code` `request_key_rejected`) | vault lists 0.26 (`JOB_FAILURE_CODE_SINCE_MINOR`) |
| 0.27 | owner export `GET /v1/export` | vault advertises `export` and lists 0.27 (`VAULT_EXPORT_SINCE_MINOR`) |
| 0.28 | reflection and letter calls (`424 request_key_rejected`) | vault lists 0.28 |
| 0.29 | job status poll (adds `busy`) | vault lists 0.29 |
| 0.34 | pipeline status `GET /v1/pipeline/status` | vault lists 0.34 (`PIPELINE_STATUS_SINCE_MINOR`) |
| 0.36 | reflection and letter calls (owner voice, related pages) | vault lists 0.36 |
| 0.37 | pipeline status (adds `totals`) | vault lists 0.37 (`PIPELINE_TOTALS_SINCE_MINOR`) |

Of those gate constants only `JOB_FAILURE_CODE_SINCE_MINOR = "0.26"` is
defined in this module (`creek_vault.py:1335`); the others are named in the
comment and live elsewhere.

## Capabilities

`CreekCapability(enum.StrEnum)` (`creek_vault.py:120-171`). "Adepthood must
never assume a capability exists without first seeing it" in the vault's
capability document (`creek_vault.py:123-125`).

| Member | Wire value | Notes (from the docstring) |
| --- | --- | --- |
| `HANDSHAKE` | `creek.handshake` | — |
| `JOURNAL` | `creek.journal` | — |
| `JOURNAL_WITHDRAW` | `creek.journal_withdraw` | — |
| `UPLOAD` | `creek.upload` | Gated separately from journal ingest (`:1564-1568`) |
| `SAVE` | `creek.save` | — |
| `CLASSIFY` | `creek.classify` | Adepthood's per-entry concept; the HTTP adapter "still refuses" it (`:138-143`) |
| `REFLECT` | `creek.reflect` | — |
| `WHEEL` | `creek.wheel` | — |
| `DRIVE_CONNECTOR` | `creek.drive_connector` | Named only: "neither has a route, a client method, or a caller" (`:130-136`) |
| `PIPELINE` | `creek.pipeline` | Whole-vault pass; deliberately not folded into `CLASSIFY` (`:138-143`) |
| `VOICE_DRAFTS` | `creek.voice_drafts` | Contract 0.15; named and called (`:143-145`) |
| `LETTERS` | `creek.letters` | Contract 0.17; the vault writes a margin note's letter (`:146-149`) |
| `AGENT_ACTIVITY` | `creek.agent_activity` | Contract 0.22; content-free list of agent calls (`:149-152`) |
| `READING_RECOMMENDATIONS` | `creek.reading_recommendations` | Not described in the docstring |
| `EXPORT` | `creek.export` | Contract 0.27; the owner's paged export (`:152-154`) |

Members table: `creek_vault.py:157-171`.

## Tiers and the wire ceiling

| Type | Members | Source |
| --- | --- | --- |
| `VaultTierCeiling` | `OPEN = "open"`, `PERSONAL = "personal"`, `INTIMATE = "intimate"` | `creek_vault.py:174-185`; `OPEN` is "Creek's word for what adepthood calls `PUBLIC`" (`:179-180`) |
| `WireTierCeiling` | `OPEN = "open"`, `PERSONAL = "personal"` | `creek_vault.py:188-207`; values are what Creek reads from `X-Creek-Tier-Ceiling` (`:202-203`) |

Creek "caps every *network* consumer below intimate -- the boundary is the
network, not the tier" (`creek_vault.py:191-193`).

`TIER_CEILING_BY_CLASSIFICATION` maps raw `JournalClassification` strings
`"public"`, `"personal"`, `"intimate"` onto `OPEN`, `PERSONAL`, `INTIMATE`.
It is keyed by strings so the module stays DB-free, with a drift-guard test
asserting the key sets match (`creek_vault.py:210-219`).

`tier_ceiling_for` fails closed (`creek_vault.py:222-234`):

```python
    try:
        return TIER_CEILING_BY_CLASSIFICATION[classification]
    except KeyError:
        raise ValueError(f"unknown journal classification: {classification!r}") from None
```

`wire_ceiling_for` is "the single door" between the two vocabularies and "the
last of the guards keeping intimate content off the network"; the write path
holds the first two before any client is touched (`creek_vault.py:629-640`).
Its table is "*deliberately partial*": `INTIMATE` is absent rather than
folded onto `PERSONAL` (`creek_vault.py:611-620`):

```python
    try:
        return _WIRE_CEILING_BY_TIER[ceiling]
    except KeyError:
        raise CreekCeilingUnrepresentableError(_UNREPRESENTABLE_CEILING_MESSAGE) from None
```

(`creek_vault.py:647-650`; the message is the static
`"creek vault cannot express this tier ceiling on the wire"`, `:626`.)

## Vault owner binding

`resolve_vault_owner(raw)` reads the single adepthood user a
deployment-configured vault belongs to. "The contract carries no tenant of
any kind", so the deployment must name the person, and `None` means the vault
"is nobody's" and the deployment "degrades to its local pipeline"
(`creek_vault.py:256-270`). It accepts only ASCII digits
(`_ASCII_USER_ID = re.compile(r"\A[0-9]+\Z")`, `:253`) and ids at or above
`_LOWEST_USER_ID = 1` (`:240`), so `0`, negatives, `1_0`, `+7` and non-ASCII
digits all resolve to `None`; surrounding whitespace is forgiven
(`creek_vault.py:272-297`):

```python
    if raw is None:
        return None
    candidate = raw.strip()
    if not _ASCII_USER_ID.match(candidate):
        return None
    owner = int(candidate)
    if owner < _LOWEST_USER_ID:
        return None
    return owner
```

## Error vocabulary

`VaultErrorCode(enum.StrEnum)` — "Nine of the eleven codes Creek publishes",
the only strings the adapter may parse out of a vault response; anything else
"is dropped on the floor" (`creek_vault.py:300-310`). `unauthenticated` and
`internal_error` are omitted on purpose because each already classifies from
its status class (`creek_vault.py:312-316`). Member order is pinned by a test
(`creek_vault.py:331-332`).

| Member | Wire value |
| --- | --- |
| `INVALID_REQUEST` | `invalid_request` |
| `UNSUPPORTED_CAPABILITY` | `unsupported_capability` |
| `INCOMPATIBLE_VERSION` | `incompatible_version` |
| `TEMPORARILY_UNAVAILABLE` | `temporarily_unavailable` |
| `PRIVACY_REFUSED` | `privacy_refused` |
| `NOT_FOUND` | `not_found` |
| `UNAVAILABLE` | `unavailable` |
| `RATE_LIMITED` | `rate_limited` (0.19) |
| `UNSUPPORTED_SOURCE` | `unsupported_source` (0.8, `415` on `POST /v1/uploads`, #3771) |

Members: `creek_vault.py:335-343`.

## Errors

Every message in the hierarchy is static and never interpolates the entry
body, a key, or vault-supplied text.

| Type | Base | Meaning | Source |
| --- | --- | --- | --- |
| `CreekVaultError` | `RuntimeError` | One vault-agnostic catch type; "an unrelated internal bug propagates unchanged" | `creek_vault.py:350-356` |
| `CreekVaultUnavailableError` | `CreekVaultError` | Transport failure; carries `code` (the vault's own `unavailable` / `temporarily_unavailable`) and `retry_after_seconds` (delta-seconds from `Retry-After` only, #3770), both default `None` | `creek_vault.py:359-391` |
| `CreekVaultRateLimitedError` | `CreekVaultUnavailableError` | A wait, not an outage. "Raised for any `429` on any `/v1` call"; the model-call cap is "one budget across both model-backed routes" (reflections and letters). Never a contract error | `creek_vault.py:394-451` |
| `VaultSendSuspendedError` | `CreekVaultUnavailableError` | Operator switch `PRIVACY_SUSPEND_VAULT_SEND` refuses content-bearing requests before anything is sent (#3075); withdrawals and deletions are not refused. Message: `"creek vault content sends are suspended by the operator"` | `creek_vault.py:347`, `:471-492` |
| `CreekVaultContractError` | `CreekVaultError` | A reachable vault refused *our* end (payload, pinned version, claimed capability); carries `code` | `creek_vault.py:495-517` |
| `CreekCeilingUnrepresentableError` | `CreekVaultContractError` | Raised by `wire_ceiling_for` before anything is sent: "the body of an intimate entry may not leave this process to be refused elsewhere" | `creek_vault.py:520-535` |
| `CreekVaultPayloadError` | `CreekVaultError` | A successful answer that cannot be read as the published shape, kept apart so a schema failure is "*observable* apart from vault absence" | `creek_vault.py:538-558` |
| `CreekVaultAuthError` | `CreekVaultError` | Rejected credential: a configuration problem "a restart or a retry will not cure" | `creek_vault.py:561-570` |
| `CreekVaultCareEscalationError` | `Exception` | The vault answered a reflection with its care handoff. **Deliberately outside** `CreekVaultError` so a caller degrading to the cloud cannot override the care guard; content-free, nothing stored on the instance | `creek_vault.py:573-596` |
| `CreekCapabilityUnsupportedError` | `CreekVaultError` | Capability not advertised, or no vault configured; "degradation is per-capability, not all-or-nothing" | `creek_vault.py:599-608` |

The pipeline is the one caller that treats `VaultSendSuspendedError` ahead of
its transient parent: a stage ends without retry, recorded FAILED when no
attempt could have reached the vault and AMBIGUOUS when an earlier unanswered
attempt may have (`creek_vault.py:479-487`).

`signals_rate_limit(status_code, code)` decides the rate-limit case,
code-first (`creek_vault.py:456-468`):

```python
    return code is VaultErrorCode.RATE_LIMITED or status_code == RATE_LIMITED_STATUS
```

where `RATE_LIMITED_STATUS = HTTPStatus.TOO_MANY_REQUESTS` (`:456`).

## Writer keys and inference receipts

- `VaultKeyProvider` — `ANTHROPIC = "anthropic"`, `OPENAI = "openai"`: vendors
  whose writer-supplied key "a managed vault will spend" (Creek contract 0.18,
  Creek-Vault ADR-0015); unknown vendors are dropped at the parse boundary
  (`creek_vault.py:653-664`).
- `INFERENCE_SOURCE_PATTERN` — Creek's published `inference_source`
  vocabulary (0.19): `local`, `pool:creek`, `pool:attested:<name>`,
  `request_key:<vendor>`, matched whole (`creek_vault.py:667-673`).
- `spent_request_key(inference_source)` returns the `VaultKeyProvider` only
  for a `request_key:<known vendor>` receipt, else `None`. "A key's prefix and
  a handshake's advertisement are *not* this evidence" (#3483,
  `creek_vault.py:679-693`).
- `VaultProviderKey(provider, _secret)` — a writer's key "held for one request
  on its way to their vault" (ADR 0009's 2026-10-16 amendment, #3437).
  `repr`/`str` show `REDACTED_KEY = "<redacted>"`, `__reduce__` raises
  `TypeError` so it cannot be pickled, and only `reveal()` returns the value
  (`creek_vault.py:696-738`).

## Handshake

`HandshakeResult` (frozen, `creek_vault.py:749-810`):

| Field | Type | Default | Meaning |
| --- | --- | --- | --- |
| `available` | `bool` | required | Whether the vault is usable at all |
| `contract_version` | `str \| None` | required | Negotiated contract version |
| `ontology_version` | `str \| None` | required | Negotiated ontology version |
| `capabilities` | `frozenset[CreekCapability]` | required | Already narrowed to known members |
| `attestation` | `Mapping[str, object] \| None` | required | Carried as received; this module does not interpret it |
| `request_key_providers` | `frozenset[VaultKeyProvider]` | `frozenset()` | Vendors whose writer key the vault will use for OPEN/PERSONAL work (0.18) |
| `keyless_inference` | `bool \| None` | `None` | `False` is "a managed vault with no shared pool" (0.20, #3501) |
| `agent_mcp` | `AgentMcpDiscovery \| None` | `None` | Optional discovery extension (0.24): `resource`, `authorization_server` (`:741-746`) |
| `supported_contract_minors` | `frozenset[str]` | `frozenset()` | Every `major.minor` the vault will answer |

Methods: `serves_minor(minor)`, `accepts_key(provider)` and
`refuses_keyless_inference()` each require `available`
(`creek_vault.py:784-794`). `unavailable()` is the single canonical "no usable
vault" value that "every degradation path (absent config, transport error,
malformed payload, version mismatch) collapses to" (`creek_vault.py:796-810`).

## Value types

All are frozen dataclasses unless noted. Fields marked `repr=False` are kept
out of `repr()` so a log line or traceback cannot print them.

| Type | Fields | Notes | Source |
| --- | --- | --- | --- |
| `VaultIngestRequest` | `entry_id: int`, `body: str`, `tier`, `tier_ceiling`, `created_at` | Idempotent by `entry_id`; for a journal entry tier equals ceiling, so Creek "refuses any widening (it never downgrades)" | `creek_vault.py:813-831` |
| `VaultIngestAction` (enum) | `CREATED`, `UPDATED`, `UNCHANGED` | What the vault did with an upsert | `creek_vault.py:834-847` |
| `VaultIngestResult` | `stored`, `vault_ref`, `action = None` | `stored=False` on the local-fallback path, "a no-op rather than an error" | `creek_vault.py:850-867` |
| `VaultJournalWithdrawResult` | `withdrawn: bool` | No id or prose in the answer; `False` means unverified, and callers keep their retry marker | `creek_vault.py:870-882` |
| `VaultUploadStatus` (enum) | `ACCEPTED`, `VAULT_UNAVAILABLE`, `CAPABILITY_UNSUPPORTED`, `DEGRADED`, `VAULT_BUSY`, `UNSUPPORTED_SOURCE`, `VAULT_UNRESPONSIVE` | Terminal outcome of an upload; `VAULT_BUSY` (#3770) and `VAULT_UNRESPONSIVE` (#3852) are waits | `creek_vault.py:885-934` |
| `VaultUploadRequest` | `external_id`, `filename`, `content_base64` (`repr=False`), `tier`, `tier_ceiling`, `created_at` | Adepthood "never parses the document itself and never names a source type" | `creek_vault.py:937-966` |
| `VaultUploadResult` | `stored`, `vault_ref`, `action = None`, `tags = ()` | Tags come from the vault's own pipeline and are never re-derived | `creek_vault.py:969-987` |
| `VaultVoiceDraftRequest` | `external_id`, `content` (`repr=False`), `tier`, `tier_ceiling` | AI-authored; Creek fixes attribution to `ai-as-user` with zero owner voice weight | `creek_vault.py:990-1009` |
| `VaultVoiceDraftResult` | `stored`, `vault_ref`, `action = None` | Idempotent upsert outcome | `creek_vault.py:1012-1018` |
| `VaultVoiceDraftDeleteResult` | `deleted: bool` | Retraction outcome | `creek_vault.py:1021-1025` |
| `VaultLetterRequest` | `external_id`, `content`, `note`, `anchor_text` (all three `repr=False`), `kind`, `tier` | `POST /v1/letters/{external_id}` (0.17); "an intimate entry has no wire spelling and so cannot ask at all" | `creek_vault.py:1028-1052` |
| `VaultLetter` | `letter` (`repr=False`), `vault_ref`, `action`, `inference_source = None`, `voice = None`, `related_praxis = ()`, `related_eddies = ()`, `related_threads = ()` | Built only from a response whose identity, tier and attribution verified | `creek_vault.py:1055-1076` |
| `VaultClassification` | `tags: tuple[str, ...]` | Frequency/Wavelength-phase tags | `creek_vault.py:1079-1083` |
| `VaultReflectionStatus` (enum) | `OK`, `EMPTY` | `escalate` is deliberately not a member | `creek_vault.py:1086-1099` |
| `VaultReflectionNote` | `kind`, `quote`, `note` | `kind` already projected onto adepthood's marginalia kinds; `quote` verbatim | `creek_vault.py:1102-1115` |
| `VaultPraxisKind` (enum) | `COMMITMENT`, `FRAMEWORK`, `HABIT`, `INSIGHT`, `PRACTICE` | Creek's spelling | `creek_vault.py:1118-1133` |
| `VaultPraxisStatus` (enum) | `ACTIVE`, `INTEGRATED`, `PROPOSED`, `RELEASED` | Closed lifecycle set | `creek_vault.py:1136-1148` |
| `VaultRelatedPraxis` | `title`, `praxis_type`, `status`, `excerpt` | The writer's own page; `excerpt` is the page as written | `creek_vault.py:1151-1168` |
| `VaultRelatedEddy` | `title`, `description`, `fragment_count`, `formed` | `description` may be `""`; `formed` is `YYYY-MM-DD` | `creek_vault.py:1171-1185` |
| `VaultReflection` | `status`, `notes`, `essay`, `essay_grounded`, `routed_tier`, `related_praxis = ()`, `related_eddies = ()`, `related_threads = ()`, `inference_source = None` | `essay` is model prose that "must never be rendered, anchored, logged, or interpolated"; a grounded-essay claim is rejected whole at contract 0.2 | `creek_vault.py:1188-1230` |
| `VaultWheelAspect` | `stage_number`, `aspect`, `fullness` | Domain mirror of the transport row | `creek_vault.py:1233-1244` |
| `VaultWheelBalance` | `aspects: tuple[VaultWheelAspect, ...]` | Return type of `wheel()` | `creek_vault.py:1466-1476` |

## Pipeline types

| Type | Members / fields | Notes | Source |
| --- | --- | --- | --- |
| `VaultClassificationMethod` (enum) | `RULES`, `LLM` | Adepthood requests the semantic `LLM` pass; Creek's router keeps intimate material local | `creek_vault.py:1247-1262` |
| `VaultLinkStage` (enum) | `TEMPORAL`, `EDDIES`, `THREADS`, `EMBEDDINGS` | Wire values for the required `LinkRequest.method` | `creek_vault.py:1265-1289` |
| `VaultPipelineStage` (enum) | `CLASSIFY`, `TEMPORAL`, `EMBEDDINGS`, `EDDIES`, `THREADS` | Adepthood's persisted vocabulary; rewording needs a migration | `creek_vault.py:1292-1320` |
| `VaultPipelineJobState` (enum) | `QUEUED`, `RUNNING`, `FAILED` | Durable job state before counts land | `creek_vault.py:1323-1328` |
| `VaultJobFailureCode` (enum) | `REQUEST_KEY_REJECTED`, `BUSY` | Persisted on `VaultPipelineRun.failure_code` (CHECK constraint); `BUSY` since 0.29 | `creek_vault.py:1338-1357` |
| `VaultPipelineJob` | `job_id: UUID`, `stage`, `state`, `failure_code = None` | `stage` is adepthood-owned correlation metadata | `creek_vault.py:1360-1377` |
| `VaultClassificationPass` | `total`, `classified`, `preserved_manual`, `preserved_llm`, `privacy_tiers_assigned`, `retiered`, `praxis_marked`, `tags_extracted`, `complete`, `method = LLM` | "**Nothing here names a fragment**"; `complete=False` means call again | `creek_vault.py:1380-1426` |
| `VaultLinkPass` | `stage`, `fragment_count`, `link_count`, `largest_cluster_fragments`, `clusters_split`, `oversized_discarded` | Counts only; `oversized_discarded` "**is data loss**" and is recorded | `creek_vault.py:1429-1463` |

## Agent activity

- `AGENT_ACTIVITY_MAX_LIMIT = 200` — Creek clamps larger limits to it
  (`creek_vault.py:1479-1482`).
- `VaultAgentActivityOutcome` — `ADMITTED` ("dispatched to the tool" and
  nothing more) and `REFUSED` (refused before any tool ran)
  (`creek_vault.py:1485-1497`).
- `VaultAgentActivityRow` — `consumer`, `tool`, `at` (timezone-aware UTC),
  `outcome`; a row stamped before Creek-Vault#1976 carries the agent's `sub`,
  "which names the *person*" (`creek_vault.py:1500-1515`).
- `VaultAgentActivity` — `rows`; Creek's `skipped` count and echoed
  `tier_ceiling` are validated and dropped (`creek_vault.py:1518-1528`).

## Client protocols

Parameters are positional-only so implementations may name them freely
(`creek_vault.py:1531-1539`). Both the HTTP adapter and the local-fallback
no-op implement `CreekVaultClient`.

| Protocol | Method | Returns | Behaviour | Source |
| --- | --- | --- | --- | --- |
| `CreekVaultClient` | `handshake()` | `HandshakeResult` | Never raises; absent, unreachable or incompatible vaults yield `unavailable()` | `creek_vault.py:1541-1547` |
| | `is_available()` | `bool` | Whether the latest handshake found a usable vault | `:1549-1550` |
| | `supports(capability)` | `bool` | Whether the latest handshake advertised it | `:1552-1553` |
| | `ingest(request)` | `VaultIngestResult` | Durable storage of writing | `:1555-1556` |
| | `withdraw_journal_entry(entry_id)` | `VaultJournalWithdrawResult` | Retracts without sending content | `:1558-1559` |
| | `upload(request)` | `VaultUploadResult` | Gated on `UPLOAD`; unsupported raises before any bytes reach the wire | `:1561-1576` |
| | `classify(body, tier_ceiling)` | `VaultClassification` | Per-entry tags | `:1578-1579` |
| | `classify_corpus()` | `VaultClassificationPass \| VaultPipelineJob` | Whole-vault pass; no id list, since that "would be an enumeration primitive"; requires `PIPELINE` | `:1581-1600` |
| | `link_corpus(stage)` | `VaultLinkPass \| VaultPipelineJob` | One linker stage per call; caller runs classification first | `:1602-1616` |
| | `reflect(body, tier_ceiling)` | `VaultReflection` | Higher Self reflection; care escalation raises `CreekVaultCareEscalationError` | `:1618-1639` |
| | `wheel()` | `VaultWheelBalance` | Optional read; a caller that cannot obtain it "falls back to computing the balance locally" | `:1641-1654` |
| `CreekVaultAgentActivityClient` | `agent_activity(limit)` | `VaultAgentActivity` | Refuses an answer carrying a fifth field | `:1657-1675` |
| `CreekVaultExportClient` | `export_page(cursor)` | `VaultExportPage` | "Every tier is returned, intimate included: this is the owner's own content coming back to the owner" (0.27, #3579) | `:1678-1697` |
| `CreekVaultPipelineStatusClient` | `pipeline_status(limit)` | `VaultPipelineStatus` | Read-only; needs 0.34, adds `totals` at 0.37 | `:1700-1718` |
| `CreekVaultVoiceDraftClient` | `upsert_voice_draft(request)` | `VaultVoiceDraftResult` | Create or update at its external id | `:1721-1730` |
| | `delete_voice_draft(external_id, tier_ceiling)` | `VaultVoiceDraftDeleteResult` | Retracts without sending content | `:1732-1735` |
| `CreekVaultLetterClient` (extends Voice Draft client) | `write_letter(request)` | `VaultLetter` | Fails as `reflect` does, care escalation included | `:1738-1756` |
| `CreekVaultPipelineClient` (extends Letter, AgentActivity, Export, PipelineStatus) | `pipeline_job(job)` | `VaultClassificationPass \| VaultLinkPass \| VaultPipelineJob` | Polls a durable job; the type the per-request dependency resolves | `:1759-1781` |

Where a method's docstring states its failure modes (`upload`,
`classify_corpus`, `link_corpus`, `reflect`, `wheel`, `agent_activity`,
`export_page`, `pipeline_status`, `write_letter`), they normalize into the
hierarchy above: unreadable answer as `CreekVaultPayloadError`, refusal as
`CreekVaultContractError`, absent vault as `CreekVaultUnavailableError`, and
an unadvertised capability as `CreekCapabilityUnsupportedError` (for example
`creek_vault.py:1644-1653`). The protocol docstrings for `ingest`,
`withdraw_journal_entry`, `classify`, the Voice Draft methods and
`pipeline_job` state none, except that `upload` "Fails exactly as ingest
does" (`creek_vault.py:1570`).

## Persistence linkage

A successful ingest writes `JournalEntry.vault_ref` and `vault_tags`
(`backend/src/models/journal_entry.py:247-262`); `vault_tags` "is encrypted
at rest like the writing (#3263)" (`journal_entry.py:254-256`). Corpus-theme
invitations consume `wheel()` readings ([domain/invitations](invitations.md));
the local computation is [domain/wheel](wheel.md). See also
[ADR 0012 — local-first privacy tiers](../../../decisions/0012-local-first-privacy-tiers.md).

---

*Grounded in adepthood@10ff938, 2026-11-30.*
