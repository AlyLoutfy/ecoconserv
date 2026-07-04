# Extraction Notes — ecoconserv.com content migration

Extracted 2026-07-04 from the live site (WordPress 5.3.2, X theme 6.5.6, Cornerstone 3.5.5).
Raw HTML snapshots were parsed with a custom HTML-to-markdown extractor; text is verbatim from the site.

## Security / SEO issues (important)

- **Spam-polluted sitemap**: `https://ecoconserv.com/sitemap.xml` contains **200 SEO-spam URLs** (prefix `84b08bed_`, keywords like "turbotax", "taxation", "premature-ejaculation", "macho", etc.) and **zero legitimate URLs**. The spam pages themselves now return 404, but the sitemap still serves them and `robots.txt` points search engines at it. This is the residue of a past site compromise / spam injection. The rebuild should ship a clean sitemap; consider Google Search Console cleanup.
- `wp-sitemap.xml` returns 404 (expected — WP 5.3 predates core sitemaps).
- The site runs **WordPress 5.3.2 (Dec 2019)** with jQuery 1.12.4 and Revolution Slider 5.4.8.3 — all severely outdated; RevSlider in particular has a history of exploits, consistent with the spam injection above.

## Broken / empty / orphan pages

- `/news-7/` — **404**. News numbering jumps from news-6 to news-8; the "News 7" page (and its thumbnail `Picture5.png`) appear to have been deleted, but the gap remains.
- `/facts-figures/` — completely **empty** (banner heading only, no body content).
- `/our-clients/` — completely **empty** (banner heading only). Client logos exist only as an unlabeled logo strip on the home page.
- `/our-news/` — empty page ("Our news" heading only); superseded by `/ecoconserv-news/`. Orphaned.
- `/testing-header/` — leftover **test page** ("testing header"). Should not be migrated.
- `/public-consultations/` — has only a bilingual heading ("الإفصاح عن المعلومات المتعلقة بجلسة التشاور العام" / "Information Disclosure related to Public Consultations") and empty layout columns. **No actual disclosure documents or text**, even though the home page prominently links to it. Ask client for the intended content.
- News index (`/ecoconserv-news/`) uses **relative hrefs** (`News15`, `News-2`, …) that only work via WordPress' redirect guessing; several thumbnails are screenshots with alt text "Image" (no meaningful alt text anywhere on the site).
- No downloadable files (PDF/DOC/etc.) were found anywhere on the site.
- No contact form exists — contact is a mailto link + phone numbers + Google Maps embed only.

## Outdated information

- Footer copyright: "**Copyright © 2019** EcoConServ Environmental Solutions SAE" — stale.
- "**20 years of experience**" (home + about) — founded 1999, so this is now 27 years; the claim was written ~2019.
- Latest news item is **December 22, 2020** (news15). News section has been dormant for 5+ years — decide whether to refresh or drop dates.
- Careers page lists 3 openings (Business Development Manager, QA/QC Manager, Environmental Management Specialist) — likely stale; verify with client.
- The `<title>` branding is lowercase-ish "Ecoconserv" while the brand is written "EcoConServ" everywhere else.

## Typos / inconsistencies in source copy (left verbatim in the extracted files)

- what-we-do.md: "Socio-Economic **Reserach**" (→ Research).
- sectors/oil-gas.md: literal stray markup "**World Bank</>**" in the Giza North entry (broken tag in source); also "prepare **and** Environmental and Social Management..." (→ an) appears in several ENI project blurbs.
- sectors/more-projects.md: "**TOTAL E7P** Egypt" (→ E&P) and a run of unbalanced bold markers around it in the Medical Convoy entry.
- news/news-5.md: "financed by **the the** World Bank".
- about-team.md: "a wide range **clients**" (missing "of"); "It is **complimented** by top notch freelance consultants" (→ complemented).
- "International Finance **Cooperation** (IFC)" (should be Corporation) on oil-gas and infrastructure pages; the correct "Corporation" also appears — inconsistent.
- Sector naming is inconsistent between menu labels, page titles, and slugs: e.g. WP page title "Waste Water & Sanitation" vs on-page heading "Water & Wastewater" (slug `water-and-waste-water`); "Industry & Urban Development" lives at slug `construction`; Agriculture at `agriculture-2`; "Tourism & CZM" title vs "Tourism & Coastal Zone Management" heading.
- Counters differ between home (300 ESIA / 200 Social / 100 Waste / 100 Baseline) and about (adds 70 EHS Audits / 70 Training / 30 Quantitative Risk Assessments). Numbers are animated counter targets, extracted from `data-x-params`.
- Home hero is a Revolution Slider with two CTA buttons: "For Consultancy Services" (scrolls down) and "For Waste Management Services" (→ http://ecoconserv.net — sister company; the footer also links to http://www.ecoconserv.net). The consultancy/waste-management split between ecoconserv.com and ecoconserv.net should be preserved or rethought in the redesign.

## Arabic-language content found

- Home page, "public consultation" section: heading "الإفصاح عن المعلومات المتعلقة بجلسة التشاور العام" ("Information disclosure related to the public consultation session") with English subtitle, and button "معلومات إضافية" ("Additional information") linking to /public-consultations/.
- /public-consultations/ page: same bilingual heading; no further Arabic content.
- Careers page requires Arabic+English fluency in all job specs (content itself is English).
- Everything else on the site is English-only. No language switcher / no hreflang.

## Page inventory (source of truth: WP REST API `/wp-json/wp/v2/pages`, 38 published pages)

All published pages were captured. Mapping quirks:
- `construction` slug → "Industry & Urban Development" → `sectors/industry-urban-development.md`
- `agriculture-2` slug → "Agriculture" → `sectors/agriculture.md`
- `tourism` slug → "Tourism & CZM" → `sectors/tourism-czm.md`
- News slugs are inconsistent: `news-1`…`news-6`, `news-8`…`news-10` (hyphenated) but `news11`…`news15` (no hyphen).
- There are no blog *posts* at all — news items are static pages, so no dates/categories/RSS (the RSS feed is empty).

## Image notes

- Hero/section backgrounds are Unsplash stock photos (filenames retain photographer names, e.g. `bart-zimny-…-unsplash.jpg`). Verify licensing is fine for the redesign or replace.
- Client logo strip (home) images: UNDP, Shell ("Schell.png"!), AAIB, EIB, Eni, JICA, UNOPS, GIZ, Siemens, TOTAL, NREA, Schlumberger + generic `Client1.png`–`Client5-1.png` and `unnamed.png` (unidentified logos — ask client to name them; likely include World Bank, EBRD, IFC, AfD, KfW based on project content).
- Alt text is missing or the literal word "Image" on every image — redesign should add real alt text.
- News thumbnails (`Picture1…Picture15`, `Picture100`, `Picture9-Copy`) are image-only links with no captions.
