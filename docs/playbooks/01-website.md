# 01 – Website

Hosting is always **Cloudflare Pages** (see [hosting standard](../hosting.md)). Plain HTML for Simple/Standard (like Avera), Astro for larger sites. Forms are always the **GHL form embed** (tradies) or Formspree (non-GHL sites). Never Netlify Forms.

## Build
- [ ] Pages by tier:
  - Simple: Home, Services (all on one page), About, Contact, Gallery
  - Standard: + a page per service (up to 10) + 5 suburb pages + project pages
  - Premium: + every service, 15 suburb pages, custom features
- [ ] Each page: unique title (keyword + suburb + business), meta description, one H1, canonical, Open Graph image
- [ ] LocalBusiness schema on every page (name, phone, address or service area, hours, ABN where relevant)
- [ ] Click-to-call phone in header and on every page; the number is the client's **advertised business number**
- [ ] Contact page: GHL **Website Quote Form** embed (see 04), "what happens next" steps
- [ ] `/thanks` page (noindex): the form redirects here so Google Ads can count the lead
- [ ] `/privacy` Privacy & Terms page (copy Avera's, change business name, ABN, contacts); footer link on every page
- [ ] Service-page quote buttons link to `/contact?service=<Exact Service Option>#quote` (pre-selects the form)
- [ ] Gallery of real job photos (compressed, descriptive alt text, no stock photos pretending to be theirs)
- [ ] Reviews/testimonials section (real ones only)
- [ ] Footer: "Website by TradeBooked"; business name, ABN, service area, hours
- [ ] 404 page, favicon, apple-touch-icon
- [ ] GHL chat widget embed (`<script src="https://widgets.leadconnectorhq.com/loader.js" … data-widget-id="…">`) just before `</body>` on every page, if the client has the chatbot. Check the bubble clears any sticky mobile call bar (widget bottom offset ~80px)
- [ ] Google tag (Ads conversion tracking) in every `<head>`; phone-tap conversion script (see 03)
- [ ] `sitemap.xml` (indexable pages only) and `robots.txt` pointing to it

## Files Cloudflare needs (in the published folder)
- [ ] `_redirects`:
  - old-site URLs → new pages (crawl the old sitemap/links first, 301 each one)
  - `/book` → the client's GHL booking calendar link (302)
  - `/review` → the client's Google review link (302)
- [ ] `_headers`: security headers, CSS/JS no-cache, images long cache, `noindex` for any internal files

## Go live
- [ ] Push to the client's repo/branch; Cloudflare Pages project: no framework, empty build (or `npm run build` / `dist` for Astro)
- [ ] Add the domain to Cloudflare (free plan), import DNS, then **compare with the old DNS host**: copy anything missing (SPF includes, DKIM, `_domainkey`, verification TXT). Website records grey-cloud until the Pages switch
- [ ] Client (or us) changes nameservers at the registrar; wait for "Active"
- [ ] Pages → Custom domains: apex + www (replaces the old A/CNAME). Redirect rule www → apex (301, keep path and query)
- [ ] SSL/TLS: Full, Always Use HTTPS on
- [ ] Check live: every page 200, old URLs 301, `/book`, `/review`, form → `/thanks`, phone links, 404, email still working (send a test to info@)
- [ ] Delete any old hosting (export old form submissions first and import them into GHL with a tag)

## Ongoing ($99/mo website care)
- [ ] Monthly: check the site loads, forms work, update photos/gallery on request, small text edits within 2 business days
