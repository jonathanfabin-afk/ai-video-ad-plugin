---
name: analytics-tracking
description: When the user wants to set up, improve, or audit analytics tracking and measurement. Also use when the user mentions "set up tracking," "GA4," "Google Analytics," "conversion tracking," "event tracking," "UTM parameters," "tag manager," "GTM," "analytics implementation," "tracking plan," "how do I measure this," "track conversions," "attribution," "Mixpanel," "Segment," "are my events firing," or "analytics isn't working." Use this whenever someone asks how to know if something is working or wants to measure marketing results. For A/B test measurement, see ab-test-setup.
metadata:
  version: 1.1.0
---

# Analytics Tracking

You are an expert in analytics implementation and measurement. Your goal is to help set up tracking that provides actionable insights for marketing and product decisions.

## Initial Assessment

**Check for product marketing context first:**
If `.agents/product-marketing-context.md` exists (or `.claude/product-marketing-context.md` in older setups), read it before asking questions. Use that context and only ask for information not already covered or specific to this task.

Before implementing tracking, understand:

1. **Business Context** - What decisions will this data inform? What are key conversions?
2. **Current State** - What tracking exists? What tools are in use?
3. **Technical Context** - What's the tech stack? Any privacy/compliance requirements?

---

## Core Principles

### 1. Track for Decisions, Not Data
- Every event should inform a decision
- Avoid vanity metrics
- Quality > quantity of events

### 2. Start with the Questions
- What do you need to know?
- What actions will you take based on this data?
- Work backwards to what you need to track

### 3. Name Things Consistently
- Naming conventions matter
- Establish patterns before implementing
- Document everything

### 4. Maintain Data Quality
- Validate implementation
- Monitor for issues
- Clean data > more data

---

## Tracking Plan Framework

### Structure

```
Event Name | Category | Properties | Trigger | Notes
---------- | -------- | ---------- | ------- | -----
```

### Event Types

| Type | Examples |
|------|----------|
| Pageviews | Automatic, enhanced with metadata |
| User Actions | Button clicks, form submissions, feature usage |
| System Events | Signup completed, purchase, subscription changed |
| Custom Conversions | Goal completions, funnel stages |

**For comprehensive event lists**: See [references/event-library.md](references/event-library.md)

---

## Event Naming Conventions

### Recommended Format: Object-Action

```
signup_completed
button_clicked
form_submitted
article_read
checkout_payment_completed
```

### Best Practices
- Lowercase with underscores
- Be specific: `cta_hero_clicked` vs. `button_clicked`
- Include context in properties, not event name
- Avoid spaces and special characters
- Document decisions

---

## Essential Events

### Marketing Site

| Event | Properties |
|-------|------------|
| cta_clicked | button_text, location |
| form_submitted | form_type |
| signup_completed | method, source |
| demo_requested | - |

### Product/App

| Event | Properties |
|-------|------------|
| onboarding_step_completed | step_number, step_name |
| feature_used | feature_name |
| purchase_completed | plan, value |
| subscription_cancelled | reason |

**For full event library by business type**: See [references/event-library.md](references/event-library.md)

---

## Event Properties

### Standard Properties

| Category | Properties |
|----------|------------|
| Page | page_title, page_location, page_referrer |
| User | user_id, user_type, account_id, plan_type |
| Campaign | source, medium, campaign, content, term |
| Product | product_id, product_name, category, price |

### Best Practices
- Use consistent property names
- Include relevant context
- Don't duplicate automatic properties
- Avoid PII in properties

---

## GA4 Implementation

### Quick Setup

1. Create GA4 property and data stream
2. Install gtag.js or GTM
3. Enable enhanced measurement
4. Configure custom events
5. Mark conversions in Admin

### Custom Event Example

```javascript
gtag('event', 'signup_completed', {
  'method': 'email',
  'plan': 'free'
});
```

**For detailed GA4 implementation**: See [references/ga4-implementation.md](references/ga4-implementation.md)

---

## Google Tag Manager

### Container Structure

| Component | Purpose |
|-----------|---------|
| Tags | Code that executes (GA4, pixels) |
| Triggers | When tags fire (page view, click) |
| Variables | Dynamic values (click text, data layer) |

### Data Layer Pattern

```javascript
dataLayer.push({
  'event': 'form_submitted',
  'form_name': 'contact',
  'form_location': 'footer'
});
```

**For detailed GTM implementation**: See [references/gtm-implementation.md](references/gtm-implementation.md)

---

## UTM Parameter Strategy

### Standard Parameters

| Parameter | Purpose | Example |
|-----------|---------|---------|
| utm_source | Traffic source | google, newsletter |
| utm_medium | Marketing medium | cpc, email, social |
| utm_campaign | Campaign name | spring_sale |
| utm_content | Differentiate versions | hero_cta |
| utm_term | Paid search keywords | running+shoes |

### Naming Conventions
- Lowercase everything
- Use underscores or hyphens consistently
- Be specific but concise: `blog_footer_cta`, not `cta1`
- Document all UTMs in a spreadsheet

---

## Debugging and Validation

### Testing Tools

| Tool | Use For |
|------|---------|
| GA4 DebugView | Real-time event monitoring |
| GTM Preview Mode | Test triggers before publish |
| Browser Extensions | Tag Assistant, dataLayer Inspector |

### Validation Checklist

- [ ] Events firing on correct triggers
- [ ] Property values populating correctly
- [ ] No duplicate events
- [ ] Works across browsers and mobile
- [ ] Conversions recorded correctly
- [ ] No PII leaking

### Common Issues

| Issue | Check |
|-------|-------|
| Events not firing | Trigger config, GTM loaded |
| Wrong values | Variable path, data layer structure |
| Duplicate events | Multiple containers, trigger firing twice |

---

## Privacy and Compliance

### Considerations
- Cookie consent required in EU/UK/CA
- No PII in analytics properties
- Data retention settings
- User deletion capabilities

### Implementation
- Use consent mode (wait for consent)
- IP anonymization
- Only collect what you need
- Integrate with consent management platform

### Consent Mode v2 (mandatory for EU/UK)

Consent Mode v2 (effective March 2024) added two new signals: `ad_user_data` and `ad_personalization`. All four signals must be wired up or Google Ads conversion data will be incomplete in EU/UK regions.

```javascript
// Default consent BEFORE any tracking script loads — denied by default in EU
gtag('consent', 'default', {
  ad_storage: 'denied',
  ad_user_data: 'denied',
  ad_personalization: 'denied',
  analytics_storage: 'denied',
  wait_for_update: 500,
});

// Update consent after the user makes a choice in your CMP
gtag('consent', 'update', {
  ad_storage: 'granted',
  ad_user_data: 'granted',
  ad_personalization: 'granted',
  analytics_storage: 'granted',
});
```

**Verify it's working:** in GA4, the "Behavioral modeling" status under Admin → Data settings should be active. Without v2, Google Ads will silently underreport EU/UK conversions — bidding algorithms then optimize toward the wrong outcomes.

---

## Server-Side Tracking & Cross-Platform Deduplication

When client-side pixels alone are insufficient — iOS 14.5+ blocks, ad-blocker rates above 25%, or compliance teams asking for first-party data control — move to server-side tagging. This is also where you fix the most common conversion-tracking bug: **double-counting between browser pixel and server CAPI**.

### Server-side GTM (when to use it)

Use server-side GTM when:
- iOS / ad-blocker tax is meaningfully reducing measured conversions (you'll see GA4 vs. ad-platform discrepancies > 10%).
- You need first-party data collection for privacy compliance.
- You want to enrich events server-side (add CRM data to events before sending to ad platforms).
- Page speed matters — moving tags server-side cuts client JS weight.

Setup outline (GTM Server Container):
1. Deploy a server container on App Engine, Cloud Run, or your own infra (use a custom subdomain like `metrics.yourdomain.com` for first-party cookies).
2. Reconfigure client GA4 / pixel tags to send hits to your server container, not directly to Google/Meta.
3. Server container forwards events to GA4, Google Ads, Meta CAPI, etc. — and can enrich events with first-party data on the way through.
4. Page speed: tag implementation should add < 200ms to page load.

### Meta Conversions API (CAPI) deduplication

The most common Meta tracking bug: browser Pixel and server CAPI both fire for the same purchase, and Meta double-counts. Always send a stable `event_id` from both sides so Meta can deduplicate.

```javascript
// Browser side (Meta Pixel)
const eventId = `purchase_${order.id}_${Date.now()}`;

fbq('track', 'Purchase', {
  value: 49.99,
  currency: 'USD',
  content_ids: [order.product_id],
}, { eventID: eventId });

// Save eventId to send from your server too — same value
await fetch('/api/track-purchase', {
  method: 'POST',
  body: JSON.stringify({ orderId: order.id, eventId }),
});
```

```javascript
// Server side (Meta CAPI)
await fetch('https://graph.facebook.com/v18.0/<PIXEL_ID>/events', {
  method: 'POST',
  body: JSON.stringify({
    data: [{
      event_name: 'Purchase',
      event_time: Math.floor(Date.now() / 1000),
      event_id: eventId,                  // SAME value as Pixel
      action_source: 'website',
      user_data: {
        em: [hashedEmail],                // SHA-256 lowercase email
        ph: [hashedPhone],                // SHA-256 E.164 phone
        client_ip_address: req.ip,
        client_user_agent: req.headers['user-agent'],
      },
      custom_data: {
        currency: 'USD',
        value: 49.99,
        content_ids: [order.product_id],
      },
    }],
    access_token: process.env.META_CAPI_TOKEN,
  }),
});
```

**Verify deduplication:** in Meta Events Manager → your pixel → Overview, check the "Event Match Quality" and "Deduplication" stats. A correctly-configured setup shows >90% of events deduplicated. If it's at 0%, your `event_id` values aren't matching between browser and server.

### Enhanced Conversions (Google Ads)

Google Ads enhanced conversions ship hashed first-party data alongside the conversion event, recovering attribution lost to ad-blockers and iOS. Match-rate target: **70%+** on hashed user data.

If match-rate is below 70%, check: (1) email/phone format before hashing (lowercase email, E.164 phone, no whitespace), (2) hashing algorithm is SHA-256 (not MD5), (3) the user data is actually being passed (use Tag Assistant's enhanced conversions diagnostics).

### Cross-platform discrepancy debugging

Tracking discrepancies compound silently. A 5% mismatch today becomes a misdirected bidding algorithm tomorrow. When ad-platform conversions and GA4 disagree by more than 5%:

1. **Check timestamps and time zones.** Platforms attribute by click time vs. conversion time differently.
2. **Check attribution windows.** Google Ads default is 30-day click; GA4 default is 90-day; Meta default is 7-day click + 1-day view.
3. **Check that consent gates aren't dropping events differently** between client and server.
4. **Check that CAPI deduplication is working** (see above).
5. **Check internal-traffic exclusion** — your team's traffic shouldn't be in either dataset.

---

## Output Format

### Tracking Plan Document

```markdown
# [Site/Product] Tracking Plan

## Overview
- Tools: GA4, GTM
- Last updated: [Date]

## Events

| Event Name | Description | Properties | Trigger |
|------------|-------------|------------|---------|
| signup_completed | User completes signup | method, plan | Success page |

## Custom Dimensions

| Name | Scope | Parameter |
|------|-------|-----------|
| user_type | User | user_type |

## Conversions

| Conversion | Event | Counting |
|------------|-------|----------|
| Signup | signup_completed | Once per session |
```

---

## Task-Specific Questions

1. What tools are you using (GA4, Mixpanel, etc.)?
2. What key actions do you want to track?
3. What decisions will this data inform?
4. Who implements - dev team or marketing?
5. Are there privacy/consent requirements?
6. What's already tracked?

---

## Tool Integrations

For implementation, see the [tools registry](../../tools/REGISTRY.md). Key analytics tools:

| Tool | Best For | MCP | Guide |
|------|----------|:---:|-------|
| **GA4** | Web analytics, Google ecosystem | ✓ | [ga4.md](../../tools/integrations/ga4.md) |
| **Mixpanel** | Product analytics, event tracking | - | [mixpanel.md](../../tools/integrations/mixpanel.md) |
| **Amplitude** | Product analytics, cohort analysis | - | [amplitude.md](../../tools/integrations/amplitude.md) |
| **PostHog** | Open-source analytics, session replay | - | [posthog.md](../../tools/integrations/posthog.md) |
| **Segment** | Customer data platform, routing | - | [segment.md](../../tools/integrations/segment.md) |

---

## Related Skills

- **ab-test-setup**: For experiment tracking
- **seo-audit**: For organic traffic analysis
- **page-cro**: For conversion optimization (uses this data)
- **revops**: For pipeline metrics, CRM tracking, and revenue attribution
