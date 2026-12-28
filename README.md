# n8n-nodes-entity-enricher

[![npm version](https://img.shields.io/npm/v/n8n-nodes-entity-enricher.svg)](https://www.npmjs.com/package/n8n-nodes-entity-enricher)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An [n8n](https://n8n.io/) community node that integrates with [Entity Enricher](https://entityenricher.ai) — a multi-model LLM enrichment platform with schema-driven structured output, multilingual support, and automated fusion.

![Single entity enrichment workflow](https://entityenricher.ai/docs/n8n/demo-single-enrichment.gif)

The package ships **two nodes** covering the whole loop, not just the enrichment call:

- **Entity Enricher** — enrich one entity or a whole batch; author schemas from generated samples; attach documents and images; pull the SQL delta feed of a Database Sync.
- **Entity Enricher Trigger** — fire a workflow on completed enrichments, on enrichments the database refused, or when new database deltas are ready.

### Enrichments become a real database — yours

The enrichment is the easy half. What you normally end up building yourself — the tables to hold the results, the DDL, the migration when the shape changes, and a loader that keeps it consistent — is what a **Database Sync** does for you:

- **A designed schema, not a JSON dump.** Create a Database Sync on a schema and Entity Enricher derives the relational model from it: a table per entity type, `PRIMARY KEY`s, real `FOREIGN KEY`s, child tables for the parts an entity owns, junction tables for entities it merely references (one row many parents point at, not a copy per parent), typed columns, and indexes on what a list screen actually filters and sorts on. An LLM classification pass proposes each column's SQL contract at link time; you curate it in the Model tab.
- **Migrations you don't write.** Edit the schema and publish: the change is diffed against what each database has actually shipped and travels down the same feed as the data — additive DDL applied silently, riskier transforms (a re-key, a type change, a renamed column) held for your confirmation. No hand-written `ALTER`, no drift between the schema and the database.
- **Synced by an open-source client you run.** [`ee-database`](https://github.com/TOT-Concept/ee-database) is an MIT-licensed Go binary that lives next to *your* PostgreSQL or SQL Server. It connects **outward** over WSS — no inbound firewall hole — and **your connection string never leaves the machine**: Entity Enricher never holds a credential to your database. It bootstraps from a `.sql` snapshot, applies each leased batch transactionally and acknowledges it; a batch the database refuses is rolled back and set aside in quarantine, never skipped silently. Releases are **Sigstore-signed** and the installer verifies that signature against the publishing workflow's identity before the binary is ever executable.

```
  your schema ──┬──▶ relational model   tables, PK/FK, child + junction tables, indexes
                ├──▶ migrations         schema edits, diffed and shipped as DDL
                └──▶ rows               every enrichment, merged into current state
                             │
                             │  one ordered feed, leased and acknowledged
                             ▼
                    ee-database  ──  MIT-licensed, Sigstore-signed, outbound WSS only
                             │       (your DSN never leaves your machine)
                             ▼
              your PostgreSQL · SQL Server
```

n8n reaches the same feed without a CLI, and without polling: the **Entity Enricher Trigger** fires the moment new deltas exist and hands them over already leased, so a workflow can apply them with n8n's own Postgres or Microsoft SQL node and acknowledge — see [Database Sync](#database-sync).

**Ready-made workflows:** see [`examples/`](examples/) — six importable workflows, including PDF-in, photo-in, and the full schema → Database Sync arc.

## Installation

### From the n8n UI

1. Go to **Settings > Community Nodes**
2. Click **Install a community node**
3. Enter `n8n-nodes-entity-enricher`
4. Click **Install**

### From the command line

```bash
pnpm install n8n-nodes-entity-enricher
```

## Prerequisites

1. An Entity Enricher instance (cloud or self-hosted)
2. A credential — either an API key (create one in **API Keys > App Access Keys**) or an OAuth2 connection (see below)

### Credential Setup — API Key (recommended for service-to-service)

First get an API key from Entity Enricher (organization owner role required):

1. In [Entity Enricher](https://entityenricher.ai), go to **API Keys → App Access Keys**
2. Click **Create Access Key**, name it (e.g. *n8n*), and pick a role — **operator** is enough to run enrichments and read records, **editor** also manages schemas — and an expiration
3. Copy the generated `ent_…` key immediately — it is shown only once

Then create the credential in n8n:

1. Go to **Credentials > New Credential**
2. Search for **Entity Enricher API**
3. Enter your API key (format: `ent_XXXXXXXXXXXX`)
4. Set the Base URL (default: `https://entityenricher.ai`)

The credential is verified against the API on save. An organization access key acts independently of any user account, so workflows keep running even if the person who created the key changes role or leaves the organization.

### Credential Setup — OAuth2

Connect with your Entity Enricher account instead of a static key. The connection acts on your behalf with your own role and is revocable anytime under Entity Enricher → **API Keys → Connected Apps**.

1. In n8n, go to **Credentials > New Credential** and search for **Entity Enricher OAuth2 API**
2. Copy the **OAuth Redirect URL** n8n displays on the credential
3. In Entity Enricher, go to **Settings → API Keys → OAuth Clients** (owner role required), create a client with that redirect URL, and copy its **Client ID**
4. Paste the Client ID into the n8n credential (set the Base URL if you self-host) and click **Connect my account**

The flow is OAuth 2.1 authorization code + PKCE with rotating refresh tokens. On the node, pick the credential type with the **Authentication** parameter (API Key / OAuth2).

## Operations

| Category | Operation | Description |
|----------|-----------|-------------|
| **Enrichment** | Enrich Entity | Enrich a single entity — just pick a schema; the best model and strategy are chosen automatically |
| **Enrichment** | Enrich Entity Advanced | Enrich a single entity with full control: models, fusion, strategy, classification, structured output |
| **Enrichment** | Batch Enrich | Enrich all input items as a single batch — automatic model and strategy |
| **Enrichment** | Batch Enrich Advanced | Enrich all input items as a single batch with the full parameter set |
| **Schema** | List Schemas | List available saved schemas |
| **Schema** | Get Schema Details | Get full schema content with extracted search key attributes |
| **Schema** | Generate Sample | Generate 1..N realistic sample objects of one entity type — the entry point of schema authoring |
| **Schema** | Generate Schema | Generate and auto-save a JSON schema from the input items — every item is one sample of the same entity type |
| **Record** | List Records | Query enrichment records with pagination and filters |
| **Record** | Get Record | Retrieve a specific enrichment result by ID |
| **Record** | Sync Records to Database | Send a stored (or transformed) enrichment output to its schema's Database Sync — re-validated against the published contract, then the admission gate |
| **Fusion** | Merge Results | Merge multiple model results with optional LLM arbitration |
| **Attachment** | Add Attachment | Upload one or more binary fields from the input item (single multipart request) and return one item per attachment ID |
| **Attachment** | Delete Attachment | Delete an attachment by ID — a handy post-enrichment cleanup step |
| **Database Sync** | List Database Syncs | List the Database Syncs of a schema, with pending delta counts |
| **Database Sync** | Fetch Deltas | Fetch the next FIFO window of SQL deltas, optionally leasing them |
| **Database Sync** | Acknowledge Deltas | Acknowledge applied deltas up to an ID (releases the lease; may purge per sync options) |
| **Configuration** | Get Options | Get available models, languages, and strategies |

The node is also exposed as an **AI Agent tool** (`usableAsTool`), so an agent can call any of these operations directly.

## Single Entity Enrichment

Enrich a single entity against a schema with one or more LLM models.

**Configuration:**

![Node configuration for single enrichment](https://entityenricher.ai/docs/n8n/enrich-entity-node-light.png)

### Simple and advanced operations

**Enrich Entity** and **Batch Enrich** (the defaults) show only the essentials:

- **Schema**
- **Entity Text** (optional: the entity as a text, instead of the input item — see below)
- **Upload Input Binary Files** (all binary files on the input, cleaned up after the run)
- **Languages**
- **Web Search**

With these operations, Entity Enricher automatically runs with your organization's best model (the pinned per-task default, else the top benchmark-scored model — manage it in *Settings → Organization Defaults*) and the `auto` strategy, and outputs clean enriched data without metadata. If your organization has neither a pinned default nor a scoring benchmark, the node fails with instructions — pin a default or use an Advanced operation.

**Entity Text.** Left empty, the node sends the input item's JSON as the entity. Filled, it sends that text instead: a JSON object, a CSV header line and its value line, or a free text the model reads as written (an email body, a page's text). For Batch Enrich it is evaluated for each item. A text holding several records is refused: give each record its own item.

**Enrich Entity Advanced** and **Batch Enrich Advanced** expose the full parameter set described below. Workflows created before this split keep the full parameter set and their exact behavior.

### Advanced parameters

- **Schema**: Select from saved schemas (dynamic dropdown, pinned schemas shown first)
- **Models**: Choose one or more models — sorted by your organization's benchmark score when scoring benchmarks are configured, with a ★ overall badge and a Quality/Speed/Cost breakdown next to pricing
- **Auto — best model**: pick the "✨ Auto" entry (shown when your organization has scoring benchmarks) to let Entity Enricher use your best-scoring model — a pinned organization default wins when set. Auto resolves to a single model, so it never triggers fusion
- **Languages**: Output languages (at least one required)
- **Strategy**: `auto` (default — the server picks from your schema's shape), `single_pass`, `expert_domains`, or `multi_expertise` (parallel calls per domain)
- **Classification Model** *(optional)*: Pre-flight entity type verification to prevent hallucination
- **Arbitration Model** *(optional)*: LLM-based conflict resolution when using multiple models
- **Attachment IDs** *(optional)*: Comma-separated IDs from prior Add Attachment steps — combinable with **Upload Input Binary Files**
- **Upload Input Binary Files** *(optional)*: Upload the input item's binary files as attachments and use them as source material — see [Document Attachments](#document-attachments)
- **Options** *(collection)*: **Response Schema** (provider response-schema channel, on by default) and **Strict Structured Output** (constrained decoding, off by default) — each locks to "off" when no selected model declares the capability
- **Timeout**: Max wait time (default: 5 minutes)

**Output (default):**

By default, the output contains only the enriched data at the top level for direct field access:

```json
{
  "company_name": "Pfizer",
  "headquarters": "New York",
  "revenue_usd": 58496000000,
  "..."
}
```

Toggle **Include Enrichment Metadata** to add cost, tokens, fusion details, and record IDs:

```json
{
  "result": { "company_name": "Pfizer", "headquarters": "New York", "..." : "..." },
  "record_id": "uuid",
  "success": true,
  "is_fused": true,
  "cost_usd": 0.0042,
  "input_tokens": 1250,
  "output_tokens": 890,
  "fusion": { "agreed_fields": 18, "conflicted_fields": 2, "total_fields": 20 },
  "source_models": ["anthropic::claude-sonnet-4-5", "openai::gpt-4o"]
}
```

Toggle **Include Per-Model Results** to also output individual model results alongside the fused output. When a model produces nothing, its entry carries a typed `error_code` — `model_retired` (the provider retired it; it is auto-deactivated, reselect and retry), `rate_limited`, `context_length_exceeded`, or `provider_timeout`.

Example workflow: [`01-enrich-single-entity.json`](examples/01-enrich-single-entity.json).

## Batch Enrichment

Enrich all input items in a single batch with parallel execution and per-provider rate limiting.

Each input item is treated as one entity. The node outputs one item per entity with the enrichment result, making it easy to chain with database upserts or further processing.

![Batch enrichment configuration](https://entityenricher.ai/docs/n8n/batch-enrich-node-light.png)

Example workflow: [`02-batch-enrich.json`](examples/02-batch-enrich.json).

## Document Attachments

Feed source documents (PDF, image, audio, office/text) into an enrichment so the models extract facts from your files instead of relying only on their training data.

**Inline upload (recommended):** toggle **Upload Input Binary Files** on Enrich Entity or Batch Enrich. The node uploads the input item's binary files as attachments (one multipart request), feeds their IDs into the enrichment, and — with **Delete Uploaded Attachments After Enrichment** (default: on) — cleans them up afterwards, even when the enrichment fails. No separate Add Attachment / Delete Attachment steps needed:

```
HTTP Request (file) ──▶ Edit Fields (entity JSON) ──▶ Enrich Entity
```

- **Binary Fields to Upload** limits which binary fields are uploaded (comma-separated); leave empty to upload every binary file on the item — merge several files onto one item to attach multiple documents
- The upstream node must pass binary data through to the enrich node — on an Edit Fields node, enable *Include Other Input Fields* (otherwise it strips binary data)
- Fetch the file **as a file**: the HTTP Request node's *Response ▸ Format* must be **File**, or the bytes get parsed into JSON and never reach the node
- On **Batch Enrich**, files are gathered from all input items and apply to **every entity in the job**
- With **Include Enrichment Metadata**, the output lists `uploaded_attachment_ids` and whether they were deleted

Each file reaches the model one of two ways, decided server-side by its format: **extracted text** inlined into the prompt (works with any model), or the **original bytes** (needs a model with the matching capability — with no model pinned, auto-selection restricts itself to models that qualify, and fails with a clear error when none does).

**Pre-uploaded attachments:** use the standalone **Add Attachment** operation when you want to upload once and enrich many entities against the same document(s), then reference the returned IDs in the **Attachment IDs** field (comma-separated). These are never auto-deleted — pair with **Delete Attachment** for cleanup. Both sources can be combined in one enrichment.

Example workflow: [`03-document-to-enrichment.json`](examples/03-document-to-enrichment.json).

## Schema Authoring

**Generate Sample** invents realistic sample objects from a free-text request; **Generate Schema** turns samples into a saved, reusable schema. Together they replace the hand-written JSON that used to be a prerequisite for the first enrichment.

```
Generate Sample (Sample Count = 3) ──▶ Code (unwrap) ──▶ Generate Schema ──▶ Enrich Entity
```

- **Several samples, one attribute set.** `Sample Count = 3` returns three *distinct instances of the same type* in one job: the first defines the attributes and names the remaining instances, the rest fill those attributes for their own instance. The schema then covers the union — an attribute missing or null in **any** sample becomes `nullable` instead of required, and the distinct observed values become the attribute's `examples`. Mixed entity types fail with a clear error before any LLM call (tune with **Commonality Threshold**).
- **Anchor the instances** with **Typical Instances** (comma-separated). Slots you leave empty are named by the model itself, all in one pass, so they stay distinct.
- **From a document or photo instead.** Set **Attachment IDs** and Generate Sample switches to source mode — transcribe the document, or describe visible photo attributes only — and generates a single sample. With 2+ attachments the first output item carries an `attachment_coherence` verdict, so a set mixing two different objects is caught before it becomes a schema.
- **Semantic IDs are a before-generation decision.** Turn **Generate Semantic IDs** on when the schema will feed a Database Sync or any relational target: without them every table keys on whatever `identifying` attribute generation picked, which drifts between runs and mints duplicate rows. Requires an organization embedding model.
- **Schema Language** pins the language the schema describes *itself* in (type names, descriptions, expertise labels). Attribute and relationship names always come from the samples and are never translated.

**Chaining the two operations needs an unwrap step.** Generate Sample emits `{ success, sample: {…}, sample_index, … }` per sample, while Generate Schema treats **every input item as one sample object**. Put a Code node between them:

```js
return $input.all().map((item) => ({ json: item.json.sample }));
```

Example workflows: [`05-samples-to-schema.json`](examples/05-samples-to-schema.json) and [`04-image-to-sample-to-schema.json`](examples/04-image-to-sample-to-schema.json) (photo → sample → schema).

## Database Sync

Create a **Database Sync** on a schema (in the app, or over MCP / the REST API) and every enrichment queues SQL deltas for it — the designed tables, their migrations, and the rows, in one ordered feed ([what that gives you](#enrichments-become-a-real-database--yours)). The node drains it into *your own* PostgreSQL or SQL Server (2022 or later) — the SQL is that of the database type the Database Sync was created with:

| Operation | Role |
|---|---|
| **List Database Syncs** | The Database Syncs of a schema, with their type (`dialect`: `postgres` or `sqlserver`), pending delta counts, linked schemas and `snapshot_required` |
| **Fetch Deltas** | The next FIFO window, one item per delta (`id`, `sql`, `kind`, `op`, `entity_type`, `revision`). **Claim** leases the window; disable it for a replayable read |
| **Acknowledge Deltas** | Releases the lease up to a delta id, and purges delivered rows per the sync's options |

Before the first run:

1. Publish the schema from the sync's Model tab (a linked but unpublished schema queues nothing).
2. Create an empty database of the sync's type.
3. Download the snapshot and apply it. It creates the tables, which the feed does not:

   ```bash
   curl -H "X-API-Key: $KEY" https://entityenricher.ai/api/databases/{id}/snapshot -o snapshot.sql
   psql "postgres://user:pass@host:5432/mydb" -v ON_ERROR_STOP=1 -f snapshot.sql        # PostgreSQL
   sqlcmd -S host,1433 -d mydb -U user -I -b -x -i snapshot.sql                         # SQL Server
   ```

   For `sqlcmd`, `-d` names the target database (without it `sqlcmd` writes to the login's default database, usually `master`); `-I` turns quoted identifiers on, `-b` stops at the first error, `-x` leaves `$(…)` in your data alone. Add `-C` when the server's certificate is self-signed.
4. Activate the workflow.

Two rules decide whether the replica stays correct:

1. **One window = one transaction.** All deltas of one enrichment share a batch, and a fetched window never splits a batch, so the window is the unit: all of it or none of it. How to run it depends on the database type:
   - **PostgreSQL** — join the window's `sql` and run it as one query (PostgreSQL treats a multi-statement query as a single implicit transaction). The projected tables carry `DEFERRABLE INITIALLY DEFERRED` foreign keys, so a batch split across transactions fails on the constraint.
   - **SQL Server** — each delta is a batch of its own: run them in order, on one connection, inside one transaction. Never join them into one batch — see [SQL Server](#sql-server).
2. **Acknowledge after the apply, never before.** An ack on an apply that then failed loses those deltas permanently.

Deltas of `kind: "schema"` are DDL migrations and arrive **before** the data rows that need them — apply them in order, never filter them out.

> For a database the CLI can reach, [`ee-database`](https://github.com/TOT-Concept/ee-database) is the better client: it bootstraps from the `.sql` snapshot, applies batches over a WebSocket and acks them. Use n8n when a CLI can't run where the database lives, or to route deltas into something other than a database.

Example workflow: [`06-delta-sync-to-postgres.json`](examples/06-delta-sync-to-postgres.json), with the [two nodes to change for SQL Server](examples/README.md#the-same-workflow-on-sql-server).

### SQL Server

- **One batch per delta.** SQL Server compiles a batch as a whole, so a data delta joined to the `kind: "schema"` delta that adds its columns fails on an unknown column name. The [example](examples/README.md#the-same-workflow-on-sql-server) wraps each delta in `EXEC(N'…')`, inside one transaction, in one query. Each delta turns `XACT_ABORT` and `QUOTED_IDENTIFIER` on itself.
- **Scripts are `sqlcmd` scripts.** The snapshot (`GET /api/databases/{id}/snapshot`) and the feed read over REST with `format=sql` are cut into batches by lines holding only `GO`, which is not T-SQL: a node that runs SQL refuses them. Run `sqlcmd -S host,1433 -d mydb -U user -I -b -x -i script.sql`. The snapshot opens and commits its own transaction. The `format=sql` feed does not: add `BEGIN TRANSACTION;` and `GO` before it, `GO` and `COMMIT;` after it. Without `sqlcmd`, split the script on the `GO` lines, run the batches in order on one connection and stop at the first error.
- **Text compares exactly, case included.** Text columns use the binary collation `Latin1_General_100_BIN2`, so `WHERE title = 'alien'` does not find `Alien`. A join with a column of another collation fails until one side is converted, e.g. `ON film.title COLLATE DATABASE_DEFAULT = mine.title`.
- **What else differs from a PostgreSQL replica.**
  - A required column outside the keys is enforced by a check `nn_<table>_<column>`; the catalog lists the column as nullable.
  - Key and indexed text holds 400 characters, each item of a text list included, and a key (or an item of an unordered text list) cannot end with a space: a value that does not fit refuses the whole enrichment, with the table and column named. This limit and declared lengths count UTF-16 units, so an emoji counts as two.
  - Numeric columns keep 10 decimals; an attribute whose database type is `double` is not limited to them.
  - An indexed multilingual attribute has one column per language, `<field>_<language>` (its first 400 characters). Filter on that column: a filter on `JSON_VALUE` does not use the index.
  - Index names starting with `idx_` or `uq_` are reserved for the sync: a migration may drop an index with such a name, so give yours another prefix.

### When the target database of a sync changes

"Change target database", in the app, restarts a sync on a new, empty database — of the same type or the other one — and discards the queued deltas. Entity Enricher revokes the credential of an `ee-database` client, but it cannot know which database a workflow writes to: **a workflow left as it is applies the new feed to the previous database.**

1. Create the new, empty database.
2. Deactivate the workflow, then change the target in the app.
3. Select the credential of the new database in the node that applies the SQL — and, if the type changed, replace that node and the way the window is run (above).
4. Download the snapshot (`GET /api/databases/{id}/snapshot`, with the same API key) and apply it to the new database, with the `psql` or `sqlcmd` command of the first run (above). Until it is downloaded, `snapshot_required` is true on *List Database Syncs* and *Fetch Deltas* returns nothing.
5. Reactivate the workflow.

## Entity Enricher Trigger

A webhook trigger — no polling — with three events:

| Event | Fires on | Emits |
|---|---|---|
| **Enrichment Result** | Every completed enrichment of a schema | One item per enrichment |
| **Rejected for Database Save** | Enrichments the Database Sync's admission gate refused (required attributes or relationships empty) | One item per rejection, with the missing attributes or relationships — a ready-made review queue |
| **Database Deltas Available** | New SQL deltas are ready for a Database Sync | With **Fetch Deltas on Fire** (default), it fetches and **leases** the next window and emits one item per delta; disable to receive only the notification |

The trigger registers itself automatically when the workflow is activated, and deregisters when it is deactivated. Delta webhooks are registered **per linked schema**, not per database: a database aggregating several schemas has one endpoint each, so each drives its own workflow. With a single linked schema there is nothing to disambiguate; a multi-schema database asks you to pick one in **Schema (Multi-Schema Databases)**.

## Key Features

- **Dynamic dropdowns** — Schemas, models, languages, and strategies are loaded from the API at configuration time
- **SSE streaming** — Uses server-sent events internally to wait for job completion with automatic lifecycle management (pause/continue/cancel)
- **Auto-continue** — Automatically continues past classification mismatch pauses (non-interactive)
- **Search key validation** — Validates that input entities contain the required search keys from the schema
- **Multi-model fusion** — When using 2+ models, results are automatically merged with attribute-level conflict detection. Conflicts are resolved via **rule-based merging** (majority vote, median, union) by default, or via **LLM arbitration** when an arbitration model is selected. Fusion can also be triggered manually on existing records with the **Merge Results** operation
- **Inactivity timeout** — The timeout resets on each progress event, so large batches won't time out as long as entities keep completing. The job is automatically cancelled if no event arrives within the configured period (default: 5 minutes)
- **Usable as an AI Agent tool** — both nodes declare `usableAsTool`, so an agent can enrich entities, author schemas, or drain a delta feed on its own

## Workflow Ideas

| Pattern | Description |
|---------|-------------|
| **CRM Enrichment** | Webhook trigger > Extract company > Enrich > Upsert to CRM |
| **Spreadsheet Pipeline** | Read CSV/Google Sheet > Batch Enrich > Write enriched data back |
| **Inbox to Structured Data** | Email/Drive attachment > Enrich Entity with *Upload Input Binary Files* > Database |
| **Photo Intake** | Webhook with a photo > Generate Sample + Generate Schema the first time, Enrich Entity every time after |
| **Waterfall Enrichment** | Enrich with cheap model > Check quality > Re-enrich failures with premium model |
| **Replica Keeper** | Delta trigger > aggregate the window > apply in one transaction > Acknowledge Deltas |
| **Rejection Review Queue** | *Rejected for Database Save* trigger > post the missing attributes or relationships to Slack/Linear for a schema fix |
| **Scheduled Refresh** | Cron trigger > Fetch stale records > Batch re-enrich > Update database |
| **Webhook-Driven** | HTTP webhook > Validate input > Enrich > Return result in response |

## Documentation

- [n8n Connector Guide](https://entityenricher.ai/docs/integrations/n8n) — Full setup and usage documentation
- [Example workflows](examples/) — Six importable workflows with a walkthrough
- [API Integration Guide](https://entityenricher.ai/docs/api) — REST API reference and code examples
- [API Keys](https://entityenricher.ai/docs/platform/api-keys) — Creating and managing API keys

## Development

```bash
# Install dependencies
pnpm install

# Build
npm run build

# Lint (type check)
npm run lint
```

### Releasing a New Version

Publishing is automated via GitHub Actions. To release a new version:

```bash
git tag n8n-v1.2.0 && git push origin n8n-v1.2.0
```

This triggers the CI/CD pipeline which will:

1. **Build & lint** the connector
2. **Run integration tests** (module loading + n8n startup verification)
3. **Publish to npm** with the version extracted from the tag
4. **Create a GitHub Release** with an auto-generated changelog from commits touching the connector directory

The tag name must follow the `n8n-v<semver>` format (e.g., `n8n-v1.0.0`, `n8n-v1.2.3`). The version in `package.json` is updated automatically during publish — no need to change it manually.

## Changelog

See [CHANGELOG.md](https://github.com/TOT-Concept/n8n-nodes-entity-enricher/blob/main/CHANGELOG.md) for a full list of changes in each version.

## License

[MIT](LICENSE)
