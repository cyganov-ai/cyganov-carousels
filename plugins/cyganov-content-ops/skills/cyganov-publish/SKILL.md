---
name: cyganov-publish
description: |
  How Roman's content reaches people on Instagram and TikTok — ranking mechanics with their sources and dates, the design and CTA consequences that follow, and a working Buffer runbook including every trap already hit. Use whenever scheduling, publishing, rescheduling or troubleshooting an Instagram or TikTok post, adding a first comment, location, music or story, deciding automatic versus reminder publishing, reading back how a post performed, or when a post fails, disappears, publishes without images or gets no views. When designing a carousel, load this alongside cyganov-carousel — slide 2 and the CTA are ranking decisions, not just design ones.
---

# Publishing: Instagram and TikTok

Platform mechanics rot. Everything below carries a date and a source; re-verify anything older than 90 days before it informs public copy. Where a claim is inference rather than documented, it says so.

## Instagram — what ranks

**Mosseri, January 2025, restated through 2026:** the top three ranking signals are **watch time, likes and sends**. Likes weigh slightly more for reach among followers; **sends weigh more for reaching people who don't follow him**. Saves and comments are *not* in the stated top three — treat any ranked ordering that includes them as folklore.

The consequence still holds, and it matters: **Roman's comment-keyword engine was tuned on Threads**, where replies drive distribution. On Instagram, sends do the work for new-audience reach and comments are not in the stated list at all. A post that only asks for a comment leaves the strongest lever untouched.

**So keyword carousels carry two asks.** The keyword comment for conversion, and a send for reach:

> Comment PRICE and I'll send the one-page rules.
> And send this to the one person you know who undercharges.

Name a person type. "Share this" does nothing; a face to picture does. On statics and posts with no keyword, a send ask alone is fine — roman-tov's "not everything needs a CTA" still governs, and the send ask belongs in the `CTA2` slot of the carousel format.

**Carousels get a second chance.** Mosseri, October 2024: if someone sees a carousel and doesn't swipe, Instagram will often show it again starting from the second image. **Slide 2 is therefore a second cover.** It must work cold, with no slide 1 for context — a standalone claim, one beat, no continuations. This overrides cyganov-carousel's current S2–S3 "deepen the gap" spec until that file is updated.

**Search indexing.** Since 10 July 2025, public content from professional accounts is indexable by Google and Bing by default, controlled by the "Allow public photos and videos to appear in search engine results" toggle. It applies here because @cyganov is a Business account, and only while that toggle stays on — worth confirming once.

**Hashtags** barely move reach. Mosseri, July 2026: they work, but were never a good way to increase reach. This skill owns the count — **0 to 2**, or none.

**Alt text** is an accessibility obligation and part of the AI-disclosure rule, plus plausible value for Google image indexing. It is *not* a documented Instagram ranking lever, and Buffer notes IG alt text is only surfaced to screen readers. TikTok alt text cannot be set through Buffer at all. Write it as a sentence a human would search; do not count on it for reach.

**Other operating facts.** First ~125 characters show before the fold. The publishing API floor is 4:5, so 1080 × 1350 is the maximum feed size and any 9:16 export must never be routed to an IG feed post. Since the January 2025 grid change, profile previews centre-crop 4:5 toward 3:4 — keep cover text inside that.

**Comment-to-DM automation** is not in the native app, but Meta supports comment-triggered DMs through the Instagram Messaging API's private replies (one private message per comment, business accounts), which is what ManyChat and similar partners are built on. Until that is wired, every keyword is a manual DM and the keyword volume a post can survive is capped by hand.

**Links** are not clickable in captions on either platform. The link lives in the DM, the bio, or a story link sticker. Buffer's `link` metadata field is the shop-grid link, not a caption link.

## TikTok — what ranks

Watch time and completion. For photo carousels, completion plausibly means swiping to the last slide — an operating heuristic, not documented mechanics, so do not state it publicly as fact. Either way the last slide has to earn the swipe.

On-screen text is indexed and TikTok functions as a search engine, so the claim should exist as text on the first frame, not only in the caption. First ~100 characters of the caption do the work. Sound matters even in photo mode, and sound cannot be chosen through API publishing.

**On "API posts get no views":** unproven. TikTok has never confirmed it, Mosseri has said scheduling does not affect reach either way, and a 202-video analysis found 43% of API-published videos exceeded 50k views. When a post underperforms here, the likelier causes are a small follower base, a cold start, or photo mode being weaker than video. Posting natively is still often correct — but for reasons below, not as a fix for a penalty nobody has demonstrated.

**TikTok Stories** cannot be scheduled through Buffer; there is no story type in its TikTok schema.

## The video gap

Both platforms weight watch time first, and this is a stills-only operation. Carousels and statics earn saves and depth; they will not out-reach video. Two concrete openings: Reels are schedulable through the same Buffer pipeline (`PostType` includes `reel`), and **trial reels** — Instagram's official test-with-non-followers feature — are purpose-built for the A/B doctrine this system already runs with `HOOKB:` and the ab-log.

## Account health

Reach loss on this account is more likely to be recommendation ineligibility than an algorithm mystery. Check Instagram's **Account Status** for recommendation restrictions, which apply silently to borderline-provocative content — a live risk for a reach engine built on arguable claims stated flat. On TikTok, watch for unoriginal-content suppression, which reposted stills can trigger.

## Buffer runbook

Org `6a6cc45ec2ebdd6f6304e7c6`. Instagram `6a6cc52c4b2d03035f764496` · TikTok `6a72760c99afb4434902c65a` · Threads `6a6cc5dc4b2d03035f764721` · Pinterest `6a6cca024b2d03035f76974c`.

The MCP domain tools do **not** expose `firstComment`. The GraphQL does. Use `execute_mutation` for anything involving one.

```graphql
mutation Create($input: CreatePostInput!) {
  createPost(input: $input) {
    ... on PostActionSuccess { post { id status dueAt externalLink } }
    ... on InvalidInputError { message }
    ... on UnauthorizedError { message }
    ... on RestProxyError { message }
  }
}
```
```json
{ "input": {
  "channelId": "6a6cc52c4b2d03035f764496",
  "mode": "customScheduled",
  "schedulingType": "automatic",
  "dueAt": "2026-08-20T09:00:00-04:00",
  "text": "caption",
  "assets": [{ "image": {
      "url": "https://raw.githubusercontent.com/.../slides/01.jpg",
      "metadata": { "altText": "a sentence a human would search" } } }],
  "metadata": { "instagram": {
      "type": "post",
      "shouldShareToFeed": true,
      "isAiGenerated": false,
      "firstComment": "…",
      "geolocation": { "text": "New York, New York" } } }
} }
```

`mode` ∈ addToQueue · customScheduled · shareNext · shareNow. `schedulingType` ∈ `automatic` · `notification` — **`notification` is what the UI calls Notify Me or a reminder.** TikTok metadata is `{ title, isAiGenerated }` only: no first comment, no location, and `isAiGenerated` applies to video.

**Traps, each hit at least once:**

- `type` must be `post`. `carousel` is rejected for Instagram. `shouldShareToFeed` is required.
- `editPost` re-validates the whole post — resend `text` and every asset or it fails with "Post must have either text or media."
- `geolocation` reads back `null` even when saved. Buffer's Instagram Preview is the only reliable check.
- Carousel image URLs are stored and fetched at publish, so a file can be fixed in the repo after scheduling. **Story images are validated at creation** and rejected if not already public.
- The Music sticker flips publishing to Notify Me. "Publish Now" in that state sends a phone notification and marks the post *sent* while Instagram receives nothing — this looks exactly like a post vanishing.
- @cyganov is a **Business** account: no trending chart music, only the Meta Sound Collection.
- `saveToDraft: true` is not a reliable hold; drafts have auto-published. Verify status.
- Once a post is `sent`, `updatePost` leaves `allowedActions` and edits return `UnauthorizedError`. Fix content before it ships.
- Three clocks: account New York, Instagram channel Denver, calendar view Argentina. Confirm against the UTC `dueAt` the API returns.
- Rate limit 100 requests per 15 minutes; 504s under load. Verify before retrying anything that writes.

Media lives at `https://raw.githubusercontent.com/cyganov-ai/cyganov-carousels/main/exports/<batch>/<post>/slides/NN.jpg`. The `github.io` host is blocked from the container — verify against `raw.githubusercontent.com`. Nothing publishes until the repo is pushed.

## Pre-publish checklist

1. Truth pass run, sources attached — cyganov-fact-check
2. Prose pass run — cyganov-human
3. Synthetic likeness labelled in all three places, if present
4. Slide 2 works standalone as a second cover
5. The gap lands in the first 125 characters
6. Keyword carousels carry both asks; the send ask names a person type
7. Alt text written as searchable sentences
8. Every keyword has a live asset behind it, or the keyword comes out
9. Image URLs return 200 before scheduling
10. **TikTok photo posts containing AI imagery go out as reminders, always** — the AIGC toggle and sound selection exist only in the app
11. Time confirmed against the UTC `dueAt`, not the calendar view
12. **After `dueAt`, read it back**: `get_post` → `status: sent` and a non-null `externalLink`. This is what catches the silent failures in the trap list
