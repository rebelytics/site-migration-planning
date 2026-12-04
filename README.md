# site-migration-planning

Open-source skill that **plans a website migration, relaunch, redesign or replatforming from first concept to the weeks after launch** so that the old site's organic search performance survives on the new one. It builds the content inventory that decides which pages, PDFs and images the new site must keep, takes the URL and content decisions, specifies the old-versus-new crawl comparison per important landing page, sets up staging protection and robots rules, hands the redirect mapping to its staging test, and runs launch-week monitoring. The mapping checks, the staging redirect test, the cutover sequence and the post-switch verification are the published companion [redirect-verification](https://github.com/rebelytics/redirect-verification); crawl and index decisions for the new site are [indexing-and-crawl-control](https://github.com/rebelytics/indexing-and-crawl-control); the structural decision before a domain consolidation is [international-site-architecture](https://github.com/rebelytics/international-site-architecture). Load it into any MCP-capable AI agent (Claude, Cursor, Codex, n8n, etc.).

Part of the [Open Skill Library](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/OPEN-SKILL-LIBRARY.md), the open-source agent skills maintained with Task Observer.

## When it triggers

When the user mentions a website relaunch, site migration, redesign, replatforming, a CMS or shop system change, a domain switch or domain consolidation, "plan our relaunch", "what do we need before go-live", "which content do we have to keep", "is staging set up correctly for SEO", a launch checklist, or post-relaunch losses that a redirect check alone does not explain.

## What this repo contains

- `SKILL.md` — the mental model (the losses are decided in the concept; three failure classes; keep URLs), the rules that fire on every invocation, the intake, the eight-phase sequence with the rule that fires in each phase, the launch-week rules, the outputs, the delivery check, the pointer list for the reference files and the published companions.
- `references/content-inventory.md` — the union of sources with what each finds and misses, the retention rule, potential pages, backlinked URLs, PDFs, images and other file types, keyword targeting carried over, worked examples and the inventory table.
- `references/old-vs-new-crawl-comparison.md` — crawl setup for both sites, the per-page comparison axes, migrating what already works and the history of past SEO changes, the verdict table and worked examples.
- `references/staging-and-launch.md` — staging protection, production robots and noindex rules on staging, real 404s and crawler access, launch-week capacity, the leftover crawls, error pages and the 503, the monitoring list, when success is readable, crawl-rate control, and the domain-switch extras.
- `references/ceilings.txt` — line ceilings for the reference files, read by the skill validator.
- `LICENSE` — CC BY 4.0.

## Install

Install the whole skill directory — `SKILL.md` and `references/` must travel together — into your MCP-capable agent's skills directory, following the client-specific path, and restart the client.

## Contributing

Open an issue or a PR at [github.com/rebelytics/site-migration-planning](https://github.com/rebelytics/site-migration-planning).

## Credits

- Original author: [Eoghan Henn](https://www.rebelytics.com) / [LinkedIn](https://www.linkedin.com/in/eoghanhenn)

## License

CC BY 4.0 — the licence text is in [LICENSE](./LICENSE): the full legal code, unmodified, as Creative Commons publishes it; the [human-readable summary](https://creativecommons.org/licenses/by/4.0/) says what it allows. Use it, fork it, adapt it, monetise it. Keep the attribution.

Copyright (c) 2026 Eoghan Henn / rebelytics.com
