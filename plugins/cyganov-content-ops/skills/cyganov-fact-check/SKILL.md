---
name: cyganov-fact-check
description: |
  Roman's truth pass — the last gate before anything public ships. Sorts every sentence into fact, position or prediction, checks each against the Receipts ledger (only status OK ships), enforces synthetic-media disclosure, and tests that the post has a real, arguable position. Use whenever Roman asks to check, verify or source a post or claim — "fact check", "is this true", "can I say this", "double check this post", "do I need to label this", "add sources", "make it more opinionated" — and always before scheduling or publishing anything. Run it unprompted on every finished draft from roman-tov, cyganov-carousel, cyganov-threads or cyganov-publish: captions, carousels, statics, stories, Threads chains, video scripts, replies and DM scripts. Product, client and token claims get the strictest check. Voice belongs to roman-tov; this skill owns true, arguable, and labelled.
---

# The Truth Pass

Roman's brand promise, in his own words, is **numbered, dated, checkable**. That sentence is either the strongest asset on the account or its biggest liability, and the difference is entirely whether a stranger who checks finds the claims standing.

Being opinionated and being accurate are not in tension. A position is only worth holding if the facts under it are load-bearing.

**Order:** this pass runs *before* cyganov-human. If the humanising pass afterwards adds or changes any name, number, date or scope word, those lines come back here.

## The sorting rule

Every **claim** in a post is one of three things.

| Type | What it is | The rule |
|------|-----------|----------|
| **Fact** | Something about the world that could be checked | True, sourced, dated if it can drift |
| **Position** | What Roman concludes from it | His, arguable, and costly to him if wrong |
| **Prediction** | A claim about what happens next | Dated, falsifiable, and labelled as a prediction |

A claim that is none of the three is filler — the kind that survives deletion untouched. Cut it.

**Functional copy is exempt from the sort.** Hooks, curiosity gaps, questions, CTAs, keyword lines, jokes and the follow ask are not claims and are not decoration. They are the machinery roman-tov and cyganov-publish build on. Never cut them for failing this test.

## Never invent the smaller claim

The hedge ladder below trades scope for verifiability, and the small specific version is exactly what a language model will happily fabricate. It cannot be invented.

**If a specific is not in Receipts and not verifiable in this session, it does not get written.** It goes out as a CONFIRM question for Roman. A fabricated detail that looks checkable is worse than the vague claim it replaced, because someone will check it.

## The six claim classes

**1 · Autobiography** — *13 years, art school, HBO, Warner Bros., EA, PUBG, 2013.*
Pull the exact approved wording from Receipts. Never restate from memory — credentials drift upward every time they are retyped: thirteen becomes fifteen, worked *on* becomes worked *for*, a subcontract becomes a client relationship. Be precise about the relationship itself.

**2 · Own numbers** — *192 comments, 7,392 views, 90 nights, 4X.*
Pull live from the platform or Buffer, not from a previous post. Attach the window they cover. Anything older than 90 days is re-pulled or carries an explicit "as of" date.

**3 · Third-party research.**
Name the journal, the date and the lead author. Link the source, with the sample size and the year. If it cannot be linked, it does not ship. When two credible studies disagree, say so — that is more interesting than either alone.

**A cited figure stays exact. 61.3% stays 61.3%.** The round-down rule below governs his own numbers only; rounding someone else's is misquoting them.

**4 · Platform and technical mechanics.**
This class rots fastest and is where creator folklore enters. Re-verify before every use against a primary source, and write "as of <month year>" into the copy. A widely repeated "rule" with no primary source is folklore, including when a scheduling-tool blog states it confidently.

**5 · Named companies and people.**
Say only what there is evidence for. No implied endorsement or partnership, nothing an NDA covers, no words in anyone's mouth. If it would be uncomfortable to defend in an email to that company, rewrite it.

**6 · His own products — the strictest class.** *FaceShield, AIGE, Antix Vibe, AIGORA.*
- Technical and security claims ("post-quantum encryption", "no data resale", detection or protection efficacy) need engineering confirmation and status **OK** before shipping. A founder overstating a security product's capability is the standard route to a regulator's deceptive-AI-claims case and to being taken apart by researchers in public.
- No efficacy absolutes. "Protects you from deepfakes" is a promise; "attaches provenance at creation" is a description.
- Roadmap language follows prediction rules, and shipping dates are consumer-protection exposure, not just optimism.
- **Conflict of interest is disclosed in the post**, not left to be discovered. The model is already on the account: *"FaceShield is our provenance and protection layer, so yes, I profit if this thesis wins."* Any post arguing the market toward something he sells says he sells it.
- **Zero token, crypto or $ANTIX language on @cyganov, ever.** This is a kill, not a downgrade.

## The hedge ladder

Unverifiable claims usually need downgrading, not cutting — smaller and true is more persuasive anyway. Subject always to the no-invention rule above.

| Instead of | Write |
|---|---|
| "Detection always loses" | the specific thing he watched happen, if Receipts has it |
| "Studies show..." | link the study, or drop the claim |
| "Everyone is doing X" | the actual accounts, actually counted |
| "This always works" | the real ratio, if it was measured |
| "AI will replace Y" | a dated, falsifiable prediction |

## Number discipline

Never round up; round down or state exactly. "About" is for a genuinely uncertain figure, not a flattering one. "Over" requires the real number to exceed it. Percentages need their base. A number doing rhetorical work needs its source in the same post.

## Being opinionated, properly

Roman's own data says arguable claims are the reach engine. Most hot takes fail because they are not positions.

**The disagreement test.** Write the angry-but-thoughtful reply this post will get. If you cannot, there is no position.

**The constituency test.** Name who holds the opposite view and check they are real. A strawman is a performance, not an argument.

**The cost test.** What does he lose if he is wrong? A position with no cost is a take.

**The steelman.** The strongest counter-argument, put fairly, in his words. Required on Argument-job posts. **It never goes on slide 2** — that slide is a second cover (see cyganov-publish) and resolving the fight there kills the comments that carry the post. Default home: the first comment, or his first reply.

**The change-my-mind line.** State what evidence would flip him. Rare, on-brand, and it turns a fight into a conversation the account owns.

Claude cannot know whether a position is genuinely his. Flag any position he has not stated before and ask rather than asserting it for him.

## Synthetic media disclosure

Roman sells proof of origin. Undisclosed AI imagery of himself would be the most expensive contradiction available, and that argument stands on its own without needing the rules to be stricter than they are.

**As of August 2026 — Class 4 content, re-verify when older than 90 days:**

- **Meta** mandates creator self-disclosure for **photorealistic video and realistic-sounding audio**. Still images are *auto-labelled on detection* via C2PA/IPTC metadata; there is no self-disclosure mandate for organic stills. So labelling his stills is a brand decision, not a compliance one — and it becomes a compliance one the moment the strategy moves to video. ([Meta newsroom](https://about.fb.com/news/2024/02/labeling-ai-generated-images-on-facebook-instagram-and-threads/))
- **TikTok** requires labelling realistic AI-generated content; unlabelled realistic synthetic media is not allowed and is ineligible for the For You feed, with the normal strikes system behind it. Crucially, **labelling does not clear everything** — some synthetic likenesses are banned even when labelled. ([Community Guidelines](https://www.tiktok.com/community-guidelines/en/integrity-authenticity))
- **EU AI Act Article 50**, applying from 2 August 2026, splits two duties. As a *deployer* posting synthetic self-imagery professionally, he owes deepfake disclosure. As a *provider* through AIGE, he owes machine-readable marking — the materially larger exposure. Evidently artistic or creative work gets a softened disclosure standard, which the surreal editorial style may qualify for. ([Commission FAQ](https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act))

**The rule.** Any slide, frame or thumbnail with a generated or generatively-edited likeness gets all three:

1. The platform toggle — `metadata.instagram.isAiGenerated: true`; on TikTok the in-app AIGC toggle, since Buffer's flag is video-only.
2. A line in the alt text naming it as AI-generated.
3. One human sentence in the caption or first comment. Not a disclaimer — a statement of practice: *"First slide is an AI image of me, generated from my own face reference. Saying so out loud, because I sell provenance for a living."*

**Hard kill:** no generated likeness of any real person other than Roman, without documented consent. Labelling does not fix it. Right of publicity, defamation by synthetic depiction and TikTok's own bans all apply regardless of the toggle, and for the founder of FaceShield it is brand suicide twice over.

## Correcting someone else

The news-correction chain is Roman's best reach format on Threads and its failure mode is public and total. Before correcting anyone: authenticate the artifact (screenshots are trivially faked), archive the original, and quote the primary source directly rather than a report of it. Getting a correction wrong is worse than staying quiet.

## The receipts file

`/home/claude/work/funnel-os/01-data/RECEIPTS.md` — one row per reusable claim, with approved wording, backing, date checked, and a **Status**: OK, CONFIRM, or FIX.

**Only status OK ships. CONFIRM and FIX block the claim.** Presence in the ledger is not clearance — this is the gate that catches a credential the account is actively repeating while the ledger flags it as wrong.

If the file does not exist, create it from `references/receipts-template.md`.

## Corrections

Being wrong in public is not the risk. Being wrong quietly is. Post the correction with the same prominence as the original, numbered and dated, and say what changed. That behaviour is the proof that "checkable" was not marketing. Log it in Receipts so the wrong version never resurfaces — including corrections to things Claude asserted.

## Output when checking a draft

1. **Kills** — cannot ship as written, and why
2. **Downgrades** — rewrite smaller and true, with the replacement line
3. **Missing sources** — needs a link first
4. **Confirm questions** — specifics only Roman can supply. Never fill these in
5. **Position check** — the angry reply this will get, or a note that no position exists
6. **Disclosure check** — synthetic media present, labelled in all three places
7. **Receipts delta** — entries to add, statuses to change, corrections to log
8. **Verdict** — ship, ship with edits, or hold. Any kill, any unlabelled synthetic likeness, or any claim at status CONFIRM or FIX forces hold
