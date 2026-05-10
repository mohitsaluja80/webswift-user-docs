<!--
PAGE TYPE: docs
PAGE TITLE: External Connectors and Chatbot Knowledge Base
STATUS: published
IS_ENABLED: true
SECTIONS: Overview | How the Knowledge Base Works | GitHub Connector | GitHub Website Docs Publishing | Confluence Connector | Notion Connector | Content Chunking | Audience Targeting | Sync Schedules | Reading Sync Results | Managing Sources | Troubleshooting
-->

# External Connectors and Chatbot Knowledge Base

## Overview

### What is the chatbot knowledge base?

The chatbot knowledge base is the collection of indexed content that your WebSwift chatbot uses to answer questions. It includes your website pages, blog posts, homepage sections, and about page — plus any additional content you bring in through external connectors.

### What are external connectors?

External connectors let you sync content from third-party systems into WebSwift. Depending on the connector and settings, that content can be sent to the chatbot index, published as website docs pages, or both.

WebSwift supports three external connector types:

- **GitHub** — markdown, MDX, and text documentation files from one or more repositories
- **Confluence** — pages from one or more Atlassian Confluence spaces
- **Notion** — pages and database entries from your Notion workspace

### Who should use external connectors?

External connectors are useful when your organization's knowledge lives outside your website — in a code repository's docs folder, a Confluence knowledge base, or a Notion wiki. Connecting those sources means your chatbot can answer questions about that content without you rebuilding it in WebSwift.

### Where do I manage connectors now?

WebSwift now separates connector configuration by goal:

- **Documentation → Documentation Source Connectors** for GitHub website docs publishing
- **Chatbot Settings → Embedding Source Connectors** for embeddings and chatbot retrieval

### What plan is required?

Embedding connectors require a plan with the chatbot feature enabled. If the embedding connector section is not visible or its fields are disabled in chatbot settings, your current plan does not include that chatbot capability.

The Documentation page has its own docs-focused GitHub connector flow for website docs publishing.

---

## How the Knowledge Base Works

### What happens when I sync a connector source?

When you trigger a sync, WebSwift:

1. Authenticates with the external service using your saved credentials.
2. Fetches documents within the scope you configured (repos, spaces, page IDs, etc.).
3. Splits each document into overlapping chunks based on your chunk size and overlap settings.
4. Compares each chunk against the existing index using a content hash.
5. Creates new index entries for new or changed chunks, leaves unchanged ones as-is, and deletes chunks that are no longer present.
6. Generates embedding vectors for any new or changed chunks.

### Why are embedding vectors important?

When a visitor or team member asks the chatbot a question, the question is converted into an embedding vector using the same model. WebSwift then scores every indexed chunk by cosine similarity to the question vector and retrieves the top-matching chunks. Those chunks are injected into the AI prompt as context so the model can give a grounded, accurate answer.

### How many chunks does the chatbot retrieve per question?

WebSwift uses an adaptive retrieval budget rather than a single fixed number. Short questions can retrieve a broader set of chunks, while follow-up refinements use fewer chunks to stay focused.

### Are stale chunks cleaned up automatically?

Yes. On every sync run, any chunks previously indexed from that source that are no longer present in the current fetch are deleted from the index. This keeps the knowledge base consistent with the live state of your external content.

---

## GitHub Connector

### What can the GitHub connector index?

The GitHub connector traverses the git tree of one or more repositories and downloads matching text files. It is designed for documentation, readme files, and markdown-based knowledge sources.

### Can GitHub docs become public website pages?

Yes. GitHub sources can publish supported markdown files as docs pages on your website, optionally while also sending the same source into embeddings for chatbot retrieval.

You can manage GitHub sources from two places:

- **Documentation page** for docs-focused website publishing
- **Chatbot Settings** for embeddings-focused retrieval

## GitHub Website Docs Publishing

### What import destinations are available?

GitHub sources support three import destinations:

- **Embeddings only** — use the files only for chatbot/search retrieval
- **Website docs only** — create website docs pages and navigation without generating embeddings
- **Both** — create website docs pages and embeddings from the same source

### What kind of website docs structure can be created automatically?

When website docs publishing is enabled, WebSwift can automatically:

- create docs pages from markdown files
- link imported pages with previous and next navigation
- create an overall docs index page
- split docs navigation by top-level folder
- nest those folder groups under one Docs dropdown

### How do folder-based navigation options work?

If you sync multiple top-level folders under the same include path, WebSwift can either:

- create separate navigation entries such as Customer Docs and Internal Docs
- keep one Docs parent item and place those groups underneath it

### Can the markdown file control page metadata?

Yes. A markdown file can start with an HTML comment metadata block to override values such as page title, status, and enabled state. That metadata block is used during import and is not shown in the final page content.

### What credentials does GitHub require?

A GitHub Personal Access Token (PAT) with `repo` read access. Tokens are stored encrypted in your connector configuration.

For **public repositories**, the token is optional but recommended to avoid API rate limits.

For **private repositories**, the token is required. Without it, GitHub will return a 404 for private repo tree requests.

### How do I create a GitHub Personal Access Token?

1. Go to GitHub → Settings → Developer settings → Personal access tokens.
2. Create a classic token (or fine-grained token scoped to the relevant repositories).
3. Grant `Contents: Read` access (fine-grained) or the `repo` scope (classic).
4. Copy the token and paste it into the GitHub connector form in WebSwift.

### How do I specify repositories?

Enter one repository per line in `owner/repo` format:

```
mycompany/docs
mycompany/api-reference
```

You can add as many repositories as needed. Each repository is fetched separately with its own file count tracked.

### What file types are synced by default?

The default file extensions are `.md`, `.mdx`, and `.txt`. You can override this to include other plain-text formats such as `.rst` or `.html`.

### How do I limit which files are synced?

Two optional scope filters let you narrow ingestion:

- **Include paths** — only sync files whose path begins with one of these prefixes (e.g. `docs/`, `guides/`)
- **Exclude paths** — skip files whose path begins with one of these prefixes (e.g. `archive/`, `drafts/`)

If include paths are set, only files matching at least one prefix are considered. If a file matches both include and exclude, the exclude rule wins.

### What are the file size and count limits?

- **Max file size** — files larger than this limit (default 256 KB, range 16 KB – 8 MB) are skipped.
- **Max files per repo** — the maximum number of files to ingest from a single repository (default 100, range 1 – 500).

These limits help control sync time and index size. Adjust them per source based on your repository size.

### What branch does GitHub sync from?

The default branch is `main`. You can change this to any branch name in the connector settings. The configured branch is used for the git tree traversal and all file downloads.

### GitHub connector field reference

| Field | Required | Default | Notes |
|---|---|---|---|
| Repositories | Yes | — | One per line, `owner/repo` format |
| Branch | No | `main` | Branch to sync from |
| GitHub Token | No* | — | Required for private repos |
| Include paths | No | (all) | Path prefix filter for inclusion |
| Exclude paths | No | (none) | Path prefix filter for exclusion |
| File extensions | No | `.md .mdx .txt` | One per line or comma-separated |
| Max file size (KB) | No | 256 | 16–8192 |
| Max files per repo | No | 100 | 1–500 |
| Chunk size (chars) | No | 1200 | 400–6000 |
| Chunk overlap (chars) | No | 200 | 0–2000 |
| Import destination | No | `embeddings_only` | Embeddings only, website docs only, or both |
| Docs nav label | No | `Docs` | Label used for generated docs navigation |
| Docs slug base | No | `docs` | Base slug prefix for generated docs pages |
| Create docs index page | No | Off | Generates a landing page linking imported docs |
| Split nav by top folder | No | Off | Creates grouped docs navigation from top-level folders |
| Nest split docs nav under one dropdown | No | Off | Places folder groups under one Docs parent item |
| Chatbot audience | No | Both | Internal, Public, or Both |
| Sync schedule | No | Manual | Manual, Hourly, or Daily |

---

## Confluence Connector

### What can the Confluence connector index?

The Confluence connector fetches full page content from one or more Confluence spaces. It reads the page body HTML using the Confluence REST API v1, strips formatting tags, and stores clean plain text for indexing.

### What credentials does Confluence require?

Three values are required:

- **Base URL** — your Confluence site root, e.g. `https://company.atlassian.net` (do not include `/wiki`)
- **Email** — the email address of the Atlassian account that owns the API token
- **API token** — an Atlassian API token (not your account password)

### How do I create a Confluence API token?

1. Go to [id.atlassian.com](https://id.atlassian.com) → Security → API tokens.
2. Create a new API token and copy its value.
3. Use your Atlassian account email and this token in the Confluence connector form.

The token is used with HTTP Basic authentication. It is never sent to any third party other than Atlassian.

### How do I specify which spaces to sync?

Enter one space key per line. Space keys are the short identifiers shown in your Confluence URL (e.g. `ENG`, `DOCS`, `MARKETING`). You can find the space key in Confluence under Space settings.

### Can I limit which pages in a space are synced?

Yes. Two optional prefix filters control page selection by title:

- **Include page roots** — only pages whose title begins with one of these strings are synced
- **Exclude page roots** — pages whose title begins with one of these strings are skipped

For example, setting include roots to `Product` will only sync pages titled "Product Overview", "Product FAQ", etc.

### What are the Confluence size and count limits?

- **Max page size** — pages larger than this limit (default 512 KB, range 32 KB – 8 MB) are skipped.
- **Max pages per space** — maximum pages to ingest per space (default 100, range 1 – 500).

### Confluence connector field reference

| Field | Required | Default | Notes |
|---|---|---|---|
| Base URL | Yes | — | e.g. `https://company.atlassian.net` |
| Email | Yes | — | Atlassian account email |
| API token | Yes | — | Atlassian API token (not your password) |
| Space keys | Yes | — | One per line |
| Include page roots | No | (all) | Title prefix filter for inclusion |
| Exclude page roots | No | (none) | Title prefix filter for exclusion |
| Max page size (KB) | No | 512 | 32–8192 |
| Max pages per space | No | 100 | 1–500 |
| Chunk size (chars) | No | 1200 | 400–6000 |
| Chunk overlap (chars) | No | 200 | 0–2000 |
| Chatbot audience | No | Both | Internal, Public, or Both |
| Sync schedule | No | Manual | Manual, Hourly, or Daily |

---

## Notion Connector

### What can the Notion connector index?

The Notion connector reads individual pages and database entries. For each page, it recursively fetches nested block content up to three levels deep, assembling the readable text from headings, paragraphs, bullet lists, toggle blocks, and other supported block types.

### What credentials does Notion require?

A **Notion integration token** (starts with `secret_...`). This is created in the Notion developer portal and must be granted access to the pages and databases you want to sync.

### How do I create a Notion integration token?

1. Go to [notion.so/my-integrations](https://www.notion.so/my-integrations).
2. Create a new integration and select the workspace.
3. Copy the integration token shown on the integration's overview page.
4. In Notion, open each page or database you want to sync, click the three-dot menu, and use **Add connections** to grant your integration access.

> **Important:** If a page or database has not been shared with the integration, the sync will return an authorization error for that page.

### How do I specify pages and databases?

- **Selected pages** — Notion page IDs (32-character hex strings with hyphens, e.g. `a1b2c3d4-e5f6-7890-abcd-ef1234567890`). You can find page IDs in the page URL.
- **Selected databases** — Notion database IDs, found in the database URL. The connector queries all pages in the database up to the per-database limit.

Enter one ID per line for both fields.

### What are the Notion size and count limits?

- **Max page size** — pages whose assembled plain text exceeds this limit (default 512 KB) are skipped.
- **Max pages per database** — maximum entries to ingest from a single database (default 50, range 1 – 500).

### Notion connector field reference

| Field | Required | Default | Notes |
|---|---|---|---|
| Integration token | Yes | — | Starts with `secret_...` |
| Selected page IDs | No* | — | At least one page or database required |
| Selected database IDs | No* | — | Queried for all child pages |
| Max page size (KB) | No | 512 | 32–8192 |
| Max pages per database | No | 50 | 1–500 |
| Chunk size (chars) | No | 1200 | 400–6000 |
| Chunk overlap (chars) | No | 200 | 0–2000 |
| Chatbot audience | No | Both | Internal, Public, or Both |
| Sync schedule | No | Manual | Manual, Hourly, or Daily |

---

## Content Chunking

### What is chunking and why does it matter?

Chunking splits each fetched document into smaller, focused pieces before embedding. Without chunking, a long document would be stored as a single embedding. When a user asks a specific question, the entire document's embedding would be compared against the question — which often returns poor matches for documents that cover many topics.

With chunking, each section of a document gets its own embedding. A focused question about one topic can match the right section precisely, even in a large document.

### What are the chunk size and overlap settings?

- **Chunk size (chars)** — the target maximum length of each chunk in characters. Minimum 400, maximum 6000, default **1200**.
- **Chunk overlap (chars)** — the number of characters from the end of one chunk that are repeated at the start of the next chunk. Minimum 0, maximum 2000, must be less than chunk size, default **200**.

### Why use overlap?

Overlap preserves context that spans a chunk boundary. If a key concept begins at the end of one chunk, it will also appear at the start of the next chunk. This prevents the retrieval model from missing relevant content that falls at a split point.

### How does the splitter choose where to cut?

Within the last portion of the chunk window, the splitter looks for:

1. A newline character — preferred, produces paragraph-aligned chunks
2. A space character — fallback if no newline is available, keeps words intact
3. A hard character cut — last resort only

This means most chunks will align naturally to paragraph or sentence boundaries.

### What chunk size should I use?

| Use case | Recommended chunk size | Recommended overlap |
|---|---|---|
| General docs and FAQs | 1200 chars | 200 chars |
| Dense technical documentation | 1500–2000 chars | 250–300 chars |
| Short FAQ-style entries | 600–800 chars | 100–120 chars |
| Long policy or legal documents | 1800–2500 chars | 300 chars |

The defaults (1200 / 200) are a strong starting point for most cases. If users report that the chatbot answers are missing relevant details, try increasing the chunk size slightly. If answers seem unfocused or mix unrelated topics, reduce the chunk size.

### How many chunks does a document produce?

This depends on document length and your chunk size setting. A 6,000-character document with chunk size 1200 and overlap 200 will produce approximately 5–6 chunks. Each chunk becomes its own indexed entry with its own embedding.

### Can I change chunk settings for an existing source?

Yes. Chunk settings are stored with the connector source configuration. However, changing them does not automatically reindex existing documents. You need to run Sync Now after changing the settings to apply the new chunk sizes to your content.

---

## Audience Targeting

### What does the chatbot audience setting control?

Each connector source has an audience setting that determines which chatbot surface has access to the indexed content:

- **Internal** — content is available only to the internal Co-Pilot chat used by your team
- **Public (External)** — content is available only to the website chatbot seen by site visitors
- **Both** — content is available to both

### When should I use Internal vs. Public?

Use **Internal** for documentation that is sensitive, operational, or intended for team use — such as internal processes, draft content, or proprietary guidelines.

Use **Public** for documentation that is appropriate for visitors to reference — such as product docs, support guides, or public knowledge bases.

Use **Both** when the same content is useful in both contexts.

---

## Sync Schedules

### What sync schedules are available?

Each connector source can be set to:

- **Manual** — sync only when you explicitly click Sync Now in chatbot settings
- **Hourly** — automatically synced approximately every hour by the background scheduler
- **Daily** — automatically synced approximately every 24 hours

### When should I use automatic sync schedules?

Use hourly or daily sync if your source content changes frequently and you want the chatbot and generated docs pages to stay current without manual intervention. Use manual sync if you want full control over when content updates propagate.

### Does a schedule guarantee exact timing?

No. Scheduled syncs run through a background sync runner. The actual trigger time depends on when that runner executes. For time-sensitive accuracy, use manual sync.

---

## Reading Sync Results

### What does the sync result message mean?

After a sync you will see a message such as:

> docs-repo: synced 18 file(s), fetched 18 document(s), indexed 52 chunk(s). Documents — created: 44, updated: 3, unchanged: 5, deleted: 1. Website docs — created: 6, updated: 2, unchanged: 4, deleted: 1. Embeddings — embedded: 47, skipped: 5, failed: 0.

Here is what each counter means:

| Counter | Meaning |
|---|---|
| Files synced | Raw files or pages fetched successfully by the provider |
| Documents fetched | Files parsed into clean content records |
| Chunks indexed | Total chunk records submitted to the index (after splitting) |
| Created | New chunk records added to the database |
| Updated | Existing chunk records whose content changed |
| Unchanged | Chunk records where content hash matched — no re-embedding needed |
| Deleted | Stale chunk records removed because they no longer exist in the source |
| Website docs | Docs pages created, updated, unchanged, or deleted when website publishing is enabled |
| Embedded | New embeddings successfully generated |
| Skipped | Embeddings skipped because the content hash was unchanged |
| Failed | Embedding generation errors (check AI provider configuration) |

### What if files synced is 0?

The provider was called but no files passed the scope filters or size limits. Check your include/exclude path settings and file extension list. Verify the repository, space, or page IDs are correct and accessible with your credentials.

### What if chunks indexed is much larger than documents fetched?

That is expected. Each document is split into multiple chunks. A document with 6,000 characters and a chunk size of 1,200 will produce 5–6 chunks.

---

## Managing Sources

### How do I add a connector source?

1. Go to Chatbot Settings for your organization.
2. Find the External Connectors section.
3. Expand the card for the provider you want (GitHub, Confluence, or Notion).
4. Fill in the connector name, credentials, scope settings, and chunk configuration.
5. Click **Add Source**.

### Can I have multiple sources for the same provider?

Yes. Each source has a unique name within its provider. You can add multiple GitHub repositories as separate sources, or add multiple Confluence sites or Notion workspaces.

### How do I update a connector source?

Each existing source in the connector card has an edit form where you can update sync schedule, audience, credentials, scope, and GitHub docs publishing options. For active GitHub sources that publish website docs, saving those docs-publishing changes also queues a fresh sync so pages and navigation rebuild from the new configuration.

### How do I temporarily pause a connector?

Toggle the **Active** switch off on an existing source. Inactive sources are excluded from scheduled syncs and manual sync requests are blocked until re-enabled.

### How do I delete a connector source?

Click the delete action on the source row. Deleting a source also removes its indexed chunks, embeddings, imported website docs pages, and connector-owned navigation links.

---

## Troubleshooting

### Problem: Sync fails with an authentication error

Verify that:

- the token or API credentials are correct and have not been revoked
- for GitHub: the token has read access to the repository (especially for private repos)
- for Confluence: the API token matches the email address entered
- for Notion: the integration token has been granted access to the specific pages or databases

### Problem: No documents are fetched

Verify that:

- the repository, space key, or page/database IDs are spelled correctly
- for GitHub: the branch name exists in the repository
- for Confluence: the space key is active and readable by your API token's account
- for Notion: the integration is connected to the page or database (via **Add connections** in Notion)
- the include/exclude path or title filters are not accidentally excluding all content

### Problem: Chatbot cannot find content I know was synced

The chatbot uses embedding similarity with an adaptive retrieval budget. If a question is very short or uses different terminology than the source document, the relevant chunks may still rank below the top results.

To improve match quality:
- lower chunk size to make each chunk more focused (600–900 chars for FAQ-style content)
- use clearer, more specific questions when testing
- expand scope filters if content was accidentally excluded during sync

### Problem: Chunks indexed count is lower than expected

If you set a very small chunk size, some documents may be fully captured in a single chunk rather than being split. If you set include paths, verify the filter is not too narrow.

### Problem: Embeddings failed count is non-zero

Embedding generation errors usually indicate an AI provider configuration issue:

- check that your organization's embedding provider and model are configured in AI settings
- verify the provider API key is valid and not rate-limited
- if using Ollama, confirm the embedding model is loaded and reachable

### Problem: Scheduled sync is not running

Scheduled syncs require the background sync runner to be active. Contact your platform administrator if hourly or daily syncs are not triggering. As a workaround, use Manual sync and trigger it from Chatbot Settings.
