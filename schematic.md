# Multiply — schematic (v2.0.0)

Draft for review by Jimmy. Status is in section 7.

## 1 Purpose and audience

- **Child:** about 7 to 10, new to multiplication or meeting it for the first time in class. They can count and skip count a little. They use a tablet, phone or laptop, often with a helper beside them.
- **Adult helper:** a parent or teacher who opens the site with the child, reads the short "start here" line, and may use the notes and settings.
- **Goal:** the child sees that a × b is the same answer in several pictures, and can say which picture helped them.
- **Not a goal:** speed drills, scores, accounts, or any data about the child.

## 2 How the site is visited

### 2a Flow

```
arrive (index.html, or a link from a helper)
  │
  ▼
first screen: "Start here"
  ├─ Groups   ─┐
  ├─ Array    ─┤
  ├─ Split    ─┤   each opens multiply2.html#<view>
  └─ All ten ways ─► multiply2.html (menu ☰ lists all ten)
  │
  ▼
a view (multiply2.html)
  │  child taps, drags, presses ▶
  │  helper can ask "what do you see?"
  ├─ switch view: ☰ menu, the numbers carry over
  ├─ change numbers: − / + under the top row
  └─ ⚙️ settings (any page): notes, version, page settings
  │
  ▼
return: the page remembers the view in the web address (#array etc.)
        and the numbers stay for the same visit
        the ⚙️ notes stay on the device for next time
```

### 2b Moving between the ways of seeing

- The child can move between views at any time. The numbers stay the same, so 3 × 4 is 12 in every view.
- The menu (☰, bottom left) lists all ten views. The current view's name is shown at the top.
- Order that a helper can suggest (a teaching choice, not a fact): Groups → Array → Split → Jumps → Table, then the rest.
- The first screen offers only three views so there is less to choose from. "All ten ways" is there for the child who wants more.

## 3 Strategy for helping the child explore

### 3a The ladder

Each view is used at five steps. The child can stop at any step.

1. **Look.** The picture is on screen. The helper says nothing but "tell me what you see".
2. **Try.** The child taps, drags or presses ▶. One thing changes at a time.
3. **Check.** The child compares the picture with the answer line at the bottom ("3 groups of 4 = 12").
4. **Explore.** The child changes a number and says what happened.
5. **Remember.** The child says the picture in their own words. A helper writes it in the notes (⚙️), not the site.

### 3b Gentle hints

- No hint appears on its own. A hint comes only when the child or helper asks, with a "?" or "Help" button (planned, see TODO.md).
- A hint is one short sentence and one picture change at most. For example: "Try counting the groups, not the dots."
- Hints never give the answer.

### 3c What the child sees first

- The first screen has three large buttons with one word and one picture each.
- Numbers are shown large and the answer line is always at the bottom.
- Colours are the same in every view: the first number is red, the second is blue, the answer is teal.

### 3d Progress without pressure

- The site does not score, time or count stars.
- Not built yet. A possible later step: a small "opened" mark on each menu tile, kept on the device only, as a memory aid for the helper rather than a reward (see TODO.md).
- Nothing is sent anywhere.

## 4 Pages and what each does

| Page | What it does | Settings (⚙️) |
|---|---|---|
| `index.html` | Start screen: three big view buttons and "All ten ways". Below it, the grid tool from 1.0 (add and multiply, tap to see groups). | Kit drawer, plus page section "This page": reset the grid numbers. |
| `multiply2.html` | The ten views of multiplication, one picture at a time, with a menu. | Kit drawer, plus page section "This page": reset the numbers to 3 and 4. |
| `about.html` | Sources and what each view took from them. For helpers and teachers. | Kit drawer. |
| `Archive/V1/` | The previous site as it was before 2.0.0. Not linked from the new pages. | None (static copy). |

## 5 Settings (the ⚙️ drawer)

One ⚙️ button per page, bottom right. Opens a drawer with four parts, in this order:

1. **About this version:** the site name, the version (2.0.0), the date.
2. **This page:** page settings (for example, reset the numbers).
3. **Notes for improvement:** a helper or child writes what to change. Saved on this device only. Each note records the view it was about. Can be marked done, deleted, or copied.
4. **Version log:** what changed in each version, newest first.

## 6 Files

| Path | Purpose |
|---|---|
| `index.html` | Start screen and the 1.0 grid tool |
| `multiply2.html` | The ten views |
| `about.html` | Sources |
| `js/kit.js`, `css/kit.css` | Shared settings drawer (copied from the house kit) |
| `CLAUDE.md` | Pointer for Claude Code |
| `schematic.md` | This design |
| `TODO.md` | Open ideas, each linked to research |
| `lessons.md` | What was learned in the restructure |
| `research/` | Research index and three research files |
| `convo/convo v0.1.md` | Q&A record with the questions for Jimmy |
| `Archive/V1/` | Previous site |

## 7 Status log

- **2026-12-21:** Restructured to the house style. Previous site archived as `Archive/V1/` (copy, verified with diff). Version 2.0.0 with the settings drawer, a start screen, and research in `research/`. Pending Jimmy's answers in `convo/convo v0.1.md`.
