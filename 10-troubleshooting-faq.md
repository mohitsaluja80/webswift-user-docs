    <!--
    PAGE TYPE: docs
    PAGE TITLE: Troubleshooting and FAQ
    STATUS: published
    IS_ENABLED: true
    SECTIONS: Security and Privacy | Common Problems | Frequently Asked Questions
    -->

    # Troubleshooting and FAQ

    ## Security and Privacy

    ### How is tenant data separated?

    Each organization is treated as an isolated workspace with organization-scoped data handling and tenant-aware request routing.

    ### Does WebSwift support secure authentication?

    Yes. The platform supports secure session auth and OAuth integrations, along with standard Django security protections.

    ### Are admin/platform settings separate from my organization settings?

    Yes. Platform-level settings such as some domain, SSL, or SaaS-wide features are managed separately from normal organization settings.

    ## Common Problems

    ### Problem: I cannot access a setting

    Likely causes:

    - insufficient role or permissions
    - feature not included in your plan
    - feature disabled for your organization

    ### Problem: I cannot add a custom domain

    Likely causes:

    - your plan does not include custom domains
    - DNS records are not configured correctly
    - verification has not completed

    ### Problem: AI tools are missing or blocked

    Likely causes:

    - your plan does not include that AI feature
    - your organization AI settings are not configured
    - the platform AI provider is not available

    ### Problem: Chatbot is not showing on the website

    Likely causes:

    - chatbot is disabled
    - plan does not include website chatbot
    - organization chatbot settings are incomplete

    ### Problem: Messages or campaigns are not sending

    Likely causes:

    - provider credentials are missing
    - sending limits are reached
    - template or campaign is incomplete

    ### Problem: Google login shows "Access blocked" or redirect URI mismatch

    Likely causes:

    - callback URL mismatch between platform configuration and Google OAuth app settings
    - login started on one domain but callback configured for another domain
    - outdated provider credentials or missing authorized redirect URI entry

    Recommended fix path:

    1. Confirm the exact redirect URI configured in Google OAuth settings.
    2. Confirm your organization domain and login domain are correct.
    3. Ask support to validate callback-base configuration for your environment.

    ## Frequently Asked Questions

    ### Question: How do I create a workspace?

    Answer: Sign up, verify your email if required, then create an organization. That organization becomes your workspace for content, leads, settings, and billing.

    ### Question: How do I publish a blog post?

    Answer: Go to the blog area, create a post, write content, save as draft or publish when ready.

    ### Question: How do I connect a custom domain?

    Answer: Open domain settings, add the domain, update the required DNS records, verify the domain, then complete SSL setup or use platform automation.

    ### Question: Why can't I use a custom domain?

    Answer: The most common reason is that your billing plan does not include custom domain support.

    ### Question: Can I invite my team?

    Answer: Yes. Owners and privileged admins can invite members by email and assign roles.

    ### Question: Can I change AI models?

    Answer: Yes, where your organization has access to AI model settings and the required providers are configured.

    ### Question: Does WebSwift have a CRM?

    Answer: Yes. Contacts, leads, notes, callbacks, tasks, templates, and campaigns are part of the messaging/CRM feature set.

    ### Question: Does WebSwift include a support chatbot?

    Answer: Yes, chatbot functionality is supported, but access depends on plan, configuration, and whether the chatbot is enabled for the organization.

    ### Question: Why does Google sign-in fail with "Access blocked"?

    Answer: This usually means redirect URI or callback-domain configuration is inconsistent. Verify authorized redirect URIs in your provider console and contact support to validate callback-base settings for your environment.
