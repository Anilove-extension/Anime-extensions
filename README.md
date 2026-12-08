# AniLove Extensions (server format)

This repository is the **provider definition** repo for AniLove. It contains no media and no
executable code — only signed JSON that tells the app *which sources/servers exist* and *how to
resolve them*.

The app only accepts an index signed by the official AniLove key, so an arbitrary repository
cannot be added by mistake.

## Layout

```
index.json                 signed repo manifest
extensions/animesalt.json  Ind. (PlayAPI embed + scraped AnimeSalt: MyStream / Abyss / Auto)
extensions/japeng.json     Jap. / Eng. (seven servers, incl. two PlayAPI embeds)

extensions/multilang.json  Multi-Lang (MovieBox) — kept for later, NOT listed in index.json yet
CAPABILITIES.md            full guide to what this repo can change without an app update
```

> Read **[CAPABILITIES.md](CAPABILITIES.md)** for the complete picture (adding languages, renaming
> and re-ordering servers, injecting iframe/embed players, defaults, and what does or does not need
> an app release).

> **Multi-Lang is intentionally not shipped yet.** The file is present so it is ready to publish,
> but it is deliberately left out of `index.json` until the MovieBox engine works in the app as
> reliably as AnimeSalt. Because the app only exposes extensions listed in the signed index, users
> will simply not see a Multi-Lang source until it is added back here.

## index.json

```json
{
  "schema": 1,
  "name": "AniLove Extensions",
  "description": "Official AniLove provider definitions.",
  "updatedAt": "2026-12-07T00:00:00Z",
  "extensions": [
    { "id": "animesalt", "version": 1, "file": "extensions/animesalt.json", "sha256": "…" }
  ],
  "signature": "…"
}
```

* `sha256` is the hex SHA-256 of the extension file's **canonical JSON** (object keys sorted
  recursively, no whitespace). Formatting changes alone do not invalidate a hash.
* `signature` is ECDSA P-256 / SHA-256 over the canonical JSON of the object **without**
  `signature` (object keys sorted, no whitespace), encoded as IEEE P1363 (raw `r||s`) and
  base64. The app embeds the matching public key.
* Each `file` is resolved relative to the repo URL.
* Bump `version` in both the index entry and the extension file when you change a provider.

## Extension format

```json
{
  "schema": 1,
  "id": "animesalt",
  "name": "AnimeSalt",
  "version": 1,
  "description": "…",
  "sources": [
    {
      "label": "Ind.",
      "engine": "animesalt",
      "config": {
        "baseUrl": "https://animesalt.cx",
        "referer": "https://animesalt.cx/",
        "defaultServer": "Server 2"
      },
      "servers": [
        {
          "name": "Server 1",
          "provider": "MyStream",
          "matchInfo": "MyStream",
          "resolver": { "type": "animesalt" },
          "referer": "https://ravok.buzz/"
        }
      ]
    }
  ]
}
```

`label` is any short source name. The app ships ordering and flags for `Multi-Lang`, `Jap.`,
`Eng.` and `Ind.`; those appear first (in that order) and any other label you define appears after
them with a generic badge. You can add, remove or rename sources freely — the app routes a source
by its **`engine`**, not by its label. `servers[]` is ordered and becomes `Server 1…N`; add or
remove entries to change the list. `config.defaultServer` selects the server used when the watch
page opens, and `config.forceAudio` pins the audio language (Jap. → `SUB`, Eng. → `DUB`).
`config.seasonMapping: "anizip"` marks a source whose lookups must go through AniZip (see below).

### Engines

| `engine` | Resolver family | Typical source |
| --- | --- | --- |
| `server-list` | generic page servers (`inline-hls` / `megavid` / `megaplay` / `playapi` / `sniffer`) | Jap. / Eng. |
| `animesalt` | AnimeSalt (ravok / abyss multi-language) | Ind. |
| `moviebox` | MovieBox multi-audio API | Multi-Lang |

### Choosing defaults, adding & removing things

* **Default server** — set `config.defaultServer` to a server `name`. Any server can be the
  default. A server may also carry `"default": true` as a fallback. An unknown name falls back to
  the first server in `servers[]`.
* **Default language / source** — set `"defaultSource": "Eng."` on the extension, or `"default":
  true` on one source. It is used only when the user has not chosen a source themselves.
* **Add or remove a server** — add or remove entries in a source's `servers[]` (max 40 per source).
* **Add or remove a language** — add or remove entries in the extension's `sources[]`, giving each
  new source a `label`, an `engine` and its `servers[]`.
* **Flag** — set `"emoji": "🇪🇸"` on a source to choose the flag shown next to it in the LANG
  dropdown (AniLove 1.9.19+; older builds show a generic badge for unknown labels).
* **Add an embed/iframe player** — add a server with `"resolver": { "type": "sniffer", "page": "…" }`
  pointing at the embed URL. Works on any language, including `animesalt` (see §Resolver types).
* **PlayAPI** — prefer `"resolver": { "type": "playapi", "server": "vidstream", "page": "…embed…" }`.
  The app asks PlayAPI for the real stream and plays it directly (no embed, no Anime4K WebGPU
  upscaling, no sniffing), so it starts instantly; `page` is only a fallback for WebView mode.

### Resolver types

| `resolver.type` | Parameters | Used by |
| --- | --- | --- |
| `animesalt` | none (source `config.baseUrl` supplies the site) | Ind. scrape slots |
| `inline-hls` | `page` template | Jap./Eng. S5 |
| `megavid` | `page` template | Jap./Eng. S7 |
| `megaplay` | `anilistId`, `malId`, `episode`, `subOrDub` | Jap./Eng. S1 |
| `playapi` | `server` (`vidstream`/`flixcloud`/`acdn`), optional `page` | Jap./Eng. S3/S4, Ind. S1 |
| `sniffer` | `page` template | Jap./Eng. S2/S6, generic embed/iframe players |
| `moviebox` | none (source `config.api` supplies the endpoint) | Multi-Lang (not shipped yet) |
| `direct` | `url` template | any direct HLS/MP4 |

**Injected servers.** On an `animesalt` source, any server whose `resolver.type` is *not*
`animesalt` is treated as an **injected** server: it is resolved straight from its own
`resolver.page`/`url` template (exactly like a `server-list` server) and appears wherever its entry
sits in `servers[]`. This is how Ind. Server 1 is the PlayAPI embed, ahead of the scraped players.
`animesalt` scrape slots still use `matchInfo` to bind to the site's own players.

Template placeholders: `{anilistId}`, `{malId}`, `{episode}`, `{season}`, `{subOrDub}`,
`{language}`, `{resolution}`, `{title}`, `{base}`.

## Season & episode mapping (AniZip)

This is the reason AnimeSalt needs no per-title fixes, and the rule any future title-search source
(Multi-Lang) must follow.

* **Jap./Eng. servers are id-based.** They address a stream with the AniList or MAL id, so they
  never search by name and are never affected by season numbering.
* **AnimeSalt is name/episode-based.** It searches by title and builds URLs like
  `/episode/<slug>-<season>x<episode>/`. Those sites follow **IMDb/western** season conventions.
* **AniList numbers episodes by Japanese broadcast**, where one western season is often split into
  several entries (arcs, cours, "Part 2", …), each restarting at episode 1. The same show on an
  IMDb-style site is one season with a continuous episode count. A naive `title + episode` search
  therefore looks up the wrong episode — or the wrong season — whenever the two numberings diverge.

Every AnimeSalt lookup is run through the **AniZip** mapping
(`https://api.ani.zip/mappings?anilist_id=<id>`) before it hits the site:

| AniZip field | Replaces | Why |
| --- | --- | --- |
| `titles.en` / `titles.rj` | the AniList title | the name the site actually indexes |
| `episodes[n].episodeNumber` / `absoluteEpisodeNumber` / `tvdbEpisode` | the AniList episode number | the site's continuous/western episode number |
| `episodes[1].seasonNumber` (or `season`) | the AniList season | the western season number used in URL slugs |

The title is additionally cleaned of release tags (`(2021)`, `Cour 2`, `Part 1`, `Season 3`, …)
so `Fullmetal Alchemist: Brotherhood (2009)` and `Fullmetal Alchemist: Brotherhood` match the same
page. Mappings are cached in memory and `localStorage` (`anizip_map_v4_<anilistId>`), and the whole
lookup has a 2.5 s timeout so a slow AniZip never blocks playback.

If AniZip is unreachable the app degrades gracefully: it falls back to the cleaned AniList title
and the original episode/season. Adding a new name-search source must route through the same
mapping — do not query the site with the raw AniList number.

## Signing

Keys live in `.keys/` (git-ignored). Back up `provider-private.pem` — losing it means you can no
longer publish updates the app will accept.

```bat
node scripts\provider-repo\sign.mjs "C:\path\to\this\repo"
```

The script generates the keypair on first use (or run it with `--keygen`), updates `sha256` values
and `updatedAt`, signs `index.json`, and self-checks the signature.

The public key is embedded in the app at `src/services/providerRegistry.ts`. Never commit the
private key.