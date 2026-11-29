# Chapter 7: September 2026 evidence and architecture update

Prepared 14 September 2026, Australia/Sydney, for the [local Chapter 7 draft](../drafts/chapter-7-architecture-and-meaning-listening-draft.md). **Draft evidence only. No manuscript, audio or deployment changes.**

The live checks took place shortly after midnight AEST, so their UTC timestamps fall on 13 September. The [aggregate JSON snapshot](snapshot-2026-09-14.json) preserves the observations, collection times and source hashes. It contains no message contents, participant identities, credentials or private transcripts.

## What the new quantities measure

### Correspondence: source communications

Read at **2026-09-13 14:19:37 UTC**, using the existing read-only reader role and `curated.v_messages`, in a repeatable-read transaction. The view filters deleted or otherwise non-exposable material. These are **visible source-message counts**, not the size of the unrestricted raw database.

| Channel | Visible source messages | Distinct chats or threads | Latest source timestamp, UTC |
|---|---:|---:|---|
| WhatsApp | 93,891 | 158 | 13 Sep 2026, 14:19:32 |
| Gmail | 53,357 | 37,401 | 11 Sep 2026, 12:04:37 |
| Discord | 56,671 | 398 | 14 Jul 2026, 16:31:50 |
| SMS | 30,874 | 1,522 | 4 Jul 2026, 01:00:56 |
| **Total visible messages** | **234,793** | | |

The query returned equal row counts and distinct message-ID counts within each channel. WhatsApp included 1,285 messages timestamped on or after 1 September UTC, and its newest message was about five seconds before collection began. This supports the claim that WhatsApp capture is continuing. A channel's latest archived timestamp does not establish whether the human has stopped using it or whether its collector is healthy.

The June evidence counted 98,343 raw messages across WhatsApp and Discord. The new query includes email and SMS and uses a filtered reader view. **Do not turn the difference into a like-for-like growth percentage.** Chat and email-thread counts are also not people counts.

The draft uses only the rounded WhatsApp quantity, written out for listening. The complete channel table belongs in an evidence note rather than the narration.

### Hindsight: derived memory

The installed Context Memory inventory tools reported:

| Inventory | Total | Read time, UTC | Meaning |
|---|---:|---|---|
| Valid memory records in `whatsapp-history` | 154,435 | 13 Sep, 14:17:26 | Derived memory units across the bank, not independently verified truths or source messages |
| Source documents in that bank | 7,798 | 13 Sep, 14:19:43 | Retained documents, including historical material; a document is not necessarily one communication |

These are the inventory endpoints' reported totals. They were not obtained by enumerating every record, and the two calls do not constitute a simultaneous database snapshot. No inference about unique people, absence of duplication, accuracy or complete source coverage follows from these counts.

### Engineering knowledge shared between agents

The live distributor reported **49 records**, with **22 distinct record IDs having completed deliveries** and **27 held revisions**. There were **49 completed delivery rows**: 22 to Claude, 21 to Codex and 6 to Hermes's `whatsapp-history` bank. These are recipient copies, so they must not be described as 49 independent findings or 49 records shared with every agent.

The service confirms a replacement document has arrived, completed extraction and contains facts before retiring the prior distributor-owned copy. That is stronger evidence than a submission being queued. It still does not establish that the recipient recalled the record in a later task or that its work improved.

### Hermes activity and model selection

The live Hermes default was `gpt-5.6-sol` through the `openai-codex` provider, with Hindsight as its memory provider. Its gateway, correspondence-sync timer and engineering-sharing timer were active.

The local Hermes session database contained 1,133 session rows started since 1 September UTC: 19 WhatsApp, 279 desktop, 75 CLI, 541 scheduled, 113 subagent and 106 tool sessions. These counts include automated work and session boundaries; they are not numbers of human conversations or successful tasks. The model field is session metadata, not a per-call audit. Two tool-session rows named Astra; most populated rows named Sol. The complete breakdown is in the JSON.

Stefan's current instruction directly establishes that he also uses Astra and Opus in his wider workflow. The Hermes database is not a cross-application ledger of Codex and Claude usage. The prose names those models without inventing usage totals, comparative performance or a claim that either is Hermes's default.

## Architecture that supersedes the June account

The current chapter needs to explain these relationships:

1. **Correspondence preserves source communications.** Its reader views retain source identifiers, channel, time, conversation and resolved identity. The source archive and the interpretation of a source remain separate.
2. **Hindsight is the active interpreted-memory engine.** Selected communications feed into it. The older `curated.facts` layer remains an audit/reference layer. The June source → accepted facts → Obsidian → QMD diagram is insufficient to describe the present active path.
3. **Access routes differ between agents.** Hermes has a native memory provider and in-process source-reading tools. Codex uses the installed Context Memory adapter for attributed memory and exact Correspondence reads. A shared source does not mean every application has identical context, automatic recall or permissions.
4. **WhatsApp retention has an authoritative route.** The deployed runtime patch disables Hermes's separate automatic turn retention on WhatsApp so Correspondence owns that ingestion route; other surfaces preserve configured retention. This avoids describing every WhatsApp exchange as independently fed by two automatic paths.
5. **Engineering sharing is selective and versioned.** The distributor sends checked engineering evidence to named agent banks, retains original source attribution and distinguishes submitting agent from source author. It tracks each destination and keeps supersession dependent on confirmed replacement. It does not synchronise all personal memory or turn imported evidence into authority to act.
6. **Scope must survive derivation.** The source-reader permission checks and Hermes memory-recall filters are separate pieces. A restriction on reading original messages is not, by itself, a guarantee that every derived memory path is equivalently restricted. The prose states the requirement without claiming an end-to-end privacy audit.

## Source checks and limits

- The canonical definition is [Correspondence architecture and read API](/Users/stefan/Documents/projects/hermes-assistant/docs/correspondence.md). The inspected local `plugins/correspondence/store.py` and `privacy.py` matched the deployed files by SHA-256.
- [Hindsight documentation](/Users/stefan/Documents/projects/hermes-assistant/docs/hindsight.md) describes the native provider. Selected lines from the live provider and its runtime patch were inspected. The deployed `runtime-patches/sitecustomize.py` matched the local source hash and contains the WhatsApp scope and retention rules.
- The live Hindsight config named `whatsapp-history` and `recall_types: observation`. Older notes saying the current setting is `observation,experience,world` are not used. The draft does not claim every stored memory type is automatically surfaced on every call.
- The live sync script reads resolved source messages, builds source-attributed items and applies room/identity tags. Its built-in channel default is `whatsapp,sms`. The local checkout's sync script differs from the deployed hash, and an attempted follow-up check of the effective service environment did not complete. **Email-to-memory sync is therefore not claimed as a verified live capability**, although email is present in Correspondence. The chapter says selected communications feed memory.
- [Engineering distributor source and contract](/Users/stefan/Documents/projects/hermes-assistant/engineering-memory/README.md) describe automatic source-verified sharing, held uncertain records, provenance, revision conflicts and replacement-before-retirement. The local `service.py` matched its deployed hash; read-only live `status` supplied the delivery totals above. Automatic release is not individual human approval.
- [Codex Context Memory adapter](/Users/stefan/Documents/Codex/plugins/context-memory/README.md) describes its bank routing and owner source-reader boundary. Its Correspondence helper matched the deployed hash recorded in the snapshot. The adapter's tool restrictions are not an upstream security sandbox against an unrestricted owner shell.
- The live Hermes repository reported head `84d2942690a9307716b72465f3eb254db92ff619`; the local checkout reported `6f6e5bae9c5d7911ce38c92b5af1c7fd2872374e`. Runtime hashes are therefore retained explicitly rather than assuming that the two checkouts are identical.
- The older `memory-architecture.md` contains an August proposal and obsolete quantities, including nearly empty Hindsight. `memory-live.md` also retains superseded access and ingestion details. Neither was treated as sufficient evidence of current configuration.
- The Neon connector was unavailable during collection. The source aggregates were obtained over the existing owner SSH transport with the existing read-only archive role. Hindsight inventory stayed within the installed Context Memory tools; no unrestricted Hindsight API or database route was used.

No fresh accuracy benchmark was run. The May percentages in the June evidence pack remain historical observations with incomplete methodology and are omitted from this narrated revision. File hashes establish which implementation was inspected; they do not prove all runtime paths correct.

## Reproducible source aggregate query

Run only through an authorised read-only connection. No credentials are included here.

```sql
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY;
SET LOCAL statement_timeout = 25000;
SELECT channel,
       count(*) AS view_rows,
       count(DISTINCT id) AS source_messages,
       count(DISTINCT chat_id) AS chats_or_threads,
       min(ts) AS earliest,
       max(ts) AS latest,
       count(DISTINCT id) FILTER (
           WHERE ts >= '2026-09-01T00:00:00Z'::timestamptz
       ) AS september_messages
FROM curated.v_messages
GROUP BY channel
ORDER BY channel;
ROLLBACK;
```

The draft's multi-agent explanation is an editorial synthesis of these checked components. The manuscript story, current audiobook hold and hypothetical later request show why they matter; they are not a fabricated end-to-end trace through the sharing system.
