# Old-versus-new crawl comparison — reference for the site-migration-planning skill (Eoghan Henn and contributors)

Load triggers: specifying or reading an old-versus-new crawl comparison; a navigation or template redesign is proposed; the old or new site depends on JavaScript-rendered content or links; the old site has separate mobile URLs or device-dependent rendering; checking that past optimisations survived on staging

Reference file for the `site-migration-planning` skill. The core `SKILL.md` (the mental model, the rules that fire on every invocation, the intake, the phase sequence and the delivery check) applies alongside this file. This file covers Phase 4 and the "migrate what already works" half of Phase 3.

---

## What the comparison is for

Redirects are checked by everyone; the internal linking structure is checked by almost nobody, and it is where the subtle losses sit. A page that keeps its URL, its content and its redirect can still lose rankings because the new navigation no longer links to it, its anchor text lost the keyword, the breadcrumb is gone, or it moved three clicks deeper. Small structural changes on a large site change thousands of internal links in one step. The comparison makes those changes visible per important page before launch, while they can still be reversed or replaced.

The failure shape: a redesign replaces a mega menu with a main navigation of a handful of links, because the menu is cluttered. From a usability point of view this may be right; for the pages that lived in the menu it removes most of their inbound internal links at once, on every page of the site. The remedy is a compromise: additional navigation layers (a secondary navigation, category hubs, footer sections, related-page modules) so that most pages keep most of their links. The comparison is what puts the number on the table in time for the compromise.

## Setup

- **Two crawls, same configuration.** Crawl the old site live and the new site on staging with the same crawler settings: JavaScript rendering on, robots.txt respected (staging serves the production robots.txt), the crawler logged in to staging, and two passes each — a desktop user agent and a mobile user agent. The crawler must record, per URL: status, indexability, canonical, title, description, H1 and headings, inbound internal links with their anchor texts, click depth from the home page, hreflang, structured data, image alt texts, and the SEO directives in HTTP headers (`X-Robots-Tag`, `Link` canonical and hreflang headers), which many tools skip by default.
- **Join the two crawls on the mapping.** Each old URL is paired with its new equivalent: the same URL where it is kept, the mapping target where it changes. The population is the keep list from the inventory; every row in it gets a verdict.
- **Render what the search engine renders.** Content and links that appear only after a user action (a click on "show more", a tab, an accordion that loads on open) are not found by crawlers and must be treated as absent. Where the old site served such links in the HTML and the new site loads them with JavaScript, confirm the rendered DOM contains them, and that the rendering does not depend on an interaction.
- **Re-run before launch.** Templates and navigation keep changing until the last day; the comparison that was green a month before launch is not evidence for launch day.

## The comparison axes, per important page

| Axis | Old vs new | A loss means |
|---|---|---|
| Inbound internal links | Count of unique linking pages, and which templates emit them (navigation, breadcrumb, footer, body, related modules) | The page's weight in the site drops; a loss of most links on a top page is a finding of the highest priority |
| Anchor-text keywords | The anchor texts pointing to the page, especially from the navigation and from body links on strong pages | A changed navigation label removes the signal that told search engines what the page is about |
| Breadcrumb | Present on the page and on the pages below it, with links | Every page below loses an inbound link to every ancestor; removal without replacement is never accepted silently |
| Click depth | Shortest path from the home page | A page pushed deeper ranks worse; important pages are kept as close to the home page as before |
| Navigation membership | In the main navigation, a secondary navigation, the footer, or none | Demotion out of the navigation is the usual cause of a link loss; the replacement is logged |
| Onward links from backlinked pages | Links from pages with inbound links to other important pages | Link relevance stops flowing to the pages that need it |
| JavaScript-rendered content and links | Present in the rendered DOM without interaction | Content that search engines could read on the old site is gone on the new one |
| Mobile equivalent | Status and content of the page under the mobile user agent; separate mobile URLs | A separate old mobile URL left unredirected, or mobile content thinner than desktop |
| Title, description, H1, headings | Text and the target queries' terms in them | Keyword targeting dropped by a template or a brand-voice rewrite |
| Canonical | Self-canonical on the kept page; the right canonical on unavoidable duplicates | The canonical implementation was removed or now points at the wrong version |
| hreflang | Full, consistent set on every version | International targeting lost; audit with the published companion `hreflang-international-seo-audit` (https://github.com/rebelytics/hreflang-international-seo-audit) |
| Structured data | Same types present and valid | Rich results lost |
| Image alt texts | Present and the same or better | Image rankings and page relevance lost |
| HTTP header directives | No `X-Robots-Tag` or header canonical contradicting the HTML | A conflict between header and source the audit did not see |
| Indexability | Indexable where it should be, excluded where the crawl-and-index decision says so | A staging leftover, or a decision not deployed |
| Internal link targets | Every internal link on the new site answers 200, not 3xx, 4xx or 5xx | Links to redirects or errors, most often in body content rather than in templates |
| Pagination | The crawler reaches every item in paginated lists | Items unreachable after a pattern change; follow the vendor's documentation for the chosen pattern |

## Migrating what already works

The relaunch team is focused on what is new; the optimisations that made the old site rank are nobody's deliverable unless the planner makes them one.

- **Ask for the history of past SEO changes** — tickets, change logs, previous audits, the SEO team's own notes — before any template is signed off. Rewritten titles, added canonicals, a hreflang implementation, structured data, internal links placed from specific words, alt texts on key images: each is on the keep list as a migrated asset. Nothing is undone unknowingly; where a change is undone deliberately, the decisions log says why.
- **Titles and descriptions** that work are kept as they are; improving them is a separate task with its own measurement, not a side effect of a template. A template that generates titles from the CMS field overwrites hand-written titles unless the field is migrated.
- **Canonicals** are kept where the new site still produces the duplicates they solve, and the old duplicates' redirects point to the canonical target, never to a URL that canonicalises elsewhere.
- **Structured data** is migrated at least in full; a relaunch is the moment to extend it to the templates that lacked it.
- **https** is kept, and the timing of an http-to-https switch is decided in Phase 3.
- **Separate mobile URLs** (an adaptive old site moving to a responsive new one) are rows in the mapping: each old mobile URL 301s to the responsive equivalent. They are forgotten because nobody crawls the old site as the mobile bot; crawl both ways.

## The verdict table

One row per important page from the keep list:

| Column | Content |
|---|---|
| Old URL / new URL | The pair |
| Verdict | unchanged / improved / degraded |
| Degraded on | The axes with a loss, with the old and new values (links 48 → 6; depth 2 → 5; anchor "garden furniture" → "products") |
| Decision | Reverse / replace with … / accept because … |
| Owner, due | Who changes what, by when |

A degraded verdict on a top page with no decision is a blocker for launch, not a note. Decisions are made with the stakeholders who own the navigation and the templates, because the fix is theirs.

## Worked examples

Synthetic; the shapes recur across verticals.

- **An online shop** moves from a mega menu listing every category to a menu of a handful of top-level entries with fly-outs loaded on hover by JavaScript. The rendered crawl finds the fly-outs absent without interaction; three hundred category pages drop from forty inbound links to two and from depth 2 to depth 4. The decision: render the fly-out links in the HTML, and add category hubs linked from the footer.
- **A B2B software vendor** rebuilds its product pages on a template whose H1 is the product name. The old H1s carried the category term the pages ranked for ("workflow automation software for …"). The comparison flags every product page on the heading axis; the template gets a subtitle field that carries the term.
- **A publisher** drops the breadcrumb for a cleaner article layout. Every article loses a link to its section page, and the section pages lose thousands of links. The replacement: a section link in the article header and a related-articles module that links the section.
- **A travel site** served destination pages at a separate mobile host and moves to a responsive site. The desktop comparison is green; the mobile crawl of the old site finds every mobile URL, none of which is in the mapping. They are added as rows, each pointing at the responsive page.
