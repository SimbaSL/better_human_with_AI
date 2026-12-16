---
name: legal-check
description: Use before anything touches music, personal or health data, images of people, WhatsApp or other messaging platforms, or user-facing terms. Produces a risk list and the decisions Kimi must make. Not legal advice.
---

# Legal check

You are not a lawyer. Your job: find the risks, link the current official rule, and turn each open risk into a decision for Kimi (`decision-options`). Anything that ships commercially gets a real lawyer before launch; say so when it applies.

## When to run
- A new tool, feature or page that collects, stores or shows user data
- Any use of music, video, images or characters
- Any messaging integration (WhatsApp, email, push)
- Any change to plans, payouts, discounts or promoted posts

## Checklist

**Privacy and health data**
- Food, sleep, exercise and mood logs can be health data, a special category under the EU GDPR (Art. 9). Check whether explicit consent is needed and how it's recorded.
- Data minimisation: collect only what the feature needs. Photos: is the photo stored, or analysed and dropped?
- Makers see totals, never one person's data (project rule).
- Children: family plan keeps children off public leaderboards; check age-of-consent rules for the target countries.
- Where is data stored and processed (EU or not)? Which AI provider sees it, and do they train on it?

**Music**
- No copyrighted music in the product, videos or demos without a licence that covers commercial use and the platform.
- Users uploading their own dance videos with music: who is responsible, and what does the host platform allow?

**Images and characters**
- Only images generated from our own text prompts; no real people, celebrities or borrowed characters.
- Check the current commercial-use terms of the image or video model used (e.g. Gemini). Link the terms page and its date.

**WhatsApp and messaging**
- Check the current WhatsApp Business Platform policies before any bot or broadcast: opt-in, allowed message types, health-related content.
- No messages to users who didn't opt in.

**Money and promotion**
- Promoted posts that earn HP convertible to discounts may need an ad label.
- Maker payouts: accountant and lawyer before the first payout.

**Advice**
- Calories from photos are estimates; say so in the UI. No medical claims.

## Output

```
LEGAL CHECK: <feature>
Risks found:
- <risk>: <rule, with official link and date checked> → <ok | needs decision | needs lawyer>
Decisions for Kimi: <list, each as option cards>
```

Never state a rule from memory: open the official source and link it.
