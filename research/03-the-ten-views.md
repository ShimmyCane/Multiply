# 03 The ten visual ways: which are strong, which are weak?

## Question

Of the ten views in multiply2.html, which are the strongest pictures of multiplication for a child of about 7 to 10, which are weak, and what would help each one?

## What we found

This is a judgement based on the research in files 01 and 02, plus the existing about.html sources. It is not measured against children. Each view is marked.

| View | Picture | Strength | Why | Weakness |
|---|---|---|---|---|
| Groups | a bags of b | Strong | Equal groups is the first route in the sources (file 01). Chips show running totals. | Counting every object is possible; the ▶ count helps. |
| Array | rows × columns, can turn | Strong | Arrays are a standard model; turning shows a×b = b×a. | Colour toggle (rows, columns, none) is three small buttons with symbols only; a child may not know what ≡ and ⦀ mean. |
| Split | area cut into parts | Strong | Area model builds on arrays (file 01); shows distributive split. | Needs the handles to be found; the knobs are small on a phone. |
| Jumps | hops on a number line | Medium | Links skip counting to groups; the source says skip counting by threes is hard. | Two lines and hopping frogs and rabbits may distract. The ▶ hop is the only way to see it. |
| Stretch | ruler stretched by a scale | Medium | Good for ½ and 1½, where "groups of" stops working. | Abstract for a 7-year-old. Needs a helper. |
| Sticks | crossing lines, place value | Medium | Shows place value clusters; one digit is an array turned on its corner (about.html). | Two-digit version is hard to read without help. Colours carry the meaning. |
| Triangles | similar triangles | Weak for this age | Good geometry, but needs a ruler idea a 7-year-old may not have. | Needs a helper to explain. |
| Circle | times tables on a circle | Weak as a first view | Striking, but the link to the times table is not obvious. | Only useful after the child knows the table. |
| Dots | rings of dots, primes | Weak for this age | Strong for factors, which come later. | Requires understanding of groups of groups. |
| Table | times table grid | Strong as a check | A reference a child can look things up in. | Looks like a worksheet; easy to read without understanding. |

Judgement: Groups, Array and Split are the strongest for the first visit. Triangles, Circle and Dots are better for an older child or a helper-led session.

## Options for the site

**Option A: A "start with three" ladder.** The first screen offers three big choices: Groups, Array, Split. Other views are under "more ways".
- Why it helps: fewer choices for a child; the three strongest views come first.
- How it is tested: note which views a child tries first without help.
- Size: small. Done in the start screen (index.html) for this restructure.

**Option B: Words under each view tile.** Each menu tile gets one short child-facing line, for example "Groups: bags of the same size." Current tiles have only icons and names.
- Why it helps: the child can read what the picture shows.
- How it is tested: a child reads the line and says what it means in their own words.
- Size: small. Text in the menu tiles only.

**Option C: Mark the weaker views as "for later".** Show Circle, Dots and Triangles with a small "older" tag, still available.
- Why it helps: sets expectations without hiding anything.
- How it is tested: helper checks that the tag matches what children manage.
- Size: tiny. But the "older" label is a judgement, so confirm with Jimmy.

## Notes

- Nothing was removed. Weak views stay in the menu.
- The colour buttons on the Array view are the weakest control in the site; see TODO.md.
