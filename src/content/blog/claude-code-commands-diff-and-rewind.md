---
title: "Claude Code Commands: diff and rewind"
description: "In this blog we will see what are diff and rewind commands, when to use them and how they work together with a simple example."
pubDate: 2026-11-22
tags: ["claude", "ai", "blogging", "blog", "non-tech", "commands", "ccc", "diff", "rewind"]
---

# Introduction

In our [previous blog,](/blog/claude-code-commands-model-and-fast/) we saw the `/model` and `/fast` commands. In today's post we will see `/diff` and `/rewind`.

Remember what I said in the [resume blog](/blog/claude-code-commands-resume-and-rename/)? Resume brings back the conversation, not the old code. So what if we actually want the old code back? 😅

Let's say we asked Claude to change the colour of the counter buttons. It did that, but it also changed the font, the spacing and a few other things we never asked for. Now the app doesn't look like our app anymore.

What did it change? And how do we go back?

There are commands for both.

### Commands

We will use the same counter application again. We ask Claude:

```text
Change the colour of the increment and decrement buttons to green.
```

Claude finishes and tells us it's done. But before we believe it, let's check.

### Diff

Usually, when someone in our team raises a pull request, we don't just approve it. We look at what changed first. At least we should. 😅

Similarly, before we accept Claude's work, we can see what it changed. Inside Claude Code, type:

```text
/diff
```

It opens a viewer showing the changes in our project. Lines in green are added, lines in red are removed. We can see the changes for the whole project, or step through them one prompt at a time using the left and right arrow keys.

In our example, we can see the button colour changed, but the font and the spacing changed as well. We never asked for that.

So, diff is only for looking. It doesn't change anything.

### Rewind

Now we want to undo it. Should we ask Claude to put everything back the way it was? It might miss something, or change something else again.

Type:

```text
/rewind
```

Or press `Esc` twice.

As the name suggests, the `/rewind` command takes us back to an earlier point in the conversation. It shows the list of our previous prompts. Select the one just before the colour change and press Enter.

Then it asks what we want to bring back:

- **Code and conversation:** Both go back to that point.
- **Conversation only:** The chat goes back, the code stays as it is.
- **Code only:** The code goes back, the chat stays as it is.

Here I want the code back to how it was before the colour change, so I would choose code and conversation. Then we can ask again, a bit more clearly this time:

```text
Change only the background colour of the increment and decrement buttons
to green. Don't change the font, spacing or anything else.
```

How is this possible? Claude Code saves a checkpoint every time we send a prompt. Rewind just takes us back to one of those checkpoints.

#### What it cannot rewind

Rewind only knows about the files Claude edited itself. If Claude ran a command that deleted or moved a file, or if we changed a file ourselves in our editor, rewind won't bring that back.

So rewind is not Git. It's more like `Ctrl + Z` for our Claude session. For anything we want to keep for a long time, we still need to commit it.

### So, what's the difference?

| Feature | `/diff` | `/rewind` |
| ------- | ------- | --------- |
| Primary action | Shows what changed. | Goes back to an earlier point. |
| Changes anything? | No, only for looking. | Yes, code, conversation or both. |
| When to use | Checking Claude's work before we accept it. | Undoing a change we don't want. |
| Shortcut | No | `Esc` twice |

One thing to remember, always look before you rewind. Use diff first to see what changed, then decide if you really want to go back.

# Conclusion:

Today we explored `/diff` and `/rewind`. To summarise, the diff command shows us what Claude changed and the rewind command takes our code and conversation back to an earlier point.

We don't need to check the diff for every small change. But when Claude says "done" after a big change, a quick look can save us a lot of time later.

In future blogs, we will see more commands in detail.
