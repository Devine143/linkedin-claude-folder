---
name: write-post
description: Write one LinkedIn post from one true thing that happened, in the voice in linkedin/voice.md, using only numbers from linkedin/proof.md. Use when the user says "write a post about", "turn this into a post", or gives an idea for the feed.
---

# write-post

1. **Read** `linkedin/voice.md`, `linkedin/proof.md` and `linkedin/findings.md`.
2. **Check the idea is real.** One thing that happened, to whom, and what it cost or returned. If any is missing, ask one question and stop.
3. **Write ten first lines**, each a different way in: a number, a mistake, a before and after, a question, a moment. Show the best three and say which you would use and why.
4. **Write the post** on that line:
   - Line 1 hooks. Line 2 says what the reader gets for reading on.
   - A scene before any list: a person, a place, a moment.
   - Short paragraphs, a blank line between each.
   - One line on what this does not do, or what you still check.
   - One close: a question only this post could ask, or ask for the repost. Never both.
   - 900 to 1 500 characters. No link in the body. No hashtags unless the voice file wants them.
5. **Check it against `voice.md`:** words it would never use, spelling, emoji. Read it aloud in your head. Cut anything that sounds like an AI wrote it: "delve", "game-changer", "in today's world", "let that sink in", three-part lists that exist only for rhythm.
6. **Check every number** is in `proof.md`. If not, replace it with `{{your number}}`.
7. **Save** to `posts/drafts/<yyyy-mm-dd>-<slug>/caption.md`, with the three first lines you offered underneath.
8. **Show it** in a copy-ready block. Never post it.

When the user says it went out, move the folder to `posts/published/` and move the idea to Used in `linkedin/ideas.md`.
