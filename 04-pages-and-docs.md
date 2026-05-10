<!--
PAGE TYPE: docs
PAGE TITLE: Pages and Docs
STATUS: published
IS_ENABLED: true
SECTIONS: Organization Settings Overview | Page Types | Docs Pages | Docs Import Automation | Connector Locations | Landing Pages | Rich Text Editing
-->

# Pages and Docs

## Organization Settings Overview

### What can I manage in organization settings?

Depending on your role and plan, settings may include:

- general profile information
- branding and colors
- homepage
- about page
- pages and docs
- navigation
- domain
- members
- apps and tools
- messaging configuration
- AI models and AI usage
- chatbot settings
- campaigns
- billing

### Can I change my organization slug from general settings?

No. Slug changes are not typically supported from the standard general settings screen.

## Page Types

### What page types are available?

WebSwift supports these main page types:

- content
- products
- services
- gallery
- landing
- docs

## Docs Pages

### What are docs pages for?

Docs pages are ideal for:

- knowledge bases
- product documentation
- onboarding guides
- structured help content

### Can I edit docs in rich text?

Yes. Docs support rich editing and also support workflows for markdown import or inline docs editing, depending on the page setup.

### Do docs pages support previous and next navigation?

Yes. Docs pages can be linked into a sequential reading flow so visitors can move between related pages with previous and next navigation.

## Docs Import Automation

### Can WebSwift create docs pages from my GitHub repository?

Yes. The GitHub connector can optionally turn repository markdown files into website docs pages instead of using them only for chatbot knowledge-base embeddings.

### What does automated docs import create?

Depending on your settings, WebSwift can automatically create:

- docs pages from supported markdown files
- previous and next links between imported docs pages
- an optional index page for the full docs set
- optional grouped index pages by top-level folder
- navigation links pointing to the imported docs

### Can I control whether GitHub docs go to the chatbot, website, or both?

Yes. GitHub import supports three destinations:

- embeddings only
- website docs only
- both embeddings and website docs

### How are imported docs titles and status controlled?

By default, WebSwift uses the markdown heading or file name to name the page and publishes the page when the file is enabled. You can also place a metadata comment block at the top of the markdown file to override values such as page title, status, and sections.

## Connector Locations

### Where do I manage documentation connectors?

WebSwift now separates documentation publishing from chatbot embeddings:

- **Documentation page**: use **Documentation Source Connectors** for website docs publishing
- **Chatbot Settings**: use **Embedding Source Connectors** for chatbot retrieval and embeddings

### Can I publish website docs without generating embeddings?

Yes. On the Documentation page, the docs connector flow is focused on website publishing. GitHub sources added there are treated as website docs sources, not embeddings-only sources.

### Which connector types can publish website docs pages?

At the moment, website docs publishing is centered on the **GitHub** connector flow. Confluence and Notion remain embedding-focused knowledge sources.

## Landing Pages

### Can I create landing pages?

Yes. Landing pages support section-based layouts such as:

- hero
- cards
- testimonials
- FAQ
- CTA
- stats
- gallery
- pricing
- and more

## Rich Text Editing

Docs and content pages use a rich-text editor. Images and media can be embedded through the authenticated upload endpoint. SEO-relevant fields like title, description, and slug are supported across all content types.
