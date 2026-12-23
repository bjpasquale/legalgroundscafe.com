# Legal Grounds Café — legalgroundscafe.com

Static brochure site for Legal Grounds Café, 1208 Kirkwood Highway, Elsmere, DE 19805. Replaced the
Squarespace site in September 2026. Ben manages it; the café is presented by the family law firm
(Doroshow, Pasquale, Krawitz & Bhaya) and is an OTHA-adjacent family business, not an OTHA property.

## How it works
- **No framework.** `node build.mjs` renders `dist/` from `data/*.json` plus hand-written page
  templates inside `build.mjs`. Shared styles in `assets/site.css`; the open-now badge and closure
  banner are `assets/site.js` (client-side, from hours embedded in each page).
- **Data is the source of truth.** `data/menu.json` (items, prices, dietary tags, seasonal block),
  `data/hours.json` (regular hours, holiday closures, one-off overrides), `data/site.json` (address,
  phone, links, form endpoint), `data/press.json` (press, review sites, guest quotes). Edit the JSON,
  never the generated HTML. The menu page, footer hours, open-now badge, and JSON-LD all derive
  from these files, so a fact lives in exactly one place.
- **Deploy:** push to `main` → `.github/workflows/deploy.yml` builds and publishes to GitHub Pages.
  `dist/` is git-ignored. The `CNAME` file (`legalgroundscafe.com`) makes it build for the
  domain root; without it the workflow builds a preview under `/<repo>`.
- **Newsletter signup** links to Square's free hosted sign-up page (`site.json → signupUrl`); those emails land in Square's Collected Emails as the café's own data and export normally.
- **Forms** (private room request) post to FormSubmit at `site.json → formEndpoint` to Jeff Maverick, with Sam Alvarez on `_cc` (`site.json → formCc`); Ben 12/16/2026. Activation goes to the primary address (Jeff)
  FormSubmit needs a one-time activation click from that inbox after
  the first submission. No account, no server.

- **Holidays** (standing policy, emailed to Bob/Kathleen/Marty 12/16/2026; matches Square sales since 2022): closed Labor Day, Thanksgiving, Christmas Day; New Year's Day 8:30 am–3 pm; Easter Sunday 7 am–2 pm; all other holidays normal hours; snow closings decided day-of. Each December, add next year's dates to `data/hours.json` and to Square (Locations → Legal Grounds Cafe → Special hours; entered through 2027). Google's listing is separate (Square isn't connected to it).
- **Square location listing** (Ben 12/16/2026): hours match the site, phone (302) 543-7350, email Jeff. Keep the two in step.

- **Photos:** `assets/img/`. Placeholders (`.ph` blocks in `build.mjs`) mark where real photos go;
  swap each for an `<img>` when Ben supplies them. Keep images ≤ 1800px, JPEG ~82.
- **Money never changes hands on this site.** Gift cards and any ordering link out to Square.
  That keeps the site inside GitHub Pages' terms.

## Domain / DNS
- Live on the custom domain since 2026-12-23. DNS records are edited in Squarespace (Domains → DNS; each
  session needs an emailed code from Ben). The Squarespace website plan is set to cancel 2027-04-17; the
  domain registration is separate and must stay renewed.
- Next: move the domain to Porkbun before 2027-04-17. Order: stage the same records at Porkbun → switch
  nameservers at Squarespace → transfer registrar. Never transfer first; Squarespace blocks nameserver
  edits while a transfer is pending.
- GitHub Pages records: four apex A records (185.199.108–111.153) + `www` CNAME →
  `bjpasquale.github.io`. HTTPS is enforced (cert issued 2026-12-23).
- The Pages custom domain is set to `www.legalgroundscafe.com`; the bare domain redirects to it. Keep it that way
  while the Squarespace site exists: Squarespace sends the bare domain to www, so a bare primary loops for anyone
  with old DNS cached. The repo setting controls this, not the `CNAME` file (which only sets the build path).
- Email: the domain has never had mail, so the site lists no email address (Ben 12/16/2026: not setting up forwarding now). Add `email` back to data/site.json only once an address works.

## Verification
- `node build.mjs && python3 -m http.server -d dist 8000` and load `http://localhost:8000/`.
- After a deploy, curl the live page and grep for the changed string; a 200 alone proves nothing.
- Facts that still need Ben's confirmation are listed in `README.md`.
