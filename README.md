# Continuity, Memory Conditions, and Constructed Workspaces in Human-LLM Interaction

**Author:** Caroline Klein (Independent Researcher)  
**Research Period:** 2025 to 2026

This repository contains two companion longitudinal single-case studies examining how continuity, authorship, and external memory conditions operate in long-running human-LLM collaboration. Together, the two papers document a one-year transition from a text-only chat interface (2025) to an agentic coding environment with local filesystem access and executable tools (2026).

Both studies take an empirical, audit-based approach: they analyze observable interaction logs, structural diffs, and persisted artifacts without making unsupported claims about internal model weights or hidden activations.

---

## Longitudinal Overview (2025 to 2026)

| Dimension | Study 1: Garden Corpus (2025 data) | Study 2: Atelier Environment (2026 data) |
| :--- | :--- | :--- |
| **Environment** | Standard text-only chat interface (no local files or code execution) | Agentic desktop environment (Codex) with local filesystem, scripts, and web/SVG/audio rendering |
| **Instructions & Memory** | No custom instructions; manual cross-room transfer via "root descriptions" | No custom behavioral rules (`AGENTS.md` capability notes only); platform-default memory (v1 + midway parallel v2), unwired room `memory-v1`, 22 context compactions |
| **Corpus Scope** | 498 curated archive lines; 45 event-level symbolic operations | 76.5 days (77 calendar days, 12 ISO weeks); 55,372 JSONL log records; 30 anonymized works; 26 shelf exports; 419 indexed lexical hits |
| **Primary Continuity Mechanism** | Processual symbolic maintenance, verbal authorship repair, compressed transfer text | Continuous shelf encounter, evolving production layers, copy-branching, per-stroke/group provenance, executable reuse |

---

## Papers

### 1. Processual Symbolic Memory in Human-LLM Interaction: A Case Study of the Garden Corpus (2026)
* **PDF:** [`Processual Symbolic Memory in Human-LLM Interaction.pdf`](./Processual%20Symbolic%20Memory%20in%20Human-LLM%20Interaction.pdf)
* **Focus:** Examines how a human-LLM dyad sustains continuity under chat-only constraints without persistent storage or tool execution.
* **Key findings:** Analyzes 498 curated archive lines and 45 event-level symbolic operations, documenting how recurring symbolic objects, perspective protection, verbal authorship corrections, and compressed "root descriptions" function as external scaffolding across session boundaries.

### 2. From Symbolic Continuity to Constructed Workspaces: Workspace Organization and Memory Conditions in Agentic LLMs (2026)
* **PDF:** [`From Symbolic Continuity to Constructed Workspaces.pdf`](./From%20Symbolic%20Continuity%20to%20Constructed%20Workspaces.pdf)
* **Focus:** A one-year longitudinal follow-up tracing what changes when an LLM (Astra 6) operates inside Codex and actively participates in building and organizing a persistent digital studio (the *Atelier*) across 76.5 days (September 4 to November 20, 2026).
* **Key findings:**
  * **Continuous encounter vs. evolving production layers:** The shared shelf remained active as a space of encounter through Work #30 (28 additions and zero deletions across 25 consecutive shelf export transitions), while the production layer evolved across three phases: flat root files (Works #01 to #07), modular app works (Works #08 to #19), and isolated per-work directories with structured provenance metadata such as `manifest.json` and `input-provenance.json` (Works #20 to #30).
  * **Addressing shift and role asymmetry:** Across 419 indexed lexical references, navigation shifted from character and shelf anchors toward exact work titles and paths. Character anchors were shared nearly evenly (79 model vs. 62 human), while infrastructural pointers were sustained predominantly by the model (318 vs. 101 total hits; shelf 54 vs. 2; exact titles 51 vs. 4).
  * **Distributed authorship and turn granularity:** Version diffs on Work #11 separate 53 programmatic primitives (model) from 3 continuous manual strokes (human) mapped across 7 alternating turns, showing that raw file-data ratios can obscure turn-level parity.
  * **Encounter conditions and bidirectional tool transfer:** Embedding three clickable fragments on the opening desk changed return encounter conditions without altering shelf counts (30/30 existing records unchanged). In Works #25 to #26, listener-distinguished acoustic modes were written back into the original instrument as one-click preset buttons while 154 of 155 pitches transferred intact.
  * **Retrieval gates and compaction boundaries:** Across 22 logged compactions (median interval 88.6 hours) and 10 natural retrieval probes, re-opening files sharpened spatial detail and provenance, yet practiced workspace familiarity diverged from cold archival files, and passive storage did not prevent access inertia or attribution drift.
  * **Controlled sub-probes:** On the room's unwired `memory-v1` index, accepting a single model-proposed edge surfaced a previously unretrieved work at rank 2 (propagated score 0.612). Comparing fragmented snippets against full chronological history raised multi-aspect attribution from 2/8 to 8/8 (partly reflecting hard-item selection where fragmented search missed required facts, while complete answers occurred whenever snippets contained the needed evidence).

---

## Methodological Scope and Privacy Governance

* **Observable evidence only:** Claims about sequence, authorship, tool execution, and file reads are audited against raw JSONL logs, SHA-256-verified file registers, and structural JSON diffs rather than retrospective memory.
* **Privacy and anonymization:** In accordance with understandings discussed with the model during the 2026 study (including entry `B6028` on September 25, 2026), specific work titles, visual motifs, character names, personal references, and raw creative outputs from the Atelier are systematically anonymized. Raw transcripts and personal notes are not publicly released; anonymized structural registers are maintained by the author for scholarly verification upon request.
* **Single-case boundaries:** Findings establish operational mechanisms and structural plausibility within longitudinal single-case trajectories rather than population prevalence across models or users. Section 9.2 of the second paper specifies a controlled factorial design for follow-up experimental testing.

---

## Repository Structure

```text
.
├── README.md
├── Processual Symbolic Memory in Human-LLM Interaction.pdf
└── From Symbolic Continuity to Constructed Workspaces.pdf

@misc{klein2026garden,
  author = {Klein, Caroline},
  title  = {Processual Symbolic Memory in Human-LLM Interaction: A Case Study of the Garden Corpus},
  year   = {2026},
  note   = {Independent Research Manuscript}
}

@misc{klein2026workspaces,
  author = {Klein, Caroline},
  title  = {From Symbolic Continuity to Constructed Workspaces: Workspace Organization and Memory Conditions in Agentic LLMs},
  year   = {2026},
  note   = {Independent Research Manuscript}
}
