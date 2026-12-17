# Decisions

## 2026-12-17
- Working product name: Adboard. Domain and trademark availability are unverified.
- Keep this project separate from vault-mobile-2.
- Build for the web; Flutter is not planned. Specific framework remains undecided.
- Maintain project context in repository files shared by Codex and Claude.
- Prototype rewards are simulated; real airtime/data delivery is future work.

## Product direction
- Match ads using declared interests and meaningful engagement signals.
- Viewing rewards must not require purchasing or clicking through.
- Direct advertiser-funded campaigns are the proposed funding model, not yet validated.

## Prototype implementation — 2026-12-17
- Use dependency-free HTML, CSS and JavaScript with a Node.js local static server for the first prototype. This is a reversible prototype choice; a production framework/backend remains open.
- Use HeyClicky as visual inspiration: playful window chrome, tactile panels and friendly copy. Adboard uses its own sage, paper and peach noticeboard design, with original CSS creatives.
- Start with Nigerian naira demo rewards; this is a presentation assumption, not a validated market or payout decision.
- Store prototype interests, reward history and campaign drafts in browser localStorage. Never rely on this for real funding or reward eligibility.
- Simulate viewing with visible-tab countdowns on static demo creatives. One reward per demo ad per local browser state; no real video validation.
- Advertiser campaigns are saved drafts only. Reporting and campaign delivery remain unimplemented rather than displaying invented live metrics.

## Repository visibility — 2026-12-17
- User approved publishing this prototype and its shared project records in the public GitHub repository https://github.com/damooola/Adboard.
