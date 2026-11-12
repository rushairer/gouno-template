# Project Documentation

This directory is inherited by projects bootstrapped from the **official Gouno default template**. It replaces the old empty `doc/.gitkeep` placeholder. **Use this single `docs/` tree** for a project's current architecture, API contracts, operations guides and retained historical ADRs.

## Architecture ownership

The default template chooses **Flat Layered** project organization (`internal/domain`, `internal/repository`, `internal/service`, etc.), Gin, Cobra and Viper. These are project/template choices, **not** Gouno Core requirements. A generated project may adopt other conventions after deliberate migration.

- [Project README](../README.md) describes the actual default template and getting started.
- [Project engineering contract](../AGENTS.md) is the inherited code/Codegen policy.
- [Gouno Core Codegen v1 normative specification](https://github.com/rushairer/gouno/blob/main/docs/codegen-template-spec.md) owns the schema; the project's `.gouno/codegen.yaml` owns concrete generator commands.
- [Gouno CLI bootstrap contract](https://github.com/rushairer/gouno-cli/blob/main/docs/project-template-contract.md) owns template copy/render behavior.

## Maintenance

Write new documentation under `docs/` only, and keep README links up to date. Check implementation, manifest, tests and current deployment configs before declaring a task unfinished. Keep dated incident/ADR/release evidence, but distinguish historical status from present-tense TODOs. Do not create a second `doc/` folder or duplicate externally owned specifications.
