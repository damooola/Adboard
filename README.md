# Adboard

A web prototype where people discover sponsored ads and collect simulated airtime/data rewards. Businesses can save local campaign drafts.

## Run

Requires Node.js 20 or newer. No dependencies to install.

```sh
npm run dev
```

Open http://localhost:5173. Use `PORT=5174 npm run dev` to select another port.

```sh
npm run check
npm test
```

## Implemented

- Responsive discovery board inspired by HeyClicky's playful desktop windows.
- Interest selection and category filtering.
- Timed ad creative previews with simulated rewards, one reward per ad on this device.
- Demo balance, reward history, and an explanation of future redemption.
- Advertiser form with creative message, audience, budget and goal; saved local drafts.
- Browser localStorage for interests, rewards and campaigns.

All brands and ad creatives are fictional demo content. The timed preview is not a real video player. Rewards have no cash value. No authentication, backend, real payments, reward delivery, campaign delivery or conversion reporting exists. Local state is editable and is not secure reward verification. Data stays in this browser; clearing site storage resets the demo.

Fonts use Google Fonts with local fallbacks. The prototype otherwise uses no external assets or services.

## Project context

Read AGENTS.md, PLAN.md, STATUS.md, DECISIONS.md, and HANDOFF.md before working. This is separate from vault-mobile-2. Version control uses a local Git repository on the `main` branch.
