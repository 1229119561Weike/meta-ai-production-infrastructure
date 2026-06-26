# AI Workflow Assetization Method

AI Workflow Assetization is a method for turning one-off AI experiments into reusable production assets.

## Core principle

Do not stop at the output. Extract the system behind the output.

A good AI run should leave behind at least one reusable asset:

- a workflow
- a template
- a skill
- a memory card
- a checklist
- a proof gate
- an example
- an owner boundary

## The 7-step loop

### 1. Explore

Start with a real task. Avoid toy examples. The task should have a concrete output, user, or business goal.

Examples:

- create a short-drama episode
- draft and validate a Reddit growth post
- turn a product page into UGC video prompts
- research a market trend
- fix a recurring code issue

### 2. Extract

After the run, identify what was reusable.

Ask:

- Which prompts worked?
- Which steps were repeated?
- Which decisions were non-obvious?
- Which mistakes should be prevented next time?
- Which files or templates should survive?
- Which quality checks mattered?

### 3. Standardize

Turn the messy run into a stable sequence.

A standardized workflow should define:

- inputs
- outputs
- roles
- steps
- quality gates
- proof requirements
- stop conditions

### 4. Package

Save the standardized workflow as durable assets.

Recommended package:

```text
workflow.md
input-template.md
output-template.md
quality-checklist.md
example/
memory-notes.md
proof-requirements.md
```

### 5. Run again

Use the package on a second task. If it only works once, it is not a reusable system yet.

### 6. Verify

Completion must be proven, not assumed.

Proof can include:

- generated files
- public URLs
- screenshots
- test results
- accepted pull requests
- published posts
- user approval
- payment or delivery records

### 7. Improve

Feed the result back into the package.

Update:

- templates when inputs change
- checklists when failures appear
- memory when a decision becomes stable
- examples when better proof exists
- workflows when a step can be removed or automated

## Asset types

### Workflow

The repeatable sequence of work.

### Template

A reusable input or output structure.

### Skill

An execution method that an agent or operator can reuse.

### Memory

A non-obvious rule, decision, constraint, or lesson.

### Checklist

A gate that prevents low-quality or risky outputs.

### Example

A real completed case that proves the method works.

### Department

An owner boundary for recurring work.

### Proof

Evidence that the output became reality.

## Maturity levels

| Level | Description |
|---|---|
| 0 | One-off prompt |
| 1 | Saved prompt |
| 2 | Repeatable template |
| 3 | Workflow with checklist |
| 4 | Workflow with examples and proof gates |
| 5 | Owned operating system with memory, skills, tasks, assets, and feedback loops |

## Matrix fit

Matrix is a natural environment for this method because it already models AI work as an Agent Company: departments, skills, memory, tasks, assets, integrations, payments, dashboards, and proof.

Learn more: https://matrix.build
