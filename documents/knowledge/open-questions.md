# Open questions

Items here are unresolved and must not be silently assumed.

## Organization and content

- Confirm approved short biography for Петро Чекаль, Ганна Франик, and Олена Мордик (team roles confirmed 2026-11-17, see team-cv.md).
- Map ЄрміловЦентр, MH4U, European Cultural Foundation, and other partners/donors to exact projects and approved logo assets.
- Confirm the public list, date, location, team, and outcomes for each older project.
- Decide which policies and reports are ready for publication.
- Confirm the preferred English organization description.

## Product

- Confirm final Latin transliteration of every route slug, particularly `istoriia-vulytsi` and individual street names.
- Decide whether autonomous projects share a cookie-free analytics solution.
- Decide whether events and opportunities are one page or two when enough content exists.

## Site content model (2026-10-29)

- «Покажіть свої документи…»: restore as a subsite from the saved copy or migrate into a large main-site project page?
- Section name: «Люди» or «Автори»? Team as a separate tab or a block in «Про нас»?
- Donations: which account of ГО «Символ» (UAH and foreign currency), which card acquiring, non-profit register status.
- Patron tiers and what patrons receive.
- Newsletter service (or Telegram channel only).
- Which donor names, credit lines, and logos may be published for each project (Voices in Motion has EU / European Cultural Foundation visibility requirements to check in the grant agreement).
- Public status, dates, and roles for «Ті, що побачили світ (Мілан)» and «Відкрита книга: поліаморія».
- Vector (SVG) version of the logo for the intro animation.

## Покажіть свої документи… (2026-10-29)

- Which November programme events took place as planned, their times, and speakers (ZMINA, artist talk guests).
- Project site `documentsart.symbol.ngo`: decided 2026-11-19 (`USER_CONFIRMED`, Петро Чекаль) to move the exhibition site from `symbol.ngo/documentsart/` to its own subdomain with its own SEO. Done 2026-12-16: repository `NGO-Symbol/documentsart`, deploy key, `DOCS_*` variables, Cloudflare CNAME (DNS only), HTTPS enforced, `DOCS_LIVE=true`; old `/documentsart/…` pages redirect. Open: add `https://documentsart.symbol.ngo/sitemap.xml` to Search Console (owner's Google account; `documents/operations/deployment.md` §4a).
- «Голоси у русі»: official «Funded by the European Union» emblem file for the donor tile (now text only).
- Photographer credits for event photos and for photos not marked «Chekal».
- Partner and donor logo files and permission to show them.
- Team: see `team-cv.md` → Open (Олена Мордик bio, Ганна Франик public name, PSD volunteers, Kharkiv Sea role wording).
- Which PSD artworks are shown in the photos (captions are generic until confirmed).

- Zakon font: confirm the web-embedding licence.
- Kharkiv Sea 2026: confirm dates (14–23.08 from photo folders) and programme.
- Full English translation of page texts (URL pattern decided in ADR-0009; interface and project titles are translated, page bodies are not).
- Logo files for partners without one (Grynyov Art Collection, President's grant, Здибанка, Khust theatre, Uzh Station, Ucraina Più) and confirmation that partners agree to logo use; current logos come from the shared Drive (Nema) and the organizations' own websites.

## Design

- Design pass: exact tone values (type pair from the design-system branch: Playfair Display + Commissioner + logo face for labels; on 2026-10-29 Петро asked for the team-supplied Zakon on the main site — reconcile), dark theme — decided 2026-10-29: light and dark modes with a toggle (see design-system.md), square vs softer card shapes, photo treatment, hero animation personality.
- Choose how widely to use the logo typeface (options A–D in the artifact «Шрифт Символу»; recommended: wordmark and name, plus navigation, eyebrows, tags and button labels). Confirm the font author's permission (Oleksii Chekal) to publish it as a web font on a public site.
- Migrate `apps/main` and `apps/istoriia-vulytsi` to the design system (page by page, using the gallery templates). `apps/main` has started: header and switches are shared components, imported one by one through a token bridge in `main.css`.

## Infrastructure

- Launch: resolved 2026-10-30 (`USER_CONFIRMED`) — symbol.ngo and the exhibition site (/documentsart/) are open to search engines (`indexable = true`), `robots.txt` points to the sitemap. «Історія моєї вулиці» (my-street) stays hidden until its own launch. Done 2026-11-15: complete sitemap with `lastmod`, structured data, titles and descriptions, SEO gate (see `changes/2026-11-15-seo-release.md`). Next: Search Console.
- Invite remaining editors to the `NGO-Symbol` organization with Write access.
- Decide whether pull requests need a human approval before going live (currently CI only).
- Configure GitHub CLI authentication on each editor's computer.

- «2, 10, 300 років потому»: website or social page of the partner Union Forum (logo only so far).

## Analytics, privacy and operations (2026-11-15)

- Create the GA4 property (measurement id), the Cloudflare Web Analytics token and the Telegram alert bot with its two GitHub secrets (guides in `documents/operations/owner-*.md`).
- Who owns each outside account (`documents/operations/services.md`, «to fill»); who owns the Clarity project `z5y92kh1wr`.
- Confirm the full legal name «Громадська організація «Символ»» against the ЄДР extract, and whether the organization is in the Register of non-profit organizations (needed for Google for Nonprofits).
- Legal basis for cookieless Cloudflare Web Analytics and the rights wording: ask a lawyer to confirm.
- Re-check Clarity cookie lifetimes in a browser when it is switched on (Microsoft publishes none).
- Self-host IBM Plex Mono on the exhibition project page to drop the Google Fonts request (named on the privacy page today).
- Add `/privacy` and `/en/privacy` to `sitemap.xml`.
- Who owns the Cloudflare account (registrar and DNS for `symbol.ngo`): the team will tell (2026-11-17). Needed for the Cloudflare Web Analytics token.
- Search Console: whether a property for `symbol.ngo` already exists under `ngo.symbol@gmail.com` (two `google-site-verification` TXT records exist); the team checks and adds the developer as owner.
- GA4 property: to be created later under `ngo.symbol@gmail.com`.
