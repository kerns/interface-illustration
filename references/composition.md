# Composition and drift

## Example 1 · Pin a column in a chart

The lesson is “Select a column to keep its reading visible.” Retain a few neighboring labels, the real column shape, the selected edge and the miniature marker. Omit filters, page navigation and decorative detail.

Feed the same column layout, formatting helpers and marker artwork to the product and illustration. Make a separate selection instance for the lesson. Bind the small illustration's layer icon to its own pressed state. When the icon changes, the guide inherits its shape and transition. A separate fake button with a copied SVG will drift.

On desktop, point at one column, click it and move over the next. The preview tint can move. The selected edge and miniature marker stay put. On touch, tap and lift, leaving the edge visible. If the real chart fits without a scroll strip, omit the strip lesson. A shortened drawing can appear to overflow even when the host does not.

## Example 2 · Set up a companion app

A help page illustrates a phone moving from a browser to another app. Reuse the product's mark and translated button label. Draw a compact phone with just enough browser chrome to distinguish the two contexts. Anchor the contact disc in the button. Show the app switch only after contact. Let the outgoing screen remain intact until the incoming one covers it.

Treat external screens as separately maintained illustrations. Verify the action name and route against the supported version or a supplied reference. Keep an explicit note of what can drift. Do not invent a system prompt or reproduce private account details. A static pair of labeled steps can teach the handoff under reduced motion.

## Choose a boundary in code

An illustrative division for a control with side effects follows.

```text
Product     owns input, persistence and real selection
            renders ControlFace(label, icon, pressed, preview)

Guide       owns phases and a separate local selection
            renders ControlFace(label, icon, pressed, preview)
            positions a decorative cue at the rendered face
```

A face can be a view, a drawing function, an SVG component or a small template. Share only the pieces whose meaning is the same. Keep the guide's state out of the product store. Avoid adding demo branches to production event handlers. If extraction is outside scope, use the smallest available shared inputs and explain the remaining duplication.

Keep lesson data stable and meaningful. Select a pair of distinguishable items away from clipped edges unless edges are the lesson. With one item, omit comparison. With no valid items, show the instruction or an explicitly labeled sample. Do not issue a second live request merely to populate an illustration.
