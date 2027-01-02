# Architecture

[← Back to the README](../README.md)

How the parts of Word Bank fit together. For what each repository is, see [Source code](../README.md#source-code).

```mermaid
flowchart TD
    app["<b>word-bank-app</b><br/>Expo / React Native<br/>Android · web · iOS soon<br/>on-device, offline"]
    reads["<b>random-reads</b><br/>example words,<br/>sentences, books"]
    library(["<b>Open Library</b><br/>book catalog"])
    dict["<b>wiktapi.dev</b><br/>dictionary<br/>en · nl · fr · el editions"]
    server["<b>word-bank-server</b><br/>word feed in SQLite<br/>AI: Groq, Cerebras"]
    site["<b>word-bank-site</b><br/>marketing<br/>live word wall"]

    reads -.->|built in| app
    app -->|book search| library
    app -->|definitions| dict
    app -->|saved words, AI| server
    site -->|reads the word wall| server
```

## How data flows

The app talks directly to the dictionary and book-search services and stores everything locally. Besides those lookups, it sends saved words anonymously to `word-bank-server` if the user agreed to that, which the marketing site reads back for its word wall. It also sends any sentence, book notes or review you explicitly ask the AI to analyze, which the server passes to Groq (or Cerebras). [Privacy](./privacy.md) lists everything that is sent.

The app's example words, sentences and books come from the AI on `word-bank-server`. When that can't be reached, it uses the ones from `random-reads`, an npm package that's built into the app and works offline.

## How the app stores data

`word-bank-app` keeps everything in AsyncStorage on the device (`localStorage` on the web), as JSON under separate keys.

```mermaid
erDiagram
    read_list ||--o| words_KEY : "linked by the book's key"
    words_KEY }o..o| memory_word_stats : "matched on the word's text"

    read_list {
        string key "Open Library key or custom_(timestamp)"
        string title
        string author
        string year
        string cover_i
        string status "want, currently_reading or read"
        number addedAt
        number rating "optional"
        string review "optional"
        string bookNotes "optional"
        object bookNotesAnalysis "optional, AI result"
        object bookReviewAnalysis "optional, AI result"
    }
    words_KEY {
        string word
        string phonetic "optional"
        string partOfSpeech "of the chosen definition"
        string definition "the chosen one"
        string exampleSentence "optional, of the chosen definition"
        array definitions "optional, all of them, at most 50"
        number selectedDefinition "optional"
        string sentence "optional, the reader's own"
        string notes "optional, the reader's own"
        number addedAt "optional"
        string sourceLanguage "optional"
    }
    memory_word_stats {
        string word
        number stillLearning
        number knewIt
        number lastReviewedAt
    }
    sentence_analyses {
        string text
        string lang
        object analysis "has the meaning"
        number createdAt
    }
```

Each box is a list, and shows the fields of one item in it:

| Key | Type | Entries |
| --- | --- | --- |
| `read_list` | `ReadListBook[]` | One entry with all books. A book's `key` is for example `/works/OL1168007W` (Open Library) or `custom_<timestamp>` |
| `words_<key>` | `WordEntry[]` | One entry per book, with that book's words (`words_KEY` in the diagram) |
| `memory_word_stats` | `WordStat[]` | One entry with the practice results of all words |
| `sentence_analyses` | `AnalysisHistoryEntry[]` | One entry with the last 20 analyzed sentences, not linked to a book |

Settings, such as the theme, languages and daily reminder, each have their own key.

**Why words are separate from books:** AsyncStorage reads and writes a whole entry at once. With one entry per book, adding a word doesn't rewrite the whole library, and no single entry gets too big for Android, which can't read one over about 2 MB.

**Keeping them together:** AsyncStorage doesn't know that a book and its words belong together, so the app has to take care of that. To remove a book, always use `removeReadListBook`, which deletes its words too. "Delete all data" clears all four kinds of data above and keeps the settings.

The code is in [`src/storage`](https://github.com/wordbank-project/word-bank-app/tree/main/src/storage) and the types are in [`src/models`](https://github.com/wordbank-project/word-bank-app/tree/main/src/models).

## How the server stores data

`word-bank-server` has one SQLite database (`words.db`, set with `DB_PATH`) with a single table, for the word feed:

```text
words                          one row per distinct word, shared by everyone
├─ word            TEXT        primary key, lowercase, at most 60 characters
├─ count           INTEGER     how many times it was saved
├─ definition      TEXT?       public dictionary data
├─ part_of_speech  TEXT?       public dictionary data
├─ phonetic        TEXT?       public dictionary data
├─ created_at      INTEGER     first saved (ms since epoch)
└─ updated_at      INTEGER     last saved (ms since epoch)
```

When a word is saved again, its `count` goes up and `updated_at` changes; there is never a second row. New dictionary data replaces the old, but missing data never erases it.

Nothing in the table says who saved a word, or for which book. It isn't linked to the data in the app either, so removing a word or book in the app doesn't change the word feed.

Some data is only kept in memory and is gone after a restart:

| What | Kept |
| --- | --- |
| AI explanations of sentences, notes and reviews, with the text they're about | The 500 most recently used of each kind |
| Example words, sentences and books, per language | 15 minutes |
| Requests per IP address, for the rate limits | 1 minute |

The first two limits are defaults that can be changed with environment variables. The table is created in [`src/word/words.ts`](https://github.com/wordbank-project/word-bank-server/blob/main/src/word/words.ts).

## Where it runs

The site and the web app are static builds on Netlify. `wiktapi.dev` and `word-bank-server` run as containers on a single DigitalOcean droplet, reached through a Cloudflare Tunnel — the droplet accepts no inbound connections, so both services are bound to loopback and the tunnel is the only route in.

## Built with

- **App** — Expo SDK 55, React Native, TypeScript, Expo Router, NativeWind, AsyncStorage
- **Site** — Astro (static), Tailwind CSS v4, TypeScript
- **Server** — Node, Express, and Node's built-in `node:sqlite`
- **Dictionary API** — Nitro, better-sqlite3, a single SQLite file built from Wiktionary dumps
- **Example suggestions** — [random-reads](https://www.npmjs.com/package/random-reads), our own TypeScript package without dependencies
- **Data** — Wiktionary via [kaikki.org](https://kaikki.org) (definitions), [Open Library](https://openlibrary.org) (books), [FrequencyWords](https://github.com/hermitdave/FrequencyWords) (how common a word is, for [our word lists](https://github.com/wordbank-project/word-bank-server/tree/main/word-lists)), [Groq](https://console.groq.com/) (AI, with [Cerebras](https://cloud.cerebras.ai/) as a second free tier it falls back to on a rate limit)
