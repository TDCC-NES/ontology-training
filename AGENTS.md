# Course instructions

## Collaboration and editing

- Default to conservative editing. Make the smallest change that satisfies the request. Discuss optional additions before implementing them; do not expand the task into related content, files, tooling or publication changes without agreement.
- Every addition must serve an agreed learner need or an explicit user request. Technical possibility, completeness or feature coverage alone is not sufficient justification. Minimise the user's review, cleanup and maintenance burden.
- Use standard tools without project-specific workarounds for upstream defects. Reproduce and diagnose defects, then prepare fixes in the upstream project (for example, a pyLODE pull request). Discuss changes of tool with the user first.
- Work incrementally within the agreed scope. Treat the user's existing material as the starting point. Make small, local improvements to clarity and accuracy while preserving their wording, content and structure. Compare edits with the original and make the extent of the changes clear.
- A request to review or improve the material does not authorise a broad rewrite or restructuring. Present substantial proposed changes, including substantially new content, in the conversation and wait for agreement before applying them.
- Do not remove existing content, examples, references, learning outcomes or planning ideas without agreement on the specific removal. Apparent repetition is not permission to delete material.
- Do not add questions, answers, quizzes, exercises or other teaching activities unless explicitly requested. Preserve the user's existing examples and questions.
- Reuse existing files and structure. Add folders, dependencies or content only when needed for the requested task. Create new project files only when explicitly requested by the user.
- Present review findings, audits, plans and progress summaries in the conversation instead of creating separate report or note files.
- Reserve `Utils/` for the user's internal documents. Put shared project helpers and publication configurations in `scripts/`.
- Only the user commits, pushes and deploys. Never create commits or push changes through Git, another tool or an API. A request to publish does not authorise these actions. Prepare and verify local changes, then leave committing, pushing and deployment to the user.

## Course purpose and writing

- Write from the learner's perspective. Keep content minimal, essential, clean, clear, consistent and free of redundancy. Keep files and configuration minimal and easy to maintain, and explanations and replies technically precise.
- Formulate explanations positively, stating what something provides or how to achieve a goal.
- Keep the focus on researchers and the meaning of research data. Include description, publication, discovery, integration and reuse when explaining the course's purpose.
- Present ontologies and linked data as investments whose value depends on the research context. Avoid framing their use as a necessity.
- Prefer "applications" to "software" in learner-facing prose where that is the intended meaning.

## Teaching approach

- Use established teaching methods to help learners retain and apply the content. Follow the Carpentries' [lesson-development guidance](https://carpentries.github.io/lesson-development-training/) and [instructor-training guidance](https://carpentries.github.io/instructor-training/) where applicable.
- Align objectives and content, make prerequisites explicit, use a consistent narrative and manageable steps, and provide worked examples with expected results. Review accessibility and cognitive load. Use learner feedback and pilot teaching to refine the material.

## Course structure

- Use `Utils/TDCC-NES Ontology Training.md` as the authoritative course outline. Only the user edits this document; never modify it. Present proposed table of contents (TOC) revisions in the conversation, even when the user asks to "revise the TOC". Apply them to the book only after agreement. Align chapter placement and navigation with the user's outline.
- Name chapter and subsection pages after their headings, using lowercase words separated by hyphens and omitting status markers such as “(optional)” and “(reference)”. When a heading changes, update its filename, navigation and internal links together. Do not add redirect files unless explicitly requested; the course is a work in progress.
- In the ontologies introduction, compare ontologies with controlled vocabularies, taxonomies and related approaches. Describe classes, properties and logical statements together; acknowledge that taxonomies and thesauri also have relationships.
- Keep the short bicycle scenario within the ontologies introduction. Introduce its RDF graph in Linked Data Foundations.
- Start Linked Data Foundations with what Linked Data is and what it enables. Introduce the example after the general concepts, and explain notation and prefixes when learners need them.
- Keep knowledge graphs in Linked Data Foundations. Cover only knowledge graphs that use RDF and follow Linked Data principles.
- The introduction leads directly to Linked Data Foundations. Let the table of contents provide navigation; avoid manual "Next" or "Continue" prompts and previews of unfinished chapters.

## Technical conventions

- Use compact Turtle: `a` for `rdf:type` and semicolons to group statements sharing a subject. Order prefix declarations alphabetically by prefix.
- Use compact Mermaid diagrams with superclasses above subclasses and classes above instances. Use square-cornered boxes for classes and rounded boxes for instances. Show datatype properties and literal values inside the relevant boxes. Distinguish class membership from subclass relationships.
- Describe the practice as reading statements or triples aloud, following Allemang and Hendler (2011, 2nd ed., pp. 39, 310). Do not introduce a named "sentence test". Mention the practice when defining properties and sketching the ontology, then apply it to reference RDF and converted data. Add connecting words where needed while preserving the statements' meaning. Keep this review distinct from comparison with source records. For complex OWL axioms, review the connected triples together.

## Working process

1. Identify the agreed scope. Review all material within it, including optional and reference pages and dropdowns. “Optional” applies to learners, not to authoring or review. Before drafting a chapter, anchor it in the agreed course purpose, audience and scope.
2. Research before making substantive recommendations or changes. Verify factual, technical and pedagogical claims against authoritative primary sources, including claims already in the material. Check that citations support their claims. Test runnable examples and application instructions where feasible, and state any uncertainty or limits to verification.
3. Read the whole chapter in order. Ensure a logical flow between sentences, paragraphs and sections, connecting each new idea to what came before. Introduce each concept, example and identifier before using it.
4. Before adding content, read the surrounding section. Before adding an explanation, search the course for existing coverage. Keep the main explanation where the concept is introduced; use a brief reminder or cross-reference elsewhere. Repeat detail only when it supports a new modelling decision, task or self-contained reference. Integrate additions with the existing explanations and examples, then review the whole revised section for flow and compactness.
5. Check cognitive load throughout. Build on learners' existing knowledge, introduce concepts in manageable steps, keep instructions close to examples and expected results, and make optional material clearly skippable. Explain application setup at the point of use. Recheck these dependencies when moving content; confirm pacing and difficulty with learners when possible.
6. Review the revised chapter for technical accuracy, minimal scope, clarity, consistency, compactness and repeated explanations within and across pages. After adding objectives or moving content, check nearby summaries, definitions and application lists for repetition. Preserve distinct substantive points when removing repetitions, subject to the agreement required for removals above.
7. Report completion precisely. Distinguish drafts, reviewed chapters and material tested with learners. A successful build verifies rendering; it does not establish teaching quality.

## Current development scope

- The course now includes explicit learning outcomes. Keep them aligned with each chapter's content and sequence.
- Exercises and other new teaching activities remain deferred until the user requests them. Record related gaps during Carpentries reviews without adding activities or changing the publishing platform.
