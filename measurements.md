# Simulator cleanup

I ran the same 24 steps on four iOS simulators in parallel on a 16 GB Mac. All four passed. The tests and videos took 43 seconds on the first run. Cleaning up took another 70.

![Cleanup took 69.67 seconds before the change and 11.03 seconds after. Each bar has one segment per simulator, in the order they were released.](./assets/cleanup.svg)

Stackbrd was restarting each simulator to restore a set of system services before deleting it. For disposable simulators, I could restore the settings on disk and verify them while the simulator was off.

I timed cleanup from the first release request to the last deletion. Each segment represents one simulator. I ran each version once on the same Mac. The full run, including startup and video processing, went from 4 min 19 s to 3 min 14 s. That total also includes a separate improvement to video processing.

# Sorting notes

My Android notebook sorts a line of text into tasks, ideas and notes. One tricky part is deciding when to split a sentence. “Buy cream and eggs” is one task. “Get a library card and call the cafeteria” is two. Both examples are translated from French.

![The original classifier matched 51 of 80 notes. The version with Qwen matched 74. Each square represents the same note in both grids.](./assets/notes.svg)

I tested 80 new synthetic notes on a Mac using the same model weights and native decoder as the app. Each square is one note, in the same order on both sides. A match requires the right number of items and the right categories in order. Faint squares mark misses, including cases the app left for review.

With Qwen, the app got 24 more cases right and one previously correct case wrong. It split “My bus pass expires Thursday, I need to renew it” into two tasks. I expected one.

This score doesn’t cover due dates or phone performance.
