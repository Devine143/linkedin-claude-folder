---
name: wrap-up
description: End a session with a short note so the next session starts where this one stopped. Use when the user says "wrap up", "end of session", or "that's it for today".
---

# wrap-up

Write `memory/<yyyy-mm-dd>.md` (add to it if today's note exists):

```
## <time>
Done:     what was finished, with file paths
Open:     what is waiting, and on whom
Next:     the first thing to do next session
Learned:  anything the user corrected, so it is not repeated
```

Five lines at most per heading. If the user corrected the same thing twice, suggest a line for `CLAUDE.md` or `voice.md` so it is fixed for good, and add it only on yes.
