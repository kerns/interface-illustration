# Acceptance checks

Choose checks that could disprove the lesson. Use a controllable clock or pause the actual transitions to inspect intermediate frames. Waiting for the final screenshot alone can hide a missed tap or backward drag.

- **Recognition.** Show the guide and real control at their intended sizes. Can a reader locate the target using the same icon, label and nearby landmark? Check the narrowest supported layout, a wider layout, both applicable themes and a long translation.
- **Proportions.** At actual size, compare the resting, hovered, pressed and selected drawings. Check that the tint surrounds the whole target, badges stay distinct and no edge crowds the text. If scale is part of the lesson, such as a slider value or a distance on a map, preserve that relationship.
- **Contact.** At the press frame, compare the rendered arrow tip or disc center with the target hit rectangle. Check after resizing, scrolling, zooming and changing language. Confirm that the cue does not obscure the resulting value.
- **Causality.** Sample before contact, at contact, after release and on departure. Assert exactly when preview, committed state and dependent indicators change. Test both directions. For a drag, compare the direction and distance at an intermediate frame.
- **Modality.** Try a narrow mouse window and a wide touch viewport. Check for phantom hover after a tap, a disc drifting between taps, mixed input cues and stale captions. Check any depicted device separately.
- **Isolation.** Snapshot host selection, scroll and pending edits. Run, interrupt and replay the guide. Compare host state afterward. Inspect requests and callbacks for unintended writes or duplicate loads. Account for intentional effects such as opening a dialog or loading a shared module.
- **Interruption.** Skip while pressed, close while moving, reopen, resize during a gesture and switch reduced motion on. Wait past the old deadline. Look for an extra advance, a stuck pressed state, recurring timers or motion in child components.
- **Access.** Navigate real controls by keyboard. Confirm focus never enters simulated controls and is restored on close. Read the caption without the picture. Verify reduced motion explains the same action and result without needing playback.
- **Drift.** In an isolated fixture, change one shared icon, label or formatting rule at its source. Verify the real and illustrated surfaces both change and the cue still lands. For a separately drawn third-party screen, compare with the current supplied reference instead.

For a public package, use original or cleared examples. Exclude customer content, private paths, credentials, recordings and host-specific dependencies. State what was tested and where manual review remains.
