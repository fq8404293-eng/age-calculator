# CalclyWorld SEO update — 4 November 2026

This package contains a conservative technical SEO cleanup based on the uploaded website source. It does not guarantee rankings or traffic; search performance depends on indexing, search demand, competition, content usefulness, reputation and external signals.

## Changes made

1. Fixed malformed canonical URLs on `recipe-converter.html`, `water-reminder.html`, and `weight-converter.html`.
   - Corrected the corresponding Open Graph URL values.
   - Corrected the malformed structured-data URL in `water-reminder.html`.
2. Standardized internal homepage navigation links from `index.html` to `/`, including links with homepage fragments. The homepage canonical already points to `/`.
3. Added the missing `calculator-directory` fragment target on `category.html` so the category-page Calculators navigation link works.
4. Removed the duplicate URL from `sitemap.xml`. The sitemap now contains 99 unique URLs and parses as valid XML.
5. Shortened 79 long page titles to retain the primary calculator/tool phrase plus the CalclyWorld brand. This is intended to make titles clearer in search results; Google may still rewrite titles.

## Validation performed

- 102 HTML files present.
- 93 JavaScript files passed `node --check` syntax validation.
- 0 missing local HTML/CSS/JS/image references detected by the local link check.
- 0 broken local HTML fragment links detected by the local link check.
- 99 canonical tags found across indexable content pages; no duplicate canonical URL values found.
- Sitemap XML parses successfully; 99 URLs, all unique, and all map to files or the root homepage.
- No duplicate HTML IDs detected in the earlier source scan.

## Important limitations

- JavaScript syntax validation does not prove that every calculator formula or user interaction is mathematically correct. Formula-by-formula and browser interaction testing remains necessary.
- Financial, tax, legal, medical, and construction assumptions can change or depend on jurisdiction. Verify current official sources before relying on or publishing those assumptions.
- This source package cannot reveal Google Search Console indexing exclusions, impressions, clicks, average positions, GA4 data quality, or live Core Web Vitals.
- No automated title or metadata change can guarantee higher rankings. Search intent, unique utility, accuracy, trust, links and competition matter.

## After deploying

1. Extract these website files into the existing local Git repository. **Do not replace or delete your existing `.git` folder.**
2. Preview the site locally and test the affected pages, especially the three repaired canonical pages, category page, homepage navigation, and financial calculators.
3. Commit and push the changes to the existing GitHub Pages repository.
4. Open `https://calclyworld.com/robots.txt` and `https://calclyworld.com/sitemap.xml` after deployment. Confirm they load and the sitemap contains the updated URLs.
5. In Google Search Console, inspect the URL Inspection result for the three repaired pages and the homepage. Confirm Google's selected canonical is the expected URL.
6. Resubmit `https://calclyworld.com/sitemap.xml` in Search Console. A sitemap submission is a discovery hint, not a guarantee of indexing.
7. Request indexing only for the homepage and the three corrected pages after the live deployment is verified. Avoid repeatedly requesting indexing for every URL.
8. Export the last 3 months of Search Console Performance (Queries, Pages, Countries) and Indexing > Pages. Those reports are needed to diagnose why organic traffic is low.

## Suggested next product/content work (not changed automatically)

- Improve the Pet Age Calculator with a clearly explained, size-aware dog-age method backed by veterinary sources. Do not present a universal dog-year multiplier as scientifically exact.
- Make the Retirement Calculator's 4% withdrawal rate clearly visible and editable, and explain that it is an assumption rather than a guarantee.
- Explain that the Water Reminder's 35 mL/kg value is a rough planning estimate, not a medical prescription; total water needs vary and include food and other drinks.
- Add country/currency context to financial tools (for example, USD for US mortgage/tax tools and INR for Indian EMI/SIP/RD tools), and clearly identify which assumptions users can change.
- Improve pages with generic or repetitive content by adding original worked examples, formula explanations, limitations, and relevant official references. Do not add filler text just to increase word count.
- Test the Resume Maker's PDF output on actual Android and iOS devices, as well as desktop browsers.
