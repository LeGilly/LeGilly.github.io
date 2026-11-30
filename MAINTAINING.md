# Maintaining legilly.com (all projects)

Notes for whoever works on these projects (including AI assistants). **This file holds what applies to every
project**; each project's own `MAINTAINING.md` only covers what's specific to it and doesn't repeat a rule
from here. READMEs describe only what an app does and how to use it; decisions and how things are built go in
the `MAINTAINING.md` files.

## The projects

| Repo (under `Documents\GitHub`) | Address | Kind |
|---|---|---|
| `LeGilly.github.io` | https://legilly.com | The hub, and the code shared by every site (`shared/`) |
| `anime-dashboard` | https://anime.legilly.com | Tool (with a Cloudflare relay at api.legilly.com) |
| `ba-halo-game` | https://legilly.com/ba-halo-game/ | Game |
| `irc-idlerpg-web` | https://legilly.com/irc-idlerpg-web/ | Game (the one the owner returns to least: keep changes minimal) |
| `frozen-cookies-plus` | https://github.com/LeGilly/frozen-cookies-plus | Game mod (Cookie Clicker), under Idle game optimisers |
| `autotrimps-plus` | https://github.com/LeGilly/autotrimps-plus | Game mod (Trimps); not listed on the hub yet |

## How the owner works

- **Plan before code.** When the owner brings up a new feature or a problem, an assistant first presents
  what it found (from the code, data or game files) and the approach it suggests, then waits for the owner's
  go before writing or changing any file. The owner reviews that plan and may push back on anything
  interesting or odd in it. "Plan mode only" means: no code.
- **Small fixes skip the plan step** and go straight to a pull request marked "Small fix, no plan step" (said
  in the chat too), when all of these hold: a bug fix or an obvious slip (typo, wrong label, broken link, a
  test updated after a deliberate change), not a feature or a behaviour change; the cause is clear from the
  code and there is one sensible fix; one project, under about 20 lines outside tests; covered by a test
  (added if missing). Always planned first, however small: a new feature or option, any change to how a bot
  behaves, a fix with several options or a trade-off, the shared bar, themes or security policy, the mods'
  wrapping of upstream, and the dashboard's Cloudflare relay. The owner's answer to a small fix is merging
  it or not.
- **Answer from the code, not from memory** (the project's own, the game's, the upstream mod's), and say
  what was checked. For bigger or debatable changes, give the options with numbers and wait for his go.
- **Changes arrive as pull requests; only the owner merges.** An assistant works in a clone of the repo
  from GitHub, on a branch of its own, runs the tests, pushes the branch and opens a pull request. It never
  pushes to `main`. The owner reviews the diff and the test result on the pull request page and merges it
  there with **Squash and merge** (one commit on `main` per pull request, titled with the pull request's
  title); that merge is what publishes a site or releases a mod. He then pulls in GitHub Desktop to update
  his PC copy. Details: "Working in a Claude session".
- Pull request titles (and so the commit on `main`) are a one-line summary of what changed. **Only a change
  with a new version starts with it**: `X.Y.Z : what changed` (e.g. `1.6.0 : Show how many halos were added
  in the last two weeks`), so the list of pull requests shows which one shipped which version. A change that
  needs no new version (see Versions) has no version in its title (e.g. `Let small, clear fixes skip the plan
  step`). Commits inside a branch follow the same rule; they disappear into the squash anyway.
- An open pull request is pending, a merged one is done. Fixes asked for on an open pull request go into
  the same branch and version; once it's merged, further changes get a new pull request and the next version.
- Line endings: git stores text files with LF (`* text=auto` in `.gitattributes`); the owner's Windows
  copies of `ba-halo-game` and `irc-idlerpg-web` use CRLF. Write LF in a clone; when writing directly into
  the owner's folders, keep each file's line endings as they are.
- Whenever something is decided or changed in how a project works, update the matching `MAINTAINING.md`.
- Quick notes he leaves for later go in the project's `TODO.md`, so the next session sees them.
- Long-running work (benchmarks, long test runs) gets a time estimate before starting; he may stop it.
- **One conversation per task** (in the claude.ai Project "legilly website projects"): follow-ups on the same
  task, like fixes on its open pull request, stay in its conversation; the next task starts a new one, even
  in the same project. Work across several projects (shared rules, the shared bar) is one task and one
  conversation. A conversation that changed something ends with `/legilly-wrap-up` (TODO.md, decisions,
  tests, pull request), so the next one starts from the repos, not from old chats.

## Versions and releases

1. Versions are major.minor.patch: patch = fixes and small visual changes, minor = a new feature,
   major = a big change in what the project is or does.
2. Set the new version where the project shows it (listed in its `MAINTAINING.md`, "Releasing"); on the
   websites that includes every `?v=` on its own CSS/JS, so browsers fetch the fresh files.
3. Add an entry at the top of the project's `CHANGELOG.md`: `## X.Y.Z · YYYY-MM-DD`, then the changes sorted
   under these headings, in this order, keeping only the ones that have something (from 2026-11-26 on;
   older entries stay as they were). One short line per change.
   - `### Added`: new features or capabilities.
   - `### Changed`: updates or modifications to existing functionality.
   - `### Deprecated`: features that remain available now but will be removed in a future release.
   - `### Removed`: features or functionality that have been completely taken out.
   - `### Fixed`: bug fixes.
   - `### Security`: fixes for vulnerabilities or security issues.

   Tests and release scripts only read the `## X.Y.Z` line, so the `###` headings are safe there (and show
   as headings in GitHub release notes).
4. Changes that don't show in the app (README, MAINTAINING, docs, comments) need no new version.
5. Pages themselves (the HTML) can stay cached in a browser for up to 10 minutes after a push (GitHub Pages);
   Ctrl+F5 shows the new one at once.

## Tests

Every project except IdleRPG has Playwright tests in `tests/`, with made-up or trimmed data (never a real
MyAnimeList account). What each suite covers is in the project's `MAINTAINING.md`.

- **Keep them up to date:** when a feature changes or is added, change or add its test in the same commit.
  A test that fails after a deliberate change is updated to the new behaviour, not deleted. Test names say
  in plain words what should happen.
- **On GitHub:** `.github/workflows/tests.yml` runs them on every push (Actions tab → "Tests"; also
  "Run workflow" on demand). On the websites it only shows ✓ or ✗ next to the commit; publishing doesn't wait
  for it. A failed run keeps a `test-report` download (screenshots, what was expected) for 7 days.
- **On the owner's PC (optional):** needs Node.js. In the repo folder, once: `npm install` then
  `npx playwright install chromium`; then `npm test` whenever. `node_modules/` and `test-results/` are ignored
  by git. To use a browser already installed instead, set `CHROME_PATH` to its .exe.
- `package.json` and `package-lock.json` exist only for the tests and builds; the sites load no packages.
- Tests don't replace a look: check a visual change by eye, in light and dark mode.

## Websites (hub, Anime Dashboard, Who's that Halo?, IdleRPG)

### Rules for every site

- **Content security policy** in a meta tag on every page: `default-src 'none'`, `script-src` and
  `style-src 'self' https://legilly.com` (the shared code), no inline scripts or styles, `base-uri 'none'`,
  `form-action 'none'`. Sizes that depend on data are set from JS, never with `style="…"`. A project's own
  `MAINTAINING.md` lists only what its policy adds (`img-src`, `connect-src`).
- No third-party scripts, fonts, trackers or CDNs on any legilly.com site.
- Two-factor sign-in is on for the owner's GitHub and Cloudflare accounts: the hub repo runs code on every
  site, and Cloudflare holds the dashboard's MyAnimeList keys. Keep it that way.
- The shared script refuses to show a page inside another site's frame (GitHub Pages can't send the header
  that normally forbids it).

### Shared code: navigation bar and colour themes

- One script and one stylesheet are shared by every legilly.com site. They live **only in the hub repo**
  (`LeGilly.github.io/shared/site.js` and `site.css`) and every site loads them from
  `https://legilly.com/shared/`, in `<head>` before its own stylesheet. A change there reaches every site
  within about 10 minutes of pushing the hub, with no commit in the other repos, so a mistake breaks every
  site at once: the hub's `npm test` checks a change on all four sites before it's pushed.
- Each page says which project it belongs to: `<html data-lg-project="home|anime|halo|idlerpg">`
  (highlights it in the bar). `<html data-tp-dark-only>` keeps a site dark (IdleRPG).
- **The bar** (top of every page, 46 px, `--lg-bar-h`): home icon → hub; **Games**, **Tools** and
  **Idle game optimisers** menus listing every project (current one highlighted); theme button on the right.
  The project list is `GROUPS` at the top of `site.js`: `[menu name, projects, shorter name]`. The shorter
  name is optional and replaces the menu name at 560 px and below ("Optimisers"), so the bar fits a phone.
  Keep the bar within 390 px wide (the tests check it) before adding a fourth menu.
  The bar replaced every "← All projects" link: don't add back links.
  Pages get `padding-top` for it from the start (`html.lg-bar-on`), so nothing jumps when it's drawn.
- **Themes:** the script reads the `legilly_theme` cookie (`theme.mode`, e.g. `purple.dark`;
  `Domain=legilly.com` so every subdomain shares it; localStorage elsewhere, e.g. localhost) and sets
  `data-theme` (blue, purple, teal, amber, rose) and `data-mode` (light or dark, System resolved) on `<html>`
  before the page draws. It also sets `<meta name="theme-color">` (the phone's address bar) to the bar's colour.
- `site.css` defines `--bg --card --ink --muted --accent --accent-ink --line --tag --track --shadow` per theme
  and mode; site stylesheets don't redefine these. Text on an accent background uses `var(--accent-ink)`:
  white in light mode and for Blue in dark mode; dark text on the lighter dark-mode accents of the other themes.
- **Base styles** every site shares are in `site.css` (section 3): `* { box-sizing }`, the `body` font and
  colours, links and the accent in titles (`h1 span`). Only rules identical on every site go there; a site
  changes them in its own stylesheet (IdleRPG does, for its dark monospace look). Check all sites when editing.
- Dark-only rules are written as `:root[data-mode="dark"] …`, plus `@media (prefers-color-scheme: dark)
  { :root:not([data-mode]) … }` as a fallback without the script.
- How the palettes were made: the blue neutrals with only the hue rotated (same lightness, so the same
  contrast); accents chosen by calculation, with at least the old blue's contrast and at least as far from the
  dashboard's status colours as the blue is from "Plan to watch". Check any new theme the same way.

### Tests of the shared code

Dashboard and Halo tests load `https://legilly.com/shared/` live. The hub's tests answer `https://legilly.com/`
(shared/ included) from the hub folder and load the other sites live. For offline runs:
`LEGILLY_SHARED=<hub>/shared` (dashboard, Halo) and `LEGILLY_SITES=<folder holding the repos>` (hub).

### Adding a project

1. Hub card: in `index.html` the cards sit in one `<section class="group">` per bar menu (Games, Tools,
   Idle game optimisers), in the bar's order. Copy one `<article class="card">` block into its category's section
   (newest at the top) and change the name (`<h3>`), description, tags and links (`/repo-name/` for a project
   under legilly.com). Icons: `icon-halo`, `icon-hash` (shows the `#`), `icon-letter` (put a letter inside) or
   `icon-cookie`. Open/Play links stay in the same tab; Source links open a new tab (`target="_blank" rel="noopener"`).
   A new category: a new section and a new menu in `GROUPS`, with the same name.
2. Bar: add it to `GROUPS` in `shared/site.js` (its menu: name, one-line description, address, `id`).
3. The project's pages: `<html data-lg-project="id">`, the shared files in `<head>`, and the security rule above.
4. The hub README: one line for it. Add a row to the table at the top of this file, and give the project its
   own `MAINTAINING.md` that starts by pointing here.

A game mod (not a website): its address in the bar and the card title is its GitHub repository (the README
explains and installs it), and the card's button is **Download**, to `<repo>/releases/latest`. Step 3
doesn't apply.

Card text: two sentences written from the project's README ("What it does"), not a list of features that
would drift. For a mod, say it's a hobby project and credit the authors of the script it builds on.

## Game mods (Frozen Cookies Plus, AutoTrimps Plus)

Local mods for Steam games (not on the Steam Workshop), each built on an automation script by someone else.
The website rules above (security policy, shared bar and themes, GitHub Pages) don't apply to them.

- **Upstream is copied in unmodified**, at a known version, and never edited: our own files carry a prefix
  (`fcp_`, `atp_`) and change what upstream does by wrapping its global functions or through its settings.
  Updating upstream then stays a copy plus a check of what we wrap (each project's "Updating").
- **Two bots, one game:** before adding an action, check what upstream already does with it, and drive or
  wrap upstream's function instead of doing it a second time, so they don't fight.
- **The mod never downloads code** at launch: everything it runs is in the release zip. Keep it that way.
- **Strategy from the players:** game-strategy choices (orders, thresholds) follow community sources
  (Discord, Steam discussions, guides), cited in the project's `docs/GAME_NOTES.md`; say when a value is
  our own guess. The owner reviews them against those sources.
- **Docs in each mod:** `docs/GAME_NOTES.md` (game facts verified in the code, with where), `TODO.md`
  (where work stands).
- **Releases:** push to `main` → "Tests" runs → if it passes, "Release" builds the mod and creates release
  `vX.Y.Z` with the zip attached, its notes taken from the changelog. A push without a new version creates
  nothing. Build output (`Steam/`, `dist/`, `.game/`) is ignored by git.
- **Tests** run against the real game's web version, downloaded into `.game/` by `tools/get-game.mjs` at a
  fixed commit, with the built mod loaded the way Steam loads it. They can't run the Steam app itself:
  after a release, check once in the game.

## The hub itself

- This is the `LeGilly.github.io` repository, published by GitHub Pages; `CNAME` points it at `legilly.com`.
  Every other repo with GitHub Pages turned on is served under the same domain (`legilly.com/ba-halo-game/`);
  Anime Dashboard has its own subdomain.
- DNS for legilly.com is managed in Cloudflare: the GitHub Pages records for legilly.com and anime.legilly.com,
  and `api.legilly.com`, the custom domain of the dashboard's relay (a Cloudflare Worker).
- Files: `index.html` (the page), `style.css`, `shared/` (site.js, site.css), `tests/`.

### Releasing

- Version: in `index.html`, the footer `vX.Y.Z` and the `?v=` on style.css.

### Testing

- `tests/bar.spec.mjs`: bar, the three menus, the shorter menu name on phones, theme panel and the theme
  carrying across sites, phone widths and frame protection, on all four sites.
- `tests/hub.spec.mjs`: cards match the bar and are grouped like its menus, Download for a mod, Source links,
  version.
- `tests/sites.mjs` puts this folder in place of the live hub.

## Working in a Claude session

### Through GitHub (the default)

1. The session has the six project repos attached with write access. Clone the one to work on
   (`git clone --depth 1 https://github.com/LeGilly/<repo>`); a session can also clone all six side by side,
   which the hub's tests need.
2. Start from the newest `main` (fetch first if the clone is older than this session's start).
3. Branch: `<project>-X.Y.Z` for a new version (e.g. `fcp-1.14.1`, `hub-1.4.1`), one branch and one pull
   request per version; `<project>-docs-<topic>` for a change that needs no new version.
4. Make the change, update tests, CHANGELOG and MAINTAINING as the rules above say, and run the tests in the
   session (below). Commit with the summary line as the message.
5. Push the branch and open a pull request against `main`: title = the commit summary, description = what
   changed and why, what was tested, and anything the owner should check by eye or in the game.
6. GitHub runs "Tests" on the branch. A ✗ is fixed on the same branch before asking the owner to merge.
7. `ba-halo-game`: the halo bot commits to `main` weekly; if the pull request conflicts, rebase the branch
   onto the new `main`.

### Through the owner's PC

The desktop app's device tools reach `Documents\GitHub` on the owner's PC. Use them only for what GitHub
doesn't have: the Steam game installs, game saves, screenshots. They refuse writes into `.github/workflows/`.
If a file has to be written into his folders after all, **read it back and diff** it against what was meant (use a
fresh staging folder per batch: an earlier session wrote stale copies by reusing one).

### Running the tests in a session

The live sites aren't reachable from the session, so tests run against local copies, with
`CHROME_PATH=/usr/bin/google-chrome`:

- Hub: clone the other site repos next to it, then `LEGILLY_SITES=<folder holding them> npm test`.
- Anime Dashboard, Who's that Halo?: `LEGILLY_SHARED=<hub clone>/shared npm test`.
- Mods: `npm test` (the exact command is in each project's Testing section).
