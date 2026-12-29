# Run it yourself

[← Back to the README](../README.md)

Each repo has its own README with full setup; the short version:

```bash
# Dictionary API — needs a wiktionary.db built first (see its README)
cd wiktapi.dev      && pnpm install && pnpm --filter @wiktapi/api run dev

# Word bank REST API — word feed + AI; set GROQ_API_KEY to enable the AI routes
# (and optionally CEREBRAS_API_KEY as the fallback when Groq is rate limited)
cd word-bank-server && npm install && npm run dev

# Marketing site
cd word-bank-site   && npm install && npm run dev

# The app — needs a custom dev client, it does not run in Expo Go
cd word-bank-app    && npm install && npm run dev

# Random words, sentences and books — a library, so there is no server to start.
# The app installs it from npm; you only need this to change it or add a language
cd random-reads     && npm install && npm test && npm run build
```

Point the app and site at your own servers with the `EXPO_PUBLIC_*` / `PUBLIC_*` environment variables documented in each repo's `.env.example`.


Want to change the code? The [contribution guide](../CONTRIBUTING.md) has the setup and checks for each repository.
