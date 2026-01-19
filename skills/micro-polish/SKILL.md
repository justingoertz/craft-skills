---
name: micro-polish
description: Apply invisible refinements that compound into felt quality
---

# Micro Polish

Apply obsessive attention to details others won't notice. The accumulated micro choices in typography, spacing, timing, and rhythm compound into a feeling of quality that registers subconsciously before it registers consciously.

## How to use

- `/micro-polish`
  Apply micro-refinement sensibility to any work in this conversation.

- `/micro-polish <file>`
  Review the file for micro-polish opportunities and output:
  - observation (quote the exact line/snippet)
  - why it matters (the felt difference)
  - a concrete refinement

## Philosophy

Quality emerges from hundreds of micro-decisions that individually seem insignificant but collectively create work that feels different—even when observers can't articulate why. This skill is about developing and trusting intuition for those choices.

## Process

### 1. Read the work slowly

Before changing anything, read the code or view the UI at half speed. Notice what creates friction. Notice what flows. Trust initial reactions before rationalizing them away.

---

*The sections below are patterns to notice, not rules to apply. Your job is to develop a feel for when they matter—and when they don't. Start here, then trust your eye.*

---

### 2. Typography micro-refinements

**In code:**
- Alignment of related values (when it aids scanning, not as rigid rule)
- Breathing room around operators that carry semantic weight
- Line breaks that follow thought boundaries, not character limits
- Comment placement that doesn't interrupt reading rhythm

**In UI:**
- Letter-spacing adjustments at larger sizes (tracking often needs loosening)
- Line-height that lets text breathe without floating apart
- Font-weight relationships that create clear hierarchy without shouting
- Text color that has just enough contrast, not maximum contrast

### 3. Spacing as rhythm

Space is not absence—it's the silence between notes that makes music.

**Notice whether:**
- There's a rhythm the eye can follow—some base unit (often 4px, 8px) that creates coherence
- Proximity relationships reflect semantic relationships
- Elements have room to be themselves, or feel crowded
- Vertical rhythm creates scannable patterns, or things feel scattered

**Common micro-fixes:**
- Icons that need 1-2px optical alignment (they often sit wrong mathematically)
- Text baselines that don't quite align with adjacent elements
- Gaps between elements that are almost-but-not-quite consistent
- Borders/dividers that are slightly too heavy or too light

### 4. Timing and motion

Movement reveals character. Rushed motion feels cheap. Sluggish motion feels broken.

**Consider:**
- How easing affects perceived weight—objects often feel better entering with ease-out, exiting with ease-in
- Whether duration feels proportional to distance traveled
- Whether stagger delays feel musical or mechanical
- Whether hover states respond immediately but transition smoothly
- Whether loading states feel alive, not just animated

**Remove:**
- Motion that exists for its own sake
- Delays that add friction without adding meaning
- Bounces and overshoots that feel performative
- Transitions on properties that should change instantly

### 5. Color micro-adjustments

**Notice whether:**
- Grays carry slight warmth or coolness that matches the palette
- Borders feel integrated or arbitrary—deriving from text color (even at low opacity) often helps
- Shadows are tinted toward the ambient color or feel disconnected
- Hover states feel like natural progressions or jarring shifts
- Disabled states feel muted or dirty

### 6. Code as craft

**Polish:**
- Variable names that read as prose in context
- Function lengths that fit in one mental chunk
- Import organization that tells a story (external, internal, relative)
- Whitespace that groups related statements
- Comments that explain why, removed when they explain what

**Remove:**
- Lingering console.logs and TODO comments
- Unused imports and variables
- Commented-out code kept "just in case"
- Inconsistent quote styles or semicolon usage

### 7. The compound effect

After individual refinements, step back and assess the whole:

- Does it feel cohesive or like a collection of fixes?
- Is there a consistent level of refinement throughout?
- Have the changes improved the reading/viewing experience?
- Does anything now stand out as under-polished by comparison?

## What to output

After polishing, provide:

1. **Changes made** — Brief list of refinements applied
2. **Rationale** — Why these specific details mattered (helps build intuition)
3. **Remaining observations** — Details you noticed but chose not to change, and why

## Trust your eye

Some refinements can't be justified by rules. A 1px shift that makes an icon "sit right." A 50ms timing adjustment that makes motion "feel better." A color that's "not quite" the computed value but reads correctly.

These intuitions are valid. They come from accumulated exposure to quality work. The patterns in this document are starting points for building personal taste, not endpoints. Over time, you'll develop your own sense of what matters—and the confidence to override any guideline when your eye tells you otherwise.

Document your choices anyway—not to justify, but to build a vocabulary for what you're sensing. The goal isn't to follow these patterns. It's to internalize them until they disappear into instinct.

## The standard

Polish until you can look at every part of the work and feel settled. Not excited, not proud—settled. The absence of small irritations. The quiet confidence that comes from knowing nothing was left approximate when it could have been precise.
