# Crawler and research discovery feasibility assessment

**Reviewed:** 2026-12-02  
**Decision:** Extend the current bounded collector in stages. Do not replace it with a general-purpose crawler, add a browser runtime to production, or persist full source snapshots by default.

## Executive assessment

The proposal is feasible for a focused, continuously maintained opportunity network. It is not feasible to build a comprehensive “crawl the whole academic web” service for free with predictable recall, timing, and no external dependencies. The useful version is a measured pipeline:

1. Monitor a curated set of high-value feeds, sitemaps and announcement pages.
2. Follow only a small number of relevant outbound links to identify organizers and official evidence.
3. Put candidate sources and opportunities through review.
4. Add search-based discovery only through selected public feeds/APIs or a separately evaluated search provider.

This is a good fit for the current modular app at pilot scale. Current ingestion already has approved-host/path policies, robots checks, bounded fetch sizes/timeouts/redirects, RSS/Atom/JSON feed parsing, a source-candidate queue, change/run records, rate/budget gates, and optional human-reviewed AI extraction. Its present limitation is meaningful: it only collects RSS/API types; it does not yet crawl HTML pages, sitemaps, arbitrary outbound links, or PDFs.

The first stage can likely remain on Cloudflare Workers without a card because network waiting is not charged as CPU time and the initial source volume is small. That is a feasibility judgment, not a measured guarantee. Cloudflare Free currently documents 100,000 Worker requests/day, 10 ms CPU per HTTP request and Cron invocation, 128 MB memory, 50 subrequests per invocation, and 5 Cron Triggers/account. D1 Free currently documents 5 million rows read/day, 100,000 rows written/day, 500 MB per database, 5 GB total account storage, and 10 databases. These are account-level or invocation-level hard boundaries, not a target budget; when D1 Free daily row limits are exceeded, queries fail until reset. Other projects on the account share relevant quotas. ([Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [D1 limits](https://developers.cloudflare.com/d1/platform/limits/), [D1 pricing/quotas](https://developers.cloudflare.com/d1/platform/pricing/), [D1 limit enforcement](https://developers.cloudflare.com/changelog/post/2026-09-01-d1-free-tier-limit-enforcement/))

That means: fetch a few source documents per scheduled invocation; keep parsing bounded; defer browser rendering, OCR and model inference to an optional batch process. Keep the public catalogue usable if any collector, parser, database write budget, or model is paused.

## Proposed architecture mapped to this project

| Layer | Recommended first implementation | Current fit/gap |
| --- | --- | --- |
| Source registry | Keep trusted sources and their approved host/path, cadence, feed kind, size and redirect rules. Add explicit source role such as `primary`, `aggregator`, `publisher`, or `discovery-only`. | The current trusted-source policy and host/path enforcement are a good base. It currently accepts only `rss` and `api` collection policies. |
| Discovery adapters | RSS/Atom/JSON first; then HTTP GET of approved HTML/sitemap URLs with conditional requests and strict response caps. | RSS/Atom/JSON code exists. Sitemap and HTML discovery adapters are gaps. A separate full Scrapy project is not justified for the current small registry. |
| Research discovery pool | Store a document-observation metadata row for URL/domain, discovery path, timestamps, title, hash/ETag, parser version and state. Keep fetched body in memory during processing; optionally keep a short-lived snapshot only for cases where review needs it. | Existing source fetch runs/candidates cover part of this for feeds. Add a distinct observation table only when HTML/PDF or source-to-source tracing requires it. |
| Opportunity candidates | Normalize extracted items and retain original URL, observation ID, exact evidence excerpts and review state. Deduplicate by canonical URL plus organizer/title/date signals. | Existing source candidates and review workflow provide much of this. Enrich source attribution and duplicate relationships as discovery expands. |
| Source candidates | Record suggested organization, candidate URL/domain, how found, relevance rationale, credibility evidence, monitoring feasibility and suggested specialties. Human approval promotes it into the trusted registry. | This is a gap. Never let a model create a trusted source or schedule directly. |
| Verification and publishing | Keep published opportunities, verified evidence, editorial revisions and discovery observations separate. Only authorized editors publish or approve material changes. | Draft/evidence workflow exists. The provenance relationship across newly discovered documents and duplicate opportunity records needs extension. |
| AI | Run only on changed, bounded, relevant text after deterministic retrieval/cleaning. Produce evidence-bearing suggestions and source leads; no crawling tools or publishing authority. | Existing extraction adapter and review gates fit this. AI remains optional and does not control crawler scope. |

The “Research Discovery Pool” should initially be a logical queue and metadata table, not a large archive of crawled pages. Keep an immutable hash and observation metadata for change detection. Retain the original source URL and short, exact evidence excerpts needed to substantiate claims. Re-fetch the page for a reviewer when possible. If the source disappears or changes, preserve the old hash and already accepted evidence, but do not need to retain the whole copyrighted page indefinitely. Establish source-specific snapshot retention only where it has clear review value and a documented purpose.

## Three discovery levels

| Level | Feasibility | Practical boundary |
| --- | --- | --- |
| A. Registered source monitoring | **High.** This is the correct pilot. RSS, Atom, JSON feeds, official APIs and fixed announcement pages can be checked once daily or weekly, based on source activity. | Keep the per-source URL/path allowlist and conservative cadence. Use ETag/Last-Modified when the site supports them, cap bytes and redirects, and record failed/blocked/stale status. For pages without feeds, hash normalized content and alert only on meaningful changes. |
| B. Source-to-source discovery | **Medium to high** when it follows links from a relevant opportunity and is capped at one hop. | Extract outbound links from the announcement, normalize the host, record why it appeared, then ask a model or deterministic rules to suggest the entity and relevance. The result is a private source candidate; an editor confirms identity, authority, permitted paths and cadence. Do not recursively crawl every linked domain. |
| C. Open-ended opportunity discovery | **Low** as a crawler-only feature; **medium** as a bounded, periodic research process. | The open web has no exhaustive, stable free academic-opportunity index. Search-engine discovery normally depends on a hosted search/index service, rate limits and changeable terms. Use targeted feeds, public APIs, selected aggregators and curated query review. Do not promise exhaustive discovery or treat a search snippet as evidence. |

“Continuously expanding” should mean that new candidates are surfaced and reviewed over time, not that the system follows arbitrary links forever. A source candidate needs an identified institution, reason for inclusion, credible evidence, rights/robots review, technical monitoring plan, and owner for stale-item review before it becomes a source.

## Technology assessment

| Technology | Value here | Compute/operations | Recommendation |
| --- | --- | --- | --- |
| Existing TypeScript Worker collector | Reuses the current app, policies, budgets, schedule, and D1 transaction model. Good for short feed and small-page fetches. | Lowest deployment burden. Free Worker CPU is strict at 10 ms per invocation; keep the work small and sequential. Network waiting is not CPU usage, but parsing large content is. | **Use for production Level A and small, bounded B.** Extend the current collector rather than creating a parallel crawler now. |
| Scrapy | Mature, controlled Python crawling with domain concurrency, delays, AutoThrottle and pipelines. It is useful when the job is a real multi-domain crawl rather than a set of known feeds/pages. | Runs outside the current Worker runtime. Needs a Python job environment, persistent cursor/state, deployment and a safe path to submit candidates. It is more machinery than needed for 8 initial source families. | **Do not add first.** Reconsider if measured HTML crawl volume becomes substantial or source-specific spiders become hard to maintain. If used, start with low per-domain concurrency and AutoThrottle; its target concurrency is an average target, not a hard ceiling. ([Scrapy AutoThrottle](https://docs.scrapy.org/en/latest/topics/autothrottle.html)) |
| Trafilatura | Attractive lightweight Python option for page text extraction and feed/sitemap/link discovery. Good candidate for a GitHub Actions benchmark against the current parser. | Adds Python and native/parser dependency versions. It can discover URLs from RSS/Atom/JSON feeds and sitemaps, but its docs state that robots.txt disallow rules are not automatically applied to feed/sitemap URLs; the collector still must enforce its policy. | **Best Python component to evaluate first**, in a bounded Actions job rather than as a second always-on service. Use it for extraction; keep source approval and retrieval policy in our own code. ([Trafilatura discovery](https://trafilatura.readthedocs.io/en/latest/usage-cli.html), [robots behavior](https://trafilatura.readthedocs.io/en/latest/usage-python.html)) |
| Crawl4AI | Useful for the small subset of pages that need JavaScript rendering, and it returns Markdown suitable for later extraction. The library itself is open source. | Self-hosted mode installs a browser and Playwright; browser processes use materially more RAM/CPU than HTTP+HTML parsers. Its optional Torch/Transformers extras add more resource load and are unnecessary here. The hosted Crawl4AI service currently advertises 1,000 free credits/month, no card, with rate/concurrency limits; that is a separate hosted dependency and not the same as running the open-source library locally. | **Use only as an escalation path for a measured JS-only page.** Benchmark a few pages locally. Do not install it in the Worker or run browser crawls across all sources. Avoid the hosted credits in the required zero-cost architecture. ([Crawl4AI docs](https://docs.crawl4ai.com/), [installation/browser requirements](https://docs.crawl4ai.com/core/installation/)) |
| Firecrawl Local | Convenient CLI/binary for page scrape, crawl/map, Markdown and PDF parsing, with a local HTTP-compatible server. It does not require the full Firecrawl queue/database stack. | It can run inside an ephemeral Actions job, but JS pages still need a browser and extra CPU/memory. Official README says the default may send a single-page miss to Firecrawl Cloud; set `FIRECRAWL_CLOUD=off` to keep that job local to the runner. Pin/test the evolving CLI and expected output before depending on it. The separate full self-hosted server has Docker Compose, Redis, PostgreSQL and browser service overhead. | **Optional Actions fallback** for pages the lightweight path cannot extract; not the default production source-of-truth. Keep Cloud fallback off. ([Firecrawl Local and fallback behavior](https://github.com/firecrawl/firecrawl)) |
| PyMuPDF | Efficient first pass for text-based announcement PDFs; extraction can be done page by page. | Adds a native Python dependency and a separate runtime from Workers. Image-only PDFs require OCR; OCR can substantially increase CPU, memory and setup needs, especially with language packs. Text order and tables can still be imperfect. | **Use in an occasional Actions batch**, not directly in the Worker. First detect whether text exists; extract text-only PDFs; label scanned/low-text files for manual review rather than launching OCR by default. ([text extraction](https://pymupdf.readthedocs.io/en/latest/recipes-text.html), [OCR guidance](https://github.com/pymupdf/PyMuPDF/blob/main/docs/the-basics.rst)) |

### Compute and hosting options

**Cloudflare-only, TypeScript:** Best production fit for low-volume monitoring because it avoids a second scheduler and keeps approval, budget and D1 writes together. It cannot run browser automation or local quantized models within the Free Worker’s 128 MB and 10 ms CPU per invocation. Keep HTTP parsing small. If an HTML/PDF page requires heavier processing, record the failure/status and defer it to a batch lane.

**Local Python batch:** Technically viable for evaluation, PDFs and local open-weight inference, but it is not selected because the operator does not plan to rely on local machines. The proposed Actions batch replaces that execution environment.

**GitHub Actions batch (recommended when no local machine is available):** A standard Linux runner for a public repository currently provides 4 CPUs and 16 GB RAM and is free for public repositories. This should be enough to benchmark small quantized CPU models and handle bounded Python parsing in separate jobs; model downloads and job time still affect freshness. Run one model at a time with pinned versions and conservative input/context/output caps. Scheduled jobs can be delayed or dropped under load, and GitHub may automatically disable public-repo schedules after 60 days without activity. Treat Actions as an asynchronous enrichment lane, not the only deadline-monitoring mechanism or a real-time service. The existing Worker remains the authoritative path for its RSS/API source checks, scan budgets, source policies and D1 state. Add a narrow Worker handoff API for approved batch work and validated result import; do not duplicate the trusted source registry in workflow files, give a workflow direct D1 access, or store source bodies/model outputs as Actions artifacts. Protect the default branch, limit workflow token permissions, pin third-party actions, and do not run the credentialed workflow on untrusted pull-request code. ([runner specifications](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job), [billing](https://docs.github.com/en/actions/concepts/billing-and-usage), [schedule reliability](https://docs.github.com/en/actions/how-tos/troubleshoot-workflows), [automatic disable behavior](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows))

**Always-on VPS or hosted crawler:** Not compatible with the strict no-cost/no-card requirement. It may simplify browser crawling later, but would introduce ongoing compute, patching, backups, uptime, monitoring and incident duties. Do not select it unless the project accepts the cost and operation burden.

**Hosted crawling credits:** Crawl4AI Cloud currently advertises a small no-card monthly allowance. This could help test a page, but it makes the service depend on an external provider, account terms, quotas and possible content transfer. It is optional experimentation, not the zero-cost guarantee. Firecrawl Local is more attractive for controlled local tests, but its cloud fallback must be disabled if all processing is to remain local.

## Initial source network practical notes

These are source-role observations from the source pages, not completed robots/feed/terms validation. Before registering a URL, still check its canonical URL, feed/sitemap endpoints, robots policy, response type/size, redirects, update pattern and terms.

| Named source | Likely role and value | Practical implication |
| --- | --- | --- |
| EEF NEWS | A weekly, moderated Egyptologists’ Electronic Forum newsletter. Its page is refreshed for the web after the weekly email and contains event, publication, job and community notices. | High-value discovery aggregator for Egyptology, but not the primary authority for every notice. Poll about weekly; follow the link to the organizer/publisher and cite that source for critical facts. Exact web URL is identifiable as `egyptologyforum.org/EEFNEWS.html`. ([EEF NEWS](https://www.egyptologyforum.org/EEFNEWS.html)) |
| Heritage Research Hub | Curated heritage research hub with news, events, funding, training/vacancies and projects. The hub says it is managed by JPI CH; contributors can submit opportunities and administrators review content. | Strong aggregator, not necessarily the original funder/organizer. It already links to or repeats calls that may also appear on E-RIHS/partnership sites; retain all discovery links but consolidate the opportunity and verify dates/funding at the call owner. ([about the Hub](https://www.heritageresearch-hub.eu/about-the-hub/), [current funding listings](https://www.heritageresearch-hub.eu/funding/)) |
| E-RIHS | News page mixes calls, events, jobs and research news. Its get-involved page says service calls appear on the site and social media and recommends its newsletter. | Relevant aggregator and primary source for its own access/service calls. Preserve category and original target link; newsletters/social posts may be a supplemental manual source if pages are not enough. ([E-RIHS news](https://www.e-rihs.eu/news/), [get involved](https://www.e-rihs.eu/get-involved/)) |
| ICOM | A network with central ICOM pages, national committees and international committees hosted on many subdomains. | “ICOM” alone is too broad as a crawl target. Begin with selected committees relevant to GEM and follow official cross-links; track source identity/aliases and avoid crawling all ICOM subdomains. |
| CIPEG / ICOM Egyptology | Egyptology committee closely relevant to the user group; current materials include events and e-newsletters. ICOM identity/name changes may affect host labels and aliases. | Maintain a stable internal source ID plus official names/host aliases and reviewed canonical URL. Monitor the committee’s own news/calls as primary; treat its e-newsletter as another discovery route and deduplicate. ([CIPEG rules](https://cipeg.icom.museum/media/docs/cipeg-rules_new_logo.pdf), [CIPEG e-news](https://cipeg.icom.museum/media/docs/2026-24-cipeg-e-news.pdf)) |
| AIC | The official annual-meeting page describes a yearly call process; its current call page contains deadlines, format instructions, review guidance, and year-specific state. | Good fixed-page monitor and strong primary source for AIC submissions. Calls, abstracts and registrations are distinct opportunities; link the new event year to the previous event instead of overwriting it. ([annual meeting](https://www.culturalheritage.org/events/annual-meeting), [current call](https://community.culturalheritage.org/events/annual-meeting/current-meeting/call-for-submissions)) |
| IIC | A specialist conservation network with congresses and other announcements. | Likely valuable but this assessment has not validated the current source endpoint or its machine-readable feeds; measure a small official-page sample before adding any crawl policy. |
| Selected academic publishers | Publisher/journal call pages can reveal publication routes, but calls are fragmented among journals, special issues, editor pages and newsletter lists. | Do not crawl entire publisher sites. Select a short list of journals/series aligned with fields; monitor their call pages/newsletters or known special-issue pages. Treat a publisher page as source only for its own call and verify publication/fees against the journal owner. |

Initial cross-source duplication is expected. For example, a call surfaced in a community newsletter, an aggregator and the official organizer should be one opportunity with multiple observations and source links, not three separate listings. Keep a lead/source record for each discovery path so a user can see why an opportunity appeared and editors can find the primary announcement.

The initial “EEF NEWS” label is unusually ambiguous; the current search resolves it to the Egyptologists’ Electronic Forum at egyptologyforum.org. Use that exact identity/URL in the pilot so it is not mistaken for another organization abbreviated EEF.

## Security and public-data distinction

Public source text usually has low confidentiality risk. There is no need to encrypt every fetched page as though it were private user information, and full-page encrypted archival is not a goal. But “publicly readable” does not mean public domain, unrestricted reuse, safe to execute, or safe to trust. Respect site terms, robots policies, request limits and applicable copyright; store only what is needed and cite the source. A robots.txt permission is not a license, and a public page is not guaranteed to be stable or accurate.

Security remains necessary for the **service and its integrity**:

- Keep editor/admin authorization and database write paths protected; otherwise an attacker could change the public catalogue or add a malicious trusted source.
- Keep bot credentials, database/service tokens, OAuth credentials and any source-provider credentials secret. These are not public just because the source pages are.
- Treat URLs and page bodies as untrusted. Keep hostname/path allowlists, revalidate every redirect, reject private/internal IP destinations, cap response bytes/decompression/time, and block unsupported protocols. This reduces SSRF, crawler loops, huge downloads and malicious document risk.
- Treat page text as hostile input to parsers and models. Bound text; do not execute HTML, scripts, embedded files, or PDF actions. Defend AI against prompt injection and require exact evidence quotes plus human review.
- Keep integrity/provenance: observation IDs, source URLs, retrieval times, hashes, extraction/parser versions, field evidence, and editorial change history. Public facts can still be corrupted or overwritten.
- Protect reader preferences and Telegram routing identifiers separately; these are user-linked data even though the opportunity catalogue is public. Keep preferences local by default and omit them from crawler/model telemetry.
- Use rate limits and a crawler budget to prevent this service accidentally overloading an institution. Record blocked/failed requests instead of evading site controls.

The correct stance is **low confidentiality for fetched public material, strong integrity/access controls for the service, and data minimization for user-linked records**. Do not spend effort on application-layer encryption for public page text before the actual sensitive assets are protected.

## Resource and scale judgment

The initial set of seven named source families plus one aggregator is a small registry, but each can point to many sub-sites, newsletters and source links. Count **fetches and rendered/PDF documents**, not only top-level organizations. At the current scan budget of 12 source scans/day and three sources/sweep, the current code is intentionally suited to a small trusted set. A conservative first cadence might be weekly for low-frequency committee pages and daily for active aggregators or deadline-rich feeds; per-source cadence should be driven by observed update intervals and deadline proximity. This schedule is an initial benchmark setting, not a guarantee.

For scale, increase in this order:

1. Improve cache validators and canonical URL/content-hash deduplication.
2. Batch work and paginate/index queries; cap source scans/day and per-domain requests; back off on 429/5xx and keep run state resumable.
3. Use a source priority score based on relevant findings, freshness, candidate yield and maintenance cost. Lower or pause sources that add duplicates or no opportunities.
4. Add a bounded HTML/sitemap adapter and PDF text extraction only where the source sample demonstrates value.
5. Add a browser escalation worker only for pages that consistently fail the static fetch path.
6. Add larger queues, R2 snapshots, multiple runner shards or paid compute only if measured data volume or freshness needs justify them.

Future ratings and popularity signals should not enlarge the crawler budget automatically. They may influence which existing candidate pages editors review or which opportunity types receive more source coverage, but they must not broaden crawl scope or raise external request frequency without an admin-set cap. This keeps popularity separate from credibility and reduces resource spikes.

## Benchmark plan and acceptance measures

Run a bounded baseline in a manually dispatched GitHub Actions workflow on a manually approved sample: one feed where available, one aggregator page, one official event/call page, one committee/newsletter page, and a few text PDFs. Do not make all 8 source families a continuous crawler before the sample shows the path works. For each source, manually record expected relevant announcements and primary URLs to estimate recall. Fetch the public source text during the job, keep it in runner memory or short-lived scratch space, suppress bodies from logs, and retain only aggregate scores, source URLs/hashes and compact reviewer labels as artifacts.

Compare:

1. Current TypeScript Worker RSS/Atom/JSON collector.
2. A lightweight Python job on the public Actions runner: HTTP client + feed parser + sitemap/URL parsing + Trafilatura extraction + PyMuPDF text-only extraction.
3. Crawl4AI or Firecrawl Local in a separate, manually dispatched Actions job only on pages where the lightweight baseline fails due to required JavaScript rendering or unusable page structure.

Do not compare all libraries on every page. That wastes setup and compute while testing tools that solve different problems.

Record these measurements:

- Discovery: known relevant announcements found, recall against manually labeled expected items, number of irrelevant items, time from source publication to detection.
- Extraction: title/organizer/date/deadline/format/eligibility/fee/funding field accuracy, quote support and critical false claims.
- Deduplication: duplicates per opportunity, false merges, canonical URL changes and repeated-page updates.
- Source expansion: source candidates proposed, proportion judged relevant/credible, duplicate sources, editor minutes per approval, and whether monitoring is technically sustainable.
- Runtime: requests/pages/PDFs per run, response bytes, CPU time, peak memory, latency, failure/429 rate, D1 rows read/written, queue depth, and model tokens/neurons if used.
- Politeness/maintenance: requests per domain/day, blocked and stale source counts, manual correction minutes, browser/OCR escalation count.

Acceptance gates for the first live pilot:

- No source is added to the trusted registry by AI or by a raw outbound link.
- All published deadline, event-date, eligibility, fee and funding claims link to primary evidence or show an explicit uncertainty state.
- No unsupported funding or fee-waiver claims. Unknown is not shown as absent.
- Duplicate rate is measured and false merges receive human review; a duplicate cannot erase distinct editions/years.
- No collection job expands beyond configured hosts/depth/request/byte budgets.
- If a source, PDF, parser, model, Actions schedule or D1 budget fails, existing public opportunities and editor review remain available.
- No full HTML/PDF snapshot is retained by default; source-specific exceptions have a deletion window and purpose.

## Recommended build sequence

1. Keep and complete the current feed collector and its app-level scan caps.
2. In a manually dispatched GitHub Actions benchmark, establish the source sample and inspect robots, feeds, sitemaps, page structure, terms, response sizes and expected announcements.
3. Add a small `html-page`/`sitemap` retrieval adapter to the existing TypeScript contract if it fits the Worker limits. Use conditional requests, content hash and controlled same-host link extraction. Store document observation metadata, not body archives.
4. Add a Python GitHub Actions evaluation job with Trafilatura and PyMuPDF for comparative extraction and difficult PDF cases. Do not make it production-required.
5. Add source-candidate review and opportunity-to-observation provenance before enabling outbound discovery.
6. If static HTML fails on a specific approved page, benchmark Firecrawl Local or Crawl4AI for that page, cloud fallback disabled. Only then decide whether a separate batch runner is worth the operational handoff.
7. Add targeted open-ended discovery using explicitly chosen aggregators/APIs after Level A and B quality is known. Set an editorial review cap and avoid “search the whole web” claims.
8. Review actual resource usage and account remaining quotas with the admin dashboard before increasing cadence or enabling model extraction.

No implementation or live crawl was performed as part of this assessment. The source notes describe the current public pages and documentation checked, not validated feed endpoints, robots rules, legal permissions, or measured model/crawler performance.

## Primary references

- Cloudflare [Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [D1 limits](https://developers.cloudflare.com/d1/platform/limits/), [D1 pricing](https://developers.cloudflare.com/d1/platform/pricing/), and [D1 Free limit enforcement](https://developers.cloudflare.com/changelog/post/2026-09-01-d1-free-tier-limit-enforcement/).
- Scrapy [AutoThrottle](https://docs.scrapy.org/en/latest/topics/autothrottle.html).
- Trafilatura [feed/sitemap/link discovery](https://trafilatura.readthedocs.io/en/latest/usage-cli.html) and [Python/robots behavior](https://trafilatura.readthedocs.io/en/latest/usage-python.html).
- Crawl4AI [project documentation](https://docs.crawl4ai.com/) and [installation/browser setup](https://docs.crawl4ai.com/core/installation/).
- Firecrawl [Local, cloud fallback, and self-hosted architecture](https://github.com/firecrawl/firecrawl).
- PyMuPDF [text extraction](https://pymupdf.readthedocs.io/en/latest/recipes-text.html) and [OCR example](https://github.com/pymupdf/PyMuPDF/blob/main/docs/the-basics.rst).
- GitHub Actions [runner specifications](https://docs.github.com/en/actions/how-tos/write-workflows/choose-where-workflows-run/choose-the-runner-for-a-job), [billing](https://docs.github.com/en/actions/concepts/billing-and-usage), [schedule delays](https://docs.github.com/en/actions/how-tos/troubleshoot-workflows), and [automatic disable behavior](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows).
- Initial sources: [EEF NEWS](https://www.egyptologyforum.org/EEFNEWS.html), [Heritage Research Hub](https://www.heritageresearch-hub.eu/), [E-RIHS News](https://www.e-rihs.eu/news/), [AIC Annual Meeting](https://www.culturalheritage.org/events/annual-meeting), and [CIPEG](https://cipeg.icom.museum/).
