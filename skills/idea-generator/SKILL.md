---
name: idea-generator
description: Generate newsletter topic ideas using frameworks for evergreen, trending, and audience-driven content.
---

# newsletter-idea-generator

## Trigger Description

Use this skill to generate an endless supply of newsletter topic ideas from a single niche topic. Applies the 10 Magical Ways framework, then multiplies ideas by Audience Archetype and Sub-Topic.

Trigger phrases:
- "I don't know what to write about"
- "Generate newsletter ideas for me"
- "I've run out of newsletter topics"
- "Help me come up with content ideas"
- "What should I write about in my newsletter"
- "Give me newsletter topic ideas"
- "Expand my ideas into more ideas"

Do NOT use for scheduling or calendaring ideas (→ `newsletter-content-calendar`) or for writing the actual newsletter (→ `newsletter-writer`).

## Inputs Required

- The user's niche topic (e.g., "Bitcoin," "ghostwriting," "at-home yoga for entrepreneurs")
- Optionally: 2-3 known audience archetypes for their niche (e.g., "CEOs, solo founders, teachers")
- Optionally: 2-3 known sub-topics adjacent to their main topic

## Process

### Stage 1: Apply the 10 Magical Ways

Take the user's niche topic and run it through all 10 expansion types. Each one produces a distinct newsletter angle.

**The 10 Magical Ways:**
- Tips
- Stats
- Steps
- Lessons
- Benefits
- Reasons
- Mistakes
- Examples
- Questions
- Personal Stories

For each of the 10, write out a full topic headline for the user's niche.

**Example — Topic: How To Buy & Accumulate Your First Bitcoin:**
- *Tips* to buy & accumulate your first bitcoin.
- *Stats* that prove why everyone should prioritize buying & accumulating their first bitcoin.
- *Steps* to buy & accumulate your first bitcoin (even if you're technologically challenged).
- *Lessons* I learned buying & accumulating my first bitcoin back in 2016.
- *Benefits* of buying & accumulating at least 1 BTC before you retire.
- *Reasons* every blue-collar worker should learn how to buy & accumulate their first bitcoin.
- *Mistakes* crypto newbies make when buying & accumulating their first bitcoin.
- *Examples* of everyday people who bought their first bitcoin, got obsessed with accumulating, and are now worth millions.
- *Questions* crypto beginners ask whenever they get orange-pilled and start thinking about buying their first bitcoin.
- *Personal Stories* — How I bought my first bitcoin in 2016, made $75,000 in 3 months, and then lost it all.

Result: 1 topic → 10 newsletter ideas.

### Stage 2: Multiply by Audience Archetype

Take each of the 10 ideas from Stage 1 and apply as many relevant Audience Archetypes as possible. Keep archetypes relevant to the niche — don't reach for any-and-every audience, only the ones that genuinely make sense in context.

For each "Way," list 3-5 audience variants.

**Example — continuing the Bitcoin topic (partial):**
- *Tips* to buy & accumulate your first bitcoin.
  - *Tips* for college students to buy & accumulate your first bitcoin.
  - *Tips* for blue collar workers to buy & accumulate your first bitcoin.
  - *Tips* for white collar workers to buy & accumulate your first bitcoin.
  - *Tips* for trust fund kids to buy & accumulate your first bitcoin.
  - *Tips* for Boomers to buy & accumulate your first bitcoin.
- *Stats* that prove why everyone should prioritize buying & accumulating their first bitcoin.
  - *Stats* from Harvard Business Review that prove why everyone should prioritize buying & accumulating their first bitcoin.
  - *Stats* from Forbes Magazine that prove why everyone should...
  - *Stats* from Inc Magazine that prove why everyone should...
  - *Stats* from BlackRock that prove why everyone should...
  - *Stats* from Viral Crypto Bros that prove why everyone should...

*Continue this pattern for all 10 Magical Ways.*

**Example audience archetypes by niche:**
- AI/Writing niche: Journalists, Copywriters, Digital Writers, Speech Writers, Content Writers, Self-Published Authors, Novelists, Fiction Writers
- Finance niche: CEOs, CTOs, Traders, Bankers, Solo Founders, Teachers, Retirees

Result: 10 ideas → 50-100 ideas.

### Stage 3: Multiply by Sub-Topic

Take any of the audience-specific ideas from Stage 2 and swap out the sub-topic for an adjacent one. This works because readers interested in the main topic are almost certainly interested in related adjacent areas.

**Example — one branch of the Bitcoin tree:**
- *Tips* for college students to buy & accumulate your first bitcoin.
  - *Tips* for college students to buy their first Ethereum.
  - *Tips* for college students to buy their first Solana.
  - *Tips* for college students to buy their first NFT.
  - *Tips* for college students to create their own token.
  - *Tips* for college students to create their own NFT collection.
- *Tips* for blue collar workers to buy & accumulate your first bitcoin.
  - *Tips* for blue collar workers to buy bitcoin in a retirement account.
  - *Tips* for blue collar workers to buy bitcoin using leverage on Robinhood.
  - *Tips* for blue collar workers to buy bitcoin in ETF accounts.
  - *Tips* for blue collar workers to buy bitcoin in ETF accounts using leverage.

Result: 50-100 ideas → 150-300+ ideas.

**The takeaway:** You cannot run out of ideas. The constraint is never the topic. The constraint is consistency.

### Stage 4: Prioritize and Surface the Best 10-15

From the full list generated, identify the 10-15 ideas most likely to resonate with the user's specific newsletter audience — based on what they already know about their readers, or what's performing well on social.

Present these as a shortlist the user can start writing from immediately, ranked by estimated resonance.

## Output Specification

- Stage 1: 10 topic headlines using the 10 Magical Ways, tailored to the user's niche
- Stage 2: Each of the 10 expanded with 3-5 audience archetype variants (50 ideas minimum)
- Stage 3: 2-3 sub-topic expansions demonstrated on 1-2 branches (show the pattern, don't exhaust the full tree)
- Stage 4: Shortlist of 10-15 prioritized ideas, ranked, with a 1-sentence rationale for each top pick

## Chaining

- **Receives from:** Nothing — this is a standalone idea generation tool
- **Passes to:** `newsletter-content-calendar` — pass the shortlist of 10-15 prioritized ideas + the full list for the 90-day calendar prompt
- **Standalone:** Yes
