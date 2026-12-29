# Interface Illustration

An [Agent Skill](https://agentskills.io/) for creating small, animated versions of your interface for onboarding and contextual help.

Show one action and what happens next. On desktop, a cursor approaches a button, the button responds to hover, and the cursor clicks. On a touchscreen, a small disc appears at contact and lifts away.

Reuse the icons, labels, and motion people recognize. Simplify the surroundings so the action is easy to follow. Give the illustration its own state so it can play without changing anything in the app.

**Your product sets the visual style.** The skill works across frameworks and requires no runtime dependencies. The example below is one interpretation.

## Install

[Download the skill](https://github.com/kerns/interface-illustration/releases/latest/download/interface-illustration.zip) and extract the `interface-illustration` folder into your agent’s skills directory. Keep `SKILL.md` at the root of that folder.

## Try it in your project

> Use the interface-illustration skill to show how to reorder a list. Reuse our actual drag handle. Show the difference between mouse and touch, keep my list unchanged, and make the lesson work with reduced motion.

The [skill](SKILL.md) includes guidance on [sharing components](references/composition.md), [input and timing](references/input.md), and [testing the demonstration](references/checks.md).

## Optional example · Field notes

[Download the standalone demo](https://github.com/kerns/interface-illustration/releases/latest/download/field-notes.html) and open it in a browser. Choose **How to use** to see a note unfold, get bookmarked and appear under Saved. Try saving a different note first. Playing the guide leaves your choice alone.

Field notes uses a white dialog, three dots and [Embla Carousel](https://www.embla-carousel.com/). Those choices belong to this example. The skill download contains no demo code or carousel library.

To explore the [example source](examples/field-notes.html), keep its adjacent `vendor` folder in place. Change the bookmark in `saveFace` and reload to see one edit update both the real button and the illustration. The [bundled library](examples/vendor/embla-carousel.umd.js) includes its MIT notice.
