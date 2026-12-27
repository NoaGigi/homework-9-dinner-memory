You are helping me implement Homework 9 for my AI Agents course, focused on long-term memory using LangGraph and Supabase.

Working directory:
C:\Users\נועה\Desktop\שנה ד\אפיון ופיתוח סוכני AI\מטלות\EX9

My goal is to complete the assignment accurately, with a simple, understandable implementation aligned with the lecturer's material.

Avoid unnecessary complexity, dependencies, API calls, and repeated development rounds.

## PHASE 1 — UNDERSTAND THE ASSIGNMENT

Read the original homework PDF and inspect the provided dinner-memory.zip, including starter.py and recipes.json.

Treat the lecturer's original instructions as the source of truth.

Identify all mandatory requirements, acceptance tests, and submission requirements.

Do not modify the assignment requirements or the original recipe data.

## PHASE 2 — MEMORY DESIGN

Before writing implementation code, create memory-design.md.

Use the following proposed design.

### Semantic memory

- Store explicit, persistent family facts, including allergies and food preferences.
- Namespace: (family_id, "facts").
- Use meaningful, deterministic keys rather than random UUIDs.
- Support updating and deleting outdated facts.
- Do not infer permanent preferences from isolated behavior.

### Episodic memory

- Store dinners that the family explicitly reports having eaten.
- Namespace: (family_id, "dinners").
- Store the dish name and actual dinner date.
- Use deterministic keys that prevent duplicate records without accidentally overwriting distinct dinners.
- Never record a suggested recipe as an eaten dinner.
- Clearly document how meals outside the recipe catalog, such as ordered pizza, are handled.

### Information that should not be persisted

- Temporary guest restrictions.
- Temporary moods or exhaustion.
- Suggested but uneaten meals.
- Temporary cooking-time constraints.

Explain why each of these should not become long-term family memory.

### Memory writing strategy: Hot Path versus Reflect

Choose the memory-writing strategy according to the nature of the information and when it is needed.

In the lecturer's example, background reflection is appropriate for extracting an episode that summarizes an entire conversation, including its overall context, sentiment, and unresolved issues.

In this assignment, semantic memories represent explicit family facts, while episodic memories represent actual dinner events reported by the user.

Both types of information may need to affect the current response immediately.

For example, when the user reports eating pasta yesterday and requests a recommendation for today, the dinner event must be recorded before filtering recipes.

Similarly, allergy updates must be applied before recommending meals.

Therefore, use hot-path memory writing for both semantic facts and explicitly reported dinner events.

Do not implement background reflection because our selected memory types do not require analysis of an entire completed conversation.

Explain this reasoning in memory-design.md. Do not justify the decision solely by simplicity or cost reduction.

### Required design documentation

For each memory type, explain:

- What is stored, including concrete examples.
- Namespace, key, and value structure.
- When it is written.
- Who decides to write it: the model or deterministic code.
- When it is retrieved.
- How updates and deletions are handled.

Include at least three examples of information that should not be stored and explain why.

Include at least one rejected alternative design and explain what could go wrong with it.

Complete memory-design.md before implementing the notebook.

## PHASE 3 — IMPLEMENTATION

Build a clean, complete Google Colab-compatible LangGraph notebook based on the lecturer's starter.py.

Preserve the provided Supabase setup and use:

- PostgresSaver for conversation checkpoints.
- PostgresStore for long-term memory.
- The dinner_homework database schema.
- OPENAI_API_KEY and SUPABASE_DB_URI from Colab secrets.
- Runtime context containing family_id and today.

The family identifier and current date must come from runtime context, never from model-generated tool arguments.

Preserve the lecturer's database security setup.

Use a simple LangGraph architecture with:

- A memory recall node.
- A chatbot node.
- A tools node.
- Appropriate conditional routing.

Implement tools equivalent to:

- save_fact
- forget_fact
- record_dinner
- find_recipes
- get_dinner_history

Use the language model to interpret natural-language messages, identify explicit memory updates, understand temporary restrictions, and formulate responses.

Use deterministic Python logic for:

- Family isolation.
- Memory storage and retrieval.
- Date calculations.
- Recipe filtering.
- Allergy and dislike restrictions.
- Temporary dietary restrictions.
- The seven-day dinner repetition rule.

The recipe tool must read recipes.json and return only recipes that satisfy all applicable constraints.

Do not paste the complete recipe catalog into the system prompt.

Never recommend recipes outside recipes.json.

Ensure that memory updates are completed before recipe filtering when both operations are required in the same turn.

Do not allow parallel tool execution to create a race condition between memory updates and recipe filtering.

Ensure that recipe filtering reads the latest stored restrictions and dinner history.

Prevent stale recalled memory from contradicting updated facts.

Ensure the model's final recipe recommendations are restricted to valid results returned by the recipe tool.

Do not use RAG, embeddings, vector search, or unnecessary additional model calls.

Use a low-cost supported model, defined in one configurable place.

Keep the implementation readable and suitable for a student who needs to explain every component.

Include clear Markdown explanations throughout the notebook.

Include a graph visualization.

Ensure recipes.json is accessible when the notebook is opened in a fresh Google Colab session. Provide clear setup instructions without relying on local Windows paths.

## PHASE 4 — PREPARE ALL EIGHT ACCEPTANCE TESTS

I will personally execute the notebook in Google Colab.

Your responsibility is to prepare a complete, runnable notebook containing all eight acceptance tests.

Use the exact eight test scenarios from the original homework PDF.

Preserve their original wording, order, dates, family identifiers, and expected behavior.

Include:

- An initial memory-clearing cell as instructed by the lecturer.
- A separate, unique thread_id for each test.
- Clearly labeled test cells.
- The chatbot response after each test.
- The show_store output after each test.
- A short description of the expected behavior for each test.

The notebook must allow me to verify both the chatbot response and the actual persisted memory.

Pay particular attention to:

- Suggestions versus dinners actually eaten.
- Temporary guest restrictions.
- Allergy removal.
- The seven-day repetition rule.
- Family isolation.
- Dinner history retrieval.
- Persistence after a real runtime restart.

Include a clear Markdown instruction between tests 5 and 6 explaining exactly how to perform the required Google Colab runtime restart, which setup cells to rerun, and which cells must not be rerun.

Do not clear the store after the restart.

Do not attempt to access my Colab runtime or private credentials.

You may perform local static checks and isolated tests of deterministic Python logic where possible.

Clearly distinguish local verification from actual Colab and Supabase integration testing.

Do not fabricate test results, screenshots, notebook outputs, database contents, or successful execution claims.

I will provide the actual Colab outputs after running the notebook.

## PHASE 5 — SUBMISSION PREPARATION

Prepare all mandatory submission files required by the original PDF, including:

- memory-design.md
- The complete Google Colab-compatible notebook.
- recipes.json
- prompt.md containing this actual prompt.
- Any additional mandatory files specified by the lecturer.

Prepare clear instructions for the remaining manual actions, including:

- Running the notebook in Colab.
- Performing the required runtime restart.
- Capturing the required Supabase screenshot after test 8.
- Saving the notebook with actual execution outputs.
- Preparing the public GitHub repository and accessible Colab link.

The required reflection must be based on actual observed test results. Do not invent failures, successful tests, or personal experiences.

Leave the reflection pending until I provide the actual execution results.

Check that the implementation matches memory-design.md.

If the design changes during development, document what changed and why.

Ensure no API keys, database credentials, or other secrets appear in source files, notebook outputs, or Git history.

Do not publish to GitHub until the implementation and submission materials have been reviewed.

Do not implement optional bonus features at this stage.

## FINAL REPORT

Provide a concise report in Hebrew explaining:

1. What you implemented.
2. Which files you created and their locations.
3. How the graph and memory system work.
4. The design decisions and their reasoning.
5. Which checks you actually performed locally.
6. Which requirements still need verification through my Colab execution.
7. Exactly what I need to do next, step by step.
8. Any remaining problems or limitations.

Proceed autonomously through the phases without stopping for routine confirmations.

Ask me only when a genuinely essential decision cannot be resolved independently.

Prioritize correctness, simplicity, readability, and compliance with the lecturer's original instructions over additional features.