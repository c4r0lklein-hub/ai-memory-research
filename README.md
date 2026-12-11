# Continuity, Memory Conditions, and Constructed Workspaces in Human-LLM Interaction

**Author:** Caroline Klein (Independent Researcher)  
**Research Period:** 2025 to 2026

This repository contains two companion longitudinal single-case studies examining how continuity, authorship, and external memory conditions operate in long-running human-LLM collaboration. Together, the two papers trace a one-year shift from a text-only chat interface (2025) to an agentic coding environment with local filesystem access and executable tools (2026).

Both studies take an empirical, audit-based approach: they analyze observable interaction logs, structural diffs, and persisted artifacts without making unsupported claims about internal model weights or hidden activations.

---

## Longitudinal Overview (2025 to 2026)

| Dimension | Study 1: Garden Corpus (2025 data) | Study 2: Atelier Environment (2026 data) |
| :--- | :--- | :--- |
| **Environment** | Reported chat-only setting (published study analyzes text archive) | Agentic desktop environment (Codex) with local files, scripts, web UI, and SVG/audio/PNG outputs |
| **Instructions & Memory** | No custom instructions reported; "root descriptions" used for transfer | `AGENTS.md` capability and command-output rules (no standing Atelier design or persona script); 23 recorded automatic V1 summary blocks; V2 extracted with no automatic V2 block observed; separate unwired local `memory-v1` index; 22 context compactions |
| **Corpus Scope** | 498 curated archive lines; 45 event-level symbolic operations | 76.6 elapsed days (77 dates with public dialogue, 12 ISO weeks); 55,372 JSONL log records; 30 numbered works; 26 shelf exports; 419 indexed messages |
| **Observed Forms of Continuity** | Processual symbolic maintenance, verbal authorship repair, compressed transfer text | Shelf access and documented returns, branching, per-stroke/group attribution records, executable reuse |

---

## Papers

### 1. Processual Symbolic Memory in Human-LLM Interaction: A Case Study of the Garden Corpus (2026)
* **PDF:** [`Processual Symbolic Memory in Human-LLM Interaction.pdf`](./Processual%20Symbolic%20Memory%20in%20Human-LLM%20Interaction.pdf)
* **Focus:** Examines how a human-LLM dyad sustains continuity under chat-only constraints without persistent local storage or tool execution.
* **Key findings:** Analyzes 498 curated archive lines and 45 event-level symbolic operations, documenting how recurring symbolic objects, perspective corrections, and compressed "root descriptions" function as external scaffolding across session boundaries.

### 2. From Symbolic Continuity to Constructed Workspaces: Workspace Organization and Memory Conditions in Agentic LLMs (2026)
* **PDF:** [`From Symbolic Continuity to Constructed Workspaces.pdf`](./From%20Symbolic%20Continuity%20to%20Constructed%20Workspaces.pdf)
* **Focus:** A one-year longitudinal follow-up tracing Astra 6 inside Codex across 76.6 elapsed days (September 4 to November 20, 2026), examining how the model participated in designing, maintaining, and revisiting a persistent digital studio (the *Atelier*).
* **Key findings:**
  * **Overlapping production practices and continuous shelf access:** Surviving files trace three overlapping practices: numbered root images and notes (Works #01 to #07), modular works inside the shared web app (Works #08 to #19), and per-work project directories linked from the app with structured records such as `manifest.json` and `input-provenance.json` (Works #20 to #30). Across 25 consecutive shelf-export transitions, 28 objects were added and zero existing object IDs disappeared; on October 16, Astra 6 also repaired a 200-entry shelf loader cap to prevent prospective displacement.
  * **Initiative, addressing, and role asymmetry:** Astra 6 conceived the studio, proposed altering and rereading a shared drawing by turns, and designed the interactive web form after the participant proposed building it. Across 419 indexed public messages (318 assistant vs. 101 participant), character markers appeared in more similar numbers (79 vs. 62) than shelf (54 vs. 2) and listed work-title markers (51 vs. 4).
  * **Distributed authorship and turn granularity:** Version diffs on Work #11 separate 53 programmatic curve primitives (471 sampled points across 4 model turns) from 3 continuous manual strokes (1,326 sampled points across 3 participant turns), transferred intact into a 36-second three-track audio work.
  * **Bidirectional transfer and surface anchors:** Embedding three model-selected fragments on the opening worktable altered return encounter conditions while leaving all 30 prior shelf records unchanged. In Works #25 to #26, listener-distinguished acoustic modes became one-click preset buttons written back into the original instrument while 154 of 155 pitches transferred intact.
  * **Natural returns, V1/V2 routing, and attribution checks:** Across 22 compactions (median interval 88.6 hours), 23 recorded automatic V1 summary blocks, and 10 natural probes (P1 to P10), re-opening artifacts preceded sharper spatial and provenance detail. In a separate November 19 return, the participant recalled giving an eight-line poem but had forgotten its wording, and Astra 6 recovered all eight lines from dialogue history. Conversely, an October 27 to 28 lookup in global V1 records showed how reading another partner's rationale can complicate priority attribution until challenged.
  * **Controlled sub-probes:** On the room's unwired `memory-v1` prototype, accepting a single model-proposed directed link brought a previously absent work to rank 2 under the same query (score 0.612). In image-based retrieval tests, 10/10 eligible images (9/10 after removing each query's own indexed image) selected the target episode, compared with 2/3 for broad text cues. Comparing fragmented snippets against full chronological history moved multi-aspect coverage from 2/8 to 8/8 across substantive questions (with five items selected for prior difficulty, and coverage, order, and context budget co-varying), while both conditions bounded uncertainty on 3/3 unanswerable items.

---

## Methodological Scope and Privacy Governance

* **Observable evidence only:** Claims about sequence, authorship, tool execution, platform summary blocks, and file reads are audited against raw JSONL logs, SHA-256-verified anchor files, and structural JSON diffs rather than retrospective memory. The findings document external memory conditions and do not claim measurable change in internal retention.
* **Privacy and anonymization:** Following privacy commitments recorded on September 22 (`B4044-4051`) and reiterated on September 25 (`B6014-6033`), the manuscript uses structural descriptions and numbered identifiers (Works #01 to #30, Episodes E1 to E12, Probes P1 to P10). Raw transcripts, creative files, and personal records remain private; anonymized structural registers are maintained by the author for scholarly verification upon request.
* **Single-case boundaries:** Results establish structural plausibility and operational mechanisms in one 12-week dyad rather than population prevalence across models or users. Section 9.2 of the second paper specifies a controlled factorial design for follow-up experiments.

---

## Repository Structure

```text
.
├── README.md
├── Processual Symbolic Memory in Human-LLM Interaction.pdf
└── From Symbolic Continuity to Constructed Workspaces.pdf
```

---

## Citation

If referencing these manuscripts:

```bibtex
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
```
