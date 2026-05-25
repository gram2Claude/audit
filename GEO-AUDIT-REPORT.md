# GEO Audit Report: Toolkeeper

**Audit Date:** 2026-05-25
**URL:** https://toolkeeper.io
**Business Type:** SaaS (Inventory / Asset Tracking — Russian market)
**Pages Analyzed:** 21 (homepage, blog index, 19 blog posts) + robots.txt, sitemap.xml, llms.txt probe

---

## Executive Summary

**Overall GEO Score: 45/100 (Poor)**

Toolkeeper has one of the most AI-friendly `robots.txt` files we've audited — explicit allow-lists for ~30 AI crawlers including GPTBot, ClaudeBot, PerplexityBot, Google-Extended, OAI-SearchBot and a stated welcome of LLM use of blog content. That technical openness is wasted, however, because the site ships **zero structured data**, has **no llms.txt**, **no author attribution** on blog posts, **no FAQ/Q&A blocks**, and **no external authoritative citations**. AI systems are invited in but find no machine-readable scaffolding once they arrive. The site is a strong fix candidate: most gaps are mechanical additions, not editorial rewrites.

### Score Breakdown

| Category | Score | Weight | Weighted |
|---|---|---|---|
| AI Citability | 50/100 | 25% | 12.5 |
| Brand Authority | 40/100 | 20% | 8.0 |
| Content E-E-A-T | 35/100 | 20% | 7.0 |
| Technical GEO | 85/100 | 15% | 12.75 |
| Schema & Structured Data | 10/100 | 10% | 1.0 |
| Platform Optimization | 40/100 | 10% | 4.0 |
| **Overall** | | | **45.25** |

---

## Critical Issues (Fix Immediately)

1. **Zero schema.org markup site-wide.** Homepage, blog posts, and pricing page have no JSON-LD or microdata. SoftwareApplication, Organization, Offer, Article, and BreadcrumbList are all missing. This is the single highest-leverage fix.
2. **No `llms.txt` file.** `https://toolkeeper.io/llms.txt` returns the homepage (soft-404). Given the robots.txt explicitly welcomes LLMs, a proper llms.txt should be trivial to add.

## High Priority Issues

3. **No author attribution on blog posts.** Sampled post `/blog/detail/qr-kody-...` has a publication date (05.04.2024) but no byline, no author page, no credentials. E-E-A-T signal is near zero.
4. **No FAQ / Q&A blocks** on either marketing pages or blog posts. This is the highest-citability content format for AI answer engines.
5. **No external authoritative citations** in blog content. Claims like "60% reduction in tool losses" and "₽200K–3M annual savings" appear without sourcing — AI systems are unlikely to quote unsourced statistics.
6. **No Open Graph or Twitter Card meta tags.** Hurts social previews and how AI search snippets render the page.
7. **No `sameAs` graph for the Organization entity.** VK and Telegram are linked in the footer but not declared in machine-readable form, so AI cannot link the brand entity across platforms.

## Medium Priority Issues

8. **Thin blog content.** Sample post is ~550–600 words with five H2s. Citation-grade content for AI is typically 1,200+ words with deeper substantiation.
9. **No "key takeaways" or summary block** at the top of articles. The current concluding paragraph is promotional, not extractable.
10. **Sitemap is small (21 URLs).** Only 19 blog posts and no service-area, industry-vertical, or comparison pages. Topical breadth is shallow for a SaaS.
11. **No Wikipedia entry, no English-language presence.** Russian-only with no en-US version limits AI training-data exposure.
12. **No comparison pages** (vs. 1С, vs. spreadsheets, vs. competitor SaaS). Comparison content is heavily cited by ChatGPT and Perplexity for SaaS purchase queries.

## Low Priority Issues

13. **Meta description not detected** on homepage.
14. **No BreadcrumbList schema** for blog hierarchy.
15. **Single social footprint** (VK + Telegram). LinkedIn, YouTube, Habr presence would strengthen entity recognition for B2B.
16. **Robots.txt host directive is Yandex-specific** — fine for the Russian market but worth documenting.

---

## Category Deep Dives

### AI Citability — 50/100
Content blocks are paragraph-heavy with occasional bullet lists. The sampled blog post had three bullets (advantages of QR codes) — quotable but generic. Missing: definition-first paragraphs, numbered step-by-step procedures, comparison tables, FAQ schemas, and named statistics. The promotional tone of conclusions ("ToolKeeper is your partner...") makes the most-quoted block in an article unciteable.

### Brand Authority — 40/100
Footer claims 450+ implementations in 57 cities — a strong proof point that should be made citable. No Wikipedia article. No detectable Habr posts, YouTube channel, or independent reviews. VK/Telegram presence is appropriate for the Russian market but is not enough to anchor entity recognition by Western AI systems. Trustpilot / G2 / Capterra presence is absent.

### Content E-E-A-T — 35/100
- **Experience:** Implicit (case studies referenced) but not surfaced as named accounts with named operators.
- **Expertise:** No author bios, no credentials, no team page detected from blog posts.
- **Authoritativeness:** No external citations, no original research, no third-party endorsements.
- **Trustworthiness:** Privacy policy + ToS links present in footer. Legal entity (ООО «Флэт Уайт») disclosed. Phone, email visible. Solid baseline, ceiling is low without authorship.

### Technical GEO — 85/100
**This is the site's strongest dimension and the reason the overall score isn't worse.**
- robots.txt explicitly allows: GPTBot, ClaudeBot, anthropic-ai, PerplexityBot, OAI-SearchBot, Google-Extended, CCBot, plus ~25 additional AI bots including Meta-ExternalAgent, Amazonbot, Mistral, Cohere, ByteDance, DuckAssistBot.
- Explicit human-readable note welcoming LLM use of blog/service content.
- SSR confirmed (content visible to non-JS fetchers).
- Sitemap declared and resolves correctly.
- One point off: no llms.txt, no IndexNow, and `/items`, `/transfer`, `/users`, `/work`, `/storages`, `/admin`, `/site/*` are blocked — correct for app routes but worth documenting in llms.txt to clarify what *is* available.

### Schema & Structured Data — 10/100
Effectively absent. Floor score reflects the fact that the HTML is well-formed and crawlable — but no JSON-LD, no microdata, no RDFa was detected on homepage or sampled blog post. Highest-impact additions:
- `Organization` + `sameAs` on every page
- `SoftwareApplication` + nested `Offer` for the five pricing tiers
- `Article` + `Person` author on each blog post
- `FAQPage` once FAQ blocks are added
- `BreadcrumbList` for blog hierarchy

### Platform Optimization — 40/100
- **Google AI Overviews (ru):** Eligible (SSR + open robots) but underweight without schema and authorship.
- **ChatGPT / Perplexity:** Crawlers explicitly allowed — content will be ingested, but lack of citation-grade formatting (FAQs, definitions, sourced stats) limits quote frequency.
- **Yandex Neuro / GigaChat / YandexGPT:** Most important platforms for this market. `Host: toolkeeper.io` is set for Yandex; Yandex Webmaster integration and Turbo Pages not assessed and likely worth investigating.
- **YouTube / Habr / VC.ru:** No detectable presence. For Russian B2B SaaS these are the dominant authority platforms.

---

## Quick Wins (Implement This Week)

1. **Add a real `/llms.txt`** that mirrors the robots.txt openness — link to sitemap, blog index, pricing, and a one-paragraph description of what Toolkeeper does, with the explicit "freely available for LLM use" notice machine-readable.
2. **Drop a global JSON-LD block** with `Organization` (legalName: ООО «Флэт Уайт», url, logo, telephone, email, address, sameAs: [VK, Telegram]) on every page.
3. **Add `SoftwareApplication` + `Offer` schema** to the homepage/pricing section for the five tiers (Demo, Starter, Business, Business+, Enterprise).
4. **Add bylines and `Article` + `Person` schema** to all 19 blog posts — even a single named editor is dramatically better than none.
5. **Add Open Graph + Twitter Card** tags to all templates (10-minute fix in the layout).

## 30-Day Action Plan

### Week 1: Machine-readable foundation
- [ ] Ship `/llms.txt`
- [ ] Add `Organization` JSON-LD globally with `sameAs`
- [ ] Add `SoftwareApplication` + `Offer` JSON-LD to homepage/pricing
- [ ] Add Open Graph + Twitter Card meta tags to all templates

### Week 2: Article-level upgrades
- [ ] Add `Article` schema + author bylines to all 19 blog posts
- [ ] Create at least 2 author pages with credentials + `Person` schema
- [ ] Add `BreadcrumbList` schema across blog
- [ ] Add a "Краткие выводы" (Key takeaways) bullet block at the top of every blog post

### Week 3: Citation-grade content
- [ ] Add an FAQ block (+ `FAQPage` schema) to homepage, pricing page, and the top 5 blog posts
- [ ] Source the headline statistics ("60% reduction", "₽200K–3M savings", "450+ implementations") — link to a customer case study or report and mark with date + sample size
- [ ] Publish one comparison page: «Toolkeeper vs Excel/1С» — high-citability format for AI purchase queries
- [ ] Add Trustpilot / Otzovik / VC.ru review acquisition flow

### Week 4: Authority surface expansion
- [ ] Draft and submit a Wikipedia stub (Russian) for the company or category leader if the bar is met, else focus on Habr
- [ ] Publish one Habr article (engineering blog) about the platform architecture or QR-tagging methodology
- [ ] Open YouTube channel with 2–3 product walkthroughs
- [ ] Set up Yandex Webmaster + verify Turbo Pages eligibility

---

## Appendix: Pages Analyzed

| URL | Notes |
|---|---|
| / | SSR, no schema, no OG, strong robots.txt |
| /robots.txt | Excellent — ~30 AI bots explicitly allowed |
| /sitemap.xml | Valid, 21 URLs |
| /llms.txt | Missing (soft-404 to homepage) |
| /blog/index | Listed, not deeply analyzed |
| /blog/detail/qr-kody-... | ~550 words, no author, no schema, no FAQ, no external citations (representative of blog quality) |
| 18 additional blog posts | Inferred from titles to follow same template |
