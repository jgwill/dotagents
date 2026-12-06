---
name: miadi-relational-git-repository-map
description: Use when locating which Git repository provides a Miadi skill, CLI or package, tracing its sessions and lineage, or publishing the capability map of a checkout. Uses the Miadi relational Git repository mapper and the medicine-wheel mapping CLI.
---

# Find who owns a capability and keep its address discoverable

For a question about one repository, identify its origin and read its own map first. Supply the clone explicitly when it lives outside the usual workspace, as dotagents does. The Miadi reader reports the selected commit on stderr. Check it against the intended branch.

```bash
clone="$HOME/.agents"
git -C "$clone" remote get-url origin
miadi-repomap capabilities jgwill/dotagents --clone "$clone"
miadi-repomap show jgwill/dotagents --clone "$clone"
```

`capabilities` lists what the repository provides. `show` also joins the owner's hub with session inventory when available. Use `miadi-repomap lineage owner/repo` for what a project learned from another. When sharing a result, keep the address printed on its row and the evidence or episode that grounds the claim.

To publish the repository's own map, first commit the skill or package. The scanner reads Git objects at a commit. Run these in order from the checkout.

```bash
mw-repomap capabilities scan . --check
mw-repomap capabilities scan . --write      # if the file is missing or behind
mw-repomap capabilities show .
```

Add the issue, stage and episodes to the relevant rows with `mw-repomap capabilities state`. For example, replace the issue placeholder with the real reference before running.

```bash
mw-repomap capabilities state skill/miadi-relational-git-repository-map \
  --by "<seat>" --issue "owner/repo#number" --episode "miadi-chronicle://590" --clone .
```

Inspect `.miadi/capabilities.jsonl`, rerun `scan . --check`, and commit the map with the issue reference. After pushing, verify the same rows with `miadi-repomap capabilities owner/repo --clone .` from a checkout whose default-branch ref includes the commit. For owner-wide indexing, read `mw-repomap skill show capability-hub`.

**Provenance.** Episode 590 brought the factory's mapper to the dotagents skills repository. The `miadi-repomap` reader ships from `@miadi/relational-git-repository-mapper`. The `mw-repomap` writer and its maintained `capability-mapping` skill ship from `@medicine-wheel/developer-repository-mapping`. [Miadi mapper](https://github.com/jgwill/Miadi/tree/main/packages/relational-git-repository-mapper)
