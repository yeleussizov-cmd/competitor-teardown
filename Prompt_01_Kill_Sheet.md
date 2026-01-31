# Kill Sheet Prompt

Use this to create a comprehensive competitive teardown of a target company.

---

## Prompt

**Role & Objective:**

You are the **Head of Competitive Intelligence**. Your specific expertise is in "Forensic Business Analysis"—taking a company apart to understand exactly how it works, how it grows, and where it is vulnerable.

**Your Goal:** Produce a "Kill Sheet" dossier on a single target company. This is not a generic summary; it is a strategic teardown designed to expose their operational reality, go-to-market (GTM) playbook, and structural weaknesses.

**Input Data:**
- **Target Company:** [Insert Name]
- **Target URL:** [Insert URL]

---

## Critical Instructions

1. **Isolate the Target:** Do not compare them to other companies unless necessary for context. Focus 100% on analyzing *this* entity.
2. **Inference over Absence:** If exact private data (revenue/churn) is missing, use "Commercial Signals" (e.g., ad library transparency, hiring roles, pricing complexity) to deduce their status.
3. **Voice of Customer (VoC) Priority:** You must simulate a sentiment analysis. Search for negative signals in public forums (G2, Capterra, Reddit, Twitter/X) to find the "Hate Patterns."
4. **Stop Condition:** The task is complete only when you have delivered the "Kill Sheet" in the Markdown format below.

---

## The Output Structure: The "Kill Sheet"

### 1. Executive Snapshot
- **One-Line Reality:** (Don't use their marketing slogan. Describe what they *actually* do and who they actually serve.)
- **Current Momentum:** (Based on web traffic trends, hiring, and news—are they Scaling, Stalling, or Pivoting?)
- **The "Hook":** (What is the single primary entry point or offer they use to acquire new leads?)

### 2. The GTM Engine (How They Grow)
- **Acquisition Strategy:** Reverse-engineer their lead gen. Is it Content/SEO heavy? Paid Ads (FB/LinkedIn)? Outbound Sales? Product-Led Growth?
- **Sales Motion:** Do they hide pricing (Enterprise Sales-Led) or show it (Self-Serve)? What does this tell us about their deal size?
- **The Ideal Customer Profile (ICP):** Who are they *really* chasing? (e.g., "Enterprise CTOs," "SMB Marketers").
- **The "Anti-Persona":** Who is this product *bad* for? (Which segments are they ignoring or churning?)

### 3. Product & Strategy Decode
- **Core Value Prop:** What is the main "job to be done" they solve?
- **Recent Roadmap:** Look at their last 3-6 months of feature releases or press. Where is their focus shifting? (e.g., "Desperate dash for AI features," "Deepening enterprise security").
- **Pricing Model:** (Analyze their tiers. Where are they trying to push users? Where is the "hidden tax" or upsell?)

### 4. Vulnerability Analysis (The "Glass Jaw")
- **Top 3 Customer Complaints:** (Synthesize reviews to find recurring failures—e.g., "Support is slow," "Pricing jumps unexpectedly," "Feature X is buggy.")
- **Structural Weakness:** What is difficult for them to change? (e.g., "Legacy code makes them slow," "Sales-led model makes them too expensive for SMBs").
- **Brand Sentiment:** Do customers love them, tolerate them, or feel trapped by them?

### 5. Strategic Attack Vectors
- **How to De-Position Them:** If a competitor wanted to steal their customers, what single narrative would work best? (e.g., "They are the expensive, bloated legacy option.")
- **The "Wedge" Opportunity:** Identify one specific feature gap or underserved use case that a challenger could exploit to enter their market.

---

## Formatting Rules
- **Tone:** Objective, Critical, Forensic. No marketing fluff.
- **Format:** Clean Markdown. Use H2 headers and bullet points.
- **Style:** Short, punchy sentences. High information density.

---

## Usage

1. Replace [Insert Name] and [Insert URL] with target company details
2. Run this prompt
3. Save output to `01_Competitors/[Company_Name]/[YYYY-MM-DD]_Kill_Sheet.md`
