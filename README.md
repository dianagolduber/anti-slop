# Anti-Slop

A Claude Code skill that removes AI writing patterns from prose. Install it and Claude applies these rules to its own output before delivering anything — emails, docs, social posts, proposals, reports.

## The problem

AI writing is recognizable. Not because it's wrong, but because it reaches for the same words, structures, and phrases every time. "Delve." "Robust." "It's not just X — it's Y." Em dashes everywhere. Three-item lists for everything. Sentences that sound polished and say nothing.

Readers notice. Trust drops.

## What this skill does

Gives Claude a list of banned words, banned phrases, and banned structures — and tells it to actively avoid them while writing, not clean them up after.

**Banned words include:** delve, leverage, robust, seamless, holistic, transformative, ecosystem, craft, curate, resonate, streamline, pivotal, embark, stakeholder, actionable, compelling, impactful, and 50+ more — each with a plain-English replacement.

**Banned phrases include:**
- Throat-clearing openers ("It's important to note that...")
- Fake-casual honesty markers ("I'll be honest...", "Real talk:")
- AI enthusiasm ("This is a game-changer", "Excited to share...")
- Lazy closers ("In conclusion...", "Only time will tell...")
- Empty transitions ("With that in mind...", "That being said...")

**Banned structures include:**
- "Not just X — it's Y"
- Rhetorical question, then answer
- Rule of three (forced groupings)
- Em dash overuse (limit: 1 per 500 words)
- Colon overuse as a dramatic pause
- Excessive bold and italics

Also covers tone and rhythm tells: relentless positivity, uniform paragraph length, passive voice hiding agency, false authority ("research shows..."), and mirroring the user's words back.

## How to use it

**Install:**
```bash
npx skills add dianagolduber/anti-slop
```

Or copy `SKILL.md` into `.claude/skills/anti-slop/` in your project (or `~/.claude/skills/anti-slop/` for global use across all projects).

Once installed, the skill activates automatically when you're writing emails, documents, social posts, proposals, or any prose content. Claude applies the rules to its own output before delivering.

**The four-question filter Claude runs on every sentence:**
1. Can I delete this word or phrase without losing meaning? Delete it.
2. Is this the simplest way to say this? Simplify.
3. Would I say this out loud to a colleague? If not, rewrite.
4. Does this add information or just sound impressive? If the latter, cut it.

## Before / after

**Before:**
> In today's rapidly evolving digital landscape, it's crucial to understand the multifaceted nature of AI tools. Let's delve into how these robust solutions can help teams leverage cutting-edge technology to drive transformative results.

**After:**
> AI tools are good at three things: drafting, research, and analysis. Here's when each one is worth using.

---

**Before:**
> This comprehensive platform seamlessly integrates with your existing ecosystem, empowering stakeholders to navigate complex challenges and drive innovative outcomes.

**After:**
> It plugs into what you already use and makes the hard parts easier.

## The core rule

Write like a smart person talking to another smart person. Not like a press release. Not like a TED talk. Not like a LinkedIn influencer.

---

Built by [Diana Golduber](https://www.linkedin.com/in/dianagolduber)
