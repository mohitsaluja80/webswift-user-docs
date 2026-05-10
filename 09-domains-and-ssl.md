<!--
PAGE TYPE: docs
PAGE TITLE: Domains and SSL
STATUS: published
IS_ENABLED: true
SECTIONS: Custom Domains | Domain Verification | SSL Support | DNS Troubleshooting
-->

# Domains and SSL

## Custom Domains

### Can I use a custom domain?

Yes, but custom domain availability depends on your billing plan.

### What if my plan does not include custom domains?

You can still use a platform-managed subdomain if that feature is available.

### Why can't I use a custom domain?

The most common reason is that your billing plan does not include custom domain support.

## Domain Verification

### How do custom domains work?

Typical flow:

1. Add the domain in settings.
2. Update the required DNS records.
3. Verify the domain.
4. Enable SSL or let platform automation provision it.

### How do I connect a custom domain?

Open domain settings, add the domain, update the required DNS records, verify the domain, then complete SSL setup or use platform automation.

## SSL Support

### Does WebSwift support SSL?

Yes. SSL can be managed through platform automation and/or existing wildcard/manual certificate setups.

## DNS Troubleshooting

### What if domain verification fails?

Check:

- A record value
- CNAME target for `www` if used
- DNS propagation delay
- whether your plan includes custom domains
- whether the platform domain settings are configured correctly

### Problem: I cannot add a custom domain

Likely causes:

- your plan does not include custom domains
- DNS records are not configured correctly
- verification has not completed

### Problem: Google login fails after moving to a custom domain

Likely causes:

- authorized redirect URI in your OAuth provider does not match the active callback domain
- login starts on one domain but callback is configured for another

Recommended fix:

1. confirm the exact authorized redirect URI in your provider console
2. confirm your active custom domain and SaaS callback domain are configured consistently
