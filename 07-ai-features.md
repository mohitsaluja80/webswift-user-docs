<!--
PAGE TYPE: docs
PAGE TITLE: AI Features
STATUS: published
IS_ENABLED: true
SECTIONS: Available AI Features | AI Models and Providers | AI Usage Reporting | AI Growth Engine Co-Pilot | Chatbots | Chatbot Widget Settings | Chatbot Knowledge Base | External Content Connectors | Content Chunking | Why AI Tools May Be Missing
-->

# AI Features

## Available AI Features

### What AI features are available?

Depending on plan and configuration, WebSwift may include:

- AI website builder assistance
- AI page generation
- AI blog/content improvement
- AI Growth Engine suggestions
- AI usage reporting
- organization-level AI model selection
- internal Co-Pilot chat
- website chatbot or support chatbot
- external content connectors for chatbot knowledge base enrichment

## AI Models and Providers

### Can I choose AI models?

Yes. Organizations can configure generation provider preferences and embedding provider/model choices where enabled.

### What providers are supported?

Supported provider families include:

- OpenAI (generation and embeddings, e.g. `text-embedding-3-small`)
- Anthropic (generation)
- Ollama (local generation and embeddings, e.g. `nomic-embed-text`)

### What are embeddings used for?

Embeddings convert content into numerical vectors stored alongside each indexed document. When a user asks a question, the question is also embedded and compared against all stored vectors using cosine similarity. The most semantically relevant content chunks are retrieved and included in the AI prompt as context.

## AI Usage Reporting

### What is AI usage?

AI usage reporting shows request counts, token usage, and in some cases estimated costs, depending on the feature.

## AI Growth Engine Co-Pilot

### What does the AI Growth Engine Co-Pilot do?

It analyzes your website and marketing content to suggest improvements such as:

- content improvements
- website health fixes
- SEO expansion ideas
- business insights
- social and campaign draft suggestions

It can also turn a chat response into structured follow-up actions such as homepage-ready copy, SEO metadata, blog drafts, social drafts, and email drafts.

### What analysis tiers does the Co-Pilot use?

The Co-Pilot runs analysis at up to three tiers depending on plan:

- **Deterministic** — rule-based pattern matching on your existing content
- **Semantic** — LLM-powered contextual analysis
- **Vector** — embedding-based topic gap and duplicate content detection

### Do suggestions require approval?

Yes. The workflow is designed around review and approval so users can approve, reject, or apply suggestions.

### Can approved suggestions create drafts automatically?

Yes. Approved suggestions can create or update drafts for supported content types such as blog posts, social posts, and campaigns.

### What can I do from a Co-Pilot chat response?

Depending on the response and your permissions, the response toolbar can offer actions grouped into:

- Create Draft
- Homepage
- Repurpose
- Refine

These actions can transform a response into homepage hero copy, feature-card copy, how-it-works steps, FAQ copy, SEO metadata, blog outlines, full drafts, LinkedIn posts, email drafts, and more.

## Chatbots

### What chatbot types exist?

WebSwift currently supports two chatbot surfaces:

- **Internal Co-Pilot chat** — for organization team members; can access internal-only content
- **Website chatbot** — a floating widget for site visitors; accesses public-facing content

### How does the chatbot answer questions?

The chatbot uses Retrieval-Augmented Generation (RAG):

1. The user's question is converted into an embedding vector.
2. All indexed content chunks for the organization are scored by cosine similarity to the question.
3. The top-matching content chunks are retrieved and included in the AI prompt as context.
4. The AI model generates a response grounded in that context.

The chatbot uses an adaptive retrieval window. Short questions can retrieve a slightly wider set of content, while follow-up refinements use a tighter window to stay focused on the current topic.

### What content does the chatbot use?

The chatbot draws from any indexed content assigned to the appropriate audience:

- pages and docs pages
- blog posts
- homepage sections
- about page content
- externally synced documents from GitHub, Confluence, or Notion

Each piece of content can be assigned to: internal chatbot only, public chatbot only, or both.

## Chatbot Widget Settings

### What chatbot widget settings are available?

You can configure:

- **Widget title** — displayed in the chat header
- **Greeting message** — shown when the chat opens
- **Placeholder text** — hint text in the input field
- **Widget position** — bottom-right or bottom-left of the page
- **Accent color** — hex color for the widget theme
- **System prompt** — instructions to the AI about its role and behavior

### Where are widget settings managed?

In Chatbot Settings under the organization settings area.

## Chatbot Knowledge Base

### How is content indexed for the chatbot?

When you sync the chatbot index, WebSwift reads your enabled content (pages, blogs, homepage sections, about page) and stores it as indexed documents. Each document is assigned a content embedding used for retrieval.

### What are the sync options?

From Chatbot Settings you can:

- **Sync** — ingest new or changed content since last sync
- **Resync** — force re-embed all documents even if content has not changed
- **Clear Index** — remove all indexed documents and embeddings

### What does the sync audience setting do?

When syncing, you can target which chatbot the content is prepared for:

- **Auto (source-aware)** — uses each document's own audience assignment
- **Internal** — marks all synced documents for the internal chatbot only
- **External/Public** — marks all synced documents for the website chatbot only
- **Both** — makes all synced documents available to both chatbots

### What is the embedding quota?

Plans may cap the maximum number of active vector embeddings. If the quota is reached, new embeddings are blocked until you upgrade or clear existing ones. After clearing the index, resyncing will reindex within the new quota.

## External Content Connectors

### What are external content connectors?

External connectors let you sync content from third-party knowledge sources into WebSwift. Depending on the connector flow you use, that content can enrich the chatbot index, publish website docs pages, or both.

### Which connectors are supported?

- **GitHub** — sync markdown, MDX, and plain-text documentation files from one or more repositories
- **Confluence** — sync selected spaces and page trees from your Atlassian Confluence site
- **Notion** — sync selected pages and database entries from your Notion workspace

### How do I add a connector?

WebSwift now separates connector setup by purpose:

- **Documentation → Documentation Source Connectors** for GitHub website docs publishing
- **Chatbot Settings → Embedding Source Connectors** for GitHub, Confluence, and Notion embeddings

Open the matching section for your goal, expand the connector card, enter credentials and scope, then save. You can then sync the source. GitHub docs-publishing changes can also trigger an automatic re-sync so website docs pages and navigation rebuild from the saved settings.

### Which page should I use for docs publishing vs embeddings?

Use these rules:

- choose **Documentation** when you want GitHub files to become website docs pages
- choose **Chatbot Settings** when you want external content indexed for retrieval and chatbot answers
- use a GitHub source in **both** destinations only when you intentionally want website docs and embeddings from the same repository

### Can I have multiple sources from the same provider?

Yes. Each saved source has a name, so you can add multiple GitHub repositories, multiple Confluence spaces, or multiple Notion databases as separate named sources.

### What credentials does each connector need?

- **GitHub** — a GitHub Personal Access Token with repository read access (required for private repos; optional for public repos)
- **Confluence** — your Confluence site URL (e.g. `https://company.atlassian.net`), your account email address, and an Atlassian API token
- **Notion** — a Notion integration token (`secret_...`) with access granted to the pages or databases you want to sync

### How do I scope which content is synced?

Each connector has scope controls:

- **GitHub**: include/exclude file paths, file extensions (default `.md`, `.mdx`, `.txt`), and per-repo file limits
- **Confluence**: include only pages whose title starts with a given prefix, or exclude pages by title prefix; set per-space page limits
- **Notion**: list specific page IDs and/or database IDs; set per-database page limits

### What sync schedules are available?

Each connector source can be set to sync:

- **Manual** — only when you click Sync Now
- **Hourly** — approximately every hour when the scheduled sync runner is active
- **Daily** — approximately every 24 hours

### What happens to stale content when I resync?

On each sync run, any previously indexed chunks that no longer exist in the source are automatically removed from the index. This keeps the chatbot's knowledge base consistent with the current state of your external content.

If the source is also publishing website docs, stale imported docs pages and connector-owned navigation links are removed at the same time.

### Do docs-only GitHub imports create embeddings?

No. When a GitHub source is configured as **website docs only**, WebSwift publishes docs pages and navigation without generating embeddings for that source.

### What does the sync result message show?

After a sync you will see a summary such as:

> Synced 12 file(s), fetched 12 document(s), indexed 38 chunk(s). Documents — created: 30, updated: 5, unchanged: 3, deleted: 2. Website docs — created: 4, updated: 2, unchanged: 6, deleted: 1. Embeddings — embedded: 35, skipped: 3, failed: 0.

- **Files synced** — raw files or pages retrieved from the source
- **Documents fetched** — files/pages successfully downloaded and parsed
- **Chunks indexed** — total chunks produced after splitting (one document may produce many chunks)
- **Created / Updated / Unchanged / Deleted** — document-level upsert summary
- **Website docs** — imported docs pages created, updated, left unchanged, or removed from the public site
- **Embedded / Skipped / Failed** — embedding generation summary

## Content Chunking

### What is content chunking?

Chunking splits large documents into smaller overlapping pieces before embedding. Each chunk becomes its own indexed entry. This improves retrieval quality because a short, focused question can match a relevant chunk even when the full document covers many topics.

### What are the chunk settings?

Each connector source has two configurable values:

- **Chunk Size (chars)** — maximum character length of each chunk. Range: 400–6000. Recommended default: **1200**.
- **Chunk Overlap (chars)** — how many characters from the end of one chunk are repeated at the start of the next. Range: 0–2000. Must be less than chunk size. Recommended default: **200**.

### Why does overlap help?

Overlap ensures that context spanning a chunk boundary is not lost. A sentence or idea that falls at the edge of one chunk will appear again in the next, preserving continuity for the retrieval model.

### How does the chunk splitter work?

The splitter prefers natural text boundaries. When approaching the end of a chunk window, it looks for:

1. A newline break in the final portion of the window
2. A space (word boundary) if no newline is found
3. A hard character cut as a last resort

This produces cleaner chunks that align with paragraph or sentence boundaries rather than cutting arbitrarily mid-word.

### What chunk size is recommended?

**1200 chars / 200 overlap** is a good starting point for most documentation. For dense technical content with long paragraphs, consider 1500–2000 chars. For short FAQ-style content, 600–800 chars may give more precise retrieval.

### Do chunk settings affect all providers?

Yes. Chunk size and overlap are set per connector source and apply regardless of whether the source is GitHub, Confluence, or Notion.

## Blog AI Settings

### How do I control blog AI generation?

Go to **Blog → Settings** (or `/blogs/settings/`) to manage per-organization AI toggles:

- **AI Image Generation** — enable/disable DALL-E 3 hero image generation for blog posts
- **AI Video Generation** — enable/disable AI-powered GIF and video generation for blog posts

These toggles work alongside your billing plan. Both the org toggle and the plan must allow a feature for it to be available.

### Why is blog AI generation blocked even though my plan includes it?

Check your **Blog Settings** page. The per-org AI toggles may be disabled. An admin or owner must enable them for AI generation to work.

## Why AI Tools May Be Missing

### Problem: AI tools are missing or blocked

Likely causes:

- your plan does not include that AI feature
- your organization AI settings are not configured
- the platform AI provider is not available

### Why might the chatbot not be available?

Common reasons:

- your plan does not include the chatbot feature
- the chatbot is disabled in settings
- organization AI access is restricted
- embeddings or content context have not been prepared yet

### Problem: Chatbot is not showing on the website

Likely causes:

- chatbot is disabled
- plan does not include website chatbot
- organization chatbot settings are incomplete

### Problem: External connector sync fails

Likely causes:

- credentials are missing or incorrect (check token, email, base URL)
- the token does not have read access to the intended repository, space, or page
- the source has been deactivated (toggle is off)
- a network or API rate-limit error occurred (retry after a few minutes)

### Problem: Chatbot gives outdated answers after I updated my content

Run a Sync or Resync from Chatbot Settings. For external connector sources, click Sync Now on the relevant source. If content still looks stale, use Resync to force all embeddings to regenerate.
