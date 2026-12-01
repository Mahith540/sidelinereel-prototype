# SidelineReel: Product Manager Assessment for Ajaia

**Video walkthrough:** <VIDEO LINK>
**Working prototype:** https://mahith540.github.io/sidelinereel-prototype/
**Prototype source:** https://github.com/Mahith540/sidelinereel-prototype
**Candidate:** Bandaru Mahith Naidu · GitHub: https://github.com/Mahith540

Prepared for [Ajaia](https://ajaia.ai), SidelineReel product team.

---

## Task 1. The roadmap call

### The call in one line
**Build next: Confident Roster Tagging.** When SidelineReel can't be sure which kid a jersey number belongs to (4 vs 14, 1 vs 11, 12 vs 21), it holds that clip and asks the coach to confirm in one tap. A clip it isn't sure about never goes into a kid's reel. **Not next: livestreaming, and more Reel Editor controls.**

### What each material actually says

| # | Material | What it seems to say | What the evidence says |
|---|---|---|---|
| 1 | Carla Reyes, Ridgeline (biggest account) | Build livestreaming or we may shop around | Her own first line: highlight reels are *"a big part of why half our parents renewed."* The value she's renewing for is the core product. Livestreaming is a different product (real-time broadcast, streaming infrastructure, scout and grandparent audiences). It's a board wish, not a reported problem. |
| 2 | Research summary | Parents want more editing (58% top ask) | What parents do contradicts what they say. The Reel Editor was opened by **6%** of parents, and **<1%** of those finished an edit. Meanwhile, Share on the **auto**-recap is used on **90%** of recaps. Parents value the reel being done for them. They don't want to do the work. |
| 3 | Support tickets (5) | A mixed bag | **3 of 5 are the same defect, from 3 different clubs** (Ridgeline, Brightwater, Cobblestone) and 2 sports: the wrong kid in a reel, every time with **visually similar jersey numbers** (14→4, swapped digits, 1→11). One is from Carla's own club. The other two (app icon, watermark on camera-roll save) are real but minor. |
| 4 | Sales (Jamal) and Sales Ops | Commit to *some* livestreaming before signups | This is the most urgent-sounding signal, but the urgency comes from the account's size ($180k), not from evidence about users. Sales Ops' point is fair, though: the answer to Carla must be concrete. |
| 5 | Weekly Product Health | Reel Share Rate is 92% | The denominator hides the problem. It counts only **opened** reels, and **~30%** of generated reels are never opened, partly because **the thumbnail shows the wrong kid** (same similar-jersey pattern) and partly because notifications arrive **late at night**. Measured over all generated reels it is about **0.92 × 0.70 ≈ 64%**. That's an upper bound, assuming an unopened reel can't be shared. |

### Why roster tagging is #1
It's the only problem that **three independent sources point to on their own**: support tickets (3 clubs), the analytics note (wrong-kid thumbnails are a named reason reels go unopened), and the at-risk account (a Ridgeline parent filed one of the tickets). It hits the **core job**: "the right highlight lands in the right kid's reel." If tagging is wrong, everything downstream is wrong: the reel, the thumbnail, the weekly recap, the share. And the auto-recap goes to *every family on the roster*, so one mis-tag is seen by the whole team, including the kid who was left out. *"She was so disappointed"* is the failure that ends a parent's trust in the product.

### Ranked roadmap

| Rank | Item | Evidence | Size | Call |
|---|---|---|---|---|
| **1** | **Confident Roster Tagging:** hold low-confidence and similar-number tags for one-tap coach confirmation | Tickets ×3 across 3 clubs; analytics note; Ridgeline ticket | M | **Build now (spec below)** |
| 2 | Smarter notification timing: deliver reels in the family's local daytime window, not late at night | Analytics note: late-night delivery is a named cause of the ~30% never opened | S | Next, cheap and independent |
| 3 | Honest health metric: report Share Rate over *all generated* reels, plus Open Rate and Wrong-Kid Report Rate | Material 5's denominator | S (analytics) | Do alongside #1. It's how we'll know #1 worked. |
| 4 | Watermark missing on camera-roll save | 1 ticket, coach says "not urgent" | XS | Bug backlog |
| 5 | Sport-neutral app icon | 1 ticket, unnamed account | XS | Backlog, bundle with the next design refresh |

### What I would NOT build next, and why
- **Livestreaming for Ridgeline.** It's outside SidelineReel's core job (after-the-game highlights for kids and families), it's a large infrastructure build, and the request comes from one account's board, not from users. Committing a "version" in six weeks would mean either shipping something half-done or pulling engineers off the defect that is hurting Ridgeline right now. I'd also flag livestreaming of minors to *scouts and the public* as a consent and safety question that needs real discovery before anyone commits to it.
- **More Reel Editor controls (trim, custom music).** 58% asked, but under 0.06% of parents completed an edit (fewer than 1% of the 6% who opened it). Building more of a feature almost nobody finishes is building on what people say, not what they do. If anything, investigate *why* the editor gets abandoned before adding to it.

### What we tell Carla (and Jamal), concretely
> "Carla, thanks for being direct. Here's what's concrete: one of your Ridgeline parents reported her daughter's reel showing another kid. We've traced it to how we read similar-looking jersey numbers, and we're shipping a fix before your signups open: any clip we're unsure about gets confirmed by the coach before it reaches a family. Your parents renewed for the reels, so we're making them right first. Livestreaming isn't on the roadmap for this season. I'd rather tell you that than promise something we can't ship well in six weeks. I'd be glad to join a call with your board to understand what they want from it, so it's part of how we plan next season."

What Jamal gets: a dated commitment that hits Ridgeline's own pain, an honest "no" on livestreaming, and a board call that keeps the relationship active. That is concrete, not "we hear you." (The ship-before-signups date assumes engineering sizes #1 at about 4 weeks. I'd confirm that before Jamal sends anything.)

---

## Task 2. Spec: Confident Roster Tagging

### Outcome
Every highlight in a kid's reel, thumbnail, and weekly recap shows **that kid**. Success means:
- **Primary:** Wrong-kid reports per 1,000 delivered highlights drop by **≥80%** within 4 weeks of launch (baseline taken from support tickets plus the new in-app report button during a 2-week pre-launch measurement).
- **Secondary:** Reel Open Rate over *all generated reels* rises from ~70% toward 80%. Share Rate is also reported over all generated reels.
- **Guardrails:** median coach review time **<60 seconds per game**. Share of clips held for review **≤10%** per game. Weekly recap still delivered on schedule for **≥98%** of teams.

### The problem, precisely
The tagging step reads a jersey number from footage and maps it to a roster name. Errors cluster on **confusable numbers**: numbers on the same roster that look alike on a moving, partly hidden, or blurred jersey:
- **Digit dropped or added:** 1↔11, 4↔14, 2↔12
- **Digits swapped:** 12↔21, 16↔61
Today a low-confidence read is treated the same as a confident one and goes straight into a reel.

### In scope
1. **Confidence gate.** Each tag gets a status from the vision model's confidence and the roster:
   - **Auto-confirmed:** confidence ≥ 0.90 **and** the read number has no confusable partner on this team's roster, **or** confidence ≥ 0.97.
   - **Needs coach review:** anything else whose top candidate is on the roster.
   - **Unmatched:** the read number isn't on the roster, or no number was read. The clip is held for review with "No match" shown.
   - Thresholds (0.90 / 0.97) are config values, not hard-coded, so they can be tuned with launch data.
2. **Confusable-pair detection** runs per roster when the roster is saved: two rostered numbers are a pair if one is the other with one digit added or removed, or if they are the same two digits reversed.
3. **Hold, don't guess.** Held clips are left out of individual reels, reel thumbnails, and the auto-recap until confirmed. Everything auto-confirmed still ships on schedule. The recap is never blocked on the coach.
4. **Coach review screen** (web and mobile): one card per held clip, with a looping 3–5s clip around the moment, the model's read and confidence, and the candidate kids as large buttons (name, number), top candidate first. Actions: **pick a kid**, **"Someone else"** (full roster list), or **"Remove clip"**. One tap per clip.
5. **Coach prompt.** When a processed game has held clips, the coach gets one notification: "3 highlights from Saturday need a quick check before they go out." Reminder at +12h.
6. **Timeout rule.** If a clip isn't reviewed within **24h of processing** (or by the recap send time, whichever comes first), it is **left out** of reels and the recap. It is never auto-assigned to the top guess. It stays reviewable for 7 days and joins next week's reel if confirmed later.
7. **Confirmed tags go back to the model** as labelled training data (team, number pair, frame).
8. **"Not my kid" button** on every clip in the parent reel view. One tap reports it, hides the clip from that kid's reel immediately, and sends it to the coach's review queue.
9. **Metrics instrumentation** for everything in *Outcome*, including Share and Open Rate over all generated reels.

### Out of scope (this release)
- Livestreaming, in any form.
- New Reel Editor features.
- Face recognition or any biometric identification of minors. Matching stays jersey-number based. (This is a deliberate product and privacy call, not an oversight.)
- Parents editing tags directly. Parents can only *report*; the coach decides.
- Retroactive re-tagging of past seasons.
- Notification-timing changes (roadmap #2, a separate spec).

### Where a human stays in the loop
- **The coach is the decision-maker for any uncertain tag.** The model proposes; the coach confirms, reassigns, or removes. The system never assigns an uncertain clip on its own, including on timeout.
- **Parents are the last line of detection** through "Not my kid," which hides the clip right away but sends the correction to the coach, so a parent can't reassign a highlight to their own kid.
- **Threshold changes** are reviewed by the PM and ML lead weekly for the first month, using the guardrail numbers. They aren't auto-tuned.

### User flow
1. Coach uploads footage (or the sideline camera does). Processing runs as today.
2. The tagging service gives each highlight a status: Auto-confirmed / Needs review / Unmatched.
3. Auto-confirmed clips build reels and the recap as today.
4. If any clips are held, the coach gets the notification and opens **Review highlights**.
5. Coach taps through the cards (pick a kid / someone else / remove). Each confirmation releases that clip into the right reel within 5 minutes.
6. At recap send time, the recap includes only auto-confirmed and coach-confirmed clips.
7. A parent who sees a wrong clip taps **Not my kid**. The clip is hidden for that kid and goes back to the coach's queue.

### Acceptance criteria
| ID | Given | When | Then |
|---|---|---|---|
| AC1 | Roster has #4 and #14 | A clip is read as #14 at 0.93 confidence | Status = Needs review, candidates shown: #14 (first), #4 |
| AC2 | Roster has #7 and no number confusable with it | A clip is read as #7 at 0.91 | Status = Auto-confirmed; the clip appears in #7's reel with no coach action |
| AC3 | Roster has #1 and #11 | A clip is read as #11 at 0.98 | Status = Auto-confirmed (≥ 0.97 overrides the confusable rule) |
| AC4 | Any held clip | Reels and the recap are built | The held clip is absent from every reel, every thumbnail, and the recap |
| AC5 | A held clip | Coach taps a kid | The clip appears in that kid's reel within 5 min and is logged as a confirmed label |
| AC6 | A held clip | 24h passes with no review | The clip is excluded and is **not** assigned to the top candidate; it remains in the queue for 7 days |
| AC7 | A game with held clips | Recap send time arrives | The recap sends on schedule with confirmed clips only; it is never delayed by pending reviews |
| AC8 | A parent viewing their kid's reel | Taps "Not my kid" on a clip | The clip disappears from that kid's reel immediately, the coach queue gets a "Reported by parent" card, and the report is counted in Wrong-Kid Report Rate |
| AC9 | Roster is edited (number added or changed) | Roster is saved | Confusable pairs are recomputed before the next game is processed |
| AC10 | A game where the coach reviews 3 held clips | Coach completes the queue | Median time on the review screen is measurable in analytics (guardrail < 60s per game) |
| AC11 | Product Health dashboard | Viewed after launch | Share Rate and Open Rate are shown over **all generated** reels, with the old opened-only figure labelled as such |

### Edge cases
- **Two kids wear the same number** (multi-team rosters, mid-season jersey swaps): always Needs review, both kids shown.
- **Kid not on the roster** (guest player): Unmatched; the coach can Remove or add the kid to the roster.
- **Coach has many held clips** (e.g., >10% of a game): an alert goes to the PM and ML lead (see Failure 1), and the review screen shows "Confirm all as suggested" only for clips whose top candidate is ≥ 0.85. Below that, each card needs its own tap.
- **Assistant coaches:** any coach with roster-edit rights can review. First action wins, and others see "Confirmed by Coach X."
- **Coach reassigns a clip that already shipped** (via a parent report): it's removed from the old kid's reel and added to the new kid's reel. No notification goes to the old family; the new family gets it in next week's recap.

### Top two ways this fails after launch, and what catches each

**Failure 1: Review fatigue. Coaches stop reviewing, so kids lose real highlights.**
If the gate holds too many clips, coaches (busy volunteers) ignore the prompt, clips time out, and kids with confusable numbers *quietly lose* highlights. That's a new kind of "disappointed kid."
- **What catches it:** a dashboard alert when **coach review completion < 70%** over a rolling week, or **timed-out clips > 5% of all highlights**, or **held share > 10%** per game. Plus a per-kid fairness check: an alert if any kid's highlight count drops >40% week over week while their team's count is flat (catches #4 and #14 losing clips because of their numbers).
- **Response:** tune the thresholds with the PM and ML lead, and improve the model on confusable pairs using the confirmed labels from in-scope item 7.

**Failure 2: Confident but wrong. The model is sure, and still wrong.**
The gate only catches *uncertain* reads. A clip read as #4 at 0.95 confidence when it's really #14 on a roster without #14's pair still ships wrong.
- **What catches it:** the **"Not my kid" report rate** per 1,000 delivered clips, split by confidence band and by number pair, plus a weekly **audit sample**: 200 auto-confirmed clips reviewed by an internal reviewer, with precision tracked against a target of ≥99%.
- **Response:** if reports cluster in a confidence band or number pair, raise that band's threshold or add the pair to the confusable list.

### Open questions (each has a default, so engineering isn't blocked)
| Question | Default until answered |
|---|---|
| Are 0.90 / 0.97 the right thresholds? | Ship with them as config, tune after 2 weeks of data |
| Is 24h the right review window for weekend games? | 24h or recap send time, whichever is first |
| Should parents get notified when a reported clip is fixed? | No for v1; the fix shows up in the next reel |
| Should held-clip counts be visible to club admins (e.g., Carla)? | Yes, read-only on the club dashboard |

---

## Task 3. Working prototype

- **Link:** https://mahith540.github.io/sidelinereel-prototype/ (opens in an incognito window, no login)
- **Source:** https://github.com/Mahith540/sidelinereel-prototype (single `index.html`, no build step)
- **What it shows, the core flow in 3 steps:**
  1. **Coach: Game processed.** 9 highlights tagged; 6 auto-confirmed and 3 held for review, with the reason ("#14 at 72%, looks like #4"). The weekly recap is ready to send with only the confirmed clips.
  2. **Coach: Review highlights.** One card per held clip: model read, confidence, and the candidate kids as one-tap buttons, plus "Someone else" and "Remove clip". Each confirmation releases the clip into the right kid's reel. Unreviewed clips are left out, never guessed.
  3. **Parent: My kid's reel.** Switch to Parent, pick a kid, and see only that kid's clips. Tap **"Not my kid"** to hide a clip and send it back to the coach's queue.
  - A **Health** tab shows the honest metrics: Share Rate over all generated reels vs. opened-only, plus held, confirmed, timed-out, and Not-my-kid counts. They update live as you click.
- **Beyond the brief (small additions, each tied to the core job, not new product lines):**
  - **Every kid gets seen (roster coverage):** the recap flags any kid with zero highlights this week and lets the coach find a moment from the full footage. A kid left out of the team video is the same disappointment as a wrong clip, and the reassignment in the demo shows this happening: once the 36:20 save goes back to Sofia, Ava has none. This is also the user-facing side of the per-kid fairness alert in Failure 1.
  - **Media consent opt-out:** some families don't allow their child in team-wide media. Those clips stay private to the family's own reel and are kept out of the recap that goes to every family. Youth platforms need this before they scale, even though no material asked for it.
  - **Smart delivery:** the recap arrives at 6 PM in each family's local time and never during quiet hours (9 PM – 7 AM). It's a preview of roadmap #2, because late-night delivery is a named cause of the ~30% of reels never opened.
  - **Learning-loop and coverage counters** on the Health tab: confirmed labels sent back to the model, and the number of kids with at least one highlight.
- **Real vs. faked:** the gating logic is real and runs in the browser: confusable-pair detection on the roster, confidence thresholds, hold and release, and parent reports going back to the coach. The video clips, vision model, and notifications are mocked. All data is fictional.

---

## Task 4. AI workflow note

<DRAFT: EDIT INTO YOUR OWN WORDS BEFORE SUBMITTING>
I used Claude (in Claude Code) to sort the five materials into a single evidence table, draft the spec structure and acceptance criteria, and build and deploy the prototype. I kept the roadmap call and the livestreaming "no" human: I decided that three tickets from three clubs plus the analytics note outweighed the loudest account, and I wrote the reply to Carla's board around that. I also set the human-in-the-loop rule myself: uncertain clips are held, never auto-assigned. One thing I checked: the "real" share rate of ~64% (92% × 70%). It only holds if an unopened reel can't be shared, and the 30% is described as "roughly", so I labelled it an upper bound rather than presenting it as fact. One thing the AI got wrong: in the first build of the prototype, when a parent tapped "Not my kid", the coach review screen still suggested that same kid as the "best guess". The AI took the model's read number at face value even after a family had contradicted it. I caught it while clicking through the flow and had it changed so the reported kid is excluded from the suggestions. I also added that rule to my thinking for the spec, where parent reports go back to the coach.
