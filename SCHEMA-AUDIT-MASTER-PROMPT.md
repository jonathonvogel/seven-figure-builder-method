# Schema Audit Master Prompt

Save this file. Paste the entire block below into any AI coding tool when you want to generate a comprehensive schema audit dashboard for any website. It works on static HTML sites, React/Next.js, Astro, Hugo, WordPress, or any other stack — the prompt tells the AI to auto-detect the tech and adapt.

---

```
You are to do two things for this website:

1. Generate a brand new `/schema/index.html` page — a self-contained, beautiful,
   noindexed internal audit dashboard.
2. Generate or update a `GEO-IMPLEMENTATION-CHECKLIST.md` file documenting every
   SEO, GEO, and schema signal on every page, with gaps flagged.

---

## PHASE 1: DISCOVERY (do NOT skip, do NOT rush)

### Step 1A — Site-wide inventory
- List every single page/route in the site. Use the sitemap, navigation, file
  system, or router config to find them all. Do not assume any page.
- For each page, note: URL, page title, type (homepage, about, blog post,
  product, contact, bio, landing page, etc.).
- Identify the tech stack (static HTML, Next.js, Astro, Hugo, WordPress, etc.)
  and note it.

### Step 1B — Extract the FULL current state from EVERY page

For every single page, extract ALL of the following signals. Be exhaustive:

1. SEO meta tags:
   - <title>
   - <meta name="description">
   - <meta name="robots"> (index/noindex, follow/nofollow, max-snippet, etc.)
   - <meta name="keywords">
   - <link rel="canonical">
   - <meta name="viewport">
   - Any other meta tags (author, theme-color, etc.)

2. Open Graph tags:
   - og:title, og:description, og:url, og:type, og:site_name, og:image,
     og:image:width, og:image:height, og:locale
   - article:published_time, article:modified_time, article:author (if blog)

3. Twitter Card tags:
   - twitter:card, twitter:title, twitter:description, twitter:image,
     twitter:site, twitter:creator

4. Structured data (JSON-LD, microdata, RDFa):
   - For every JSON-LD <script type="application/ld+json"> block, parse it and
     return: @type, @id, and EVERY property present (name, url, address,
     geo, sameAs, openingHours, aggregateRating, founder, areaServed,
     hasOfferCatalog, alumniOf, memberOf, knowsLanguage, worksFor, author,
     publisher, datePublished, dateModified, keywords, articleSection,
     mainEntityOfPage, inLanguage, isAccessibleForFree, breadcrumb items,
     FAQ question/answer text, etc.)
   - Count total JSON-LD blocks, total unique @types used.

5. GEO/location signals:
   - Any addresses (street, city, region, postal code, country) in JSON-LD
     or visible on page
   - GeoCoordinates (latitude, longitude)
   - areaServed entries (cities, regions, states)
   - Google Maps links or embedded maps
   - OpeningHoursSpecification
   - Phone numbers (telephone property in schema + visible on page)
   - Email addresses
   - sameAs/social profile URLs
   - Any alternate locations, service areas, or multi-location data

6. Global SEO assets (check these files exist and catalog their contents):
   - /robots.txt (list every rule, every user-agent, every crawler by name)
   - /sitemap.xml (count URLs, list priorities, check for lastmod/changefreq)
   - /llms.txt or /llms-full.txt (if exists)
   - /_redirects or netlify.toml or vercel.json redirect rules
   - Favicon, apple-touch-icon
   - Any manifest.json
   - RSS/Atom feed URLs

---

## PHASE 2: GENERATE THE AUDIT DASHBOARD

### Step 2A — Create `/schema/index.html`

This is a SINGLE, self-contained HTML file. No external CSS or JS dependencies.
Must be beautiful, responsive, and print-friendly. Use inline CSS only.

Required sections (in order):

#### 1. Header
- Title: "Schema & SEO Audit"
- Subtitle: "[Site Name] — Comprehensive page-by-page GEO & structured data
  inventory"
- Dark green header bar with white text (business-like but clean)

#### 2. Summary Grid (6 stat cards in a row, responsive grid)
- Total pages indexed
- Total unique JSON-LD @types
- Total Person/Organization schemas
- Total BreadcrumbLists
- Total FAQ/HowTo/Q&A pages
- Total AI crawlers allowed in robots.txt

#### 3. Global SEO Assets
- A two-column tag-grid showing every global asset:
  robots.txt (summary + link), sitemap.xml (URL count + link), llms.txt,
  OG image path, favicon, Twitter card default, redirects, phone, email,
  language, meta robots default, and anything else site-wide.

#### 4. AI Crawler Allow List (from robots.txt)
- Grouped by company (Anthropic, OpenAI, Google, Meta, etc.)
- Show each crawler name in a mono tag/badge
- If robots.txt disallows some, show those in red
- Total count by company

#### 5. Page-by-Page Schema Detail
- One expandable <details> section per page
- The <summary> shows: page route, page type badge, count of JSON-LD blocks
- Inside the expanded section, for EACH JSON-LD block on that page:
  - @type as a heading
  - @id if present
  - A property table: left column = property name (mono, green), right
    column = value. For boolean values show checkmark/cross. For arrays,
    show all items separated by commas or as a sub-list. For nested objects,
    show as indented JSON or a sub-table.
  - If the page has NO schema, show an italic "No structured data" message.

#### 6. JSON-LD Type Inventory
- A summary table: @type | Count | Purpose (1-line description of what
  that Schema.org type signals to search engines)

#### 7. Data Gaps & Action Items
- A table: Gap | Location | Recommended Action
- Parse the full audit to find:
  - Pages missing meta descriptions
  - Pages missing OG images
  - Pages missing canonical URLs
  - Schema types missing recommended properties (e.g., Attorney without
    alumniOf, LegalService without geo, etc.)
  - Blog posts where author is Organization instead of Person
  - Images with non-standard filenames
  - Sitemap missing lastmod/changefreq
  - Any pages with no structured data at all
  - Missing knowsLanguage on Person/Attorney schemas

#### 8. GEO Readiness Checklist
Show these 8 signals as a checklist table (Signal | Status | Notes):
  1. Answer-first content (does site answer user questions directly?)
  2. Named authorship (are content authors named Persons, not Organization?)
  3. Structured Q&A (FAQPage/HowTo/QAPage present?)
  4. NAP consistency (Name/Address/Phone same everywhere in schema + visible?)
  5. Social proof (AggregateRating, Review, testimonials in schema?)
  6. Service catalog (hasOfferCatalog or Service types?)
  7. Geo signals (GeoCoordinates, areaServed, PostalAddress present?)
  8. Multilingual signals (knowsLanguage, hreflang, inLanguage present?)

#### 9. Validation Links
- Link to Schema.org Validator
- Link to Google Rich Results Test
- Link to Google Search Console
- Link to Bing Webmaster Tools
- Note to paste individual page URLs for testing

#### 10. Footer
- "Generated on [date]" and "[Site Name] — Internal use only"

### Step 2B — Styling requirements
- CSS variables: --red for accent, --green for success, --bg #f5f5f5,
  --card #fff, --text #222, --muted #666, --border #ddd
- Responsive: stat cards wrap on mobile, tables scroll horizontally
- Dark code blocks for JSON samples (background #1e1e1e, light text)
- Smooth expand/collapse on <details> (native, no JS needed)
- Max-width container ~960px, centered
- No external fonts, use system font stack
- Print-friendly: remove backgrounds, show all details open

### Step 2C — Meta tags on the schema page itself
- <meta name="robots" content="noindex"> (this page is for humans only)
- <title>Schema & SEO Audit | [Site Name]</title>

---

## PHASE 3: UPDATE GEO-IMPLEMENTATION-CHECKLIST.md

Create or update this file with:

### Section 1: Completed (per page)
A checkbox list per page showing every schema type deployed and key properties.
Format:
```
### Homepage (`/index.html`)
- [x] `LegalService`: name, url, telephone, PostalAddress, GeoCoordinates,
      OpeningHoursSpecification, areaServed (12 entries), AggregateRating,
      hasOfferCatalog (6 services), founder, sameAs (7 URLs)
- [x] `WebSite`: name, url, publisher ref
- [x] `FAQPage`: 5 Q&As on [topic]
```

### Section 2: Validation Steps
Numbered list of 4 steps:
1. Paste any URL into Schema.org Validator
2. Paste key pages into Google Rich Results Test
3. Submit sitemap via Search Console
4. Test crawler access via robots.txt Tester

### Section 3: Known Data Gaps
A markdown table: gap | location | recommended action

### Section 4: Files Modified
A list of all files touched in this session.

---

## CRITICAL RULES

1. NEVER fabricate data. Only include what you actually found.
2. If a property is missing, say so — do not invent it.
3. Parse the actual HTML files. Do not summarize from memory.
4. Every page must have its own section in the audit. No lumping pages together.
5. If the site has 50+ pages, group similar page types but still list every URL.
6. The schema page must be NOINDEXED so search engines ignore it.
7. If the site uses a CMS or framework, adapt — but the output (schema/index.html
   and checklist.md) format stays the same.
8. Double-check all URLs in links are correct relative paths.
```
