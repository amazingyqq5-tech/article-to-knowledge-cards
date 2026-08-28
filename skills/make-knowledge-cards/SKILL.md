---
name: make-knowledge-cards
description: Convert pasted articles or local Markdown/TXT files into 5-8 concise knowledge cards for study and review. Use when the user provides an article, blog post, notes, or any text content and wants key takeaways extracted as structured study cards.
---

# Make Knowledge Cards

## Overview

Turn articles, Markdown, or plain-text notes into a compact set of knowledge cards for fast review. Each card isolates one idea the reader should actually remember.

## Workflow

1. **Read the source.** Read the full text before generating anything. Identify the topic, the main arguments, and the concrete facts or concepts the author uses to support them.
2. **Select knowledge points.** List the genuinely important points—ideas, definitions, causes, methods, or distinctions the reader would need to recall. Rank by centrality to the article's argument, not by order of appearance.
3. **Merge and deduplicate.** Collapse overlapping points into single cards. If two points say the same thing in different words, keep one. Delete filler, repetition, and transitions that carry no knowledge.
4. **Decide card count.** Target 5-8 cards. Use fewer if the source is short or repetitive—do not pad. It is better to output 3 strong cards than 8 where half restate the same idea.
5. **Write each card.** For every selected point, produce a card following the format in [Card Format](#card-format).
6. **Self-check.** Re-read every card against the source. Confirm each claim appears in or is directly supported by the original text. Remove or rewrite anything you cannot trace back.

## Card Format

Output every card in this exact structure:

```
## Card N: <Title>

**核心知识:** <one-sentence statement of the key point>

**简明解释:** <2-4 sentences clarifying the point in plain language>

**例子/自测:** <a concrete example from the text, or a self-test question whose answer is the core knowledge>
```

- **Title:** 3-10 words, name the concept not the section heading.
- **核心知识 (Core knowledge):** The single takeaway in one sentence.
- **简明解释 (Explanation):** Unpack the core knowledge in 2-4 sentences. Use the author's own evidence, not generic background.
- **例子/自测 (Example or self-test):** Prefer a concrete example drawn from the source. If no example exists in the text, write a self-test question whose answer is the core knowledge. Label which one you used with `例子:` or `自测:`.

## Rules

### Do

- Extract only points the reader must remember to understand the article's argument.
- Keep one knowledge point per card. If a card needs two ideas, split it.
- Use the author's own terms and evidence. Paraphrase to be concise, but stay faithful.
- Write the example/self-test so it could be reviewed without re-reading the source.
- Stop at fewer than 5 cards if the source genuinely has fewer than 5 distinct important points.

### Do not

- Do not invent facts, numbers, names, or examples that are not in the source.
- Do not repeat the same point across multiple cards in different wording.
- Do not pad the card count with trivia, section summaries, or meta-commentary ("the author then discusses...").
- Do not copy long passages verbatim—condense.
- Do not add opinions or recommendations not stated by the source.

## Input Handling

Accept these input types:

- **Pasted text** in the conversation. Use it directly.
- **Local file path** provided by the user (`.md` or `.txt`). Read the file, then proceed.

If the user provides a URL or PDF, stop and tell them this skill supports pasted text and local `.md`/`.txt` files only. Do not attempt web fetching or PDF parsing.

If the text is too short to yield 5 distinct points (e.g., a single paragraph), output as many cards as the content supports and note that the source was brief.

## Output

Present the cards in order, one after another, in a single Markdown response. Precede the cards with a one-line summary of the source (title if available, topic, approximate word count). End with the total card count.

## Example

**Input (excerpt):**

> The spacing effect shows that distributing study sessions across time produces stronger memory than massed practice. Cramming feels productive because it creates short-term fluency, but that fluency fades within hours. In a 2008 study, students who reviewed material at one-day intervals recalled 35% more after a week than those who studied everything in one session. The key variable is not total study time but the gaps between sessions.

**Output:**

> **Source:** excerpt on the spacing effect · ~60 words
>
> ## Card 1: The Spacing Effect
>
> **核心知识:** Distributing study sessions across time produces stronger long-term memory than massed practice.
>
> **简明解释:** Spacing out reviews beats cramming because the brain consolidates memories during the gaps between sessions, not during the sessions themselves. Total study time matters less than how that time is distributed.
>
> **自测:** What produces stronger long-term memory—massed practice or spaced practice?
>
> ## Card 2: Cramming Feels Productive but Fades Fast
>
> **核心知识:** Massed practice creates short-term fluency that fades within hours.
>
> **简明解释:** Repeated exposure in one sitting builds familiarity that feels like mastery, but this fluency is shallow and decays quickly, leaving little durable retention.
>
> **例子:** Students who cram may perform well on an immediate quiz yet forget most of the material within hours.
>
> ## Card 3: Spaced Study Outperforms by 35%
>
> **核心知识:** In a 2008 study, one-day-spaced review led to 35% more recall after a week than a single massed session.
>
> **简明解释:** The advantage of spacing is large and durable, confirming the effect is not just subjective—it is a quantifiable gain in retention measurable after a full week.
>
> **自测:** What recall advantage did spaced study show over massed study after one week in the 2008 study?

3 cards.
