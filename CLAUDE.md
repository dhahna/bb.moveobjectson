# CLAUDE.md: handoff for anyone (human or AI) working on this repo

Read this first, then `docs/design-system.md` and `docs/roadmap.md`.

## Who and what

- **Owner:** Dana Hahn, EA ID **@dhahna**. A Sims 4 gallery builder since 2020 (building-focused, 3k+ uploads, plays on Mac).
- **Project:** bb.moveobjects, a free, open-source site of Sims 4 building tools and a "START HERE" front door for newer builders. Live at **bb.moveobjects.com**.
- **Contact:** **bb@moveobjects.com** (since Oct 2026). It sits in the nav strip of every page as a dashed "Contact" chip, next to every "Send us the wording" link, and in README and CONTRIBUTING. GitHub issues stay as the other route; email is for people without an account.
- **Discord:** **https://discord.gg/456GJhzNUU** (permanent invite, never expires; lands in #welcome-and-rules). Server *bb.moveobjects* has a private Beta Testers category (Tester role) with #bug-reports (forum), #tester-chat, #glossary-corrections, #feature-ideas. It sits in every page's nav strip as a "Discord" chip after Contact, and in each "Send us the wording" line. Every footer also has an "open source" line linking the GitHub repo and the Discord. Inside the tools: the Tag Builder shows a Discord line under the copy buttons after the first Copy tags / Copy all; the House Style Finder's correction links add #glossary-corrections; the Activity Finder's no-results row asks people to tell us in the Discord. In EA gallery text write it as `discord + gg/456GJhzNUU`; the gallery filters links.
- **Authorship:** Dana built these tools herself, using Claude as a tool. The knowledge in them is entirely hers. **Never describe the tools as commissioned**, and never invent first-person anecdotes, motivations or "things I wish I'd known" in her voice. If copy needs her voice and you don't have her words, leave a clearly marked placeholder and ask.

## Hard rules

1. **Single self-contained HTML per tool.** Base64 fonts and images, no CDNs, no analytics, no network calls. They must work when downloaded and opened offline.
2. **Public builds contain no personal data.** No performance figures, no projected-download readouts, no "weaker choice" chip colouring, and no hardcoded handle (the public Tag Builder has an EA ID field instead). Dana keeps a separate personal build with her export data. It does not belong in this repo.
3. **Crowd-sourced honesty.** Where something is missing or unverified, say so plainly and invite corrections. Don't present guesses as fact. Glossary entries written by AI that Dana hasn't reviewed must be flagged as unreviewed.
4. **Attribute everything.** Tips are tagged by source (measured from data / a contributor's / Dana's). Contributors get named credit.
5. **EA disclaimer on every page.** Not affiliated with EA or Maxis.
6. **Design consistency.** Follow `docs/design-system.md`. Every tool is the same notebook; only the sections inside a tool change highlighter colour.
7. Titles and chip labels in **Title Case**; titles never wrap (shrink instead), including on mobile.

## Repo layout (target)

```
index.html                          bookcase home page (live)
sims-tag-builder-public.html        Gallery Tag Builder
sims4-house-style-finder.html       House Style Finder
sims-business-activity-finder.html  Small Business & Getaway Activity Finder
sims-pack-timeline.html             Pack Timeline
docs/design-system.md
docs/roadmap.md
AUDIT.md                            consistency / mobile / content audit (Oct 2026)
```

Files sit at the root because that's how the live site is laid out: the pages link to each other by bare filename and to `https://bb.moveobjects.com/<file>`. Keep the names; renaming breaks live links. These are the Sep 16 2026 versions from Dana's computer. **Don't rebuild a tool from scratch.** Edit the file that's here.

## Tool notes

### Gallery Tag Builder
- Build scope is chosen first: Lot, Room or Shell. Dana's own build order is Shell → Rooms → Lot.
- Generates gallery titles, a description and hashtags from chip selections.
- The description ends with the marker **`[[bb.moveobjects on]]`**. It was briefly `[[bb.moveobjects.com]]` (Sep 2026), but the gallery rejects any description containing `.com`, so it went back (Oct 2026). It matches gallery searches for `bb.moveobjects`, credits the tool and says MOO was used.
- **EA ID is required.** The tag block isn't generated, and Copy tags / Copy all won't copy, until it's filled in. It's remembered in `localStorage` in that browser, and **Clear all leaves it alone**: it's the builder's, not the build's.
- CC line: "No CC, no mods." or "No CC, no mods, no packs." depending on selections.
- **500-character description cap** (EA's limit): meter with progress bar, green/amber/red states, a visible ✂ marker showing which tags will be truncated, a "no spaces between tags" toggle to save characters, click-to-remove for individual tags with a restore row.
- The description is editable; manual edits survive chip changes. The field is not re-rendered while the user is typing (that would make the caret jump). Paste strips formatting. **Clear all** resets edits too.
- Tag counter lives in the sticky sidebar next to Clear all and reads zero until the first manual selection.
- Pack counts stay out of titles (the "only show what I own" filter handles that). Pack *names* may appear in titles.
- Chip *ordering* is still derived from Dana's own gallery export. The source carries only an ordering rank per chip (`rank`, or `bg`/`pack` on features: higher sorts first); the download multipliers behind those ranks were stripped in Oct 2026 and must not come back. Whether to say so on the site is undecided.
- Description logic avoids repeating itself: a structure doesn't restate the lot's phrase and a use doesn't restate the room (see `dropEchoes`).

### House Style Finder
- Tabs; colours scoped to content sections, not whole tabs.
- A definition card answers "what is that?" before showing filtered results, with a path back to the style card.
- About 180 glossary entries; 117 of them were AI-drafted and are **flagged unreviewed**. Missing entries prompt for crowd-sourced contributions.
- Build tips are limited to base-game techniques.
- A `CONTRIBUTE` config object at the top of the injected script holds the correction-form URL so it can be swapped with a one-line edit. It points at GitHub issues on this repo for now (`https://github.com/dhahna/bb.moveobjectson/issues/new`); a WPForms page is the long-term plan. The same link sits in every tool's footer under "Send us the wording".

### Small Business & Getaway Activity Finder
- Which activities are available as Club Activity, Small Business Customer/Employee, or Getaway activity, by pack. Built around Businesses & Hobbies.
- Reference source: konanhurry's activity master spreadsheet (from the *Club & Business Activity Expanded* mod). Credit konanhurry wherever that data is used.

### Pack Timeline
- Every official pack in release order (added Dec 2026). New packs go in the `D` data block at the top of the script: `code|name|date|flag`, where `c` = fashion only and `m` = build and fashion. When adding one, also update the count on the home page book and the "through December 2026" text.
- Fashion Only labels come from kit descriptions and are not checked in game. Kit colors were picked, not matched to the game; visitors can change them.

## Gallery knowledge worth building into tools and guides

These are Dana's working methods. Label them as one builder's methods.
- "Post" means save to My Library first; upload to the gallery later.
- One build can be posted under several gallery categories (a great room under Career/Misc, Living Room and Kitchen).
- Temporarily wall off an open-plan great room to post the kitchen and living room separately under their own categories.
- Space those uploads out to appear repeatedly in "Newly Added".
- My Library (the Tray folder) is stored locally, not on EA's servers, so builds can be lost when you switch computers. Back it up.
- My Library's "Newest" sort uses a date stored inside each `.trayitem`, not the file's date.
- EA's gallery search endpoint caps results at 500, which limits any export or stats tool.
- Follower counts have been inaccessible through the gallery since March 2026.

## Deployment

- Hosted on SiteGround (static HTML at `bb.moveobjects.com`; WordPress is also installed there). `moveobjects.com` redirects to it.
- SiteGround's file manager extracts a zip into a folder named after the zip. That caused a 403 once. Upload files, or extract and then move them.
- **Search indexing is on (Oct 11 2026):** `robots.txt` allows everything and points at `sitemap.xml`, which lists the five public pages only. Unlisted pages stay out of the sitemap and carry `noindex`. Search Console is verified by a DNS TXT record at SiteGround (Dana's login).
- **Auto-deploy is live (Oct 10 2026):** pushing HTML changes to `main` uploads them to SiteGround via GitHub Actions and verifies each page came back matching (`docs/deploy.md`). The SSH key, passphrase, host, user and path live only in the repo's GitHub secrets; never in a file here. The workflow deletes nothing on the server, so WordPress and any extra files in `public_html` stay as they are.
- Possible future: GitHub Pages as a mirror or deploy source. Ask before changing where the live site comes from.

## Tone

Not cheesy, not salesy. Plain and direct, written by a builder who worked it out the hard way and is handing over the map. No "unlock your creativity", no exclamation-point enthusiasm.

## Working style

- Dana wants real opinions and initiative, not just agreement, while respecting that she knows Sims building best.
- Don't invent names, brands or copy. Ask.
- Show work in progress early; she'll redirect.

## Unlisted pages

- `dhahna-post-calendar.html` (Oct 2026): Dana's personal post calendar, 30 of her top builds scheduled one a day Oct 12 to Nov 10 2026, editable posts (saved in the browser), Save/Load Schedule File, and an "Have An AI Build Your Kit" handoff (scrape only / scrape + posts / scrape + posts + schedule). `noindex`, **not in the nav, and don't add it**. Her gallery numbers on it are public on EA's gallery anyway, but it's still her page, not a tool. Its Save Schedule File writes `SCHEDULE - Build Posts Oct-Nov 2026.json`, the file her daily posting task reads from her SIMS BACKUP folder.
- A general version (Gallery Post Planner) exists but is deliberately held back until the beta-tester group is running. Don't publish it without Dana saying so.
