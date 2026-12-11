# Staging and launch — reference for the site-migration-planning skill (Eoghan Henn and contributors)

Load triggers: checking or specifying a staging environment; a staging site is blocked by robots.txt or set to noindex; a vendor testing tool needs to reach a staging page; planning launch week or its date, including a proposed hold for a core update; the site is down or expected to be down during the switch; setting up launch monitoring; the migration includes a domain switch, merges several domains or moves the site to a new host or platform on the same domain; stakeholders ask when the migration can be called a success

Reference file for the `site-migration-planning` skill. The core `SKILL.md` (the mental model, the rules that fire on every invocation, the intake, the phase sequence and the delivery check) applies alongside this file. This file covers Phases 5, 7 and 8, the domain-switch extras and the same-domain platform switch. The staging redirect test, the cutover sequence and the post-switch verification of the old URLs belong to the published companion `redirect-verification` (https://github.com/rebelytics/redirect-verification) and are not restated here.

## Contents

- Staging protection
- Production robots.txt and noindex rules on staging
- Real 404s and crawler access
- Launch-week capacity and launch timing
- The leftover crawls
- Error pages and the 503
- The monitoring list and what normal looks like
- When success is readable
- Crawl-rate control
- Domain-switch extras
- Same-domain platform switch

---

## Staging protection

Staging must not be indexed, and the common way to ensure that — a robots.txt with `User-agent: *` and `Disallow: /`, or every page set to noindex — is the wrong way. It is weak (a crawler can ignore both), and it makes staging useless as a test environment and dangerous at launch.

- **Protect staging with HTTP authentication (username and password), or with an IP allow-list.** HTTP authentication is the preferred method: nearly every crawler can log in, and it works for people and tools without a static IP. An IP allow-list is painful where remote workers, external agencies and third-party tools without a fixed IP need access; it is still acceptable where the crawler can use a static IP that is allow-listed.
- **Both methods keep crawlers out for certain**, which robots.txt and noindex do not.
- **A vendor's testing tool** (a rich-results test, a mobile-friendliness check) cannot pass HTTP authentication. Expose the single page under test through a tunnel for the duration of the test rather than opening staging; the search console itself is a tool for live pages, and a staging property rarely answers a real question.

## Production robots.txt and noindex rules on staging

The robots.txt and the noindex rules that the new site needs at launch are deployed on staging as early as possible, for two reasons:

1. **A crawl of staging then simulates real crawling behaviour.** With a crawler that respects robots.txt and no custom robots settings, the crawl shows whether every important page is still reachable through crawlable links when the blocked URL classes are skipped, and whether crawl budget leaks into URL classes that should be blocked but are not yet. With `Disallow: /` on staging, every such check needs a crawler override and proves nothing about launch.
2. **It removes the launch-day defect of going live with a robots.txt that blocks the whole site**, or with every page on noindex. Both are common precisely because the staging settings were meant to be swapped at launch, and the swap is the step that gets forgotten under pressure.

The content of those rules — which URL classes are blocked, which carry noindex, which are indexable — is decided with the published companion `indexing-and-crawl-control` (https://github.com/rebelytics/indexing-and-crawl-control). What this skill requires is that the decision exists, is deployed on staging before the comparison crawl, and is checked in the staging crawl: every page that should be indexable is, and every page that should not be is excluded by noindex (or its header equivalent), not by robots.txt alone. A page blocked in robots.txt is excluded from crawling, not from indexing; a noindex on a page the crawler cannot fetch is never read.

## Real 404s and crawler access

- **Staging answers a request for a path that does not exist with a real 404.** Some staging setups answer every path with a 200 (a catch-all route, a maintenance page, a front-end router). On such a staging site every missing URL looks served, and the mapping's gap crawl in `redirect-verification` finds nothing. Request a made-up path and read the status before anything else is tested; fix the configuration if it is not 404.
- **The crawler can reach staging:** credentials for HTTP authentication, or a static IP on the allow-list, confirmed with a short crawl before the full one is scheduled. A crawl that returns 401 for everything is not a comparison.
- **The staging check** recorded in the planning record: protection method; production robots.txt deployed (yes/no, with the date); noindex rules deployed; real 404 confirmed; crawler access confirmed.

## Launch-week capacity and launch timing

Something goes wrong at every launch, however well it is planned. The plan therefore reserves SEO and development capacity for troubleshooting in the weeks after launch, agreed in Phase 1 and confirmed before the launch date is fixed. The team's holiday waits a couple of weeks: most problems surface in the first days and must be fixed immediately, and the people who can fix them are the people who built the site.

**Launch timing around a core update.** An announced or running search-engine core update is not a reason to move the launch date. The plan records the overlap and the update's start and end dates as an analysis caveat, and the reporting hand-over carries them. Name the cost plainly: movements in the overlap window are harder to attribute, because the update's effects and the launch's can coincide. Whether that cost justifies a different date is the business's decision, not the plan's; the failure shape is advice that holds a launch for an external event the business never weighed.

## The leftover crawls

Search engines notice a relaunch and crawl more until they have processed it, so a blocking leftover costs more in launch week than at any other time.

- **Just before the switch**, crawl staging (or the pre-production host) one last time and look for everything that would stop an important page being indexed: noindex tags, password-protected areas, internal nofollow links, `X-Robots-Tag` headers, robots.txt rules blocking pages or the CSS and JavaScript needed to render them.
- **Shortly after the switch**, crawl the live site with the same checks. The first thing to read is the live robots.txt; the second is a sample of important pages for noindex and headers.
- Crawl every host the new site answers on, with both desktop and mobile user agents.

The failure shape: the staging robots.txt or a blanket noindex goes live with the site because the swap was a manual step on launch day. Running the production rules on staging (above) removes the step; the leftover crawl catches the cases where it was not done.

## Error pages and the 503

A relaunch produces more 404s and more server errors than normal; the error handling is checked before launch, not after.

- **The 404 page loads on the requested URL and returns a 404 status.** Never redirect a missing URL to an error page at another URL, and never serve the error page with a 200.
- **A custom page for 5xx errors** exists, so that users get help and the error can be tracked.
- **Both error pages carry the normal tracking code and an identifiable page title**, so the analytics tool can report errors experienced by users: one report for errors reached from internal links (with the previous page), one for errors reached from other sites (with the referrer). These reports find broken links faster than any crawl, and a user-experienced error is more urgent than one found by a bot.
- **When the whole site is down, it answers 503.** A 503 tells the crawler the problem is temporary and to come back; a 404 or 500 during downtime reads as a permanent problem and can demote pages. Confirm with the hosting owner how the server answers during the switch and during any maintenance window, and that the answer is 503.

## The monitoring list and what normal looks like

Watched daily from the switch until success is readable, with the baseline taken before the switch:

| Metric | Where | Normal after a relaunch | A finding |
|---|---|---|---|
| Number of indexed pages | Search console index coverage; sitemap submitted vs indexed | A temporary rise: new URLs are indexed quickly, old URLs linger for weeks | A drop while the new site is not smaller than the old one; a count that does not converge on the number of pages meant to be indexed |
| Crawl errors | Search console | An elevated number for a while | Errors on important pages; errors that grow instead of shrinking; the pre-launch crawl should have found most of them first |
| Errors experienced by users | The analytics tool's error-page reports | A few, from stale external links | Internal links to error pages; a cluster on one template or section |
| SEO KPIs (revenue or leads from organic search) | The analytics tool, daily | Movement in the first days | A drop: find the cause before reacting — a checkout or form defect looks like an SEO loss and is not one |
| Number of organic landing pages | The analytics tool | Stable: redirects keep the old pages' traffic on their new URLs | A sudden change: it is caused internally, not by search demand; also filter landing pages carrying an error-page title |
| Search console performance data | Per page and per query | Movement; the data arrives with a delay, so check the current delay before reading a dip as real | Drops in clicks or impressions on specific pages or queries; CTR and position drops that persist |
| XML sitemaps | Search console | Submitted and indexed counts converging | Sitemap URLs that are blocked, noindex or non-canonical |

The old URLs are crawled after the switch and verified against the mapping by `redirect-verification`; it is listed in the launch plan, not here.

## When success is readable

Not in launch week. Rankings and traffic move for weeks while search engines process the changes; indexed-page counts rise and then fall. Three to four weeks after the switch, the picture is normally clear enough to say whether the migration succeeded from an SEO perspective; on a large site it takes longer. Say this to the stakeholders before launch, in the hand-over to reporting, and again when the first dip appears.

## Crawl-rate control

Limiting how fast search engines crawl in the days after launch is sometimes proposed, to protect a server of uncertain capacity or to buy time for fixes before the crawler finds the errors. Before advising it, **check whether the search console still offers a crawl-rate control and what it does**; the setting has changed over time. Where one exists, it also delays the processing of the whole migration, because the site has to be crawled and re-crawled several times before the changes are understood. In doubt, let the search engines choose the rate and fix the server capacity instead.

## Domain-switch extras

A domain switch — to a new domain, or a consolidation of several domains into one — needs everything above plus the following. The structural decision (how many site versions, which domains) is taken first with the published companion `international-site-architecture` (https://github.com/rebelytics/international-site-architecture); this section plans the move once the target is fixed.

- **Expect a temporary loss even when everything is right.** Moving content to an entirely new domain almost always costs organic traffic for a while, because the new domain has no history; moving onto an already established domain may not show the dip. A switch therefore pays off only against an expected long-term gain, and the stakeholders are told before launch that a dip is normal, how long it may last and what would make it a defect instead. A switch to a new or unusual top-level domain carries the same expectation.
- **Keep the old domains and their SSL certificates — forever.** The redirects from the old domain work only while the domain is registered to the business and, for https URLs, while a valid certificate is served. Both are routinely cancelled at the first renewal after launch by whoever pays for them. Put them on a keep-forever list with an owner, and renew them while any inbound link or indexed URL on the old domain exists, which in practice is always.
- **The redirect rules live on the old domain and point directly at the final targets**; the chain-free rule and its test are the companion's. Two planning consequences stay here: the people who control the old domain's server and DNS are named in the plan, and the targeted rules are kept as they are, permanently. The failure shape: years after a switch, the 1:1 rules on the old domain are replaced by a plain domain swap "to simplify things", and every old URL now chains through the new site's root and its geo-redirect, losing the targeted equivalence the migration had built.
- **A path reused with different content.** Where the new site puts different content on a path the old site used (a root home page that changes language in a consolidation, a section slug reused for a different section), the old path must still redirect to the moved content, so the new content needs a distinguishable path (a different slug or shape) rather than sitting on the old URL. Accept a short-term loss for the moved content and make sure hreflang describes the new arrangement.
- **Update every external link the business controls**: social profiles, business listings and directories, partner sites, the company's other domains, app store entries, email signatures and templates, advertising destination URLs, and any site a colleague can edit. List them in the plan with an owner each.
- **Outreach for important backlinks.** For links the business does not control, prioritise by the linking page's value and ask the site owner to update the link; a link that points directly at the new URL passes more than one that passes through a redirect. Staying in contact with the sites that link to the business is worth the effort on its own, and the new domain is a reason to get in touch.
- **Search console properties for the new domain are created and verified before launch**, with every host and protocol, so data arrives from the first day. It can take days for a new property to show data, and the first days are when the monitoring matters most. Use Google Search Console's Change of Address tool after checking its documentation for whether it still exists, what it covers (for example, whether it handles a domain move but not a path change) and its preconditions; other search engines' webmaster tools may offer an equivalent, which is checked in their documentation rather than assumed.
- **A domain that was never live carries nothing.** Redirecting unused, parked domains into the new site is housekeeping, not a ranking gain, and a property for them does no harm but shows nothing.
- **Stakeholder awareness** for a domain switch is a line item of its own: the dip, the keep-forever list, the external link updates and the outreach all need budget and people after the launch that is otherwise treated as the end of the project.

## Same-domain platform switch

A move to a new host or platform that keeps the domain removes everything the old system silently provided, including what only proved ownership of it. List those items before the switch, with an owner each:

- **A DNS-verified domain property exists before the switch.** A URL-prefix property verified by a method that lives on the old site (an HTML file, a meta tag, an analytics or tag-manager snippet) loses its verification when the old site goes; a property verified in DNS survives any hosting change.
- **No indexing request or sitemap resubmission until the search engine's live test shows the new site.** The search engine's own DNS resolution lags the change, so in that window a live test, an indexing request or a resubmission acts on the old server. Re-run the live test until it renders the new site, then request.
- **List every DNS record the new host needs** (address records, host-verification and certificate-challenge TXT records) **and check each against existing wildcards before saving.** A record at a specific name ends the wildcard (`*`) for that name for every record type, so a TXT record at `www` stops `www` resolving through the wildcard; add the explicit A or CNAME record for that name first.
- **Decide which host serves the apex redirect, and its hop count, in the plan.** A new host may not redirect the apex as configured, leaving it on the old server with an extra hop to the canonical host. Hand the apex and every host variant to `redirect-verification` as rows of the mapping.
