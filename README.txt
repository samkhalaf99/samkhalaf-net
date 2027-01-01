SAM KHALAF — PERSONAL PAGE — samkhalaf.net
==========================================
Bilingual static site, no build step. Latin type is the same family as samkhalaf.org / .com
(Cormorant, Inter, JetBrains Mono); Arabic type is Reem Kufi (display) and Amiri (text).
Ivory, lapis and gold, with an eight-pointed-star pattern (assets/pattern-star*.svg).

FILES
  index.html      English page: hero, numbers band, the three sites, story (with the Michigan-to-Arizona
                  journey graphic), school, milestones timeline, heritage (ahlan wa sahlan, Arabic
                  paragraph, three proverbs), photos (the five pictures of Sam + usage terms), off the
                  clock (the workbench album), community, languages, find me (contact card + copy-email)
  sam-khalaf.vcf  the contact card the "Save my contact card" button downloads (name, title, email,
                  the three sites, LinkedIn, city). No phone number on purpose.
  ar.html         the same page in Arabic, right-to-left, served at /ar (hreflang-linked both ways)
  404.html, sitemap.xml (with hreflang alternates), robots.txt, site.webmanifest,
  og-image.png (English preview), og-image-ar.png (Arabic preview), favicons
  _redirects (www -> apex, /ar.html -> /ar), _headers (caching, security headers)
  assets/  fonts (Latin + Arabic, all open-licence, licences included), mark.svg, patterns,
           the five pictures of Sam: headshot, on-site portrait, site exterior, office portrait,
           W. P. Carey / ASU campus (webp + full JPEG). These are the ONLY photos of Sam on the site,
           by his choice (Dec 31, 2026); do not add more portraits without asking.
  assets/album/  the off-the-clock album: 12 photos from the degree, the workbench and the park (no
           pictures of Sam). Each photo is a pair, NAME-800.webp (shown on the page) and NAME.jpg (full size:
           opened by the photo viewer, listed in sitemap.xml and in each page's ImageObject data so
           Google Images can pick it up). Location and camera metadata is stripped from every file.

EDITING
  styles.css is linked as /styles.css?v=DATE in both pages and cached for a day. After any CSS change,
  bump the ?v= value in index.html and ar.html so phones that cached the old file pick up the new one.
  Keep the two pages in step: a change to index.html usually needs the same change in ar.html.
  Arabic text must stay inside elements with lang="ar" dir="rtl" (already in place) so the
  fonts and direction apply. To add a photo to the press-kit gallery: drop the file in assets/, add a
  <figure> to the gallery in both pages, and an <image:image> entry to sitemap.xml.
  To add a photo to the album: export NAME-800.webp and NAME.jpg into assets/album/ (name it
  sam-khalaf-what-it-shows), copy one <figure> in the "album mixed" block of
  both pages (file names, width/height, alt, the two caption spans), add an ImageObject to each
  page's JSON-LD and an <image:image> entry under both URLs in sitemap.xml. The viewer picks up any
  <a data-view> automatically.

1. CONTACT EMAIL (already filled in)
   The page shows sam@samkhalaf.com. Set up forwarding for that address at GoDaddy (see the
   samkhalaf.com README) so mail reaches your inbox. To change it later, replace both occurrences
   in index.html.

2. PUT IT ON GITHUB
   New repository (e.g. samkhalaf99/samkhalaf-net). "Add file" > "Upload files": drag the top-level
   files, then drag the assets FOLDER itself, commit.

3. DEPLOY ON NETLIFY
   Add new site > Import an existing project > GitHub > the repository. No build command,
   publish directory "/". Deploy.

4. CONNECT THE DOMAIN
   Domain management > Add a domain > samkhalaf.net. Create the DNS records Netlify shows at
   GoDaddy (or move the nameservers to Netlify DNS). HTTPS is automatic. Make samkhalaf.net primary.

5. AFTER IT IS LIVE
   - Google Search Console: Domain property "samkhalaf.net", submit https://samkhalaf.net/sitemap.xml,
     request indexing for https://samkhalaf.net/ (one request).
   - Bing Webmaster Tools: add the site, submit the sitemap.
   - Tell Claude it is live so samkhalaf.org links back (footer, Person sameAs, humans.txt).
   - LinkedIn website slot: samkhalaf.net, type Personal.

WHAT CHANGES HERE, AND WHAT DOES NOT
   This page is meant to stay short and personal. Facts that belong to the portfolio (roles, projects,
   credentials) are linked to samkhalaf.org rather than repeated, so the two sites never compete.
   Update this page when something personal changes: city, languages, volunteering, the MBA, photos.
