---
name: in-your-own-words
description: Readback before work. Use for long brain dumps, voice-dictated prompts, rambling multi-part requests, or "in your own words" / "did you get that?". Restates goal, problem, and done, then asks a few defaulted questions and waits for a yes.
---

# In your own words

Give a readback before acting, so a misunderstanding costs one message instead of wrong work.

Treat dictation as noisy: a later statement replaces an earlier one ("no wait, actually"), and speech-to-text swaps sound-alikes ("mew text" for mutex). Check misheard names and anything the user says already exists against the project when that is quick.

Reply in this shape, dropping empty lines. Keep each item to one line and the whole readback under half the length of the user's message: it restates what they asked, and design decisions wait for the questions or the go-ahead.

```
**Goal:** what and why, in one or two sentences
**Problem:** what is wrong or missing today
**Done looks like:** an outcome the user could check
**Requirements:** ...
**Constraints / out of scope:** ...
**Inferred:** what you filled in, marked as yours
**Heard as:** transcription fixes; conflicts and which one wins
```

Then ask up to four questions whose answers change the work, each with the default you will use if the user does not answer.

The readback is done when every requirement in the message appears in it or is named as dropped. Then wait for the user. Their corrections update the readback, and the agreed version becomes the plan. If they said to just go ahead, give the readback, take the defaults, and proceed.

Adapted from pstack's [in-your-own-words](https://github.com/cursor/plugins/blob/main/pstack/skills/in-your-own-words/SKILL.md), extended for brain dumps and voice prompts.
