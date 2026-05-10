<!--
PAGE TYPE: docs
PAGE TITLE: Feature Map by App
STATUS: published
IS_ENABLED: true
SECTIONS: Purpose | Website Features | Team and Operations Features | AI Features | Utilities and Assessments
-->

# Feature Map by App

## Purpose

This guide maps customer-visible WebSwift features to the product areas where they live. Use it when you know what you want to do but do not know which part of the platform owns it.

## Website Features

### Website structure and branding

Use these areas:

- `Homepage` for the main landing page sections
- `About` for the about page content
- `Pages and Docs` for custom pages, documentation pages, product pages, and service pages
- `Blog` for articles and news posts
- `Domains and SSL` for custom domain setup

### Blog publishing

Use `Blog` when you want to:

- create or edit blog posts
- organize content into categories and series
- generate AI hero images or GIF/videos for posts
- configure blog AI settings (enable/disable AI generation)
- use the review workflow for team-authored content

### Documentation pages

Use `Pages and Docs` when you want to:

- create knowledge base or documentation pages
- control whether a docs page is for internal chatbot use, public chatbot use, or both

## Team and Operations Features

### Organization and team management

Use these areas:

- `Account and Organization` for workspace setup
- `Email (SMTP)` for custom outbound email settings for your organization
- `Team and Permissions` for members, roles, and group-based permissions (including blog, messaging, social, assessment, password vault, and page permissions)
- `Plans and Billing` for plan changes, invoices, and billing history

### Billing and invoices

Use `Plans and Billing` when you want to:

- compare plans
- pay for a paid plan
- review invoices
- download invoice PDFs
- email an invoice PDF to a recipient

For paid onboarding, the order is:

1. choose a plan
2. choose a template
3. complete payment
4. create the organization

## AI Features

### AI content tools

Use `AI Features` and page/blog editing screens when you want to:

- generate website or page copy
- improve or expand content
- use AI writing assistance

### Chatbots

WebSwift has two main chatbot surfaces:

- internal chatbot for team/copilot usage
- public website chatbot for visitors

Documentation pages can be labeled so they are used by:

- internal chatbot only
- public chatbot only
- both chatbots

If chatbot content looks outdated or incorrect, use chatbot settings to:

- sync content
- resync and force-refresh embeddings
- clear indexed data

### Chatbot external knowledge sources

Use these areas when you want to add knowledge from outside your website:

- `Documentation → Documentation Source Connectors` when you want GitHub content to become website docs pages
- `Chatbot Settings → Embedding Source Connectors` when you want external content indexed for retrieval

Embedding connectors support:

- **GitHub connector** — index markdown and documentation files from one or more repositories
- **Confluence connector** — index selected spaces and page trees from your Atlassian site
- **Notion connector** — index selected pages and databases from your Notion workspace

Each embedding connector source has configurable:

- credentials and scope (repos, spaces, page IDs)
- chunk size and overlap for retrieval quality tuning
- audience targeting (internal, public, or both chatbots)
- sync schedule (manual, hourly, daily)

Documentation connectors are more docs-focused. They are used to publish website docs pages and navigation from GitHub sources.

## AI Social Engine Features

### Social media management

Use `Social` (standalone app, separate from CRM) when you want to:

- connect social platform accounts (LinkedIn, Twitter/X, Facebook, Instagram, TikTok, YouTube, Threads, WhatsApp)
- create and schedule social posts
- run social campaigns with A/B testing
- view social post analytics

AI Social Engine requires a Professional or Enterprise plan.

## Utilities and Assessments

### App Store tools

Use `App Store` for utilities such as:

- password vault
- conversion and generator tools
- other enabled utility apps

### Assessments

Use `Assessments` when you want to:

- run skill or evaluation workflows
- invite users to complete assessments
- review assessment outcomes