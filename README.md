# Kovra Docs

Mintlify-powered docs for [kovra.xyz](https://kovra.xyz).

## Local preview

```bash
# Install Mintlify CLI (once):
npm i -g mintlify

# Preview locally at http://localhost:3000:
cd docs-site
mintlify dev
```

## Deploy

Docs auto-deploy on push to `main` when the Mintlify GitHub app is installed on this repo.

Production URL: `docs.kovra.xyz` (configure the subdomain in the Mintlify dashboard).

## Structure

```
docs-site/
  mint.json             Site config + navigation
  introduction.mdx      Landing page
  quickstart.mdx        5-minute install guide
  features/             Per-feature deep dives
    guard.mdx
    desk.mdx
    rise.mdx
    automod.mdx
    starboard.mdx
    verification.mdx
    anti-nuke.mdx
  dashboard/            Dashboard UX tours
    overview.mdx
    moderation.mdx
  billing/              Pricing + upgrade flow
    plans.mdx
    upgrading.mdx
    agency-addon.mdx
  legal/                Summaries; canonical versions live at kovra.xyz/privacy and /terms
    privacy.mdx
    terms.mdx
  faq.mdx               Common questions
  images/               Assets referenced from MDX
```

## Writing guidelines

- Professional tone. No emoji in body copy.
- Short sentences. Table > prose when listing options.
- Every feature page should answer: what it does, how to turn it on, what to tune, what can go wrong.
- Use Mintlify components (`<CardGroup>`, `<Steps>`, `<AccordionGroup>`, `<Frame>`) for visual structure — avoid walls of markdown.
- Link to the dashboard deeply: `https://dash.kovra.xyz/...`.

## Sync with the product

When shipping a feature, update the matching docs page in the same PR. Stale docs hurt more than missing docs.
