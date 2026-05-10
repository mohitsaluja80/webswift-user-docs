<!--
PAGE TYPE: docs
PAGE TITLE: Plans and Billing
STATUS: published
IS_ENABLED: true
SECTIONS: Available Plans | What Changes Between Plans | Plan Limits | Upgrading and Downgrading | Trial Periods | Payment Providers | Password Vault and Utilities
-->

# Plans and Billing

## Available Plans

Plans usually include a progression such as:

- Free
- Starter
- Professional
- Enterprise

Canonical plan slugs used by the platform are:

- `free`
- `starter`
- `professional`
- `enterprise`

## What Changes Between Plans

Plans may vary by:

- team-member limits
- custom domain support
- AI limits and AI features
- storage limits
- navigation customization
- group permissions
- API access or advanced workflows

## Plan Limits

### What happens if I hit a plan limit?

You keep your existing content, but creation or expansion of new items may be blocked until you upgrade or free capacity.

## Upgrading and Downgrading

### Can I upgrade or downgrade?

Yes. Subscription changes are supported through billing flows.

### What is the onboarding order for trial or paid plans?

For new trial or paid workspaces, the normal order is:

1. choose a plan
2. choose a template
3. complete payment if you are not starting a trial
4. create the organization

Free plans and trial starts can continue without an immediate payment step.

## Trial Periods

### Which plans can offer a trial?

The exact trial offer depends on how the plan is configured.

- Free plans do not include a trial period.
- Paid plans can show a trial option on the plan-selection screen.
- If a trial is available, the plan card shows the number of trial days directly on the button.

### When does the trial start?

The trial starts when you finish onboarding and create the organization. Selecting the plan alone does not activate the trial.

### What happens after the trial ends?

In the current onboarding flow, when a paid-plan trial ends, the organization moves back to the default free plan unless you complete a paid upgrade before or after trial expiry.

## Currency and Invoices

### Which currency is shown?

Plan pricing and invoices use the currency configured on the billing plan.

Operational default:

- New/default plan setup is standardized to `INR` unless an operator explicitly configures a different currency.

### Why do plans look different across old and new environments?

Plan records are seeded and normalized during deployment. Older environments may have historical overrides, while new environments start from canonical seeded plans.

### Can I download invoices?

Yes. Invoice history supports PDF download.

### Can I email invoices?

Yes. Invoice detail screens support emailing the invoice PDF to a chosen recipient.

## Payment Providers

### Which payment providers are supported?

The active checkout experience depends on how the platform operator configured billing.

Current checkout modes may include:

- **Razorpay** for real payment processing
- **Mock or demo checkout** for test, approval, or non-live environments

You do not choose the payment gateway from the plan screen. WebSwift shows the checkout flow that is active for the environment.

## Password Vault and Utilities

### What utilities are available?

WebSwift includes a tool/app area with utilities such as:

- password vault
- JSON validator
- YAML to JSON conversion
- regex tester
- QR code generator
- UTM builder
- cron generator

### Is the password vault secure?

The platform is designed to store vault data using encryption and access-control rules. Access is governed by vault visibility and user permissions.
