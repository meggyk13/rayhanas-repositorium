# Rayhana's Repositorium

Meg's SCA site, written as her persona Rayhana: Ottoman and Turkish Arts & Sciences projects, class handouts, research, and browser tools for SCA folk (pattern generators, the Ebru marbling tray, event planners). Live at **rayhanasrepositorium.com**.

## How it's built

- **Astro**, static output to `dist/`. Deployed as a Cloudflare **Worker with static assets** (`wrangler.jsonc`). The "Connect Cloudflare Pages" steps in `README.md` are from before the switch; the rest of the README (content how-to, structure) is current.
- **Merging to `main` deploys** through Cloudflare Workers Builds. Pushing a branch doesn't.
- `worker/index.js` only handles `/api/*` and shared Ebru print links (`/tools/ebru/p/*`); both are listed in `run_worker_first`. Everything else is served straight from `dist/`.
- D1 database `repositorium-db` (binding `DB`) stores the Ebru shared gallery. The worker creates its own table, keeps the newest 100 prints, and limits each visitor to 6 every 10 minutes.

## Where things live

- `src/content/ans/`: A&S entries in markdown. `kind` is `project` (default), `handout` or `research`. Tags come from a fixed list in `src/content.config.ts` (garb, headwear, accessories, embroidery, textiles, food, performance, painting, teaching); one or two per entry. Optional `event`, `description` (alternate spellings people search for), `pdf`, `cover`.
- `src/content/sca-life/`: newcomer guides and commentary. Empty for now, so it's kept out of the sitemap (`astro.config.mjs`).
- `src/pages/tools/`: the Astro tools (şalvar and kaftan pattern generators, war food planner, award recommendation helper, packing list, gate calculator).
- `src/data/tools.ts`: the one list of tools. Adding a tool here puts it on `/tools/` and, with `featured: true`, on the home page.
- `public/tools/ebru/`: the Ebru tray (`index.html`, one large standalone file) and its gallery page. Plain HTML, so its URLs are added to the sitemap by hand in `astro.config.mjs`.
- `src/data/gallery.ts`, `src/lib/gallery.ts`: the `/gallery` page.
- `src/lib/seo.ts`: titles, descriptions and structured data. `src/lib/cover.ts` picks index thumbnails.
- `src/styles/global.css`: design tokens and all CSS. `src/layouts/Base.astro`: header, nav, footer.
- `public/_redirects`: old URLs to the current structure, plus Brambletally's move to brambletally.com. When a page moves, add both slash forms here.

## How to work here

- Work on a branch and open a pull request; fill in `.github/pull_request_template.md` (what changes, database and deploy, how it was tested, what to try after merging). Write it for someone deciding whether to merge.
- Test before a PR: `npm run build` must pass. For the Ebru tray or anything under `/api`, run `npx wrangler dev --local` after the build and open http://localhost:8787/tools/ebru/ (it uses a throwaway local database). Check desktop and phone widths.
- Meg also edits content from a phone in the GitHub app. Content changes are markdown plus frontmatter; never require a code change to add an entry.
- Images go in `public/images/` (A&S images in `public/images/ans/`, named `<slug>-1.jpg` and so on). Use JPEG, not PNG, for photos. PDFs go in `public/files/`.
- The writing is Meg's, in her own voice. Don't rewrite research or handout text unless asked; fix typos and formatting only. No em dashes in new copy.
- Period accuracy matters. Flag a claim you can't source rather than smoothing it over.

## STATUS.md: keep it current

`STATUS.md` is the one-page "where things stand" for this project: what's live, what's next, what's waiting on Meg. Read it at the start of a session.
- Update it on the same branch as the work, so it merges to `main` with the pull request. Never open or merge a PR with a stale STATUS.md.
- Move finished items to "Recently done" with the date and PR number (newest first), and update "In progress", "Next up", "Waiting on Meg" and "Last updated".
- Keep it to about a screen. Trim "Recently done" to roughly the last month or ten entries.
