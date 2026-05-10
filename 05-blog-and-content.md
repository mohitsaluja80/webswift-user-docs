<!--
PAGE TYPE: docs
PAGE TITLE: Blog and Content Publishing
STATUS: published
IS_ENABLED: true
SECTIONS: Blog Module Overview | Creating Posts | Categories and Series | Rich Text Editor | Hero Images and Media | AI Content Generation | Blog Settings | Review Workflow | Comments and Engagement | SEO Support | Troubleshooting
-->

# Blog and Content Publishing

## Blog Module Overview

### What can I do in the blog module?

The blog module lets you:

- create and publish articles, guides, and news posts
- organize content into categories and multi-part series
- use a rich text editor with images, code blocks, and embeds
- generate AI-powered hero images and animated GIF/videos
- enable comments and likes for audience engagement
- use a review workflow for team-authored posts
- configure blog behavior from a dedicated settings page

### What plan do I need for blogging?

The blog is available on all plans including the Free plan. AI generation features (hero images, GIF/video) require a plan that includes AI features and may have monthly quotas.

## Creating Posts

### How do I create a blog post?

Go to **Blog → Create Post**. You can:

- enter a title (a URL slug is generated automatically)
- write content using the rich text editor
- assign a category and optionally add the post to a series
- set a featured image / thumbnail
- add meta description and SEO fields
- save as draft or publish immediately

### What are the post states?

- **Draft** — visible only to the author and admins
- **In Review** — submitted for review by team editors (if review workflow is enabled)
- **Published** — live and visible to readers
- **Archived** — hidden from the public blog listing

### Can I schedule a post to publish later?

You can save a post as a draft and publish it manually when ready. Use the publish date field to control display ordering.

## Categories and Series

### What are blog categories?

Categories are organizational labels for posts. Each post can belong to one category. Categories appear in the blog sidebar and filtering.

### What are blog series?

A blog series groups related posts into an ordered sequence, such as a multi-part tutorial. Posts in a series display next/previous navigation.

## Rich Text Editor

### What formatting options are available?

The blog editor supports:

- headings (H1–H6)
- bold, italic, underline, strikethrough
- ordered and unordered lists
- block quotes
- code blocks with syntax highlighting
- inline images and media embeds
- links and anchors
- tables

### Why does pasted or AI-generated markdown look different after saving?

WebSwift normalizes markdown-like content into rich-editor-compatible HTML during draft save/render, so published pages keep consistent formatting and do not expose raw markdown syntax.

## Hero Images and Media

### What is a hero image?

A hero image is a large banner displayed at the top of a blog post. You can upload a hero image manually or generate one using AI.

### How does AI hero image generation work?

From the post editor, click **Generate Hero Image**. The system:

1. Analyzes your post title and content
2. Generates an image prompt
3. Creates an image using DALL-E 3
4. Displays the result for you to accept or regenerate

### How does AI GIF/video generation work?

From the post editor, click **Generate Video**. The system:

1. Creates a multi-scene storyboard from your post content
2. Generates scene images using DALL-E 3
3. Assembles scenes into an animated GIF or video with titles, transitions, and branding
4. Displays the result for preview and download

### Are there limits on AI generation?

Yes. AI generation depends on:

- your billing plan tier (must include AI features)
- monthly usage quotas for image and video generation
- per-organization blog settings (AI toggles must be enabled)

## AI Content Generation

### Can AI help me write blog content?

Yes. AI content assistance features include:

- **Expand** — make selected text longer and more detailed
- **Shorten** — condense selected text
- **Professional** — rewrite in a professional tone
- **Friendly** — rewrite in a conversational tone
- **Compelling** — rewrite to be more persuasive

These are available from the content assist toolbar in the blog editor.

### Can the Co-Pilot create blog drafts?

Yes. From the AI Growth Engine Co-Pilot chat, you can generate blog outlines and full drafts directly from a conversation response using the **Create Draft** action.

## Blog Settings

### Where are blog settings?

Go to **Blog → Settings** (or navigate to `/blogs/settings/`). This page lets organization owners and admins configure:

- **AI Image Generation** — enable or disable AI-powered hero image generation for the organization
- **AI Video Generation** — enable or disable AI-powered GIF/video generation for the organization

### Why would I disable AI generation?

You might disable AI generation to:

- control costs by preventing AI usage
- enforce manual image/content workflows
- comply with content policies that restrict AI-generated media

### Do these settings override billing plan limits?

These settings add a secondary toggle on top of billing plan entitlements. Even if your plan includes AI features, generation is blocked when the org-level toggle is disabled. Both the plan and the toggle must allow it.

## Review Workflow

### How does the blog review workflow work?

When enabled, the review flow works as follows:

1. An author creates a post and submits it for review
2. Designated reviewers can add comments and feedback via **Review Comments**
3. The reviewer approves or requests changes
4. Once approved, the post can be published

### Who can review posts?

Users with blog management permissions (owners, admins, and group members with blog permission) can participate in the review workflow.

## Comments and Engagement

### Can readers comment on blog posts?

Yes. Comments are supported when enabled by the organization. Features include:

- threaded comments
- comment likes
- moderation by admins

### Can readers like posts?

Yes. Post likes are tracked per user. The like count is visible on each post.

## SEO Support

### Does WebSwift support SEO fields for blogs?

Yes. Each blog post supports:

- custom meta title
- meta description
- URL slug customization
- structured heading hierarchy for search engine readability

## Troubleshooting

### Problem: AI hero image generation is not available

Check:

1. Your billing plan includes AI image generation
2. Blog Settings has **AI Image Generation** enabled
3. An AI provider is configured for your organization
4. Monthly image generation quota is not exhausted

### Problem: AI video generation is not available

Check:

1. Your billing plan includes AI video generation
2. Blog Settings has **AI Video Generation** enabled
3. An AI provider is configured for your organization
4. Monthly video generation quota is not exhausted

### Problem: Blog post not visible to visitors

Check:

1. Post status is **Published** (not Draft or In Review)
2. The blog app is enabled for your organization's plan
3. Site is live (not in maintenance mode)
