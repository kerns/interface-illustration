# Interface Illustration

A Codex skill for making small, animated versions of your interface for onboarding and contextual help.

Imagine a guide that shows how to save a note. The reader sees the same bookmark icon and button label they use in the app. On desktop, an arrow moves into the button, the button responds to hover, and a click fills the bookmark. On touch, a disc appears at contact and lifts away. The reader’s own notes stay untouched.

The trick is deciding what to share. Reuse the parts people recognize, like icons, labels, formatting and motion. Draw just enough of the surrounding screen to orient them. Give the demonstration its own state so it can play, pause and reset independently.

## Try the example

Open [Field notes](references/field-notes.html) locally in a browser after downloading or cloning this repository. No build or dependencies are required. Choose **Mouse** or **Touch**, then **How to save**. Try saving the note yourself before replaying the guide.

To see how the two views stay in sync, change the `labels` array or the bookmark in `saveFace`. Reload and compare the real button with the illustration.

## Install

To install for your user account on macOS or Linux, clone the repository into your personal Codex skills directory.

```sh
git clone https://github.com/kerns/interface-illustration.git "${CODEX_HOME:-$HOME/.codex}/skills/interface-illustration"
```

Start a new Codex session in your project and try this prompt.

> Use $interface-illustration to show how to reorder a list. Reuse our actual drag handle. Show the difference between mouse and touch, keep my list unchanged, and make the lesson work with reduced motion.

## How it works

The [skill](SKILL.md) guides the agent through the real interaction, what to simplify, and how to verify the result. It includes notes on [sharing components](references/composition.md), [input and timing](references/input.md), and [testing the demonstration](references/checks.md).

The guidance works across frameworks. The example uses plain HTML, CSS and JavaScript.
