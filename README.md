# Loop-Engineering

## Loop Forge — design the loop before you run it

**Try it here → [Loop Forge (Claude Artifact)](https://claude.ai/public/artifacts/221a525b-8083-4c5d-bc88-540b887e1a1e)**

Loop Forge is an interactive thinking tool for brainstorming and designing the
agent loops you need for a task — *before* you burn tokens running one.

Instead of hand-prompting an AI agent over and over, you describe the work
once in a structured form. Loop Forge assembles it live into a runnable loop
spec (`LOOP.md`) that you can paste straight into Claude Code, Codex, or any
agent CLI.

It builds on the agent-loop pattern popularized by [Addy Osmani](https://addyosmani.com/blog/ai-loop/),
[Anthropic's agent research](https://www.anthropic.com/engineering/building-effective-agents), and the Ralph technique.

### How it works

The form walks you through the pieces every good loop needs. Fill the left
side; the loop spec on the right updates live with a **readiness score** so
you can see how complete your spec is.

| Section | What you define |
|---|---|
| **01 — The main idea** *(required)* | The one outcome the loop exists to produce, plus the context the agent needs (stack, repo, constraints). Osmani: a loop is "a recursive goal where you define a purpose and the AI iterates until complete." Vague goals make wandering loops — be concrete. |
| **02 — Support tasks** | The steps the loop works through each pass, in priority order. Anthropic found agents fail when they one-shot everything — so the loop does **one item at a time**. List tasks the way you'd brief a new hire. |
| **Definition of done** | A *programmatic* stop condition — the loop stops only when this check passes, not when the model "feels" finished. |
| **Verifier** | A separate checker agent (a different model if possible) that reviews the work against your definition of done. |
| **Guardrails** | Hard limits that keep the loop safe: `max_iterations` (a hard stop), `stop_if_no_progress_for` (recommended), and `forbidden` rules — e.g. *never edit or delete tests to make them pass*. |

### The output: `LOOP.md`

The generated spec looks like this:

```markdown
# LOOP.md — agent loop spec
# target: Claude Code

GOAL
  <what should exist when this is done>

TASKS  # work one at a time, in order
  <your support tasks>

DEFINITION_OF_DONE (programmatic)
  stop only when: <checkable condition>

VERIFIER
  separate checker agent — different model if possible
  reviews against: <your definition of done>

GUARDRAILS
  max_iterations: <hard stop>
  stop_if_no_progress_for: <recommended>
  forbidden:
    - never edit or delete tests to make them pass
```

### Why use it

- **A thinking tool first.** Filling the form forces you to answer the
  questions that make or break an autonomous loop: what does "done" mean,
  how is it checked, and what must the agent never do?
- **One brief instead of many prompts.** Describe the work once; the agent
  iterates until the definition of done passes.
- **Portable.** The spec is plain markdown — copy it into Claude Code,
  Codex, or any agent CLI.
