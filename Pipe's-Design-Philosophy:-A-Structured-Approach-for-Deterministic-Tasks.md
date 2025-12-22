## Assumptions: Target Domain and Users

This design philosophy is based on the following premises:

- **Target Domain**: Deterministic tasks, such as coding.
- **Target Users**: Engineers with clear intentions.
  - They can clearly envision "what needs to be done."
  - They do not offload interface or endpoint design entirely to APIs.
  - They understand that LLMs are tools, not magic.

Usage scenarios where tasks are blindly offloaded without clear intent are not considered. In such cases, whether using **pipe** or "Vibe Coding," retries would be inevitable.

## The Essence of LLMs: Understanding as Translation Machines

LLMs are fundamentally translation machines. This is evident from the origins of Transformer models; what we perceive as conversation is merely tracing responses provided through instruction tuning.

Crucially, in cases where "I don't know" would be the better response, LLMs often lie. This is not malice; it is simply because RLHF rewards providing an answer more highly than silence.

If no similar response is found, LLMs combine vast data—trillions of tokens—to fabricate a plausible answer. Most of what we call hallucinations stem from this mechanism.

The root cause of hallucinations is **knowledge gaps**:

- Information not in the training data.
- Areas with high uncertainty.
- New information post-cutoff date.
- Mismatch between temperature settings and reward design.

In deterministic tasks, it is crucial to prevent these knowledge gaps from forming.

## Structural Issues with RAG

### 1. Loss of Context Due to Chunking

Many articles recommend RAG for retrieving similar answers, but is that truly the solution? RAG-based information retrieval inevitably involves chunking.

Consider this: In HTML, if there is a description like `<span>YYYY is</span>` within a context of `In the case of XXXX`, it is easy to imagine an LLM extracting only the content within the `<span>` tag.

Even for file reading, many tools limit intake to about 250 lines to control token costs. But what if the prerequisite is on line 250 and the required action is on line 251? Without considering the surrounding context, prerequisites can easily be lost.

### 2. Waste of Inference Time

We must not forget that RAG supplementation comes with two costs.

The first is the **waste of inference time**. What LLMs do is exploration. Think of parameter count as "visibility" and "action points" in a simulation game. When LLMs retrieve information via RAG, they are forced to expend these action points to scrutinize information within a limited time.

In other words, **the time budget for inference is sacrificed for RAG**.

Recent research, such as OpenAI's o1, shows that increasing inference time improves performance. Therefore, shouldn't the costs spent on RAG's search steps be redirected to deeper thinking (Chain of Thought / Reasoning)?

### 3. Context Window Saturation and Hidden Costs

The second is **context window saturation**. Information collected via RAG becomes voluminous. This data accumulates in the context window, and as it fills up, the space available for inference decreases.

**Empirical Evidence**: Using tools like Claude Code reveals that even with visible information at a few thousand tokens—or at most 20,000—compaction (automatic summarization) kicks in. This indicates a significant accumulation of invisible tokens.

RAG consumes about 10-20 times more tokens than what is visible to us. This hidden massive consumption drastically degrades the Signal-to-Noise Ratio (SNR), diluting the model's attention and triggering compaction.

### 4. Opacity Makes Improvement Difficult

RAG's most serious problem is **opacity**:

- What was searched?
- Which chunks were retrieved?
- Which information was used?

Everything is hidden, and users see only the results. Even in failure, there are no clues for improvement. This turns engineering into a game of chance.

## Pipe's Structured Approach

### 1. Eliminating Knowledge Gaps with Pre-Defined Dictionaries

Given the above, for cases seeking deterministic outputs, I believe it is vital to **provide dictionaries in advance that lead to those outputs**.

To prevent LLMs from producing plausible but incorrect outputs, we must avoid creating knowledge gaps. Furthermore, smaller contexts improve inference efficiency and reduce divergence.

**Context Minimization Strategy**:

- Break tasks into subtasks to keep required dictionaries small for each.
- Small contexts = Maximize space for inference.
- Dictionary deficiencies are issues in task design (the engineer's responsibility).

This is a microservices-like approach: Divide large problems into small parts, have clear responsibilities for each, and integrate them systematically.

### 2. Transparency and Continuous Refinement

Existing tools make this hard to achieve. Preparing multiple rule files is easy, but manually providing them per task is tedious. Since loading dictionaries directly into the prompt is most effective, endless copy-pasting is painful.

**Pipe visualizes the information retrieval flow**:

- It discloses exactly what information was retrieved without hiding it.
- This enables the **refinement** of dictionaries.
- It allows engineers to continuously improve the system.

This is the fundamental difference from RAG. RAG is a black box; **pipe** provides transparency.

### 3. Planned Workflow

**Pipe** is the tool I created for myself to automatically provide such dictionaries (roles or procedures) according to a plan, while freely assembling workflows via agents or the CLI.

## Metaphor: Precise Intake from a Massive Dam

Think of an LLM as a massive dam holding trillions of tokens of knowledge. The tokens a specialist encounters in a lifetime are in the tens of billions. The information lying there is billions of times greater than what is needed for a specific output.

Prompting is like drilling a hole in that dam to get water. RAG is like setting explosives inside the hole, easily causing breaches and muddy outflows.

**By drilling multiple small, precise holes, we obtain water stably.**
This structural approach draws out the maximum efficiency and accuracy from LLMs—which are essentially translation machines—by enforcing **Deterministic Lookup** (Reverse Lookup) into injected dictionaries, rather than relying on **Probabilistic Guessing** (Inference).

## Scope of Application and Limitations

This design philosophy is most effective **for deterministic tasks (e.g., coding) used by engineers with clear intentions**.

It is not suitable for:

- Exploratory tasks (where "what to do" is unclear).
- Handling dynamically changing information sources.
- New domains that cannot be defined in a dictionary beforehand.
- "Offloading" style usage.

**Pipe** is not a universal tool but one optimized for a specific niche.
To be precise, it is less a "tool" and more a foundation for those—**specifically myself**—who want to build a factory by stacking small, deterministic workflows.
