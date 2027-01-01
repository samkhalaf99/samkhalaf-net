SAM KHALAF — PERSONAL PAGE — samkhalaf.net
==========================================
One-page static site, no build step. Same fonts and layout family as samkhalaf.org, copper accent.

FILES
  index.html      the page: hello, the three sites, where, languages (with an Arabic paragraph),
                  community (United Way, SAE International), school, photos, find me
  404.html, sitemap.xml, robots.txt, site.webmanifest, og-image.png, favicons
  _redirects (www -> apex), _headers (caching, security headers)
  assets/  fonts (self-hosted), mark.svg, headshot (webp + full-size JPEG), on-site portrait (webp + JPEG)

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
