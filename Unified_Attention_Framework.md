# Unified Attention Framework

**CSP App · Doctrine**

> The CSP has one brain. The app should have one attention system. Everything that asks for attention — tasks, state changes, messages, programs — must pass through the same rules.

- **Version:** v1.3 + v1.4 amendment
- **Status:** Locked
- **Source:** `Unified_Attention_Framework_v1_1.md`
- **Surfaces:** Home feed · Bell · Push · Owning surface

---

## v1.4 Amendment — LOCKED 2026-04-30

> **Locked 2026-04-30 · Amends v1.3 · 6 changes.** v1.3 content unchanged except where explicitly replaced.
> Source: `docs/features/attention-framework/Unified_Attention_Framework_Amendment_v1_4.md`
> Schema rename + intensity ladder split + Level-3 matrix provisioned + §8a notification reference table.

| Change | What changed | Code impact (v1 mock) |
|--------|--------------|------------------------|
| **C1** | `is_first_occurrence` → `occurrence_number` (int, 1-indexed). Belief break fires when `occurrence_number == 1`. Future rules use `> N` for escalated behavior. | KDocs + comments updated in 5 `.kt` files. Mock store unchanged (boolean ≡ `== 1`). Backend contract field renamed in IMPLEMENTATION_PLAN §3b. |
| **C2** | Level 2 → 2a (silent) + 2b (sound + vibration). New work arrival gets sound in v1 — not gated. CSP is in the field; silent push = missed work. | `IntensityLevel` enum split: `PUSH_SILENT` + `PUSH_SOUND`. v1 mock doesn't fire pushes — values are spec only. v3 dispatcher consumes. |
| **C3** | Level 3 = 2×2 matrix (sound × dismissibility): 3a / 3a-ND / 3b / 3b-ND. Provisioned per use-case. None active in v1. | `IntensityLevel` enum extends to all 4 sub-levels: `OVERLAY_3A`, `OVERLAY_3A_ND`, `OVERLAY_3B`, `OVERLAY_3B_ND`. |
| **C4** | §8 install/service/pickup rules: new arrival = 2b, updates = 2a, SLA breach = 2b + 1 repeat (15 min before). | Doc-only for v1. v3 push handler will use this. Logged in IMPLEMENTATION_PLAN. |
| **C5** | NEW §8a Notification Reference Table — 14 scenarios × {Push, Sound, Vibration, Overlay, Repeat, Tap destination}. Single engineering source. | Doc-only for v1. v3 dispatcher implements directly from this table. |
| **C6** | SLA breach repeat reminder: 1 repeat, 15 min before, server-gated (skipped if CSP already acted). | Doc-only for v1 (no SLA scenarios in mock yet). Captured in plan. |

> **Net behavioural change in v1 mock build: Zero.** The mock APK doesn't fire push notifications, so Changes 2–6 are spec-only for now. Change 1 is a schema rename — internal mock store semantics are equivalent (`boolean per type` ≡ `occurrence_number == 1`). Atomic belief-break flow, bell mechanics, and all 10 PC locks unchanged. Build re-verified clean against amended spec.

---

## v1 Implementation Decisions — All 10 LOCKED

> **Locked 2026-04-29 · Branch `attention-v1`.** 10 of 10 Pending Clarifications resolved.
> Repo: **wiom-csp-app-release-03** · Source of truth: `docs/features/attention-framework/FEATURE_STATUS.md`
> v1 mock build is unblocked. PC-4 chose to keep §4a + §17.

| PC | Question | Locked decision | Doctrine ref |
|------|----------|-----------------|--------------|
| **PC-1** | Bell entry point | **Top-app-bar icon, home shell only.** No drawer entry, no per-screen icon. Opens `BellRoute`. | §5b · §6 |
| **PC-2** | Bell badge scope | **Badge visible on home shell only.** Other screens have no bell, no badge. `AttentionRepository.unreadCount` consumed only by home-shell top app bar. | §5b |
| **PC-3** | When does belief-break fire? | **Foreground only.** Dispatcher checks `ProcessLifecycleOwner.RESUMED`. Cold-start lands on push deep-link target normally; queued belief-break fires after the user is settled. | §4 · §4a |
| **PC-4** | Quiz wrong-answer flow | **Doctrine kept (option a).** Wrong → correction shown + correct option highlighted in green + one CTA `[ठीक है]` → belief-break complete forever. **No restart. No retry. No loop.** Backend payload `correction_text_hi: String?` (nullable); UI fallback template `"सही जवाब: {correct option label}"` when null. | §4a · §17 |
| **PC-5** | Proof-moment visual | **3dp side-bar on left edge** of proof-moment row. Calm tones — credit-green for credits, NetBox-orange for debits. Persists 7 days then drops to standard. New shared component `ProofMomentRowDecoration` in Component Registry. | §4a (proof moments) |
| **PC-6** | Bell archive policy | **Tap → grey → 7 days → auto-archive.** One retention rule for all bell items. No item-type-specific behavior. | §5b |
| **PC-7** | Heads-up template (gated) | **Identity line: full** (from backend, untruncated). **Attention line: truncated to 60 chars** with ellipsis (app-side). Both fields untruncated in payload; truncation applied only in heads-up render. | §7 · §10 |
| **PC-8** | Open-bell read behavior | **Tap-only marks read.** Opening the bell is a no-op for read state. Only `BellViewModel.onItemTap()` fires `markRead()`. Badge stays until user actually engages with a row. | §5b |
| **PC-9** | QA reset mechanism | **All four paths.** AttentionDebugPanel: (a) master "reset all belief-breaks", (b) per-event reset × 5, (c) per-event "trigger now" × 5. Plus deep-link `/debug/attention?reset=all` for QA scripts. Mock + staging variants only. | §4a impl owners |
| **PC-10** | Mock first-occurrence storage | **DataStore-backed flag per `event_type`.** Lives at `feature/attention/data/store/AttentionCompletionStore.kt`. Survives app restart. Reset path goes through this store. v4 swap = replace store reads with API calls — interface unchanged. | §12 (memory rules) |

> **What this unlocks:** v1 build chain is fully ungated. Next step: `android-feature-navigator` → `android-feature-architecture` → `android-spec-to-presentation` → `android-pre-build-gate` → `./gradlew assembleMockDebug` → install on emulator → run 10 QA scenarios from `SCENARIOS_FLOWS_STATES.md §L`.

> **What stays locked (v1–v4 non-goals):**
> - No conversation surface (HUMAN_CONVERSATION routes via bell only — doctrine v2)
> - No Level-3 dispatch heads-up activation (gated; built but never fired)
> - No full-screen launchers by default (§9)
> - No client-side first-occurrence tracking — backend-owned (A1, §12)
> - No quiz scoring, streaks, or gamification (§4a, §17)
> - CI banner stays in `feature/home/`; this feature governs its rules but doesn't own the surface

---

## In 60 seconds

1. **One system, multiple surfaces** — Every attention item, regardless of source, passes through the same classification, priority, and surface selection rules.
2. **Three lifetime classes** — Belief break (once, with verification quiz). Task correction (repeatable in task context). Permanent guidance (visible while true).
3. **Two primary surfaces** — Home feed = doing. Bell = noticing and routing. Notifications are delivery bridges, not a third surface.
4. **No duplication** — Each attention item has ONE owning surface. All others link to it. Bell routes. Banner alerts. Only the owning surface explains.
5. **No system internals exposed** — Attention items show **consequence**, not **mechanics**. The CSP sees what changed and what to do — never the rules engine, the cron, or the flag.

---

## What to do · Implementation owners

| # | Action | Owner |
|---|--------|-------|
| 1 | **Product:** Lock the belief-break event list (5 rule-based beliefs for v1) | Yash |
| 2 | **Backend:** Add `is_first_occurrence` flag to belief-break-eligible events | Devender |
| 3 | **Frontend:** Implement bell with persistence, grouping, read mechanics per §5b spec | Adit / Mukul |

---

## §1 · Objective

The attention system exists to do one thing: **make the CSP notice the right system truth at the right time, in the right place, with the right intensity.**

> **Not:** It is not a notification system, not an onboarding layer, not a messaging feature.

It must help the CSP:

1. Know what changed
2. Know whether action is needed
3. Know where to go
4. Act without interpretation

---

## §2 · Core Principle

### One attention system. Multiple surfaces.

Everything that asks for CSP attention must pass through one common framework, whether it comes from:

- Backend / OS state changes
- Task updates
- Belief-breaking system events
- Direct Wiom↔CSP communication
- Policies / program notices

> **Forbidden:** No separate logic for notifications, adoption events, banners, conversations, or alerts. All are part of one system.

### No-duplication rule

Each attention item has exactly ONE owning surface. All other surfaces may **link to it** but must not **duplicate its content**.

> **Rule: Bell routes. Banner alerts. Only the owning surface explains.**

| Item | Owning surface | Other surfaces |
|------|---------------|----------------|
| Carry fee | NetBox (Assurance Strip → NetBox drilldown) | Earnings ledger entry links to NetBox |
| CI program | CI detail surface | Home banner links. Quality links. Earnings links. |
| Task state change | Home feed task card | Bell may carry lightweight record |
| Wallet HOLD | Wallet (banner + balance) | — |
| Policy update | Policy page | Bell routes to it |

### Owning-surface tie-break

```
If item requires immediate execution on a task → task surface owns it.
Else if item is a governed state → its program/module surface owns it.
Bell may route but never own.
```

> **Example · CI activation:** CI activation affects quality + earnings + routing. But CI is a governed program state → **CI surface owns it**. Quality links to it. Earnings links to it. Bell does not own it (CI has its own banner).

---

## §3 · Source Classes

Every attention item belongs to one of these source classes:

| # | Source class | What it covers | Example |
|---|--------------|----------------|---------|
| 1 | **TASK_EVENT** | A task changed in a way that may affect action | New install, slot accepted, customer rescheduled |
| 2 | **SYSTEM_STATE** | A system state changed and the CSP should know | Quality at risk, payout frozen, carry fee started |
| 3 | **HUMAN_CONVERSATION** *(v1 routes via bell)* | Wiom sent or received a message that materially changes action, constraint, or operating context | Ops message about specific task, policy clarification |
| 4 | **PROGRAM_STATE** | A governed system program became active or changed | CI active, CI recovery confirmed |
| 5 | **REFERENCE_CHANGE** | Policy or account information changed and the CSP should see it | Policy update, payout rule change |

> **v1 nuance · Conversation surface:** Framework includes **HUMAN_CONVERSATION** for architectural completeness. In v1, human messages route through **bell → deep-link to relevant surface** (task drilldown, CI detail, etc.). Dedicated conversation surface deferred to v2.

---

## §4 · Lifetime Classes

Every attention item must be classified by **lifetime**, not just by event type.

| Class | Name | Behavior |
|-------|------|----------|
| **A** | **Belief Break** | **Until answered, with verification.** Used to break an old mental model the first time it happens. Inform + quiz = one atomic moment. Shown at most once a day until the quiz is attempted; never repeated after that. |
| **B** | **Task Correction** | **Repeatable in context.** Used when an execution error or state issue recurs on a task. Stays in task context. |
| **C** | **Permanent Guidance** | **Continuous.** Used for state truths that must remain visible while true. No one-time logic. No educational framing. |

### A · Belief Break — once, with verification

**Examples:** First carry fee · First bonus loss · First routing drop · First CI activation

```
1. Event fires with is_first_occurrence = true   (Backend produces the flag — client never tracks this.)
       ↓
2. INFORM screen                                  (One-time screen: what changed, why, consequence.)
       ↓
3. CSP taps [ठीक है]                              (Inline transition — same flow, next screen. NOT a separate entry point.)
       ↓
4. VERIFY · quiz appears inline (mandatory)       (One question, 2–3 options. 5 seconds. No skip. No bell fallback.)
       ↓
5. Right → done. Wrong → correction, then complete (Backend marks belief break complete for this CSP + event type. Never shown again.)
```

> **Rules:**
> - One-time per event type per CSP
> - Never repeated globally unless explicit reset condition exists
> - `is_first_occurrence` must be in the event payload from backend — client never tracks this **(A1)**

### B · Task Correction — repeatable in context

**Examples:** Install delayed · Complaint delay · Slot changed · Service escalated

> **Rules:**
> - May repeat per task or per occurrence
> - Must stay in task context
> - Must not become a recurring global interrupt after first belief-break

### C · Permanent Guidance — continuous

**Examples:** Quality state (Assurance Strip) · Carry fee ongoing (NetBox) · CI active (Home banner + CI surface) · Bonus state (Earnings) · Wallet state (Wallet banner)

> **Rules:**
> - Visible while true
> - No one-time logic
> - No educational framing
> - Part of the product, not onboarding
> - Disappears when state ends — **no "completed" celebration**

---

## §4a · Belief Break Verification (Quiz)

> **Definition: Quiz is not a feature. Quiz is the verification step of a belief break.**

🔒 *PC-3 · fires foreground only* · 🔒 *PC-4 · doctrine kept · no retry* · 🔒 *PC-9 · QA reset = panel + deep-link* · 🔒 *PC-10 · DataStore per event_type*

### Constraints

| Constraint | Rule |
|------------|------|
| **When** | Only on belief-break events. Never on task corrections or permanent guidance. |
| **Frequency** | At most once a day per event type per CSP, until the quiz is attempted (right or wrong). After the attempt: never again. No "refresh quiz." No total cap (amended 18 Dec 2026). |
| **Length** | One question. Not two. Not three. **One.** |
| **Delivery** | Inline — immediately after inform dismiss (same flow, next screen). Mandatory. No skip. |
| **Blocking** | One question, 2–3 options. 5 seconds. Not "blocking execution" — completing the belief break. |
| **Format** | Binary or single-select (2–3 options). Never free text. Never multi-step. |
| **Scoring** | No scores. No streaks. No gamification. Right = done. Wrong = re-inform once. |

### Flow

```
INFORM (one-time screen):
  "[what changed] + [why] + [consequence]"
  [ठीक है]   ← tap

  ↓ (same flow, next screen — NOT a separate entry point)

QUIZ (inline, mandatory):
  ┌─────────────────────────────────────────┐
  │ [question about the new truth]          │
  │                                         │
  │  ○ [wrong option]                       │
  │  ○ [correct option]                     │
  │  ○ [wrong option]                       │
  │                                         │
  │  [जवाब दें]                              │
  └─────────────────────────────────────────┘

ANSWER → RIGHT → "✓ सही" — belief break complete. Never again.
ANSWER → WRONG → correction shown + correct answer highlighted.
                  [ठीक है] → belief break complete. Never again.
```

**Example quiz:**

> **कैरी शुल्क कब रुकेगा?**
> - ○ जब अगला महीना आएगा
> - ✅ जब NetBox इंस्टॉल हो जाएगा *(correct)*
> - ○ जब Wiom से बात होगी
>
> `[ जवाब दें ]`

> **Absolute:** No skip. No "बाद में." No bell fallback. One question, 5 seconds, mandatory. Inform + quiz together are one atomic belief-break moment. Separating them weakens both.

### v1 Belief-Break Events — Locked list

| # | Belief-break | Old model | New model | Quiz question | Correct answer | Fires when |
|---|--------------|-----------|-----------|---------------|----------------|------------|
| 1 | Idle NetBox = daily cost | Idle device has no cost | Unused asset = daily loss until installed | कैरी शुल्क कब रुकेगा? | जब NetBox इंस्टॉल हो जाएगा | First NetBox assigned |
| 2 | Withdrawals are governed | My money, I take whenever | 2 times/week, governed days | पैसे कब निकाल सकते हैं? | हफ़्ते में 2 बार, तय दिनों पर | First earnings credited |
| 3 | Recharge earns ₹300 | Unclear payout model | Direct: recharge → ₹300 | रिचार्ज होने पर कितना मिलेगा? | ₹300 हर रिचार्ज पर | First connection activated |
| 4 | NetBox pickup earns ₹50 | Pickup is unpaid chore | Pickup is compensated | पिकअप करने पर कितना मिलेगा? | ₹50 हर पिकअप पर | First pickup task assigned |
| 5 | Quality governs bonus + routing | Bonus is fuzzy, work comes regardless | Quality directly changes money and future work | Quality का बोनस और काम पर क्या असर है? | अच्छी quality = ज़्यादा बोनस + ज़्यादा काम | Onboarding or first quality evaluation |

> **Five rules. Five questions.** All proactive — fired **before** the consequence, not after. This is the v1 belief-break inventory. Not eternal truth. Product may add or modify based on field results. Framework governs HOW belief breaks work. This list governs WHICH rules are belief-broken in v1.

> **What these are NOT — Outcome events.** "First bonus = 0" or "first routing drop" are **proof moments** — they confirm the rule, they don't teach it. The belief break teaches the rule. The first real consequence says "see? The rule is real."

### Proof moments — Level 1 only · no quiz

🔒 *PC-5 · 3dp side-bar · calm tone · 7-day decay*

| Proof moment | What CSP sees | Where |
|--------------|---------------|-------|
| First carry fee debit | Highlighted ledger entry: "−₹20 कैरी शुल्क" | Earnings ledger |
| First ₹300 credit | Highlighted ledger entry: "+₹300 रिचार्ज" | Earnings ledger |
| First ₹50 pickup credit | Highlighted ledger entry: "+₹50 पिकअप" | Earnings ledger |
| First blocked withdrawal | Disabled CTA + reason: "अगला दिन: बुधवार" | Wallet |
| First bonus = 0 or reduced | Earnings bonus block shows outcome | Earnings drilldown |
| First routing reduction | "नया काम अभी कम मिलेगा" | CI banner / quality |

Proof moments are **Level 1 (feed only)**. No quiz. No interrupt. Just a highlighted entry that says "remember the rule? Here it is working."

### What this does NOT become

| Forbidden | Why |
|-----------|-----|
| Quiz after every task completion | Training, not belief break |
| Multi-question assessment | Pathshala, not app |
| Mandatory quiz before work starts | Blocks execution — belief break fires at rule-relevant moment, not at app open |
| Skippable quiz | Defeats verification. One question, 5 seconds, mandatory. |
| Recurring quiz for same concept | Belief breaks once |
| Quiz with scoring/gamification | AP9 — no gamification |
| Quiz as a section in drilldown | Inline after inform, not a surface element |
| Outcome events as belief breaks | Teach the rule BEFORE the consequence, not after |

### Implementation owners

| Component | Owner |
|-----------|-------|
| Which events are belief-break-eligible | Product (locked list above) |
| `is_first_occurrence` flag per event type per CSP | Backend (each OS that produces belief-break events) |
| Quiz question + options per event type | Copy Agent (locked per event type, Hindi) |
| Quiz delivery | Inline mandatory — same flow as inform screen. No bell. |
| Answer recording | Backend (not client) |
| Re-inform on wrong answer | Same inform mechanism, once more |
| Completion marking | Backend marks belief break complete for this CSP + event type |

---

## §5 · Attention Channels

The CSP app has **two primary attention channels** and one delivery mechanism.

🔒 *PC-1 · bell icon, top app bar* · 🔒 *PC-2 · home shell only* · 🔒 *PC-6 · 7-day archive* · 🔒 *PC-8 · tap-only marks read*

### §5a · Home Feed = execution attention

The operational work queue. Things requiring action, task-bound urgency, current work that should be done or inspected now.

**Examples:** install request, service ticket, slot accepted, return pending, task state changes that change next action.

> **Rule:** Home feed is for **doing**. If CSP can act on it as work right now → Home feed.

### §5b · Bell = cross-surface attention inbox

Routing layer for important attention whose **truth lives elsewhere**.

**Should contain:**

- Direct Wiom messages (v2)
- Policy updates
- Payout/account clarifications
- First-time awareness for non-task, non-belief-break events
- Important cross-surface alerts

> **Bell does NOT contain:**
> - CI awareness (CI has its own Home banner — banner IS the attention mechanism)
> - Task work (that's Home feed)
> - Permanent guidance states (those live in their owning surfaces)

#### Bell specification

| Property | Rule |
|----------|------|
| **Badge count** | Unread items only. Per-item, not per-source-class. |
| **Persistence** | Items persist until: (a) tapped/read, AND (b) underlying state resolved. Policy items persist until tapped. |
| **Grouping** | Same event type within 1 hour → grouped. "5 नए रिचार्ज" not 5 separate items. Different event types → separate items always. |
| **Read/unread** | Tapping marks read. Badge decrements. Item stays in list (greyed) until state resolves or 7 days, whichever is first. |
| **Max items** | 50 items max. Oldest auto-archived. If >50, CSP is not checking bell — problem is upstream, not in bell. |
| **Ordering** | Latest first. Always. No priority reordering within bell — priority determines whether something ENTERS bell, not where it sits. |
| **Empty state** | "कोई नई सूचना नहीं" — neutral, not celebratory. |

### §5c · Push / Notification = delivery bridge

Notifications are **NOT a third logic layer**. They are delivery outputs from the same attention framework. Push notification = transport mechanism for getting attention when app is backgrounded.

> **Rule:** Notification is an attention bridge into the same object, not a second workflow. Same identity line, same latest attention line, compact form, tap → exact owning surface via deep-link.

---

## §6 · Surface Selection Rules

For every attention item, ask: **Can the CSP act on this as work right now?**

| Answer | Surface | Example |
|--------|---------|---------|
| Yes | **Home feed** | New install task, service ticket |
| No, but should notice | **Bell** | Policy update, Wiom message about payout delay |
| Permanent state truth | **Owning surface** (Assurance Strip, Wallet, CI) | Quality chip, Wallet HOLD, CI banner |
| Both action + notice | Primary in Home feed. Bell may carry lightweight record ONLY if it helps persistence/retrieval. | Urgent service task → feed card + bell backup |

> **CI-specific rule:** CI awareness uses **Home banner, NOT bell**. Banner is non-dismissible, persistent while active, and taps to CI surface. Adding CI to bell would duplicate the banner's job.

---

## §7 · Notification Intensity Ladder

Three levels only.

🔒 *PC-7 · identity full · attention truncated 60ch*

| Level | Name | Behavior | Used for |
|-------|------|----------|----------|
| **Level 1** | Feed only | No push, no sound, no haptic. | Passive updates · low-stakes task state changes · history / non-actionable detail additions · ongoing states already visible in product surfaces |
| **Level 2** | Push · silent or light haptic | CSP should notice — no hard interruption. | Normal new task · slot accepted, reschedule, reminder · non-urgent service state update · first important program/policy notice · belief-break inform + quiz delivery |
| **Level 3** *(GATED · not active in v1)* | Strong attention | Heads-up over other apps, sound, vibration, strong in-app banner. | New install in dispatch mode · urgent same-day service · immediate deadline breach · severe blocking financial state |

> **v1 gate · why Level 3 is OFF:** Your CSP is a **territory partner with 15–20 tasks/day**, not a gig worker responding to dispatch. Level 3 (heads-up + sound + vibration) reframes the app as a job controller, conflicting with the Operational Stewardship Model. Gate it until dispatch mode is a deliberate product choice. Until a family is explicitly designated as dispatch, **maximum intensity = Level 2.**

---

## §8 · Install and Service Attention Rules

### Install

- **v1 (non-dispatch):** Level 2. Push notification. Tap → task drilldown.
- **Future (if dispatch mode activated):** Level 3. Heads-up over other apps. Sound + haptic. Tap → task drilldown directly. **Do NOT** use Level 3 for every later update — only for new arrival.

### Service

Level 2 for most service tasks. Level 3 consideration ONLY for:

- Same-day or overdue service states
- Active customer pain
- Urgent escalation

*Same gate applies: Level 3 only when dispatch mode is activated.*

---

## §9 · Full-Screen vs Heads-Up

**Default:** Use heads-up over other apps for dispatch-level arrivals (when Level 3 is activated).

> **Do NOT auto-launch full-screen by default.** Full-screen reserved for very rare cases where:
> 1. Action is immediately required
> 2. Delay causes real harm
> 3. Heads-up is not enough
> 4. The event class is deliberately treated as dispatch-critical

---

## §10 · Outside Notification Pattern

Notification / heads-up should feel like **the same task object** as Home feed. Use:

- Same identity line
- Same latest attention line
- Compact form
- Tap → exact task drilldown or owning surface

> **Rule:** Notification is an attention bridge into the same object, **not a second workflow**.

---

## §11 · Stable Layout Integration

> **Scope:** This rule applies to **task drilldowns and module execution surfaces only**. Home feed, bell, banners, and conditional surfaces (CI) follow their own visibility rules.

### For drilldowns and execution surfaces

**Stable spine, elastic payload.** The core section structure is always present, always in the same order. Content density varies by family and state. Sections never appear, disappear, or reorder. CSP builds muscle memory — "executor is always the 6th thing I see." Never "where did that section go?"

> **Only permitted shift:** CTA bar hides when zero actions. **This is the only permitted layout shift.**

**Elastic payload means:** content density varies by family and state (Install briefing = 3 lines, Restore briefing = full diagnostic block).

### For other surfaces (not drilldowns)

- **Home feed:** items appear/disappear as tasks arrive/complete. That's the feed's nature, not a layout shift.
- **Bell:** items accumulate and archive. Expected.
- **Banners (CI, HOLD):** appear when state is active, disappear when resolved. Conditional presence is the design — these are state overlays, not permanent sections.

---

## §12 · Memory Rules

### First occurrence memory · belief-break events

- One-time per event type per CSP
- Backend tracks via `is_first_occurrence` flag in event payload
- Client NEVER tracks first occurrence **(A1 — app renders, never decides)**
- Each OS that produces belief-break-eligible events must include this flag

### Task occurrence memory · task correction events

- Per task / per occurrence
- Backend tracks per `task_id`

### State persistence · permanent guidance

- Shown while true
- Disappears when state ends
- No "completed" confirmation when state resolves

### Quiz completion memory

- Backend records: `csp_id + event_type + answered + correct/wrong`
- Wrong answer: correction shown inline, then marked complete (no re-inform cycle)
- Once marked complete → never resurfaces
- Client reads completion status from backend, never stores locally

---

## §13 · Priority Resolution

If multiple attention triggers happen together, resolve in this order:

| Priority | Category | Example |
|----------|----------|---------|
| 1 | Immediate customer/service harm | Urgent service task, active customer pain |
| 2 | New work arrival | New install, new service ticket |
| 3 | Blocking money / system state | Wallet HOLD, payout frozen |
| 4 | Program / policy / communication | CI activation, policy update |
| 5 | Low-stakes updates | Task status change, history addition |

Only the highest-priority item gets interruptive treatment at a given moment. Others:

- Enter feed (if actionable work)
- Enter bell (if notice/routing)
- Remain in permanent state surfaces (if ongoing truth)

---

## §14 · Capability Intervention (CI) in the Framework

CI belongs in the same attention framework.

### Touchpoints

1. **Home banner** — Awareness · support-first: "Wiom मदद करेगा"
2. **CI surface** — State + support + what to do + what happens next
3. **Earnings ledger** — Support money truth (visually distinct from normal earnings)

> **Rules:**
> - CI appears only when `ci_state = INTERVENTION_ACTIVE`
> - No drawer item
> - No permanent placeholder
> - No bell item (banner IS the attention mechanism)
> - Banner is support-first, not punishment-first
> - Quality links to CI, CI links back to Quality, Earnings links to CI
> - On terminal state: all CI UI disappears. **No completion screen.**

> **CI is NOT a belief-break event.** It's a program state — governed by permanent guidance (banner while active, CI surface for details). CSP doesn't need to "believe in" CI before it happens. They need to understand it when it happens.
> - Home banner appears when `INTERVENTION_ACTIVE` (permanent guidance)
> - CI detail surface explains state, support, action, outcomes
> - No quiz. No belief-break treatment.
> - Banner disappears on terminal state.

---

## §15 · Direct Wiom↔CSP Communication

Direct conversations are part of the same framework as **HUMAN_CONVERSATION** source type.

### Routing

- **Task-specific conversation** → Attach to task context → May create task attention update in feed
- **Non-task but important conversation** → Bell item → Deep-link to conversation thread / owning surface

### Admission rule

> **Rule: Human messages may enter the bell only if they materially change action, consequence, or operating context.** Without this rule, bell becomes a message dump.

| Enters bell | Does NOT enter bell |
|-------------|---------------------|
| "आपका payout KYC issue से रुका है" | "Hi, hope you're doing well" |
| "NB-4821 का customer cancel कर रहा है" | "Monthly update: everything looks good" |
| "नई policy: carry fee rate change" | Generic motivational messages |
| Task-specific instruction that changes action | Status confirmations with no new information |

> **Test:** "Does this message change what the CSP **does**, what **consequence** they face, or what they need to know to **operate**?" If no → do not create a bell item.

> **v1 note:** Conversation surface is TBD. In v1, human messages route through bell → deep-link to relevant existing surface. Dedicated conversation surface deferred to v2.

---

## §16 · Help

Help is not universal. It should not become a parallel comfort layer.

> **Rules:**
> - Help is never an interruptive attention surface — no push notifications, no banners, no modals
> - Where included in drilldowns, it appears in a stable tertiary position (collapsed, bottom of Zone C)
> - Whether a specific drilldown includes help is a product decision per surface, not a framework invariant
> - Task-specific help belongs near action (inside drilldown collapsed section)
> - Global support lives in app shell (drawer → सहायता)

> **Do not:** Make Help a primary attention surface. Push help notifications. Add help banners. Use help as a belief-break mechanism (that's §4a's job).

---

## §17 · What the System Must Never Do

> **Absolute prohibitions:**
> - Never let the client decide event truth
> - Never let Firebase or notification transport define policy
> - Never make bell a second work queue
> - Never duplicate the same explanation across multiple surfaces
> - Never use sound/haptic for everything (Level 3 gated)
> - Never repeat a belief-break interrupt after the quiz is attempted; before that, at most once a day
> - Never expose internal mechanics CSPs can optimize against
> - Never create two separate attention systems for system events and human messages
> - Never show/hide drilldown sections based on attention state (stable layout)
> - Never let quiz become training, gamification, or recurring assessment
> - Never make belief-break quiz skippable — one question, mandatory, 5 seconds
> - Never admit human messages to bell without the material-change test (§15)
> - Never let Help become an interruptive attention surface

---

## §18 · Implementation Architecture

```
OS / backend state change
  → event trigger check
  → source classification (§3)
  → lifetime classification (§4)
  → is_first_occurrence check (belief break only — backend)
  → priority resolution (§13)
  → surface decision: feed / bell / banner / owning surface (§6)
  → intensity decision: none / push / heads-up / strong (§7)
  → render
```

| Backend owns — Truth + policy | App owns — Render + navigate | Delivery (FCM) — Transport only |
|-------------------------------|------------------------------|----------------------------------|
| Event trigger | Rendering | Transport only |
| `is_first_occurrence` flag | Foreground behavior | No policy decisions |
| Lifetime class | Navigation | No content decisions |
| Priority | In-app placement | |
| Payload (display strings, not enums) | Bell read/unread state (synced to backend) | |
| Deep-link | | |
| Quiz questions + correct answers | | |
| Quiz completion tracking | | |

---

## §19 · Final Lock

> **Doctrine: One attention system. One source of truth. One set of rules** for when to interrupt, when to repeat in context, and when to remain permanently visible.
>
> **Home feed is for doing. Bell is for noticing and routing. Notifications are only delivery bridges. Belief breaks once. Mandatory verification confirms. Behavior is shaped forever.**

---

### Version history

- **v1.0:** Consultant's original framework.
- **v1.1:** Quiz verification. Bell spec. Level 3 gated. Stable layout integration. No-duplication rule. CI bell exclusion. `is_first_occurrence` backend contract. HUMAN_CONVERSATION deferred.
- **v1.2:** Quiz inline-first. Stable layout scoped to drilldowns. Help tertiary not universal. Owning surface tie-break. Human conversation admission rule.
- **v1.3:** Quiz mandatory (no skip, no bell fallback). Belief-break list corrected: 5 rule-based beliefs (not outcome events). Proof moments defined as separate non-quiz layer. Wrong-answer flow simplified.
- **v1.4 (2026-04-30):** Six amendments. Schema: `is_first_occurrence` → `occurrence_number` (int, 1-indexed). Intensity ladder split: Level 2a (silent) + 2b (sound + vibration); Level 3 redefined as 2×2 matrix (sound × dismissibility) — provisioned, none active. New §8 install/service/pickup rules. New §8a notification reference table (14 scenarios). New SLA breach repeat reminder (1 repeat, 15 min before, server-gated).
