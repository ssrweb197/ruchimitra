# RuchiMitra source audit

Audit date: 1 December 2026  
Repository: https://github.com/ssrweb197/ruchimitra  
Audited branch: main  
Working branch: audit/ruchimitra-privacy-seo-fixes

## Scope checked
- Homepage and primary JavaScript application
- 12 recipe pages
- 3 cooking guides
- About, Contact, Privacy, Terms, Disclaimer and FAQ pages
- ads.txt, robots.txt and sitemap.xml

## Findings

### Fixed on this working branch
- Privacy policy previously said advertising services might be added in the future, while the homepage already loaded the Google AdSense script.
- Privacy policy did not describe the browser localStorage features found in app.js: favourites, shopping list, locally saved recipe reviews and ingredient prices for recipe costing.
- Updated privacy-policy.html to accurately describe those observed features and the Google advertising script, with links to Google's privacy/advertising information. No claim is made that AdSense approval or ad serving is active.

### SEO and crawlability
- Homepage has a title, meta description, canonical URL, Open Graph metadata, Twitter metadata, and Organization JSON-LD.
- Recipe pages have individual titles, descriptions, canonical URLs and Recipe JSON-LD.
- sitemap.xml currently lists 22 URLs: homepage, 12 recipes, 3 guides and 6 supporting pages.
- robots.txt allows crawling and references the sitemap.
- ads.txt publisher ID matches the AdSense client ID present in the homepage script (pub-8708174869828941).
- Improvement opportunity: homepage social preview currently points to logo.svg and Twitter uses a small summary card. A dedicated 1200x630 share image would be a better social preview.

### Content and recipe accuracy — needs owner/test-kitchen validation
- The homepage app.js recipe dataset contains 12 recipes and quantity calculator ingredient data.
- Some ingredient descriptions are explicitly incomplete, e.g. “Salt and spice mix (exact blend unspecified)” and “Cumin and black pepper (combined; split unspecified)”. These should be resolved with exact ingredient breakdowns before presenting those recipes as fully precise.
- The quantity calculator scales ingredient amounts proportionally. This is useful as an estimate, but salt, chilli, souring agents, water and cooking time may not scale linearly. The FAQ already cautions users about this.
- Pickle pages include safety cautions and avoid claiming a validated shelf life. Their exact preservation proportions and method still require verification against a tested food-preservation recipe. Do not invent curing periods or shelf-life claims.
- I did not certify recipe taste, safety, or exact quantities. These require a qualified/test-kitchen review.

### Technical and live-site checks not certified
- This is a source review of the GitHub default branch, not a complete browser/device test.
- The live Cloudflare Pages deployment could not be fetched by the available page inspection in this audit, so deployment parity, live HTTP status, mobile rendering, form delivery and current AdSense account status remain unverified.
- No production deployment was made.

## Next recommended actions
1. Review and merge this privacy-policy correction after checking the diff.
2. Verify the deployed page and Google AdSense account status in the respective dashboards.
3. Confirm exact ingredient splits and test recipe quantities, especially preserved-food recipes.
4. Consider a dedicated social sharing image for the homepage.
