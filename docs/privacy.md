# Privacy

[← Back to the README](../README.md)

The [privacy page](https://wordbankapp.com/privacy) is the full version, and also covers the website, our servers and your rights. This is the overview for the app.

## What stays on your device

Your reading list, words, sentences, notes, reviews and practice stats are stored on your device, and you can read and practice them offline. There is no account and no tracking in the app, and no server holds your library.

## What is sent, and where

| When | What is sent | To |
| --- | --- | --- |
| You search for a book, or a cover loads | What you typed, or the book's title and author | Open Library |
| You look up a word | The word and its language | Our dictionary server |
| You type a word | The letters you typed | Our own servers (older versions of the app: Datamuse for English) |
| You tap **Translate to** | The word and the two language codes | Google Translate |
| You save a word, if you agreed to share | The word and its public definition, part of speech and pronunciation | Our word feed |
| The app shows example words, sentences or books | A language code | Our server, which asks the AI |
| You tap **Analyze a sentence** | That sentence and the language | Our server, then the AI |
| You tap **Analyze notes** | Your notes on that book, its title and author, and the language | Our server, then the AI |
| You compare a review | Your review of that book, its title and author, and the language | Our server, then the AI |
| The Android app checks for updates | The app version, the platform and a random ID for this install | Expo |

The AI is Groq, or Cerebras when Groq is rate limited.

## The word wall

**Your saved words are only added to the public word wall** on [wordbankapp.com](https://wordbankapp.com) **if you agree.** The app asks once, when you save a word, and you can change your answer under More. Words you shared before stay on the wall. Older versions of the app always shared saved words.

It's anonymous: [word-bank-server](https://github.com/wordbank-project/word-bank-server) stores only the word, how often it was saved, and its public dictionary data. It never receives your reading list, your sentences or your notes with it.

## AI features

Three features send text you wrote, and only when you tap them: analyzing a sentence, analyzing your notes, and comparing a review. The app tells you what is sent. Don't put names or other personal details in that text.
