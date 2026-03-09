# Mobile Wireframe Framework - Stitch System Context

> Most AI-generated wireframes are aesthetically plausible and behaviorally empty.
> This framework fixes that.

Inject this into [Google Stitch](https://stitch.withgoogle.com/) and stop getting layouts that look like wireframes but think like nothing.

---

**Author:** [Marcos Rezende](https://marcosrezende.com) - Senior Product Designer
**License:** MIT - free to use and fork. Attribution required.

---

## The Problem This Solves

When designers use Stitch (or any generative UI tool) without a constraint system, the output defaults to visual convention. Buttons where buttons usually go. Cards because cards look like UX. Navigation because navigation is expected.

None of that is design. That is pattern retrieval.

Real wireframing starts with a single question: **what is the user mentally asking when they arrive at this screen?** Every zone, every hierarchy decision, every word in the interface - answers that question or gets cut.

This framework gives Stitch the behavioral constraint layer it doesn't have by default. You bring the screen intent. The framework brings the rules. Stitch does the rendering.

---

## How to Use

Three entry points:

| You have | Do this |
|---|---|
| A hand-drawn sketch or photo | → [Section 4 - Sketch Translation](#4-sketch-to-prompt-translation-guide), then inject [System Context Block](#2-stitch-system-context-block) |
| A written screen description | → Paste [System Context Block](#2-stitch-system-context-block) first, append using a [Screen Template](#3-screen-prompt-templates) |
| Just a screen intent or state | → Pick a [Screen Template](#3-screen-prompt-templates), fill it, prefix with [System Context Block](#2-stitch-system-context-block) |

**The rule that doesn't bend:** System Context Block always goes first. It is the constraint layer. Your description is the intent layer. Never mix them.

---

## Table of Contents

1. [Framework Fundamentals](#1-framework-fundamentals)
2. [Stitch System Context Block](#2-stitch-system-context-block)
3. [Screen Prompt Templates](#3-screen-prompt-templates)
4. [Sketch-to-Prompt Translation Guide](#4-sketch-to-prompt-translation-guide)
5. [Component Specifications](#5-component-specifications)
6. [Pre-Handoff Validation Checklist](#6-pre-handoff-validation-checklist)
7. [Quick Reference Card](#7-quick-reference-card)
8. [Contributing](#contributing)

---

## 1. Framework Fundamentals

### Device Target

Default: iPhone Pro current generation. Adjust for your target device.

| Parameter | Value |
|---|---|
| Frame | 390 × 844 px |
| Safe area - top | 59 px |
| Safe area - bottom (home indicator) | 34 px |
| Base grid | 4 pt |
| Horizontal margin | 16 px |
| Minimum touch target | 44 × 44 px |

### Typography Scale

One piece of information per screen earns `primary-info` treatment. One. If you think two things deserve that weight, you have a product problem, not a layout problem.

| Role | Size / Weight | Use case |
|---|---|---|
| `title` | 20 / Semibold | Screen titles, section headers |
| `section` | 17 / Semibold | Subtitles, groupings |
| `primary-info` | 34 / Bold | The single dominant datum per screen |
| `secondary` | 15 / Regular | Body text, descriptions, instructions |
| `meta` | 13 / Regular | Timestamps, labels, status |

### Screen Zone Vocabulary

Six zones. Every mobile screen is a composition of some of these - never all of them at once. If you're using all six, you're answering more than one question per screen.

| Zone | ID | Position | Purpose |
|---|---|---|---|
| Top Bar | `TOP_BAR` | Fixed top | Navigation + at most 1 contextual action |
| Content Area | `CONTENT` | Center, 50–70% of screen | Primary surface: map, feed, list, form, chart |
| Primary Action Surface | `ACTION_CARD` | Fixed bottom | Dominant instruction + main CTA |
| Next Step Bar | `NEXT_STEP` | Fixed bottom, sequential flows | What comes after this - shown before they ask |
| Floating Controls | `FLOAT` | Right edge, vertical stack | Utility actions that don't deserve permanent real estate |
| Bottom Sheet | `SHEET` | 30–50% overlay from bottom | Detail, confirmation, or completion context |

### Mental State Mapping

This is the engine of the framework. Every screen maps to one state. The state determines which zones activate and what hierarchy they carry.

| State | User's question | Wireframe priority |
|---|---|---|
| **Orient** | "Where am I? What is this? Where do I start?" | Visual context + 1 clear action |
| **Act** | "What do I do right now?" | Minimum instruction + preview of what's next |
| **Wait** | "Is it working? How long?" | Progress feedback + current status |
| **Result** | "Did it work? What's next?" | Confirmation + clear forward options |
| **Error** | "What went wrong? How do I get out?" | Diagnosis + recovery - nothing else |
| **Explore** | "What else is here?" | Browse surface + accessible filter/search |

Identify the state before touching layout. This is not optional.

---

## 2. Stitch System Context Block

Copy everything inside the code block below. Paste it at the start of your Stitch prompt. Add your screen description after the final `---`. Do not modify the constraint rules.

```
SYSTEM CONTEXT - Mobile Wireframe Framework
v1.0 - Marcos Rezende (marcosrezende.com)

You are generating a high-fidelity black-and-white mobile wireframe.
Apply these constraints exactly. Do not improvise structure for aesthetic reasons.
Every decision here is behavioral, not visual.

DEVICE SPECS
- Frame: 390 × 844 px
- Safe area top: 59 px | Safe area bottom: 34 px
- Base grid: 4 pt | Horizontal margin: 16 px
- Minimum touch target: 44 × 44 px on all interactive elements

TYPOGRAPHY SCALE
- title:        20px Semibold  - screen/section headers
- section:      17px Semibold  - subheadings, groupings
- primary-info: 34px Bold      - exactly ONE element per screen
- secondary:    15px Regular   - body, descriptions, instructions
- meta:         13px Regular   - timestamps, labels, status text

ZONE RULES

TOP_BAR (44–56 px, inside safe area)
→ Maximum 3 elements: 1 back action left + 1 title + 1 contextual action right
→ More than 3 elements = collapse to menu. No exceptions.

CONTENT (50–70% of screen height)
→ Map, image, feed, list, form, chart, video, or empty state
→ No small text overlaid directly on visual content
→ Scrollable content requires visible scroll affordance
→ Contrast must hold in outdoor/ambient light

ACTION_CARD (96–140 px, fixed above home indicator)
→ Border radius: 16 px top corners only
→ Structure: primary-info datum + support text + 1 primary CTA
→ Optional addition: 1 secondary action as text link only
→ Primary datum: ≤ 5 words, Bold or CAPS
→ One CTA. Never two.

NEXT_STEP (80–96 px, fixed bottom - sequential flows only)
→ Step label + description of next action + optional complement info
→ Activate only when user must anticipate what follows this screen

FLOAT (right edge, vertical stack)
→ 44 × 44 px buttons, 12 px gap
→ 4 buttons maximum
→ Use for: mute, recenter, quick settings, report, zoom

SHEET (30–50% height overlay)
→ Border radius: 16 px top corners
→ Drag indicator: 36 × 4 px pill, centered at top
→ Must not cover full screen - context behind it must remain visible
→ Content: title + context info + 2–3 buttons max + optional thumbnail

BEHAVIORAL RULES - non-negotiable
1. One mental question per screen. Identify it before composing.
2. One primary CTA per screen. No competing actions at equal visual weight.
3. One primary-info element per screen. One.
4. No modals or popups during active action flows.
5. Error and loading states are always inline - never overlay.
6. All instructions: verb first, ≤ 4 words.
7. WCAG AA contrast on every interactive element.

MENTAL STATES
Orient  → "Where am I?"       → Visual context + 1 action
Act     → "What do I do?"     → Instruction + next step preview
Wait    → "Is it working?"    → Progress + current status
Result  → "Did it work?"      → Confirmation + next options
Error   → "What went wrong?"  → Diagnosis + recovery only
Explore → "What's here?"      → Browse + filter/search

INLINE STATE HANDLING (no popups - ever)
- Error:       TOP_BAR shifts to warning/error tint + inline text update
- Loading:     skeleton / shimmer / inline spinner within existing zones
- Success:     brief visual feedback (checkmark, color shift) + smooth transition
- Celebration: subtle - never full-screen

ACCESSIBILITY
- WCAG AA on all interactive elements
- 44 × 44 px touch targets everywhere
- Text floor: 13 px meta / 15 px body
- Haptic feedback implied on state transitions and critical actions

OUTPUT
- All zones relevant to this screen state, composed correctly
- Placeholder text reflects real content hierarchy - no Lorem ipsum
- State annotations included (loading, error, empty, success)
- Dimension callouts on spacing-critical zones

---

[YOUR SCREEN DESCRIPTION BELOW THIS LINE]
```

---

## 3. Screen Prompt Templates

System Context Block first. Then the template. Fill in the `[BRACKETS]`.

---

### Template A - Orient

```
SCREEN STATE: Orient
MENTAL QUESTION: "[What is this screen? What does the user need to understand first?]"

CONTENT AREA: [Primary visual - map, hero image, dashboard summary, etc.]

TOP BAR:
- Title: "[Screen name]"
- Left action: [Back chevron / None / Logo]
- Right action: [Filter / Settings / None]

ACTION CARD:
- Primary info: "[Main datum - destination, item count, total, etc.]"
- Support text: "[One contextual line - max 12 words]"
- CTA: "[Imperative verb + object - e.g. 'Start Session', 'View Details']"
- Secondary action: "[Text link / None]"

FLOATING CONTROLS: [Utility buttons if needed / None]

EMPTY STATE: "[Message + CTA if no data exists]"
```

---

### Template B - Act

```
SCREEN STATE: Act
MENTAL QUESTION: "[What specific action is the user performing?]"

CONTENT AREA: [Form fields, map route, step indicator, scan surface, etc.]

TOP BAR:
- Title: "[Current step or action label]"
- Progress: [Step X of Y / None]
- Right action: [Cancel / Help / None]

ACTION CARD:
- Primary info: "[The one thing to do or know - ≤ 5 words]"
- Support text: "[Brief context or constraint]"
- CTA: "[Primary action]"
- Secondary action: "[Back / Skip / None]"

NEXT STEP BAR:
- Label: "Next"
- Next action: "[What follows this step]"
- Complement: "[Time, distance, name, or relevant hint]"

INLINE STATES:
- Loading: [How it appears within existing zones]
- Validation error: [Inline field error or TOP_BAR tint shift]
```

---

### Template C - Wait

```
SCREEN STATE: Wait
MENTAL QUESTION: "[What is processing? What reassures the user it hasn't broken?]"

CONTENT AREA: [Animated map, progress visualization, skeleton screen, etc.]

TOP BAR:
- Title: "[Status - e.g. 'Processing', 'On the way', 'Connecting']"
- Subtitle: "[Secondary status - optional]"
- Right action: [Cancel / None]

ACTION CARD:
- Primary info: "[Time remaining / Percentage / Status word]"
- Support text: "[What is happening - 1 line]"
- CTA: "[Cancel if allowed / None]"

PROGRESS TREATMENT: [Spinner / progress bar / skeleton / shimmer - where and how]
```

---

### Template D - Result

```
SCREEN STATE: Result
MENTAL QUESTION: "[Did it work? What does the user do now?]"

CONTENT AREA: [Receipt, map, summary card, confirmation visual, etc.]

TOP BAR:
- Title: "[Completion - e.g. 'Order Placed', 'Payment Sent', 'Done']"
- Left action: [Close / Home / None]

ACTION CARD:
- Primary info: "[Key confirmation datum - number, amount, time]"
- Support text: "[What happens next, plain language]"
- CTA: "[Primary next action]"
- Secondary action: "[View Receipt / Done / None]"

CELEBRATION: [Checkmark animation / color shift / None - never full-screen]

BOTTOM SHEET (if supplementary detail needed):
- Content: "[What the user might want but doesn't need right now]"
```

---

### Template E - Error

```
SCREEN STATE: Error
MENTAL QUESTION: "[What failed? What is the fastest path to recovery?]"

ERROR TYPE: [Connection lost / Validation / Action unavailable / Payment declined / etc.]

TOP BAR:
- Background: WARNING or ERROR tint (amber / red - no modal, no popup)
- Title: "[Error label - e.g. 'Payment Failed', 'No Connection', 'Session Expired']"
- Subtitle: "[One-line diagnosis - optional]"

CONTENT AREA: [What remains visible - partial state, grayed form, interrupted map]

ACTION CARD:
- Primary info: "[The problem in ≤ 5 words]"
- Support text: "[What the user can do - 1 instruction]"
- CTA: "[Recovery - 'Try Again', 'Use Different Card', 'Go Back']"
- Secondary action: "[Contact Support / Dismiss / None]"
```

---

### Template F - Explore

```
SCREEN STATE: Explore
MENTAL QUESTION: "[What is available? How does the user find what they want?]"

CONTENT AREA: [Feed / grid / list / map with markers - describe the browse surface]

TOP BAR:
- Title or Search: "[Screen name or live search field]"
- Filter/Sort: [Right-aligned icon or label]

LIST/GRID ITEM:
- Primary label: "[Item name]"
- Secondary: "[Subtitle, category, or descriptor]"
- Meta: "[Price, distance, time, or rating]"
- Thumbnail: [Image slot / Icon / None]

EMPTY / ZERO RESULTS:
- Message: "[Why nothing is here + what to do]"
- CTA: "[Adjust filters / Explore nearby / None]"

FLOATING CONTROLS: [Map toggle / View switch / None]
```

---

## 4. Sketch-to-Prompt Translation Guide

You have a sketch. It has intent but no structure. This section converts intent into Stitch-injectable language.

### Step 1 - Name the Mental State

```
First time arriving at this screen?            → Orient
In the middle of completing something?         → Act
Waiting for the system to respond?             → Wait
Something just finished successfully?          → Result
Something just failed?                         → Error
Browsing without a specific goal?              → Explore
```

If your screen tries to be two of these at once - split the screen.

### Step 2 - Map Sketch Regions to Zones

| What you drew | Zone it is |
|---|---|
| Bar at top, title, back arrow | `TOP_BAR` |
| Big central area - map, image, list | `CONTENT` |
| Floating rounded card at the bottom | `ACTION_CARD` |
| Thin bar below the action card | `NEXT_STEP` |
| Stack of small icon buttons on the side | `FLOAT` |
| Panel coming up from the bottom | `SHEET` |

### Step 3 - Write Intent, Not Appearance

| Don't write this | Write this instead |
|---|---|
| "Big blue button at the bottom" | "Primary CTA - 'Confirm Pickup' - full-width in ACTION_CARD" |
| "Text floating over the map" | "CONTENT: map. ACTION_CARD: destination name as primary-info" |
| "Little icons on the right" | "FLOAT: recenter, mute, report problem" |
| "Popup with the error" | "TOP_BAR: warning tint. ACTION_CARD primary-info: 'Payment failed'. CTA: 'Try Again'" |
| "Loading spinner in the middle" | "CONTENT: skeleton screen. ACTION_CARD: estimated time as primary-info" |

### Step 4 - Assemble the Prompt

```
[SYSTEM CONTEXT BLOCK - Section 2]

---

MENTAL STATE: [Orient / Act / Wait / Result / Error / Explore]
SCREEN NAME: [What you call this screen]
USER QUESTION: "[The exact question this screen answers]"

[FILLED TEMPLATE - Section 3]

SKETCH NOTES: [Anything in your sketch not covered above - unusual patterns, edge cases, non-standard interactions]
```

---

## 5. Component Specifications

For design system generation in Stitch, use these as component definitions.

| Component | Zone | Variants |
|---|---|---|
| `TopBar` | `TOP_BAR` | default, with-subtitle, warning, error, success |
| `ActionCard` | `ACTION_CARD` | compact (datum only), standard (datum + support + CTA), expanded (+ secondary) |
| `NextStepBar` | `NEXT_STEP` | with-icon, without-icon, with-complement |
| `FloatingControls` | `FLOAT` | 2-button, 3-button, 4-button |
| `BottomSheet` | `SHEET` | small (confirm), medium (detail), large (explore) |
| `StateHeader` | `TOP_BAR` + inline | default, warning, error, success |
| `EmptyState` | `CONTENT` | with-illustration + CTA, without-illustration + CTA, text-only |

### Component Generation Prompt

```
Generate [COMPONENT NAME] with these variants: [LIST].

Constraints:
- Touch targets: 44 × 44 px minimum
- Typography: title/section/primary-info/secondary/meta scale only
- Safe area aware where applicable
- WCAG AA contrast on all interactive elements
- No decorative elements - structure and behavior only

Per-variant requirements:
[Differences between variants]
```

---

## 6. Pre-Handoff Validation Checklist

```
STRUCTURE
[ ] Each screen answers exactly one identified mental question
[ ] 1 primary CTA per screen - no equal-weight competing actions
[ ] 1 primary-info element per screen - not two, not zero
[ ] Safe areas: top 59 px / bottom 34 px

BEHAVIOR
[ ] No modal or popup interrupts active action flows
[ ] Error and loading handled inline - no overlays anywhere
[ ] Sequential flows have NEXT_STEP or equivalent forward signal
[ ] Instructions: verb first + ≤ 4 words + Bold or CAPS

ACCESSIBILITY
[ ] WCAG AA contrast on all interactive elements
[ ] Touch targets ≥ 44 × 44 px
[ ] Text floor: 13 px (meta), 15 px (body)
[ ] No state communicated by color alone

STATES
[ ] Loading
[ ] Empty
[ ] Error + recovery
[ ] Success/completion
[ ] Edge cases: offline, no permission, no data

HANDOFF
[ ] Placeholder text reflects real content hierarchy - no Lorem ipsum
[ ] Spacing-critical zones annotated with dimensions
[ ] All zones labeled by ID
[ ] Component variants match Section 5 specs
```

---

## 7. Quick Reference Card

```
ZONES              MENTAL STATES         TYPOGRAPHY
─────────────      ─────────────         ──────────────────────────
TOP_BAR            Orient                title        20 / Semibold
CONTENT            Act                   section      17 / Semibold
ACTION_CARD        Wait                  primary-info 34 / Bold - 1×
NEXT_STEP          Result                secondary    15 / Regular
FLOAT              Error                 meta         13 / Regular
SHEET              Explore

DEVICE             RULES
──────────         ──────────────────────────────────────────────
390 × 844 px       1 mental question per screen
16 px margin       1 CTA per screen
44 px touch min    1 primary-info element per screen
4 pt grid          Verb first, ≤ 4 words
59/34 safe area    No popups in active flows
                   Inline states only
                   WCAG AA everywhere
```

---

## Contributing

This framework is behavioral, not cosmetic. Contributions that add patterns must justify them structurally.

Open an issue with:

1. The mental question the new pattern answers
2. Which zones it activates and why
3. A real product scenario where existing templates fail
4. Why splitting it into two screens is not the right solution

No issue template = pattern addition rejected.
No behavioral justification = component rejected.
"It looks better this way" is not a contribution.

---

## License

[MIT](LICENSE) - free to use, fork, and adapt.
If this framework saves you time or ships into a product you're proud of, credit the source.

---

*[Marcos Rezende](https://marcosrezende.com) - Senior Product Designer*
*Framework built for Google Stitch. Behavioral constraint layer for AI-generated wireframes.*
