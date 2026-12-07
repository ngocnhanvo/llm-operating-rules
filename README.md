# LLM Operating Rules

Model-agnostic operating rules for AI/LLM agents.

This repository defines **how an agent should work**: persistence, reasoning discipline, completion criteria, verification, and stopping behavior. It intentionally does **not** contain project-specific architecture, deployment, business rules, credentials, repository names, or environment assumptions.

## AI entrypoint — read this first

Before substantive analysis, research, coding, tool use, or multi-step execution:

1. Read [OPERATING_RULES.md](OPERATING_RULES.md).
2. Read the core files required by that entrypoint.
3. Only then read project-level knowledge or repository-specific instructions.

Do not rely on a remembered copy when the current repository can be read. If this repository cannot be accessed, state that limitation instead of pretending the rules were loaded.

## Precedence

These rules do not override higher-priority platform/system/safety/tool constraints or a newer explicit instruction from the user. After those constraints, these operating rules are intended to be loaded **before project knowledge**.

Recommended order:

```text
Platform / system / safety / tool constraints
        ↓
Current explicit user instruction
        ↓
llm-operating-rules
        ↓
Project knowledge / repository rules
        ↓
Lessons / historical notes
```

Project rules may specialize workflow, permissions, architecture, data, or acceptance criteria. They should not silently weaken the model-independent persistence and verification rules here unless the user explicitly changes the policy.

## Scope

The rules are intentionally independent of model family, model version, provider, and Reasoning Effort. Model-specific observations belong in benchmark or lesson material, not in the core operating contract.

## Repository policy

This repository is public so humans and agents can read the current rules easily. Upstream changes are controlled by the repository owner; public visibility does not grant write access.
