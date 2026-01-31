# Competitive Intelligence Workflow

## Phase 1: The Takedown (Research)

**Trigger:** Quarterly review, new competitor funding news, or loss of a major deal.

1. **Select Target:** Identify Name + URL
2. **Run Prompt:** Execute `99_Prompts/Prompt_01_Kill_Sheet.md`
3. **Save Output:** Save as `01_Competitors/[Name]/[YYYY-MM-DD]_Kill_Sheet.md`

---

## Phase 2: The Update (Indexing)

**Goal:** Maintain the "Living Radar" of market threats.

1. **Feed Context:** Feed the newly generated "Kill Sheet" back into the AI
2. **Run Prompt:** Execute `99_Prompts/Prompt_02_Index_Updater.md`
3. **Action:** Copy the output row and append it to the top of the table in `00_Competitive_Radar.md`

---

## Phase 3: Activation (Asset Generation)

**Goal:** Arm the sales and marketing teams.

1. **Run Follow-up Prompts:**
   - For Sales: Run `99_Prompts/Prompt_03_Battlecard_Generator.md`
   - For Marketing: Run `99_Prompts/Prompt_04_Comparison_Page.md`

2. **Distribute:** Slack/Teams message to relevant channels with links to the new assets

---

## Directory Structure

```
/competitor_teardowns
│
├── 00_Competitive_Radar.md        <-- THE MASTER INDEX
├── 00_Workflow_SOP.md             <-- This document
├── 01_teardown_prompt.rtf         <-- Kill Sheet prompt
│
├── 01_Competitors/                <-- Raw Reports
│   └── [Competitor_Name]/
│       └── [YYYY-MM-DD]_Kill_Sheet.md
│
├── 02_Battlecards/                <-- Sales Enablement
│   └── [Competitor]_Battlecard.md
│
└── 99_Prompts/                    <-- Prompt Library
    ├── Prompt_01_Kill_Sheet.md
    ├── Prompt_02_Index_Updater.md
    ├── Prompt_03_Battlecard_Generator.md
    └── Prompt_04_Comparison_Page.md
```
