# Architecture

[← Back to the README](../README.md)

How the parts of Word Bank fit together. For what each repository is, see [Source code](../README.md#source-code).

```text
                        ┌──────────────────────────────┐
                        │        word-bank-app         │   Expo / React Native
                        │   Android · web · iOS soon   │   — on-device, offline
                        │   random-reads (built in)    │   — example words, sentences, books
                        └──┬─────────────┬───────────┬─┘
        book search        │  definitions│           │  saved words · AI
    ┌──────────────────────┘             │           └──────────────────┐
    ▼                                    ▼                              ▼
Open Library                       wiktapi.dev                  word-bank-server
(book catalog)              (en · nl · fr · el editions)   (word feed · Groq AI, Cerebras AI · SQLite)
                                                                        │
                                                                        ▼
                                                                 word-bank-site
                                                        (marketing · live word wall)
```

## How data flows

The app talks directly to the dictionary and book-search services and stores everything locally. Besides those lookups, it sends each saved word anonymously to `word-bank-server`, which the marketing site reads back for its word wall. It also sends any sentence, book notes or review you explicitly ask the AI to analyze, which the server passes to Groq (or Cerebras). [Privacy](./privacy.md) lists everything that is sent.

The app's example words, sentences and books come from the AI on `word-bank-server`. When that can't be reached, it uses the ones from `random-reads`, an npm package that's built into the app and works offline.

## Where it runs

The site and the web app are static builds on Netlify. `wiktapi.dev` and `word-bank-server` run as containers on a single DigitalOcean droplet, reached through a Cloudflare Tunnel — the droplet accepts no inbound connections, so both services are bound to loopback and the tunnel is the only route in.

## Built with

- **App** — Expo SDK 55, React Native, TypeScript, Expo Router, NativeWind, AsyncStorage
- **Site** — Astro (static), Tailwind CSS v4, TypeScript
- **Server** — Node, Express, and Node's built-in `node:sqlite`
- **Dictionary API** — Nitro, better-sqlite3, a single SQLite file built from Wiktionary dumps
- **Example suggestions** — [random-reads](https://www.npmjs.com/package/random-reads), our own TypeScript package without dependencies
- **Data** — Wiktionary via [kaikki.org](https://kaikki.org) (definitions), [Open Library](https://openlibrary.org) (books), [Datamuse](https://www.datamuse.com/api/) (English autocomplete), [Groq](https://console.groq.com/) (AI, with [Cerebras](https://cloud.cerebras.ai/) as a second free tier it falls back to on a rate limit)
