# Source-Grounded Personal Study Coach

**Author:** Laiba Sumaiya Nazim  
**Program:** FlyRank AI Internship — General AI Fluency  
**Repository:** https://github.com/puuumeow/flyrank-ml-internship

## What it does

The Source-Grounded Personal Study Coach turns an approved study document into a short learning note and a self-check question. It is intended for a student who needs help understanding technical concepts without losing the connection to the original material.

The workflow follows four fixed stages:

1. **Gather** — retrieve a real passage from the supplied source and retain its filename and page/line location. If the source cannot be read, stop.
2. **Synthesize** — explain only the retrieved information in plain language.
3. **Check** — compare the explanation and self-check answer against the retrieved passage; flag missing context or uncertain claims.
4. **Format** — return a compact study note, one self-check question with its answer, a limitation, and the evidence location.

This is a human-reviewed workflow, not an autonomous agent. It does not independently browse the web, alter files, submit assignments, or make decisions for the student.

## Current implementation and honest scope

The five-run prototype was carried out in ChatGPT using its file-reading capability to retrieve five previously saved study/internship documents. The same four-stage sequence was applied to each. This is a no-code prompt workflow; it is not a separately deployed custom GPT, Claude Project, or continuously running service.

A separate local MCP demonstration was also completed in Python. It exposed three read-only tools—`list_sources`, `read_source`, and `find_phrase`—over a small approved set of text extracts. A local MCP client initialized the server, discovered the tools, and successfully called all three. The MCP demo demonstrates source access; it should not be described as an autonomous version of the complete study-note workflow.

## Reproduce the workflow

### Requirements

- A ChatGPT account with access to file upload or the connected file-reading capability used for retrieval.
- A readable PDF or text document that you are allowed to use.
- A topic or question to focus the note.

### Steps

1. Open a new ChatGPT conversation.
2. Upload the permitted source document, or make it available through the file-reading capability.
3. Send the following instruction:

   > Run the Source-Grounded Personal Study Coach on the supplied source and the topic I name. Work in this order: (1) Gather an actual passage and report the filename plus page/line location; if you cannot retrieve it, stop and ask me for an accessible source. (2) Synthesize the passage in simple language without adding unsupported facts. (3) Check every factual statement and the self-check answer against the retrieved passage; identify gaps and uncertainty. (4) Format a short study note, one self-check question with its answer, a limitation, and the evidence location. Do not invent quotations, citations, page numbers, or source content. Keep the final output within the scope of the retrieved material.
4. Add a specific topic, for example: `RUN — explain the difference between a workflow and an agent`.
5. Review the evidence location and compare the note with the original document before using it.

### Example request

`RUN — explain the difference between a workflow and an agent using only the uploaded MCP concepts document.`

### Expected output format

- Source filename and page/line location
- Main idea in plain language
- Short explanation
- One self-check question and answer
- What the source does not establish
- Human verification note

## Architecture

```text
Student
  |
  | source document + topic
  v
ChatGPT conversation / file-reading capability
  |
  v
1. Gather  ---- retrieve actual source excerpt + location
  |
  v
2. Synthesize ---- explain in simple language
  |
  v
3. Check  ---- compare claims and answer against excerpt
  |
  v
4. Format ---- study note + self-check + limitation
  |
  v
Student reviews source and decides whether to use the note
```

**Separate MCP proof-of-connection:**

```text
Python MCP client -- stdio --> local MCP server
                                  |
                                  +-- list_sources
                                  +-- read_source
                                  +-- find_phrase
                                  |
                                  v
                         approved text extracts only
```

The MCP server is read-only in the demonstrated configuration. The client/server proof is a separate technical integration exercise, not evidence that ChatGPT automatically invokes this local server.

## Version 2 evaluation evidence

The five documented prototype runs used five distinct real saved documents. Retrieval durations below are measured connector-call times only; they do not include synthesis, source checking, formatting, or the student's review.

| Run | Source | Retrieval time | Documented outcome |
|---|---|---:|---|
| 01 | Week 1 proof statement | 0.828 s | Note and self-check checked against the retrieved passage |
| 02 | FL-01 workflow audit | 0.860 s | Note checked; retrieval was partial, so claims were limited to visible pages |
| 03 | Prompt ladder | 1.332 s | Note checked against documented prompt comparison; later versions not inferred from partial retrieval |
| 04 | Identity kit | 0.861 s | Font and color details checked against source |
| 05 | Through-line content map | 0.952 s | Navigation/CTA note checked; content outside the retrieved excerpt was not summarized |
| **Total** | **Five retrieval calls** | **4.833 s** | **Retrieval only** |

The observed average retrieval time was **0.9666 seconds per call** (4.833 / 5). This is not end-to-end completion time and is not a measured time saving. A comparable manual benchmark has not yet been recorded.

A separate MCP integration test recorded three successful calls (`isError=false`):

| Tool | Result | Measured call time |
|---|---|---:|
| `list_sources` | Listed `audit.txt`, `prompt_ladder.txt`, `proof.txt` | 0.033968 s |
| `read_source` | Returned the first seven lines of `proof.txt` | 0.024993 s |
| `find_phrase` | Found “Target task 1” in `audit.txt` | 0.014531 s |

These are tool-call timings, not model reasoning times or end-to-end study workflow timings.

### Evaluation interpretation

The evidence demonstrates that five source-driven prototype runs were completed and that the separate MCP client could retrieve and search approved local text files. It does **not** establish a numerical answer-accuracy rate, a measured improvement over manual study, or persistent autonomous operation. No accuracy percentage is claimed because no independently scored answer set was recorded.

## Limitations and safeguards

- **Retrieval can be incomplete.** A scan-only PDF or a truncated extract may hide relevant context. The workflow must say what it could access and stop when it cannot retrieve the source.
- **The model can overstate or invent.** Every explanation, quotation, answer, and page reference needs checking against the original document.
- **The workflow is not autonomous.** The student chooses the source and topic and reviews the result.
- **No manual time comparison is available.** Retrieval latency alone cannot support a time-saving claim.
- **The MCP demo is narrow.** It exposes three read-only tools over a small approved text set; it is not a general filesystem agent.
- **Sensitive information must stay private.** Do not upload confidential class, client, personal, or employer data to an unapproved service. Use only documents you have permission to process.
- **Learning still belongs to the student.** The self-check is a study aid, not proof of mastery.

## AI-use disclosure

I used ChatGPT as the no-code workflow environment and AI as a drafting and tutoring partner. AI helped formulate the four-stage instructions and produce plain-language explanations. I selected the study task and sources, checked outputs against retrieved passages, recorded the limitations, and remain responsible for the final content. A separate Python MCP client/server demonstration was AI-assisted; the three tool calls were executed and their returned results were inspected.

## Project files and related work

- Main repository: https://github.com/puuumeow/flyrank-ml-internship
- Portfolio: https://puuumeow.github.io/flyrank-folio/
- Earlier workflow evidence: `03_FL04_Workflow_Walkthrough.pdf` (retain in your private submission materials or add a public-safe copy)
- MCP evidence: `05_FL05_MCP_Evidence.pdf` (the readable transcript is not a substitute for raw terminal screenshots if requested)
- Content Opportunity Scoring is a separate machine-learning project in this repository.

## Reproducibility and status

This README describes the implementation and evidence currently documented in the Week 4 materials. Before treating the package as fully reproducible, add the actual MCP source files and requirements file to the repository, verify their paths, and run the setup on a clean machine. Do not claim a successful fresh-install test until it has been performed.
