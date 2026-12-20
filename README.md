<p>
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/cover.svg">
    <img src="./assets/cover.jpg" alt="Maher Isnard (@misnard) · AI &amp; Software Engineer" width="100%">
  </picture>
</p>

I’m **Maher Isnard**. At **Pictarine**, I build the APIs that coordinate coding agents and work on a Mac app my teammates use to try out iOS and Android prototypes.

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

I wrote [**session-audit**](https://github.com/misnard/session-audit) to see which instructions I keep repeating in Claude Code and where I still have to step in.

<p>
  <a href="https://github.com/misnard/misnard/blob/main/measurements.md#simulator-cleanup">
  <picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/stackbrd-dark.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stackbrd-dark.png">
  <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/stackbrd-light.svg">
  <img src="./assets/stackbrd-light.png" alt="Stackbrd checks whether a saved trail appears in the list." width="100%">
  </picture>
  </a>
</p>

I built **Stackbrd** to replay mobile tests. I caught it rebooting four simulators just to delete them. Skipping that step [cut cleanup from 70 seconds to 11](https://github.com/misnard/misnard/blob/main/measurements.md#simulator-cleanup).

<p>
  <a href="https://github.com/misnard/misnard/blob/main/measurements.md#sorting-notes">
  <picture>
  <source media="(prefers-color-scheme: dark) and (prefers-reduced-motion: no-preference)" srcset="./assets/notebook-dark.svg">
  <source media="(prefers-color-scheme: dark)" srcset="./assets/notebook-dark.png">
  <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/notebook-light.svg">
  <img src="./assets/notebook-light.png" alt="An Android notebook splits a sentence into two tasks. Only the call is due tomorrow." width="100%">
  </picture>
  </a>
</p>

I fine-tuned **Qwen3-0.6B** for an offline Android notebook. The app sorted [74 of 80 synthetic French notes](https://github.com/misnard/misnard/blob/main/measurements.md#sorting-notes) correctly. It still filed “Garage closed on Wednesday afternoons” as a task.
