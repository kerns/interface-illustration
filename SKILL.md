---
name: interface-illustration
description: Design, implement, or review simplified animated demonstrations of software interactions for contextual help, onboarding, feature tours, and product explanations. Use when a miniature interface should teach a gesture or state change, adapt to mouse and touch, or stay in sync with real components. Skip ordinary production UI animation and screenshots unless they are part of an instructional demo.
---

# Interface Illustration

Make a small, recognizable version of the product that teaches one action and shows its consequence. A reader should be able to close the guide and find the same control immediately.

## Follow the host product

This skill teaches a method. It prescribes no visual style, layout, framework or library. Start from the host’s typography, colors, shapes, controls and motion. Follow the user’s art direction where given. If the visual direction is open, choose one that fits the audience and task.

Treat every example as one interpretation. Do not copy the Field notes palette, artwork, dialog, dots or timing by default. Its use of Embla is optional. Prefer existing project tools and introduce a dependency only when the requested interaction justifies it. A single gesture may need no navigation at all.

## Find the lesson

- Follow the real interaction from the starting state through input to the visible result. Inspect the host at the size where the lesson will appear. Check for alternate layouts, disabled states and differences in touch behavior. If you have only a reference, identify any assumptions that affect what you teach.
- Write the action and payoff in one short sentence. Decide which visual detail proves it worked. For a pinned item, the proof might be that it stays selected after the pointer moves away.
- Keep the requested fidelity. For a sketch, show the idea in context. For implementation, put it in the requested help or onboarding surface. For review, report drift and missing cues without editing.

## Show, don’t tell

Try the lesson without its caption. Can a viewer see where the gesture starts, what changes and where the result goes? Make the proof visible first. For example, let a saved count rise and then open the collection to reveal the same item. Use words for outcomes the drawing cannot show, unfamiliar controls or distinctions that are easy to miss. Preserve an equivalent text explanation for assistive technology.

Keep the guide’s navigation visually distinct from the controls it depicts. Choose navigation to suit the task. Named steps help someone find a topic. For a short sequence, a small indicator may be enough. Give each control an accessible name. See [Input and timing](references/input.md) for multi-step lessons.

## Draw for recognition

Preserve what a control does, where to find it and how it responds. Its exact proportions can change. At the final display size, give the important gesture enough room to read. A small bookmark can stay full size while the surrounding list shrinks to a few strokes. Enlarge a handle, shorten a row or widen a tab if that makes the action clearer. Keep the order, movement direction and relationship between a control and its result intact.

Inspect the brief states too. Leave room around the entire label and badge when a tab lights up. Keep nearby items still through hover, press and selection. Check that the pointer or finger lands on the redrawn target and that its feedback remains visible.

## Decide what stays real

| Share with the product | Draw for the lesson | Keep private to playback |
| --- | --- | --- |
| Identity-bearing icons and control faces, localized labels, geometry and formatting functions, design tokens, easing | Cropped surroundings, short illustrative rows, irrelevant text as strokes, pointer or contact cue | Selection, focus depiction, sample edits, simulated scroll position, playback clock |

Prefer a small shared rendering primitive with explicit state inputs. If a real component subscribes to global state, writes data or handles focus, reuse its visual part or build a faithful drawing from its tokens. Avoid importing an entire application screen into a guide. Use the same component in both places when improving a shared detail. Verify what actually propagates.

Use safe, already-loaded data when it makes the lesson more useful. Keep it stable for a gesture. Use clearly illustrative fixtures for private, missing or unsuitable data and for public examples. Never trigger a real submit, purchase, message, permission prompt, navigation or analytics event to act out a lesson. Keep real guide controls separate from the simulated surface.

For shared views, external app drawings, or data-dependent scenes, see [Composition and drift](references/composition.md).

## Direct the interaction

1. Establish the target. Leave one nearby landmark for orientation. Preserve legible labels, spacing and recognizable hit areas. Crop peripheral detail before shrinking the whole screen.
2. Show intent using the input the lesson actually teaches. A mouse arrow approaches, settles and shows the product's hover treatment, if any. Its **tip** lands on the target. A touch **disc** appears centered only at contact, compresses, then releases. No traveling finger before a tap and no invented hover on touch.
3. Drive the cue, control state, consequence and caption from the same progression. Anchor effects to the rendered target. Use the product's direction and easing. Slow the approach or extend the reading pause before changing the response itself.
4. Let the result breathe. Move the pointer away if it hides the result. A hover preview ends on departure. A committed selection survives. Reset outside the teaching beat so the reset cannot be mistaken for an undo gesture.

Read [Input and timing](references/input.md) when staging gestures, hybrid devices, responsive changes or a sequence of scenes. Choose layout from available space and input from the interaction being taught. A phone depicted inside a desktop page still receives taps.

## Give the reader control

Use one playback owner. Stop work on close, unmount or a hidden page. Cancel obsolete callbacks when a reader skips, replays or changes mode. Let readers stop automatic advancement by choosing a step. Keep a way to revisit each gesture. Under reduced motion, show the informative still or manually stepped before and after states. Remove autoplay, travel, pulse and incidental animation inside reused components.

Make the illustration inert and omit decorative cues from the accessibility tree. Keep captions, equivalent instructions and real controls accessible, localized and keyboard operable. Avoid repeated announcements on every loop. Give readers the complete instruction even if the animation never runs.

## Prove it works

Render at the intended size. Inspect approach, contact, release and result, including after a resize. Test applicable input modes, long labels, themes, reduced motion and interruption. Confirm the guide leaves the host unchanged. For a reusable implementation, run a small change through a shared source and verify both views respond. See [Acceptance checks](references/checks.md) for concrete tests.

Show the working result in the requested surface. Say which parts stay synchronized automatically, which are drawn separately, and what you could not verify. Keep proposed work, local previews and published releases distinct.
