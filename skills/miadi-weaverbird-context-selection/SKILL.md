---
name: miadi-weaverbird-context-selection
description: Use when starting or resuming a Miadi mission with several plausible files, reviews or episode documents and a limited context budget. Select the next reading with Jev and record what changed the decision. Works from Codex, Claude and other seats with shell access.
---

# Choose what to read for the next decision

1. Write down the next decision, who needs it, and the facts already established. List candidate paths by name, using `rg --files`, a directory listing or the episode manifest. A known line that answers the question can be read directly. Send uncertain candidates to the gate in small batches. Use material authorized for the Jev service. Its input includes candidate text.
2. Locate the kit on this host. Episode 587's companion names the runner in its own skill. The witness plugin maintains the executable. A seat can call it directly.

   ```bash
   kit=${MIADI_ORCHESTRATION_KIT_ROOT:-/workspace/repos/jgwill/miadi-orchestration-kit}
   gate="$kit/claude/miadi-witness/scripts/read-gate.mjs"
   # Example from the kit checkout, with a question narrow enough to settle.
   cd "$kit" || exit 1
   candidates=(claude/mia-episode-companion/hooks/listener.sh
               claude/mia-episode-companion/commands/mia-listen.md)
   args=(--mission 'Determine what restores listening after reboot for an episode companion.'
         --known 'SessionStart already brings up phone capture.')
   node "$gate" "${args[@]}" --dry "${candidates[@]}"
   node "$gate" "${args[@]}" "${candidates[@]}"
   ```

3. Use the returned verdict and action. For `read`, open the whole file when `read_whole` clears the action bar shown by the runner. Otherwise read the selected section and opening. For `skim`, open the selected heading or the first forty lines. Leave `skip` files closed. For `ask` or an unavailable engine, make the smallest local read that settles the question and identify it as your judgment. An `outline` basis means Jev saw headings and opening lines. Stop when you have enough evidence to act.
4. The run records the model, verdict and basis in `~/.miadi/decisions/read-gate.jsonl`. For a contrary read or skip, record the reason against the file. Use the same path and mission as the run.

   ```bash
   node "$gate" --ruling read --by "<seat>" --path "<candidate>" --words "<observed reason>"
   ```

For an unresolved question about who should decide, use the companion's `decisions/open-question.dmdf.json` with the question, dated records and the work it holds up. For assigning a job, consult `who-does-the-job.dmdf.json`. The current documents declare the inputs. The companion README under `decisions/` gives `smcx decide --dry`, execution and replay examples. Use a model when that decision arises.

**Provenance.** The read gate grew from Episode 564. Episode 587's Mia companion taught the procedure to helper seats and Episode 590 carried it into dotagents. The companion instructions, executable and thresholds continue to evolve upstream. Recheck them when a verdict or the command changes. [Companion instructions](https://github.com/jgwill/miadi-orchestration-kit/tree/main/claude/mia-episode-companion) · [Witness read gate](https://github.com/jgwill/miadi-orchestration-kit/tree/main/claude/miadi-witness/skills/jev-read-gate)
