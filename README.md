# AI Wrapped

Your year with Claude or ChatGPT, roasted Spotify-Wrapped style. It takes one paste.

## Make yours

Paste this into **Claude** or **ChatGPT**:

```
Make my Wrapped: whywhyjoe.github.io/wrapped/go.txt
```

Your AI reads the instructions, digs through your chat history, writes the roast and sends you a link. Tap the link and tap through. Hold to pause.

To preview first, open [the sample](https://whywhyjoe.github.io/wrapped/#sample).

## It's funnier with history turned on

The AI can only roast what it can see.

- **Claude:** Settings → turn on **Search and reference chats**. Web search should be on too, so it can read the instructions link.
- **ChatGPT:** Settings → Personalization → turn on **Memory** and **Reference chat history**. Use a model that can browse and run code.

If it can't see your history, it asks you three quick questions instead.

## If you get a block of text instead of a link

Some setups can't run code. Copy the block, open [whywhyjoe.github.io/wrapped](https://whywhyjoe.github.io/wrapped/), tap **"Your AI gave you a block of text instead of a link?"**, paste, and hit **Play it**.

## Privacy

Your whole Wrapped lives in the link, after the `#`. Browsers never send that part to a server, so GitHub never sees it, and nothing is stored anywhere. Only people you send the link to can see it.

## What's in here

| File | What it does |
|---|---|
| `go.txt` | The instructions your AI reads: what to look for, the rules (real quotes only, no sensitive topics) and the data format. |
| `index.html` | The player. It reads the data from the link and plays it as an animated story. |

## Fork it

Change the two `whywhyjoe.github.io/wrapped` URLs in `go.txt` to your own GitHub Pages address. The player works out its own address.
