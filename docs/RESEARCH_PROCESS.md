# Research process: how ideas live and die here

The process is a loop, and most ideas do not survive it:

1. **Question** — a specific, falsifiable hypothesis (never "make it better")
2. **Pre-registered test design** — evidence required, baseline, sample size, success criteria — written before running
3. **Build** — directing Claude Code to implement the capture/analysis needed
4. **Evidence** — the test runs on held-out or forward data
5. **Adversarial review** — attack the result: decompose *why* it works, re-derive it independently, look for the boring explanation (luck, leakage, one unusual day)
6. **Decision on record** — promote, keep collecting, or reject — each with a written reason

## What the record shows
The private development history (380+ commits) documents this loop repeatedly. Representative decisions, paraphrased from the actual log:

- A promotion **rejected** after decomposition showed its profit was entirely explained by a generic correction, not the claimed insight — followed by an adversarial self-review to test whether the rejection itself was wrong (it survived)
- An apparent edge **rejected** as a double-counting artifact concentrated in a single day
- A suspected code defect **reclassified** as a well-known statistical bias — fixing the real cause instead of "fixing" working code
- A scary performance regression **traced to a measurement error** in the test itself, not the system
- A batch of losses **investigated one by one** and honestly attributed to variance — with the conclusion that every candidate "protection" filter would have removed more wins than losses, so the right change was none
- An entire independent search for new predictive structure ending with **all candidates rejected**, each with a stated mechanism

The willingness to write "I was wrong" and "this doesn't work" into the permanent record is, in my view, the most valuable thing the project produced.
