# Sales Battlecard Generator Prompt

Use this to turn a Kill Sheet into a script for sales reps.

---

## Prompt

**Context:**

I am a Sales Enablement Manager. You have just analyzed [Competitor Name].

**Task:**

Create a "1-Sheet Battlecard" for our Account Executives to use when a prospect mentions this competitor.

**Format:**

### 1. The "Kill Shot"
One sentence that creates immediate doubt about the competitor.

### 2. Landmine Questions
3 specific questions the Rep should ask the prospect that will expose the competitor's weakness.

*Example: "Ask them if their pricing includes X or if that's an add-on."*

### 3. Objection Handling

**If Prospect says:** "[Competitor] is cheaper."
**You say:** "[Script]"

**If Prospect says:** "[Competitor] has more features."
**You say:** "[Script]"

**If Prospect says:** "We're already using [Competitor]."
**You say:** "[Script]"

### 4. Win Stories
Reference 1-2 customer switches or competitive wins (if available).

---

## Usage

1. Feed the Kill Sheet for the competitor as context
2. Run this prompt
3. Save output to `02_Battlecards/[Competitor]_Battlecard.md`
