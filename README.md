# crazyTwitter

> It follows people. It waits. It judges. It unfollows.

The bot follows the followers of similar accounts, takes random naps to look human, and then drops everybody who did not follow back. Cold, but fair.

It works only in office hours, from 07:31 to 22:21. Even robots need a life.

## Try it

Put your keys in `config.json`.

```sh
uv run --no-project --python 3.8 --with-requirements requirements.txt crazyTwitter.py
```

**Museum piece.** The logic runs against a fake API. The real one is closed to normal accounts, and X does not allow this type of bot.

## What changed since then

- The network check now knows that macOS exists.
- I added `requirements.txt`, with the versions of that time.

The first commit is the code as I wrote it, without keys and personal data. The second commit is the small push that it needed to start again.

## Vintage code, handle with care

I wrote this in 2021, when I was a kid with a lot of enthusiasm and very little experience.
No AI, no autocomplete that thinks for you: only me, a search engine and too many `print()`.

It is not perfect. There are strange names, brave decisions and comments that I would not write today.
But every line was typed by hand, and today almost nobody does that anymore.
So I keep it like an old vinyl record: it crackles a bit, and that is why it is beautiful.
