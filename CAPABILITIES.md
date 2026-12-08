# AniLove Provider Repository — Capabilities & Full Potential

This repository is the **provider definition** repo for AniLove. It ships **signed JSON only** — no
media, no executable code. It tells the app *which languages and servers exist*, *in what order*,
*what each one is called*, and *how to resolve it*. Because the app already contains the resolver
engines, almost everything about the servers can be changed here **without shipping a new APK**.

> Supported by **AniLove 1.9.19+**. Older builds ignore a few of the newer fields (noted inline).

---

## 1. The mental model

```
index.json                     → signed manifest: which extension files exist + their hashes
extensions/<id>.json           → one file per family of languages
   └─ sources[]                → languages shown in the LANG dropdown
        ├─ label, engine       → what it is called, which engine resolves it
        ├─ config              → per-language settings (base url, default server, forced audio…)
        ├─ emoji               → flag shown in the LANG dropdown
        └─ servers[]           → the SERVERS dropdown, in order
             ├─ name           → what the server is called
             ├─ resolver.type  → how it is resolved
             └─ resolver.*      → the page/url template
```

The app routes a language by its **`engine`**, never by its label. That is the key that makes the
repo flexible: you can rename, re-order, add or remove things freely as long as each source names an
engine the app knows.

---

## 2. Languages (`sources[]`)

Each entry in `sources[]` is one item in the LANG dropdown and one audio track family.

| Field | Meaning |
| --- | --- |
| `label` | The name shown in the dropdown (e.g. `Jap.`, `Eng.`, `Ind.`, `Spa.`). **Free-form.** |
| `engine` | `server-list`, `animesalt` or `moviebox`. Picks the resolver family. |
| `config` | Per-language settings: `baseUrl`, `referer`, `defaultServer`, `forceAudio`, `seasonMapping`. |
| `default` | `true` marks this source as the repo-wide default language. |
| `emoji` | Flag/emoji shown in the LANG dropdown. Falls back to a built-in map, then 📺. |
| `servers[]` | The servers for this language (see §3). |

**Add a new language** — add a source with a new `label` and an `engine`. Known labels
(`Multi-Lang`, `Jap.`, `Eng.`, `Ind.`) are shown first in that fixed order; any label you invent is
appended after them. Nothing in the app hard-codes the label.

```json
{
  "label": "Spa.",
  "engine": "server-list",
  "emoji": "🇪🇸",
  "config": { "defaultServer": "Server 1" },
  "servers": [
    { "name": "Server 1",
      "resolver": { "type": "sniffer",
                    "page": "https://anime.playapi.cyou/embed?id={anilistId}&ep={episode}&server=vidstream&audio={subOrDub}" },
      "referer": "https://anime.playapi.cyou/" }
  ]
}
```

**Rename a language** — change its `label`. (A saved user preference refers to the label, so users
who had the old label selected simply fall back to the default.)

**Remove a language** — delete its source entry. Only languages listed here appear in the app.

**Set the default language** — put `"default": true` on one source, or `"defaultSource": "Eng."` on
the extension. A language the user picked themselves always wins over this.

**Pin the audio** — set `config.forceAudio` (`"SUB"` / `"DUB"` / `"HIN"` …). `Jap.` and `Eng.` are
pinned to SUB/DUB by their shipped config.

---

## 3. Servers (`servers[]`)

The array order **is** the SERVERS dropdown order. Each entry:

| Field | Meaning |
| --- | --- |
| `name` | Shown in the dropdown. Free-form; conventionally `Server 1`, `Server 2`, … |
| `resolver.type` | One of the resolver types in §4. |
| `resolver.*` | The template/parameters for that resolver. |
| `referer` | Exact `Referer` the provider's CDN expects. |
| `matchInfo` | **`animesalt` only.** Text used to bind this slot to one live scraped player. |
| `provider` | Documentation only; has no effect. |

**Add / remove / rename / re-order servers** — edit the `servers[]` array. A source may hold up to
40 servers. The app numbers/positions them exactly as written.

**Default server** — `config.defaultServer` (a server `name`), or `"default": true` on one server.
Unknown names fall back to the first server.

---

## 4. Resolver types

| `resolver.type` | Parameters | What it does |
| --- | --- | --- |
| `sniffer` | `page` template | Loads the page in the player WebView and captures the HLS/MP4 stream. The generic choice for **any iframe/embed player**. |
| `inline-hls` | `page` template | The page publishes the HLS master inline in its HTML; the app reads it directly. |
| `direct` | `url` template | A direct HLS/MP4 URL. |
| `megavid` | `page` template | MegaVid extraction. |
| `megaplay` | `anilistId`, `malId`, `episode`, `subOrDub` | MegaPlay (needs a per-episode Anikoto id lookup). |
| `playapi` | `server` (`vidstream`/`flixcloud`/`acdn`), optional `page` | PlayAPI: asks its API for the real stream and plays it directly (no embed, no GPU upscaling). Falls back to `page` in WebView. |
| `animesalt` | none (`config.baseUrl` supplies the site) | Scrapes an AnimeSalt episode page for its players. |
| `moviebox` | none (`config.api` supplies the endpoint) | MovieBox multi-audio API. |

**Template placeholders:** `{anilistId}`, `{malId}`, `{episode}`, `{season}`, `{subOrDub}`,
`{language}`, `{resolution}`, `{title}`, `{base}`.

---

## 5. Injected embed servers — the iframe capability (new in 1.9.19)

An `<iframe src="…">` embed is just a page the player can load. You do **not** need the raw HTML —
put the iframe's `src` in a `page` template:

```json
{ "name": "Server 3",
  "resolver": { "type": "sniffer",
                "page": "https://some-embed.example/embed?id={anilistId}&ep={episode}" },
  "referer": "https://some-embed.example/" }
```

> **PlayAPI specifically** — use `"type": "playapi"` with a `server` value instead. The app then
> asks PlayAPI's API for the real stream and plays it directly, which is much faster than sniffing
> the embed (and avoids the embed's on-by-default Anime4K WebGPU upscaling). Keep the `page` embed
> URL as a fallback for WebView mode:
>
> ```json
> { "name": "Server 3",
>   "resolver": { "type": "playapi",
>                 "server": "vidstream",
>                 "page": "https://anime.playapi.cyou/embed?id={anilistId}&ep={episode}&server=vidstream&audio={subOrDub}" },
>   "referer": "https://anime.playapi.cyou/" }
> ```

- On a **`server-list`** source (Jap. / Eng. / any new language) this is enough: add it to
  `servers[]` and it appears immediately. **No app update.** (See §7 for the exact example shipped.)
- On an **`animesalt`** source it is also possible now: an `animesalt` source's `servers[]` may mix
  **scrape slots** (`resolver.type: "animesalt"`, matched by `matchInfo`) with **injected servers**
  (`resolver.type` anything else — `sniffer`, `inline-hls`, `direct`, …). Injected servers are
  resolved straight from their template, exactly like a `server-list` server, and they appear
  wherever their entry sits in the array. This is how **Ind. Server 1** is now the PlayAPI `acdn`
  embed ahead of the scraped MyStream/Abyss/Auto players.

```json
{ "label": "Ind.", "engine": "animesalt",
  "config": { "baseUrl": "https://animesalt.cx", "defaultServer": "Server 1", "seasonMapping": "anizip" },
  "servers": [
    { "name": "Server 1",
      "resolver": { "type": "playapi", "server": "acdn",
                    "page": "https://anime.playapi.cyou/embed?id={anilistId}&ep={episode}&server=acdn&audio={subOrDub}" },
      "referer": "https://anime.playapi.cyou/" },
    { "name": "Server 2", "matchInfo": "MyStream", "resolver": { "type": "animesalt" }, "referer": "https://ravok.buzz/" },
    { "name": "Server 3", "matchInfo": "Abyss",    "resolver": { "type": "animesalt" }, "referer": "https://abysscdn.com/" },
    { "name": "Server 4", "matchInfo": "*",        "resolver": { "type": "animesalt" }, "referer": "https://animesalt.cx/" }
  ]
}
```

`matchInfo` binds a scrape slot to the site's own player by matching the text against the player's
info/name/embed URL; `"*"` takes whatever is left over. Slots that match nothing are skipped, and
any live player no slot claimed is appended with a positional name.

---

## 6. Defaults — precedence

| What | From the repo | User preference |
| --- | --- | --- |
| Language | `defaultSource` / `"default": true` | always wins |
| Server | `config.defaultServer` / `"default": true` | always wins |

So a repo can set the out-of-the-box language and server, while never overriding a choice the user
made on the watch page.

---

## 7. What can change without an app update

| Change | Repo only? |
| --- | --- |
| Add / remove / rename / re-order servers | ✅ |
| Add an embed/iframe server to a `server-list` language | ✅ |
| Add an embed/iframe server to an `animesalt` language | ✅ (1.9.19+) |
| Change a server's page template / referer / default | ✅ |
| Add / remove a **new language** category | ✅ |
| Change the default language / server | ✅ |
| Add/replace the flag (`emoji`) of a language | ✅ (1.9.19+) |
| A brand-new **resolver engine** (new extraction logic) | ❌ needs an app release |

---

## 8. Recipes

**Drop a server** — delete its entry from `servers[]`.
**Swap two servers** — swap the two entries (this is how Jap./Eng. S3↔S5 and S2↔S6 were swapped).
**Point a server at a new embed** — change `resolver.page`.
**Make Server N the default** — set `config.defaultServer` to that `name`.
**Add PlayAPI flixcloud as Jap. Server 4** — copy the S3 entry, set `server=flixcloud`, bump name.
**Give a language a flag** — add `"emoji": "🇪🇸"` to the source.

---

## 9. Publishing (signing)

Keys live in `.keys/` (git-ignored). **Back up `provider-private.pem`** — without it you can no
longer publish updates the app accepts.

Every time you change (or add) an extension:

1. Bump `version` in **both** the extension file and its `index.json` entry (they must match).
2. Sign:

```bat
node scripts\provider-repo\sign.mjs "C:\path\to\this\repo"
```

The script recomputes each `sha256` (canonical JSON), sets `updatedAt`, signs `index.json`, and
self-checks the signature. Then commit and push.

The app auto-updates repositories on launch and every 6 hours (plus a throttled re-check when it
returns to the foreground), so a pushed change reaches users within minutes of opening the app.

---

## 10. Currently published (this repo)

- `extensions/japeng.json` **v4** — `Jap.` and `Eng.`, seven servers each:
  1. MegaPlay (megaplay) · 2. VidNest (sniffer) · 3. PlayAPI vidstream (playapi) ·
  4. PlayAPI flixcloud (playapi) · 5. AniApiWebs (inline-hls) · 6. TryEmbed (sniffer) ·
  7. MegaVid (megavid). Default: **Server 1**.
- `extensions/animesalt.json` **v3** — `Ind.`, four servers:
  1. PlayAPI acdn (injected playapi) · 2. MyStream (scrape) · 3. Abyss (scrape) ·
  4. Auto (scrape). Default: **Server 1**.
- `extensions/multilang.json` — `Multi-Lang` (MovieBox), present but intentionally **not listed in
  `index.json`** until the MovieBox engine is reliable enough to ship.
