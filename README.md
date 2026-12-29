# Interface Illustration

An [Agent Skill](https://agentskills.io/) for creating small, animated versions of your interface for onboarding and contextual help.

Show one action and what happens next. On desktop, a cursor approaches a button, the button responds to hover, and the cursor clicks. On a touchscreen, a small disc appears at contact and lifts away.

Reuse the icons, labels, and motion people recognize. Simplify the surroundings so the action is easy to follow. Give the illustration its own state so it can play without changing anything in the app.

## Install

Download or clone this repository into the skills directory used by your agent. Keep `SKILL.md` at the root of the `interface-illustration` folder.

```sh
git clone https://github.com/kerns/interface-illustration.git
```

## Try it in your project

> Use the interface-illustration skill to show how to reorder a list. Reuse our actual drag handle. Show the difference between mouse and touch, keep my list unchanged, and make the lesson work with reduced motion.

The [skill](SKILL.md) includes guidance on [sharing components](references/composition.md), [input and timing](references/input.md), and [testing the demonstration](references/checks.md).

## Optional example

Open [Field notes](references/field-notes.html) locally in a browser. Choose **How to use** to see how to read a note, save it and find it again. The guide follows your input and runs without a build or dependencies. Change the bookmark in `saveFace` and reload to see how one change updates both the real button and its illustration.
