# Contributing to Word Bank

Thanks for helping out! Bug reports, translations, documentation and code are all welcome.

- **Found a bug or have an idea?** [Open an issue](https://github.com/wordbank-project/word-bank/issues/new).
- **Planning a bigger change?** Open an issue first, so we can agree on it before you spend time on it.

## Which repository?

| You want to change | Repository |
| --- | --- |
| The Android, iOS or web app | [word-bank-app](https://github.com/wordbank-project/word-bank-app) |
| The word feed or AI features | [word-bank-server](https://github.com/wordbank-project/word-bank-server) |
| The website or its translations | [word-bank-site](https://github.com/wordbank-project/word-bank-site) |
| The built-in example words, sentences and books, or their languages | [random-reads](https://github.com/wordbank-project/random-reads) ([its own guide](https://github.com/wordbank-project/random-reads/blob/main/CONTRIBUTING.md)) |

You only need the repository you're changing. By default, the site works without the server.

## Making a change

You need Git and [Node.js](https://nodejs.org) 24 or later.

1. Fork the repository and clone your fork.
2. Create a branch: `git switch -c fix/short-description`.
3. Make your change, following the setup for the [app](#app), [server](#server) or [site](#site).
4. Run that project's checks.
5. Commit with a [Conventional Commits](https://www.conventionalcommits.org) message, such as `fix(book): keep the keyboard open`.
6. Open a pull request to `main`. Say what changed and how you tested it, and add screenshots for visual changes.

## App

Built with Expo, React Native and TypeScript. The quickest way to start is in the browser:

```bash
npm install
npm run web
```

To run it on a device or emulator, install Android Studio, or Xcode on a Mac. Expo Go won't work because the app uses native modules, so build the development app instead:

```bash
npm run android    # or: npm run ios
```

After that first build, `npm run dev-client:android` or `npm run dev-client:ios` is enough. Build again if you add a native package or edit `app.config.js`.

To use your own server, set `EXPO_PUBLIC_WORDS_FEED_API_URL` in `.env.local` and include `/v1` at the end. Without it, the app looks for a local server, and AI features and word of the day fall back or show an error.

**Checks:**

```bash
npm run format
npm run verify
```

`verify` checks the formatting, lint and types.

**Good to know:**

- People's books and words exist only on their device. If you change how data is stored, existing data must keep working.
- Test visual changes in light and dark mode, and on Android as well as web if you can.

More detail: [AGENTS.md](https://github.com/wordbank-project/word-bank-app/blob/main/AGENTS.md)

## Server

Built with Express, TypeScript and SQLite.

```bash
npm install
cp .env.example .env
npm run dev
```

It runs at `http://localhost:4000/v1`. The AI features need an API key; `.env.example` explains which one. Everything else works without it.

**Checks:**

```bash
npm run format
npm run verify
```

`verify` checks the formatting, lint and types, and tests the rate limits.

**Good to know:**

- Installed apps can't all update at once, so don't rename or remove an endpoint or response field they use.
- If you add an endpoint or environment variable, document it in `README.md`, `CLAUDE.md` and `.env.example`.

More detail: [CLAUDE.md](https://github.com/wordbank-project/word-bank-server/blob/main/CLAUDE.md)

## Site

Built with Astro, Tailwind CSS and TypeScript.

```bash
npm install
npm run dev
```

You don't need a `.env` file. Don't copy `.env.example` unchanged, because its placeholder values break the dictionary demo.

**Checks:**

```bash
npm run format
npm run verify
```

`verify` checks the formatting, lint and types, and builds the site.

**Translations:**

Text lives in `src/i18n/`, with one file each for English, Dutch and French. If you add or change text, update all three. Not fluent in one? Say so in your pull request and we'll help. To add a language, follow the steps at the top of `src/i18n/index.ts`.

More detail: [AGENTS.md](https://github.com/wordbank-project/word-bank-site/blob/main/AGENTS.md)

## Privacy

Word Bank promises no account and no tracking in the app, and keeps people's data on their device. Please open an issue before adding anything that sends user data somewhere, collects analytics or adds a new outside service.

## Code style

- Prettier formats the code. VS Code does it when you save, if you have the Prettier extension; otherwise run `npm run format`.
- Return early instead of nesting conditions.
- Use braces around every `if`, `for` and `while` body.
- Add a [TSDoc](https://tsdoc.org/) comment to exported functions, and to others when something needs explaining.
- Never commit API keys or `.env` files.

## License

By contributing, you agree that your work is released under the project's [MIT License](./LICENSE).
