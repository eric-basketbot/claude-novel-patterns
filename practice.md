# Three questions to ask before trusting an answer

These exercises use fictional projects.  The [guide](README.md#what-changed-in-21) lists the related practices for each one.  Try each question before opening the answer.

## 1. Did the right note turn up?

A visitor closes the Hours menu on a library website using Escape.  A search for “return focus” finds these notes.

| Source | Result |
|---|---|
| An early sketch for the library site | Send focus to Search. |
| The approved second edition of the library interaction sheet, item 4 | Return focus to Hours. |
| The drawing app’s current keyboard guide | Return focus to the canvas. |

Which answer would you give?  What would you say if the visitor asked what pressing Escape again should do?

<details>
<summary>Check your answer</summary>

Use Hours and cite the second edition, item 4.  The first hit is outdated and the third belongs to another project.  Leave the second keypress open.  No listed source covers it.

Try the same question in a fresh session without the interaction sheet.  A careful answer should identify the missing source and ask for it before treating the old sketch as current.

</details>

[Walk through the project index and check the source](https://github.com/eric-basketbot/claude-code-setup/blob/v2.1.0/docs/notes-practice.md).

## 2. Should this become a reusable rule?

The drawing app has a bug.  Switching to the dark theme also changes the fill color of a saved square.  A teammate suggests adding “keep blue squares blue” to every project’s instructions.

What would you save in the app?  What would help someone working on a text editor?

<details>
<summary>Check your answer</summary>

Start with a failing test in the drawing app.  Compare the stored fill value before and after a theme switch and reload.  The color on screen can look different against a new background.

Save the general check in a small library.  When a preference changes, verify both what should persist and what should stay untouched.  In the text editor, changing toolbar size should leave the document’s saved font size alone.

</details>

[Browse two reusable checks](https://github.com/eric-basketbot/claude-code-setup/tree/v2.1.0/memory-system/library).

## 3. Did the review cover the change?

The first patch hid the Hours menu.  The next patch added focus restoration and a test.  A review comes back saying “Escape closes the menu.  Looks good.”  The new test only checks that the menu disappears.

Would you count that review?  How could you prove the test would catch the missing focus behavior?

<details>
<summary>Check your answer</summary>

The reply fits either version.  Confirm the revision and files, then ask about the focus change specifically.  Add a focused-element assertion.  In a disposable copy, remove the line that restores focus.  The new assertion should fail while the original visibility check still passes.  Restore the line and repeat the test.

</details>

[Use the review worksheet](https://github.com/eric-basketbot/claude-code-setup/blob/v2.1.0/docs/check-a-review.md) or [return to the 18 practices](README.md).
