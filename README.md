<p>
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="./assets/cover.svg">
    <img src="./assets/cover.jpg" alt="Maher Isnard (@misnard) · AI &amp; Software Engineer" width="100%">
  </picture>
</p>

I’m **Maher Isnard**. At **Pictarine**, I work on a Mac app my teammates use to try out iOS and Android prototypes. I also build the APIs that coordinate coding agents and the infrastructure that tests their changes.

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

I wrote [**session-audit**](https://github.com/misnard/session-audit) to find out which instructions I keep repeating in Claude Code. It reads a sample of my sessions and shows me where I had to step in.

### Side projects

**Stackbrd** runs mobile tests and records each step. While testing four iOS simulators on one Mac, I noticed I was rebooting devices I was about to delete. Restoring their settings on disk [cut cleanup from 70 seconds to 11](https://github.com/misnard/misnard/blob/main/measurements.md#simulator-cleanup).

I fine-tuned Qwen3-0.6B for my **offline Android notebook**. The app sorted [74 of 80 synthetic French notes](https://github.com/misnard/misnard/blob/main/measurements.md#sorting-notes) correctly. It still filed “Garage closed on Wednesday afternoons” as a task.
