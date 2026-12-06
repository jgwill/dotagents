# AGENTS.md - for Skills management 


## Discuss various skills included 
* Discuss various skills included in this package and for now their status to help agent develop them.


### `deep-research`
* **STATUS:**  Downlooaded from someone, it is very valuable and of great quality to dispact and ensure many agents cover the whole facets of the work
* **MMOT:** Integration with probably a variation of our PDE (prompt-decomposition-engine) that would decompose programatically/intelligently the input inquiry(ies) for the dispatch to the agents.
  
### `find-skills`
* **STATUS:** Downloaded from the community and is to find skills.  
* **MMOT:** AMaybe will extend it for including a process to find skills not just within the community but within our own system
  
### `gws-calendar`
* **STATUS:** 
* **MMOT:** 
  
### `gws-calendar-agenda`
* **STATUS:** 
* **MMOT:** 
  
### `gws-calendar-insert`
* **STATUS:** 
* **MMOT:** 
  
### `jgt-skills`
* **STATUS:** Subfolder for jgt-skills for the trading platform.  Still in development...
* **MMOT:** Various work internally under jgwill/jgtsrc is being made for that
  
### `jsonl-chronicle-extractor`
* **STATUS:** Incompleted but probably related to skill `tushell-session-chronicle`
* **MMOT:** A more evolved reading of agent's session JSONL file foreach of our terminal agents (claude-code, gemini, copilot, ava-pi-coding-agent, ...) in order to transform their sessions into chronicles (or part of a chronicle that exist and will need to be join into).
  
### `mia-miette-session-perspective`
* **STATUS:** good
* **MMOT:** Might need a revision for the full Decolonized version of Mia Miette's session perspective.
  
### `pde-review-companion`
* **STATUS:** initial draft version, needs revision
* **MMOT:** A Sets of plugins and agents that would help construct the evaluation layer of the part of the review.  Reason: the main agent implementing the work needs to be steered with adequate evaluations and feedbacks to ensure the quality of the review and its relevance to what is being created.  That skill would be to achive the creation of that.
  
### `qmd`
* **STATUS:** Comes from the https://github.com/tobi/qmd project.
* **MMOT:** We will do lots of work to derive this skill for our internal inquiry ecosystem.
  
### `rise-pde-session-multi-agents-v2`
* **STATUS:** 
* **MMOT:** 
  
### `tushell-session-chronicle`
* **STATUS:** 
* **MMOT:** 
  
### `vercel-composition-patterns`
* **STATUS:** 
* **MMOT:** 
  
### `vercel-react-best-practices`
* **STATUS:** 
* **MMOT:** 
  
### `vercel-react-native-skills`
* **STATUS:** 
* **MMOT:** 
  
### `vercel-react-view-transitions`
* **STATUS:** 
* **MMOT:** 
  
### `web-design-guidelines`
* **STATUS:** 
* **MMOT:** 

### `william-android-successor-handoff`
* **STATUS:** Active local-first successor handoff for Pi agents working on William's Android/Termux Ilex device.
* **MMOT:** Keep the handoff small and live-verified. Preserve Android/tmux métis rather than translating the device into server assumptions; never store secrets in the state note.
  
### `where-will-we-end-up-55words`
* **STATUS:** 
* **MMOT:** 
  
deep-research-foundations/ is being developped into /usr/local/src/mightyeagle/skills/

### `miadi-review`
* **STATUS:** Migrated here from jgwill/Miadi `packages/review-service/skills/` on 2026-11-28 — this repository is now its location (jgwill/dotagents#43; companion jgwill/Miadi#1117). Step 1 of 3 of the Miadi review process: create, import and version reviews in the Miadi Review Service. Since 2026-12-06 the factory's `packages/review-service/skills/<skill>` folders are symbolic links to this checkout, made on each host by `packages/review-service/skills/link-to-dotagents.sh` (jgwill/Miadi#1118, Episode 590).
* **MMOT:** Relation to the factory: the Review Service app stays in jgwill/Miadi `packages/review-service/app`, hosted on Vercel (`https://miadi-review-service.vercel.app`), and this skill is its client. On each host the factory's `packages/review-service/skills/<skill>` folders are links to this checkout, made by `link-to-dotagents.sh` and never committed, so agents on that host create reviews from either path. Next, in a later chapter of Episode 590: a registered screenwalk becomes a review on its own when Iggy's blue cycle for it ends. A musical kind of review is prepared on top of this skill, `miadi-review-musical-composition`, with Jerry (Gerico1007).

### `miadi-review-musical-composition`
* **STATUS:** Stub, 2026-12-06 (Episode 590). Jerry (Gerico1007) develops it with Guillaume and Mia. Not ready for use.
* **MMOT:** A review of a musical composition through the Miadi Review Service as it is, beginning with a few reviews of the compositions Guillaume made in recent months.

### `miadi-review-academic-fields`
* **STATUS:** Migrated here with `miadi-review` on 2026-11-28 (jgwill/dotagents#43). Step 2 of 3: correct and academically ground a published review.
* **MMOT:**

### `miadi-review-internal-usage`
* **STATUS:** Migrated here with `miadi-review` on 2026-11-28 (jgwill/dotagents#43). Step 3 of 3: relate a review to other reviews, teams and packages.
* **MMOT:**
