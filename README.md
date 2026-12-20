<p>
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/cover.svg">
    <img src="./assets/cover.jpg" alt="Maher Isnard (@misnard) · AI &amp; Software Engineer" width="100%">
  </picture>
</p>

**I build the infrastructure that helps coding agents ship reliable software.**

I’m **Maher Isnard**, an AI & Software Engineer. My work spans agent orchestration, developer tooling, mobile test automation and on-device AI.

At **Pictarine**, I build the APIs that coordinate coding agents and work on a Mac app that lets my teammates try prototypes on iOS and Android.

<p>
  <a href="https://github.com/misnard/session-audit">
    <picture>
      <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/session-audit-dark.svg">
      <source media="(prefers-color-scheme: dark)" srcset="./assets/session-audit-dark.png">
      <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/session-audit-light.svg">
      <img src="./assets/session-audit-light.png" alt="Open session-audit, a Claude Code plugin. Where do coding agents need a hand?" width="100%">
    </picture>
  </a>
</p>

I built [**session-audit**](https://github.com/misnard/session-audit) to find patterns in my Claude Code sessions. It shows me where I repeat instructions, fix the setup or finish a change by hand.

<details>
<summary>See a sample finding</summary>

Imagine three sessions that end the same way. The agent reports that the build passed. Each time, the developer has to ask it to open the app and check the screen that changed.

The audit groups those follow-ups into one recurring task — **verify the change in the running app**. The report stays local unless the developer chooses to share it.

</details>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/mobile-qa-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/mobile-qa-dark.png">
    <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/mobile-qa-light.svg">
    <img src="./assets/mobile-qa-light.png" alt="Stackbrd checks that a starred trail appears in the saved list on a second screen." width="100%">
  </picture>
</p>

With **Stackbrd**, I run the same user journey on iOS simulators and Android emulators. I can replay the video alongside each check to see where a change broke the flow.

<details>
<summary>Compare a passing run with a regression</summary>

Here’s an example from a fictional hiking app.

| Check | Original | Regression |
| --- | --- | --- |
| Tap the star | Filled | Filled |
| Open the saved list | Opens | Opens |
| Find Lake Trail | Listed | **Missing** |

Stopping at the first screen would have missed the bug. The final check catches it without assuming what caused it.

</details>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/on-device-dark.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/on-device-dark.png">
    <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/on-device-light.svg">
    <img src="./assets/on-device-light.png" alt="En vrac turns a French note into two tasks and assigns tomorrow only to the dentist call." width="100%">
  </picture>
</p>

For **En vrac**, my Android notebook, I fine-tuned Qwen3-0.6B on fictional French notes. The model runs offline on the phone and works with a set of rules to sort tasks, ideas and information.

<details>
<summary>See how one sentence becomes two tasks</summary>

> Acheter du lait puis appeler le dentiste demain

*Buy milk, then call the dentist tomorrow.*

| Task | Due date |
| --- | --- |
| Buy milk | Unspecified |
| Call the dentist | Tomorrow |

The app keeps the original note. Tapping either task highlights the words it came from.

</details>
