# Input and timing

## Choose what the viewer sees

First decide whose device is on stage. For help about the current control, use the product's input rules and actual rendered affordances. For a walkthrough of another device, follow the depicted device. A desktop browser playing a phone setup lesson shows touch, even when the viewer uses a mouse to advance slides.

On the web, a reasonable starting point for an adaptive scene is a fine primary pointer with hover support. Check the app's own breakpoints and behavior. On hybrids, a recent genuine pointer type on the host control or an explicit input choice can resolve ambiguity. A touchscreen laptop may have a mouse. A narrow window may still have a trackpad. Do not equate any available hover device with the active one. If the device is unknown, teach a supported common action without inventing a hover step. Change modes at a clean scene boundary or restart the gesture. Keep keyboard navigation available in every mode.

| Gesture | Preparation | Contact and consequence |
| --- | --- | --- |
| Point or click | Move an outlined arrow from nearby. Pause at the target. Show the real preview only when the tip enters it. | Show the actual down state or a restrained pulse at the tip. Commit at the same point as the real control. Move clear to reveal what persists. |
| Tap | No cursor or hover. Allow enough time to locate the control. | A filled, partly transparent disc appears at the point of contact, tightens, releases and fades. A contrasting edge helps on mixed backgrounds. Keep the target legible. |
| Long press | Establish what can be held. | Keep one disc down for the product's hold interval. Show the result only after the threshold. Teach release or dismissal if it matters. |
| Drag or swipe | Start on the actual draggable region. Show a handle hover only where supported. | Maintain continuous contact through travel. Couple cue and object to one progress value. Release before inertia or snapping. A finger moving left carries content left while the viewport advances right. A scrollbar thumb follows a different rule. |
| Keyboard | Use the real focus indicator and focus order. | Show the supported key and its effect. Keep focus distinct from selection. Do not add a cursor click to explain a keystroke. |

For a hover-only desktop feature, inspect the real touch equivalent. It may be a tap, hold, menu or an entirely different route. Change the caption as well as the gesture. Omit an unavailable action.

## Aim at the control

Attach a tap marker inside a positioned target when possible. For an arrow moving between controls, put an overlay in the scene and measure both rectangles in the same coordinate system. With an unscaled, borderless overlay, subtract its viewport origin from the target's viewport center. Offset the arrow artwork by its actual tip in rendered pixels. Scale a press about that tip. The disc uses its center. Use an inverse transform or local anchors for scaled or rotated scenes.

Measure after layout and fonts settle. Update on relevant size, scroll, content or orientation changes. Resize observers alone miss movement without size changes. If the target moves during a drag, derive cue and content from one coordinate system to avoid double movement. For a cropped target, reveal it first. Keep overlays transparent to real pointer events.

## Choreograph one clock

Model meaningful states such as ready, aiming, down, released and settled. Derive visual state from the active phase. Capture the starting data once per pass. Use a single cancellable timeline or the host's motion system. Wait for required content before starting. Cancel on interruption and discard delayed work from the previous pass. When returning from a hidden page, hold a meaningful still with Replay or resume from a clean beat. Avoid racing through missed gestures or restarting a lesson the viewer paused. Keep outgoing scenes at their last frame until a crossfade ends.

For a first timing study, allow roughly half a second to orient, a third of a second for pointer travel, a brief dwell, a short press, then a second or two to read. Tune at actual size. Product-specific delays, such as a hold threshold, take precedence. Hide the cue during reset. An instruction to drag twice should be distinguishable from a single drag replayed twice.

## When several gestures form a story

A carousel can act as the state controller. Prefer the host’s existing primitive. With Embla, derive the lesson and active dot from the selected snap. Use the same selection path for swipes, dots, arrow keys and timed changes. Give each lesson a complete starting state so readers can enter it directly. Keep gesture coordinates relative to the moving slide, or wait until it settles.

The Field notes example gives each gesture seven seconds including a quiet hold on its result. Tune dwell time to the lesson. A manual selection stops automatic advancement and choosing the current dot repeats that gesture. Offer keyboard access and meaningful names even if only dots are visible. With reduced motion, let the reader step through still results. Keep carousel gestures separate from any simulated drag inside the drawing.
