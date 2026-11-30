# The LinkedIn folder for Claude: start here

Nine plain text files that let Claude write your LinkedIn posts in your voice, from what is true, and remember what worked. This is the empty version of the folder I run my own LinkedIn from.

## What you need

- Claude Code, the version of Claude that works inside a folder on your computer. It runs in the Claude desktop app or in a terminal.
- About 20 minutes for the first setup.

## Three steps

1. **Unzip this folder** somewhere you will find it again, and open it in Claude Code.
2. **Say: "Set me up."** Claude reads `CLAUDE.md`, sees your voice and proof files are empty, and interviews you. It asks for three posts you wrote that sound like you, what you do, who you write for, and the numbers you can prove. It fills `linkedin/voice.md` and `linkedin/proof.md` from your answers and shows you both before it saves.
3. **Say: "Write a post about ..."** and give it one true thing that happened. It drafts in your voice, checks the draft against your rules, and saves it in `posts/drafts/`.

## The nine files

| # | File | What it is | Your part |
| --- | --- | --- | --- |
| 1 | `CLAUDE.md` | The front door: the rules, and which skill to use for each ask | Write the rules once |
| 2 | `linkedin/voice.md` | How you sound: words you use, words you never use, who you write for | Give it 3 posts you wrote |
| 3 | `linkedin/proof.md` | Every number and claim you are allowed to make | Only what you can prove |
| 4 | `.claude/skills/` | One folder per job: write a post, plan the week, review the month, wrap up | Approve every draft |
| 5 | `linkedin/ideas.md` | The idea bank. Raw thoughts in, ready ideas out | Drop thoughts in the inbox |
| 6 | `linkedin/plan.md` | This week: what goes out, on which day, and why | Pick the days |
| 7 | `posts/` | One folder per post: the caption, the image and the prompt behind it | Post it yourself |
| 8 | `linkedin/findings.md` | What worked on your account, with the numbers behind it | Add your numbers monthly |
| 9 | `memory/` | A short note at the end of each session, so the next one starts warm | Say "wrap up" |

## What to say, once it is set up

| Say | It runs |
| --- | --- |
| "Write a post about ..." | `write-post` |
| "Plan my week" | `plan-week` |
| "Here are my numbers for the month" (paste them) | `review-month` |
| "Wrap up" | `wrap-up` |
| A thought you want to keep for later | It goes in the Inbox of `linkedin/ideas.md` |

## What it will not do

- Post for you. Nothing leaves the folder. You copy the post into LinkedIn yourself.
- Make up a number. If a post needs one that is not in `proof.md`, it leaves a gap for you to fill.
- Know anything you did not write down. A stale `proof.md` means stale posts.

Free to use and change. If it helps, tell me what you built with it.

Don Proudfoot
