# Claude Code & Claude Basics

## Slash Commands

### `/plan`

**What it does:** Puts Claude in _planning mode_. Claude **thinks and makes a plan first**, but does **not change any file** yet.

**Why use it:** For big or risky tasks, you want to check the plan before Claude starts working.

**Example:**

```
/plan Add a login page to my website
```

Claude shows the steps. You read them, say "OK", and only then Claude starts coding.

---

### `/compact`

**What it does:** **Shrinks (summarizes)** the old conversation so Claude has more room to remember new things.

**Why use it:** Claude can only hold a limited amount of text at one time (called the _context window_). Long chats fill it up. `/compact` keeps the important points and removes the extra words.

**Example:** You chatted for 2 hours. Type `/compact` and the long chat becomes a short summary. You can continue working smoothly.

---

### `/rewind`

**What it does:** **Goes back in time.** It restores your conversation and/or your code to an earlier point (a checkpoint).

**Why use it:** Claude made a mistake or you did not like the change? Rewind and try again.

**Example:** Claude edited 5 files and broke your app. Use `/rewind` to go back to before the edit.

---

### `/goal`

**What it does:** You give Claude **one finish line (a goal)**, and Claude **keeps working until that goal is done**. You do not need to type "continue" again and again.

**Example:**

```
/goal All tests in my project pass
```

Claude will write code, run tests, fix errors, and repeat until all tests pass.

---

### `/schedule`

**What it does:** Makes Claude do a task **automatically at a set time**. It can run in the cloud, even when your computer is off.

**Example:**

```
/schedule run a security check every Monday at 9am
```

---

## Skills

A **Skill** is a **set of instructions that teaches Claude how to do one specific job well**. It is saved in a folder, and Claude uses it **only when needed**.

**Example skills:**

- "Write a code review the way my team likes"
- "Create a weekly report in a fixed format"

**Why Skills are useful:**

- You **write instructions once** and reuse them again and again.
- Claude loads a skill **only when the task matches**, so it does not waste memory.
- You can **share** skills with your team or friends.

---

## CLAUDE.md

**CLAUDE.md** is a normal text file in your project. It holds the **rules and background information Claude should always remember** about your project.

Claude **reads it at the start of every session**.

**What to write inside:**

- What the project is about
- How to run and test the code
- Coding style rules
- Things Claude must **never** do

**Example `CLAUDE.md`:**

```markdown
# My Project

This is a shopping website made with React.

## Rules

- Use TypeScript only.
- Run `npm test` before finishing any task.
- Never delete the /data folder.
```

---

## SKILL.md

**SKILL.md** is the **main file inside a Skill folder**. It tells Claude **how to do one specific task**.

It has two parts:

1. **Top part (name + description):** short info so Claude can decide _"Do I need this skill now?"_
2. **Bottom part (instructions):** the full steps. Claude reads this only **when it uses the skill**.

**Example `SKILL.md`:**

```markdown
---
name: weekly-report
description: Use this when the user asks for a weekly status report.
---

# Weekly Report Steps

1. Ask for this week's completed tasks.
2. Write three sections: Done, In Progress, Blockers.
3. Keep it under one page.
```

---

## Difference: CLAUDE.md vs SKILL.md

| Point                    | CLAUDE.md                                 | SKILL.md                                     |
| ------------------------ | ----------------------------------------- | -------------------------------------------- |
| **Purpose**              | General rules for the **whole project**   | Steps for **one specific task**              |
| **When Claude reads it** | **Always**, at the start of every session | **Only when needed** (when the task matches) |
| **Size**                 | Keep it short                             | Can be longer and detailed                   |

---

## Permission Modes

Claude Code can read files, edit files, and run commands. **Permission modes** decide **how much Claude can do without asking you first**.

### Manual (Default mode)

Claude **asks you before** editing files or running commands.

- ✅ Safest
- ❌ Many "Allow?" questions
- Best for:sensitive projects.

### AcceptEdits

Claude can **edit files without asking**, but still asks before running other commands.

- Best for: when you trust the file changes and will review them later.

### Plan

Claude can **only read and plan**. It **cannot change anything**.

- Best for: checking the plan before any work starts.

### Auto

Claude **decides by itself** which actions are safe. A built-in safety checker blocks risky actions.

- Best for: long tasks when you do not want constant questions, but still want safety.

### dontAsk

Claude **does not ask permission**. It only uses tools you **already approved in advance**.
Anything not on the list is **denied automatically**, not asked.

- Best for: repeatable work.

### bypassPermissions

Claude **skips almost all permission checks.** No questions at all.

- ⚠️ **Very risky.** Claude could delete files or run harmful commands.
- Use it **only** inside a safe, isolated place, never on important data.

### Quick comparison

| Mode              | Asks you?                          | Safety       | Simple meaning                |
| ----------------- | ---------------------------------- | ------------ | ----------------------------- |
| Manual            | Always                             | 🟢 Highest   | "Ask me every time"           |
| AcceptEdits       | Only for non-edit actions          | 🟢 Good      | "Edit files freely"           |
| Plan              | Cannot change anything             | 🟢 Very high | "Think only, don't touch"     |
| Auto              | A safety checker decides           | 🟡 Medium    | "Use your judgment, safely"   |
| dontAsk           | Never asks; denies unknown actions | 🟡 Medium    | "Only do pre-approved things" |
| bypassPermissions | Never                              | 🔴 Lowest    | "Do anything, no questions"   |

---

## Claude Code Review

**Claude Code Review** means using Claude to **check code like a careful teammate**. It looks for:

- 🐞 Bugs
- 🔒 Security problems
- 🧹 Messy or confusing code

**Where it helps:** Before you merge code into the main project (a _pull request_), Claude reviews the changes and leaves comments with suggestions.

**Example:**

```
/code-review
```

Claude reads your changes and says: _"Line 42: this password is stored in plain text. Please hash it."_

**Important:** Claude is a **helper, not the final judge**. A human should still check important code.

---

## Plugins

A **Plugin** is a **ready-made package** that adds new abilities to Claude Code.

A plugin can contain:

- **Skills**
- **Slash commands**
- **Connections to other tools** (like GitHub, Slack, databases)
- **Other helpers**

**Why use plugins:** You **install once** and get many features together. Teams can share the same plugin so everyone works the same way.

---

## The 4 Pillars of How Claude Works

These four ideas help you understand **what AI can and cannot do** .

### 🔹 Pillar 1: Next Token Prediction

Claude **writes one small piece of text (a "token") at a time**. Each time, it **predicts the most likely next piece**, using patterns it learned.

A token is a small chunk of text .

**Example:** "The sky is \_\_\_" → Claude predicts "blue".

**Why it matters:** Claude is very good at language, but it is predicting, not "looking things up".

---

### 🔹 Pillar 2: Knowledge

Claude learned from a **huge amount of text** during training. This is its **knowledge**.

**Limits:**

- Knowledge has a **cutoff date**. Claude may not know very recent events.
- It does not know your **private data** unless you give it.
- It can be wrong or outdated.

**Fix:** Give Claude documents, or let it use **web search** for fresh information.

---

### 🔹 Pillar 3: Working Memory

**Working memory** is what Claude can **"see and remember" right now in the current chat.** It is also called the **context window**.

**Limits:**

- It has a **maximum size**.
- When the chat gets very long, early details can be forgotten or less accurate.
- A new chat starts **fresh**, so Claude does not remember the old one (unless memory features or files like CLAUDE.md are used).

**Suggest:** Use `/compact`, keep chats focused, and put important rules in **CLAUDE.md**.

---

### 🔹 Pillar 4: Steerability

**Steerability** means you can **guide how Claude behaves** using clear instructions: its tone, format, role, length, and style.

**Example:**

- ❌ "Explain photosynthesis."
- ✅ "Explain photosynthesis to a 10-year-old in 5 short bullet points, with one example."

**Why it matters:** Better instructions = better answers. Give **context, goal, format, and examples**.

> 💡 Like steering a car: Claude is the car, and **your prompt is the steering wheel**.

### Summary of the 4 Pillars

| Pillar                | One-line meaning                          | Main limit                           |
| --------------------- | ----------------------------------------- | ------------------------------------ |
| Next Token Prediction | Writes by predicting the next small piece | Can sound sure but be wrong          |
| Knowledge             | What it learned in training               | Has a cutoff date                    |
| Working Memory        | What it can see in this chat              | Limited size; forgets old parts      |
| Steerability          | You guide it with instructions            | Unclear prompts give unclear results |

---
