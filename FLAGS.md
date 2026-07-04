# FLAGS — Things to review before launch

Everything below came out of the full content extraction of ecoconserv.com (37 pages, saved verbatim in `content/`). Nothing has been removed from the content — but these items need your decision or the company's input.

## 🔴 Important — security & trust

1. **The old site was compromised at some point.** Its `sitemap.xml` contains 200 spam URLs (tax/adult-keyword spam, prefix `84b08bed_`) and zero real pages, and `robots.txt` still points search engines at it. The spam pages themselves are gone (404), but Google may still associate the domain with them.
   - The site runs WordPress 5.3.2 (Dec 2019) with Revolution Slider 5.4.8.3 — a plugin with a long exploit history, the likely entry point.
   - **Action:** when the new site launches, ship a clean sitemap, verify the domain in Google Search Console, and request removal/recrawl. Decommission the old WordPress entirely (don't leave it reachable on a subdomain).

## 🟠 Content gaps — need input from the company

2. **Public Consultations page is empty.** The homepage prominently links (in Arabic + English) to an "Information Disclosure related to Public Consultations" page — but the page has no documents or text at all. This is often a **donor compliance requirement** (World Bank/EBRD disclosure), so it shouldn't stay empty. → What should be published there?
3. **"Our Clients" and "Facts & Figures" pages are completely empty** on the old site (heading only). The client logos exist only as an unlabeled strip on the homepage. → Keep as pages (I can populate them from homepage data) or drop?
4. **Unidentified client logos:** the homepage strip has generic files (`Client1.png`–`Client5.png`, `unnamed.png`) alongside UNDP, Shell, AAIB, EIB, Eni, JICA, UNOPS, GIZ, Siemens, TOTAL, NREA, Schlumberger. Project pages also repeatedly cite **World Bank, EBRD, IFC, AFD, JICA, EIB, AfDB, UNIDO, KfW** as funders. → Please name the unidentified logos so we can render them properly (ideally as crisp SVGs).
5. **Careers page lists 3 openings** (Business Development Manager, QA/QC Manager, Environmental Management Specialist) — posted years ago. → Still open?
6. **News is dormant** — newest item is Dec 22, 2020. The new design shows dates, which makes this obvious. → Get 2–3 recent projects/announcements to launch with, or we launch the section as "Projects & News" where older items read as project references rather than stale news.

## 🟡 Stale / inconsistent facts (I applied a fix, you verify)

7. **"20 years of experience"** — written in 2019; the firm was founded in 1999, so it's now **27 years**. New site says "Since 1999 / 27 years" (never goes stale in the "Since 1999" form). → Confirm.
8. **Copyright "© 2019"** → updated to 2026 (auto-updates going forward).
9. **Stat counters differ between pages:** Home shows 4 (300 ESIAs, 200 social/resettlement, 100 waste, 100 baseline); About shows 7 (adds 70 EHS audits, 70 training projects, 30 quantitative risk assessments). Kept both as-is, but → are these numbers still current in 2026? Great opportunity to update them upward.
10. **Sector naming is inconsistent** across menus/titles/URLs on the old site (e.g. "Waste Water & Sanitation" vs "Water & Wastewater"; "Industry & Urban Development" lives at slug `/construction`; Agriculture at `/agriculture-2`). New site uses one canonical name per sector and clean URLs, with the old names preserved in content.

## 🟢 Typos found in source copy (kept verbatim in `content/`, corrected in the new site)

- "Socio-Economic **Reserach**" → Research (What We Do)
- "financed by **the the** World Bank" → the (News #5)
- "**TOTAL E7P** Egypt" → TOTAL E&P (More Projects)
- "International Finance **Cooperation** (IFC)" → Corporation (Oil & Gas, Infrastructure — the correct form also appears elsewhere)
- "a wide range clients" → a wide range **of** clients; "complimented by" → **complemented** by (Team page)
- Stray broken markup `</>` in the Giza North project entry (Oil & Gas)
- "prepare **and** Environmental..." → **an** (several ENI project blurbs)

## 💡 Suggestions (my recommendations, not yet built)

- **Add a contact form.** The old site has none — only a mailto link to genena@ecoconserv.com. A form + a general inbox (info@ecoconserv.com) looks more institutional and protects the CEO's address from scrapers.
- **Turn the ~90 named past projects** (currently buried as text lists on 9 sector pages) into a **filterable "Projects" database** — filter by sector, country, service, funder. This is the strongest credibility asset the company has, and it becomes trivial to manage from the phase-2 dashboard.
- **Arabic:** the only Arabic on the site is the consultation notice. Given the Egypt/MENA client base, consider a proper AR version later — the new build will be i18n-ready either way.
- **Real alt text everywhere** (old site has none) + proper SEO metadata per page — included in the build.
- **The ecoconserv.net split:** the hero sends "Waste Management Services" traffic to the sister site (ecoconserv.net). Preserved in all three designs — but confirm ecoconserv.net is alive and maintained, otherwise this is a dead-end CTA.
- **Unsplash stock heroes:** old site's big photos are generic stock. If the company has real project photos (site visits, consultations, field work), they'd transform the design's credibility. The new design uses stock as placeholders, easily swapped from the dashboard later.
