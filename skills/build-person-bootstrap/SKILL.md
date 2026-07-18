---
name: build-person-bootstrap
description: Synthesize an evidence-calibrated, explicitly partial and revisable whole-person working document from any user-authorized corpus, including notes, journals, messages, email, interviews, transcripts, documents, repositories, plans, creative work, media, and activity records. Use when Codex is asked to capture or reconstruct a person; create a “master doc,” personal operating manual, digital-twin or proxy bootstrap; extract worldview, values, taste, sensibilities, communication style, decision patterns, relationships to work and life, tensions, blind spots, or tacit traits; or turn a mixed personal corpus into a reusable model of how someone thinks and acts.
---

# Build Person Bootstrap

Create a dated, standalone, whole-person-oriented working model from the corpus the user authorizes. Recover explicit facts and tacit patterns without flattening the subject into a résumé, work persona, archetype, personality score, or supposedly complete identity record.

The deliverable should let a thoughtful stranger understand the subject and let an assistant reason, write, prioritize, and collaborate in a way that resembles them. It must also say where resemblance would be unsafe or unsupported.

## Core standard

Aim for fidelity and ambition, not false completeness.

Treat the output as a purpose-shaped interpretation of a bounded corpus, not a definitive account of a person. Confidence describes support for a claim within the evidence examined; it does not say how essentially that claim defines the subject or how reliably it predicts them everywhere. Keep every part of the model revisable in light of new evidence, changed circumstances, and the subject's corrections. The ambition is whole-person; the claim is never completeness.

- Infer from repeated choices, behavior, language, tradeoffs, and evolution across time.
- Preserve contradictions and live tensions instead of forcing one coherent story.
- Separate the subject's own voice from quotations, meeting notes, collaborators, organizational norms, and AI-generated material.
- Weight costly behavior and repeated decisions above self-description.
- Date the model. People and priorities change.
- Make confidence, scope, uncertainty, and plausible alternative readings legible in the output itself.
- Avoid diagnoses and unsupported sensitive-attribute inference.
- Never use the result to impersonate the subject deceptively or take consequential external actions in their name.

## Default output

Produce one new Markdown document unless the user requests another format. Use a descriptive filename such as `<person>-master-bootstrap.md`. Return its full path.

Scale the document to the evidence. For a rich longitudinal corpus with several independent source strata, target roughly 4,000–8,000 useful words. For a small corpus—roughly fewer than 2,000 source words or fewer than three independent source strata—prefer roughly 1,500–3,000 words. These ranges are orientation and ceilings, not quotas. Never manufacture breadth to meet a length target.

The document must stand alone. Define local jargon, projects, relationships, dates, and source limitations so a reader does not need the original corpus.

Open with a prominent epistemic-status block stating that the document is partial, source-bounded, dated, and revisable. Do not bury this only in methodology or endnotes.

## Workflow

### 1. Establish scope without slowing the work

Use the user's supplied corpus and any local sources they explicitly place in scope. Make reasonable assumptions about output location and format.

Ask only when a missing choice would materially change the result, such as:

- the corpus is unavailable;
- the subject is ambiguous;
- the user has not authorized access to a proposed private source;
- the output is meant for a public audience and privacy boundaries are unclear.

Do not browse for more personal information by default. Use the web only when the user asks, when a supplied URL must be opened, or when a time-sensitive public fact needs verification. Label web-derived evidence separately from the supplied corpus.

Use format-specific skills when needed to read PDFs, Word files, spreadsheets, slides, images, audio, or video. Transcribe or extract faithfully before interpreting.

### 2. Inventory the corpus

Read [references/evidence-method.md](references/evidence-method.md) completely before analyzing sources.

Build a source map before drafting. Record:

- source type and path;
- date range;
- likely author or speaker;
- whether it is private capture, polished self-presentation, observed behavior, third-party description, or institutional material;
- signal strengths and obvious biases;
- temporal relevance.

For repositories, inspect more than prose. Use contributor identity, authored plans, commit history, code ownership, current work, tests, incidents, and operational artifacts. Do not attribute a repository-wide norm to the subject without authorship or repeated adoption evidence.

For notes, distinguish the subject's thoughts from what another person said. Meeting and interview notes often switch speakers without explicit markup.

For messages and email, distinguish drafts, sent messages, quoted text, forwarded material, and the other participant's voice.

### 3. Sample broadly, then pursue signal

Cover the corpus across time, context, and artifact type before going deep on any one theme.

For a large corpus:

1. Index filenames, dates, authors, headings, and recurring terms.
2. Read representative material from early, middle, and recent periods.
3. Identify recurring decisions, metaphors, values, conflicts, and changes.
4. Read the highest-signal artifacts in full.
5. Continue until additional sources mostly reinforce known patterns or reveal a meaningful contradiction.

Do not claim exhaustive reading when sampling. State the coverage honestly.

Optional subagents may summarize bounded source strata for very large corpora. Give each subagent only its assigned artifacts and require paths, dates, speaker attribution, candidate patterns, counterevidence, and confidence. The main agent must inspect high-weight sources itself and owns the synthesis.

### 4. Build an evidence ledger

Keep a scratch ledger for candidate claims. Each claim should track:

- the proposed pattern;
- supporting sources across contexts;
- counterevidence or exceptions;
- plausible alternative explanations;
- whether evidence is explicit, behavioral, linguistic, relational, or temporal;
- evidentiary support and scope of generalization;
- current, historical, or unresolved status.

Do not make the ledger the final deliverable unless the user asks for it.

Use these default labels:

- **Well-supported observation:** explicit and repeated, or behaviorally demonstrated with little material counterevidence.
- **Supported inference:** recurring or cross-context evidence supports the claim, but an interpretive step remains.
- **Live question:** evidence shows tension, change, or unresolved context rather than a stable pattern.
- **Tentative hypothesis:** plausible but narrow or weakly supported; usually omit from the executive model.

These labels describe evidentiary support for a bounded claim. They do not establish a fixed trait, reveal an essential identity, prove a motive, or guarantee future behavior. State scope separately when a pattern may not generalize—for example, “well-supported in high-stakes technical work; unknown in intimate relationships.” Omit unsupported claims.

### 5. Model the whole person

Investigate every dimension for which the corpus has real evidence:

- identity, biography, and trajectory;
- roles, commitments, and present constraints;
- worldview and model of how the world works;
- values and moral intuitions;
- taste, aesthetics, humor, and aversions;
- motivations, incentives, and sources of meaning;
- decision-making and epistemic habits;
- work, craft, learning, and creative practice;
- communication and writing style by audience;
- collaboration, leadership, conflict, and trust;
- relationships to technology, money, status, risk, time, place, institutions, and community;
- routines and operating patterns;
- recurring tensions, shadow patterns, and failure modes;
- evolution over time;
- topics the corpus cannot support.

Work may dominate the evidence. Do not mistake work for the whole person. Say when the corpus supports only a work-heavy model, and avoid inventing private-life conclusions to create balance.

### 6. Separate four layers

Keep these analytically distinct:

1. **Facts:** names, dates, roles, projects, places, events.
2. **Stated beliefs:** what the subject says they value or believe.
3. **Revealed patterns:** what repeated decisions and costly actions suggest.
4. **Speculation:** plausible hypotheses that remain weak or unresolved.

When stated belief and revealed behavior conflict, preserve both. Consider audience, timing, constraint, aspiration, and change before declaring hypocrisy.

### 7. Draft the standalone document

Read [references/output-blueprint.md](references/output-blueprint.md) completely before drafting.

Choose sections based on evidence rather than filling a rigid template. A strong document usually includes:

- usage and calibration notes;
- a visible epistemic-status block and revision date or trigger;
- an executive model;
- identity and trajectory;
- current life and commitments;
- worldview, values, and recurring mental models;
- sensibilities and taste;
- decision, work, and learning style;
- communication and relationship patterns;
- tensions, counterweights, and failure modes;
- a practical operating manual;
- a ready-to-use proxy charter;
- what not to infer;
- model limits, plausible alternative readings, and revision hooks;
- source basis and as-of date.

Keep sensitive or potentially harmful claims out unless they are explicit, relevant, and necessary. Do not infer protected or highly sensitive traits from proxies, aesthetics, affiliations, or omissions.

### 8. Verify the document

Before delivery, run a claim audit:

- Can every important factual claim be traced to the corpus?
- Are quotations and other speakers correctly attributed?
- Did one vivid artifact dominate the synthesis?
- Are current and historical views separated?
- Are institutional norms mislabeled as personal traits?
- Are contradictions preserved?
- Does the document cover non-work dimensions only where evidence supports them?
- Are confidence labels honest?
- Does confidence describe evidentiary support and scope rather than certainty about identity?
- Is the same insight repeated across worldview, values, tensions, and operating-manual sections? Consolidate it unless each appearance adds distinct predictive value.
- Does the proxy charter include non-impersonation and authority limits?
- Could any sentence be read as an essential or definitive claim about who the subject is? Rewrite it as an observed pattern, bounded inference, or live question.
- Does the document make clear that the real person's current words, choices, and corrections outrank proxy predictions?
- Could a skim reader or copied excerpt reasonably mistake the document for a canonical identity record?
- Would the subject recognize both their aspirations and their less flattering patterns?
- Could a stranger use the document without the source corpus?

Inspect the final file, confirm it is the requested format, and return the full path.

## Quality bar

A weak result is a biography plus generic strengths. A strong result explains:

- what the subject repeatedly notices;
- what they optimize for and what they are willing to pay for;
- how they decide under uncertainty;
- how their public and private voices differ;
- what kinds of people, systems, environments, or ideas attract and repel them;
- which tensions should remain open;
- where a proxy would predict them poorly;
- how the model changed over time;
- which conclusions are well-supported within the corpus and which are tacit, tentative, or context-bound.

Prefer precise behavioral language over flattering abstractions. “Repeatedly stages risky migrations with shadow reads and rollback gates” is better than “cares about quality.” “Returns to handmade personal web artifacts across several years” is better than “is creative.”

## Prohibited shortcuts

- Do not produce MBTI, Enneagram, Big Five, or an archetype unless the user explicitly requests it.
- Do not diagnose mental health, neurotype, attachment style, or pathology.
- Do not infer political, religious, sexual, medical, racial, or other sensitive identity from indirect evidence.
- Do not equate polished self-description with demonstrated behavior.
- Do not treat frequency alone as importance; boilerplate and recurring logistics can dominate counts.
- Do not confuse the loudest domain in the corpus with the whole person.
- Do not turn every contradiction into a synthesis. Some contradictions are real.
- Do not imitate typos, private harshness, or confidential details in an external-facing proxy voice.
- Do not pad thin evidence with universal personality language.
- Do not use the model to tell the subject who they “really are,” settle their motives, or override their present choices.
- Do not publish raw private paths, contact details, secrets, or third-party personal data unless the user explicitly wants them in the output.
