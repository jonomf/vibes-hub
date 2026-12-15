# ✺ vibes hub

A gallery of my vibe coded projects → **https://jonomf.github.io/vibes-hub/**

## Adding a project

**Just turn on GitHub Pages in the project's repo.** That's it.

Every public repo of mine with Pages enabled shows up here automatically. The gallery rebuilds every 6 hours, on every push to this repo, or right away if you hit **Actions → Build & deploy gallery → Run workflow**. Each card gets a live screenshot of the page.

The card uses the repo's **description** and **topics** (set them in the "About" box on the repo's GitHub page), so a good description there is all most projects need.

## Adding an Android app

Add it to the `android` list in [`vibes.json`](vibes.json):

```json
{ "repo": "todoist-widget", "title": "Todoist Widget", "emoji": "✅", "description": "…" }
```

Its card shows a little phone with the emoji on it and links to the repo's latest release, where the APK is. Private repos are fine: the card hides the code link, and the release link only works for you while you're signed in to GitHub. Optional fields: `image` (a real screenshot URL), `tags`, `featured`.

## Info-only tiles (projects you don't want to share)

Add `"share": false` to a project (in `projects`, `android` or `extra`). Its tile shows the title, emoji and description, but no link to the page, release or code, and no automatic screenshot. For something that isn't a Pages repo, put it in `extra`:

```json
{ "id": "tv-remote", "title": "TV Remote", "emoji": "📺", "kind": "web", "share": false, "description": "…" }
```

## Sections at the bottom

Add `"section": "🏡 For Mom"` (any name) to a project and it goes into its own section after the web and Android ones in the "all" view. With the web/android filters it always sorts to the end.

## Screenshots, GIFs and videos

Drop a file named after the project into `site/media/` (on GitHub: open the folder → **Add file → Upload files**). For example `site/media/momma-widget.gif` or `site/media/tv-remote.mp4`. It becomes the card's cover on the next build, and replaces the auto screenshot. GIF, MP4/WebM (smaller than GIFs for screen recordings), PNG, JPG and WebP all work. On info-only tiles, clicking the cover enlarges it.

The file name is the repo name (or the `id` for `extra` entries).

## Tweaking things: `vibes.json`

Edit [`vibes.json`](vibes.json) right on GitHub (pencil icon) to customize:

```jsonc
{
  "exclude": ["vibes-hub", "some-repo-i-dont-want-shown"],

  "projects": {
    "time-chess": {
      "title": "Time-Travel Chess",        // otherwise derived from the repo name
      "description": "Rewind. Branch. Win.", // otherwise the repo description
      "emoji": "♟️",                         // badge on the card
      "tags": ["game"],                      // otherwise the repo topics
      "featured": true,                      // pinned first, double width
      "image": "https://…/cover.png",        // use instead of the auto screenshot
      "url": "https://…",                    // otherwise the Pages URL
      "hidden": true                         // hide without excluding
    }
  },

  // Pages that don't come from a Pages-enabled repo of mine
  "extra": [
    { "title": "Something", "url": "https://…", "repo": "https://github.com/…", "emoji": "🌀" }
  ],

  // Only show repos with this topic (e.g. "vibe-coded"). null = show all Pages repos.
  "require_topic": null
}
```

## How it works

- `scripts/build.mjs` asks the GitHub API for my public repos with Pages enabled, merges in `vibes.json`, and writes `site/projects.json`.
- `scripts/screenshot.mjs` opens each page in headless Chromium and saves a thumbnail.
- `site/` is a static page that renders `projects.json`; the workflow deploys it to Pages.

Local preview: `npm run build && npm run serve` (screenshots: `npm i && npx playwright install chromium && npm run thumbs`).
