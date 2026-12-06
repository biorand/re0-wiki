# Workflow

* **Tasks**: GitHub issues. Who works on what = **assignee** (`IntelOrca` or `Namsku`).
* **Labels**: `area:research`, `area:formats`, `area:loader`, `area:graph`, `area:items`, `area:enemies`, `area:doors`, `area:cloud`, `area:infra`; priority `p0` (must ship), `p1`, `stretch`; `blocked`; `epic`.
* **Milestones**: M0–M6, see [[Plan]].
* **Code**: short branches, then a PR to `main`. Format code goes to `biorand/biohazard-utils` on the `re0` branch.
* **Knowledge**: findings go on this wiki. An issue's closing comment links to the wiki page it updated.
  * Agents edit the wiki through git: `git clone https://github.com/biorand/re0.wiki.git`
  * Tables (IDs, offsets) as markdown tables; formats as C-style struct definitions with offsets.
  * Always state the exe build (all addresses assume **Jan 28 2025**, image base `0x400000`, no ASLR).
* **Third-party code**: link it, learn from it, never copy it into our code.

## Verifying research

A research finding counts as verified once it has been demonstrated in-game. For example, edit one item pickup through an overlay arc and see it change in game. Write down how it was verified.
