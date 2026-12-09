# Shared Copilot

A shared repository for Copilot agents, skills, and related instructions and resources. Its purpose is to maintain these components in one place and make them reusable across projects.

## Contents

- **Agents** — specialized roles with a defined area of responsibility and workflow.
- **Skills** — reusable instructions and supporting materials for specific tasks.
- **Related resources** — shared instructions, templates, examples, and configuration used by agents and skills.
- **Prompt evaluation criteria** — definitions and scoring guidance in [`docs/prompt-evaluation-criteria.md`](docs/prompt-evaluation-criteria.md).

## Organization

Components are grouped by type to make them easy to discover and use. For example:

```text
.
├── agents/       # Agent definitions
├── skills/       # Skill definitions and their resources
├── instructions/ # Shared instructions
└── templates/    # Templates and examples
```

The structure can grow as needed. Each component should include the files it requires and clear usage instructions.

## Adding a component

1. Place the agent, skill, or resource in the appropriate directory.
2. Give it a descriptive name and state its purpose clearly.
3. Document how to use it, its inputs, and the expected result.
4. Keep shared instructions in one place instead of duplicating them across components.

## Maintenance

Changes to this repository may affect more than one project. Keep components self-contained, consistent with shared instructions, and up to date with how they are used.

## Using this repository as a Git submodule

Use this repository as a shared source of truth from another project:

```bash
git submodule add https://github.com/martinslavov/shared-copilot.git .github/shared-copilot
git submodule update --init --recursive
```

For the first clone of a repository that already contains this submodule, use:

```bash
git clone --recurse-submodules <repository-url>
```

If cloned without it, run:

```bash
git submodule update --init --recursive
```

### What `git submodule update --init --recursive` does

- **`update`** checks out each submodule to the exact commit recorded in the parent repository.
- **`--init`** initializes submodules that are listed in `.gitmodules` but are not yet initialized locally.
- **`--recursive`** applies the same behavior to nested submodules (submodules inside submodules).

Together, this guarantees that everyone gets the exact same version of shared assets.

### How to use agents and skills only from `shared-copilot`

In the consuming project:

1. Keep agents and skills only in the submodule path (for example `.github/shared-copilot/.github/agents` and `.github/shared-copilot/.github/skills`).
2. Do not copy these definitions into the consuming repository.
3. Reference and use only the assets from the submodule path as the canonical source.

This keeps behavior consistent across projects and avoids drift.

### Contribution policy

If someone wants to change agents, skills, or shared instructions, they must contribute those changes in the `martinslavov/shared-copilot` repository.  
Consumer repositories should only update the submodule pointer to adopt newer shared versions.

### Setup automation via agent/skill

This repository now includes a dedicated setup automation pair:

- **Agent:** `Shared Copilot Submodule Configurator`
- **Skill:** `shared-copilot-submodule-setup`

Use prompt examples like:

```text
conf the shared-copilot-project
```

or

```text
configure this repository to use shared-copilot as submodule
```

The agent/skill will add or sync the submodule, run initialization, and enforce the shared usage/contribution policy in the consuming repository.

## Branching and merge policy

Direct commits to `main` are not allowed. All changes must go through a pull request from a feature branch.

### Required branch format

Create branches with this format:

```text
feature/<branch-name>
```

Example:

```bash
git checkout -b feature/update-submodule-docs
```

### Merge flow

1. Create a `feature/*` branch.
2. Push the branch and open a PR to `main`.
3. Merge only through PR after checks/review.

This repository includes a PR check that fails when the source branch does not start with `feature/`.
