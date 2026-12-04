# Content inventory — reference for the site-migration-planning skill (Eoghan Henn and contributors)

Load triggers: building or reviewing a content inventory; deciding what the new site keeps; a stakeholder proposes deleting content; a relaunch concept is being drafted without an inventory; PDFs or images drive search traffic on the old site

Reference file for the `site-migration-planning` skill. The core `SKILL.md` (the mental model, the rules that fire on every invocation, the intake, the phase sequence and the delivery check) applies alongside this file. This file covers Phase 2 and the content half of Phase 3.

---

## Why the inventory comes first

The relaunch concept is where content is dropped, and it is drafted by people who see the site from the inside: a product owner knows the pages the business cares about, not the pages search engines send people to. The two sets overlap less than anyone expects. Pages that look unimportant from the inside — an old guide, a glossary entry, a comparison page nobody has touched in years — are often steady organic landing pages, and if the new structure has no equivalent for them, their traffic is gone at launch and no redirect can bring it back, because there is nothing to redirect to.

So the inventory is built before the concept is frozen, handed to the people drafting the concept, and the new structure is built around it. An inventory built afterwards is still worth building: it prices the concept's decisions and gets some of them reversed.

## The union of sources

No single source sees everything. Build the inventory from all of these and name any that is unavailable as a gap in the deliverable.

| Source | What it finds | What it misses |
|---|---|---|
| The analytics tool's organic landing page report, over at least twelve months | Pages that currently receive organic search traffic, with volume per page | PDFs and other files without tracking code; image search traffic (often attributed to a referral or not at all); pages with impressions but few clicks |
| The search console's performance data, per property (every host and protocol the old site answers on), by page and by query | Clicks, impressions, position per page; pages with many impressions and few clicks; the queries each page ranks for; image and other search types where the tool offers the filter | Pages with no impressions; anything on a host without a verified property |
| A ranking tool, filtered to the site's URLs | Pages ranking around positions 7 to 15 for queries with relevant volume: the potential pages | Rankings outside the tool's tracked keyword set |
| Link data: the search console's link report, link tools, and the analytics tool's referral report | URLs on the site that have inbound links from other sites, with the linking page | Links the tools have not discovered; recent links |
| A full crawl of the old site, with JavaScript rendering and both desktop and mobile user agents | Every URL that exists and is linked, including PDFs, images and other file types, and the internal link graph the comparison phase needs | Orphan URLs that are indexed or linked externally but not linked internally |
| Server logs, where available | URLs requested by search engine bots and users, including orphan URLs, old redirected URLs still in use, and file downloads | Nothing about rankings or value |
| The history of past SEO changes: tickets, change logs, previous audits | Which pages carry deliberate optimisation (rewritten titles, added canonicals, hreflang, structured data, internal link changes) | — |

A page found in only one source is still in the inventory; the sources are a union, not an intersection.

## The retention rule

Export the organic landing pages with their traffic, sort by traffic, and look at the cumulative share. On most sites, a minority of the traffic-carrying URLs — often no more than about 40% of them — carries at least 90% of the organic traffic. Make the cut where it makes sense for the site, but **account for at least 90% of organic search traffic in the keep list**; below that, the loss is visible in the numbers after launch and the planner is asked why. Then add, regardless of their traffic:

- every potential page (next section),
- every URL with inbound links from other sites,
- every PDF, image or other file that drives search traffic,
- every page carrying a past optimisation that still works.

The keep list is the must-not-fail set. It is the mapping's source list for every URL that does not survive unchanged, and the population the old-versus-new comparison runs on.

**Keeping is not copying.** The best outcome is an improved version of each kept page, linked better internally than before. Where a stakeholder wants a page gone, the question is whether its traffic, rankings and links can be carried by a rewritten or merged page; the answer is logged in the decisions log with the redirect target.

## Potential pages

Pages that rank but do not yet drive traffic are invisible in the analytics tool and get deleted first. Two ways to find them:

- In the ranking tool, every URL ranking roughly between positions 7 and 15 for a query with relevant volume.
- In the search console, every page with many impressions and few clicks.

Losing them costs nothing at launch, which is why nobody objects, and everything later: they are the pages that would have grown with a little optimisation on the new site. They go on the keep list with the note "potential", and their target queries go into the keyword-targeting check below.

## Backlinked URLs

Inbound links are still a strong ranking signal, and a link that ends on an error page or on stale content passes little of it on. The rule for every backlinked URL:

1. Best: the content stays at the same URL.
2. Otherwise: the content moves and the old URL 301s to it.
3. If the content cannot exist on the new site in its old form: write new content that satisfies the person who follows the link, and redirect to that. Never redirect a backlinked URL to the home page by default.

A backlinked page should itself link onwards to important pages, because the link's relevance flows through it. Check in the comparison phase that the new version of each backlinked page still carries those onward links.

## Non-HTML assets

The analytics tool does not show them, so a relaunch plan built from analytics alone drops them without noticing.

### PDFs

Find them in the search console (filter by URL pattern), in the ranking tool, in the crawl and in the logs. For each PDF that drives search traffic or has inbound links, the recommended migration is:

1. Create an HTML page with the same content.
2. 301 the old PDF URL to the new HTML page.
3. Publish a new PDF at a new URL, excluded from indexing, and link to it from the HTML page.

The reasons, for the stakeholder who asks: an HTML page sits in the navigation and leads people on, where a PDF is a dead end; an HTML page shows up in the analytics tool, where a PDF is a black hole; an HTML page works on a phone. A PDF kept as a PDF is still redirected like any other URL.

### Images

Image rankings survive a migration only if the old image URL 301s to the new one **and** the file name (everything after the last slash) does not change; keep the dimensions too. A relaunch that regenerates every image under new names loses the image rankings even with perfect redirects. Find the ranking images in the search console's image search type where it exists, and in the ranking tool. Images that rank also need the pages they sit on to survive: an image on a deleted page has no page to rank for.

### Other file types

Downloads, feeds, video files, embedded documents: any file type that drives traffic, has inbound links or is indexed is a row in the inventory and in the mapping.

## Keyword targeting carried over

For every kept page, the queries it ranks for (search console, ranking tool) are recorded next to it, and the new version is checked for the same targeting: the query's terms in the title, the description, the headings, the internal link anchor texts pointing to it, and the body. A redesign that rewrites every heading to a brand voice, or a template that replaces the H1 with a product name, silently drops the targeting of pages that were doing fine. The check runs in the comparison phase; the targets are recorded here.

## Worked examples

Synthetic; the shapes recur across verticals.

- **An online shop** rebuilds its category tree. The inventory shows that filtered category pages for a few colour and size combinations are among the top organic landing pages, that two hundred product images rank in image search, and that the "how to measure" guide — out of the main navigation for years — is in the top twenty landing pages. The concept had dropped the guide and planned new image file names. Both decisions are reversed before the concept is frozen; the filter pages go to the crawl-and-index decision as a URL class that must stay indexable.
- **A B2B software vendor** replaces its site on a new CMS. The analytics tool shows nothing for forty datasheet and whitepaper PDFs; the search console shows they carry a tenth of all organic clicks and most of the inbound links from industry sites. Each becomes an HTML page with a non-indexable PDF attached, and the old PDF URLs go into the mapping.
- **A publisher** wants to archive everything older than two years. The ranking tool finds a block of evergreen explainers ranking between positions 8 and 14 for high-volume queries; none drives traffic yet. They stay, marked "potential", and the archive rule is rewritten as "archive unless on the keep list".
- **A travel site** merges destination guides into fewer, longer pages. The inventory shows which guides have inbound links from tourist boards; each merged page gets the 301s from its constituent guides and keeps the onward links to the booking pages those guides carried.

## The inventory table

One row per URL, with at least these columns; the planning record keeps it.

| Column | Content |
|---|---|
| URL | As crawled, with host and protocol |
| Type | HTML, PDF, image, other |
| Organic sessions (12 months) | From the analytics tool |
| Clicks, impressions, average position | From the search console |
| Potential | Yes if ranking around 7 to 15 for relevant volume, or high impressions with few clicks |
| Inbound links | Count and the most important linking pages |
| Past optimisation | What was changed and when, from the history |
| Target queries | The queries the page ranks for |
| Decision | Keep at URL / keep, URL changes / merge into / rewrite / retire — filled in Phase 3, with the reason |
| Redirect target | For every row whose URL does not survive |

The failure shape the table prevents: the concept is approved from a list of "the pages we want", the inventory is built afterwards from analytics alone, and the launch loses the PDFs, the images and the potential pages that neither list contained.
