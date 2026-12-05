# AI Wrapped: Spotify Wrapped for ChatGPT, Claude, Gemini and Codex

**Your year of AI chats, roasted.** Paste one line into ChatGPT, Claude, Gemini, Copilot or a coding agent like Codex or Claude Code. It reads back through your chat history and hands you an animated, Spotify Wrapped-style story of your year with it.

That covers the 2 a.m. rabbit hole, the tiny request that turned into a three-week project, the question Google could have answered, and the message you typed in all caps.

Free. No signup, no app, no upload.

**[Make yours](https://whywhyjoe.github.io/chatgpt-claude-wrapped/)** · **[See a sample](https://whywhyjoe.github.io/chatgpt-claude-wrapped/#sample)**

![AI Wrapped slides: secret sauce prompt, most tokens wasted, latest-night ramble and unhinged](docs/preview.jpg)

## Get your ChatGPT Wrapped or Claude Wrapped in one paste

Copy this into your AI:

```
Make my AI Wrapped from my chat history using whywhyjoe.github.io/chatgpt-claude-wrapped/go.txt
```

It sends back a link. Tap it, tap through, and screenshot the good ones for the group chat.

## What's in your AI Wrapped

Each one is built from your real chats. It never makes up quotes or numbers, so you only get the slides your history can back up.

- **Your secret sauce prompt.** The AI says it's done. You start typing "listen here you little…", delete it, and send what you actually sent.
- **Most tokens wasted.** A five-minute ask and everything it snowballed into.
- **Pointless project of the year.** Fun to build, hard to explain.
- **Latest-night ramble.** The timestamp, plus how you got from one topic to the next.
- **Your loudest message.** Word for word, caps lock included.
- **Unhinged.** Your most chaotic questions, on stickers.
- **Could've Googled it.** One question, asked more than once.
- **Biggest fight.** The time you argued with your AI, and who turned out to be right.
- **Other models you brought home.** Every time you showed it another AI's homework.
- **Emotional damage.** One painful number.
- **Your AI personality.** "The Overbuilder." "The Polite Menace." You'll know it when you see it.

## Works with

| Your AI | Turn this on first | Status |
|---|---|---|
| **ChatGPT** | Settings → Personalization → **Memory** and **Reference chat history** | Works |
| **Claude** | Settings → **Search and reference chats**, plus web search | Works |
| **Gemini** | Access to your past chats | Should work |
| **Microsoft Copilot** | Memory or chat history | Should work |
| **Codex, Claude Code, Gemini CLI** | Nothing; it reads your local session logs | Experimental |

If your AI can't see any history, it asks you three quick questions and builds your Wrapped from the answers.

## Private by design

Your whole Wrapped lives inside the link, after the `#`. Browsers never send that part of a link to a server, so GitHub doesn't see it, nothing gets uploaded, and nothing is stored. The only people who see your Wrapped are the ones you send the link to.

The AI is also told to leave out anything sensitive: health, relationships, money, legal stuff and private details about other people.

## FAQ

**Is there an official ChatGPT Wrapped or Claude Wrapped?**
This one is unofficial and free. It works across ChatGPT, Claude, Gemini, Copilot and coding agents, so you can compare with friends who use a different AI.

**How do I get my Codex Wrapped or Claude Code Wrapped?**
Paste the same line into Codex or Claude Code. Coding agents read your local session history instead of cloud chat history, so your Wrapped is about what you built and how you talked to it while building.

**My AI gave me a block of text instead of a link.**
Some setups can't run code. Copy the block, open [the site](https://whywhyjoe.github.io/chatgpt-claude-wrapped/), tap **"Your AI gave you a block of text instead of a link?"**, paste it, and hit **Play it**.

**It doesn't know much about me.**
Turn on chat history or memory (see the table above), then paste the line again in a new chat.

**Can I share it?**
Yes. Tap **Copy link** on the last slide and send it anywhere.

## How it works

| File | Job |
|---|---|
| [`go.txt`](go.txt) | The instructions your AI reads: what to look for, the rules (real quotes only, nothing sensitive) and the slide format |
| [`index.html`](index.html) | The player. It reads the Wrapped from the link and plays it as an animated story |

The AI writes your Wrapped as a small block of data, compresses it and puts it in the link. That's the whole backend.

## Fork it

Change the `whywhyjoe.github.io/chatgpt-claude-wrapped` addresses in `go.txt`, then turn on GitHub Pages. The player works out its own address.

---

AI Wrapped is a fan project. It isn't affiliated with or endorsed by Spotify, OpenAI, Anthropic, Google or Microsoft. ChatGPT, Claude, Gemini, Copilot, Codex and Spotify Wrapped are trademarks of their owners.
