# SmartShelf Analytics — Agent Engineering Guide

This file contains operational instructions for AI coding agents and automated contributors working in this repository. It is intentionally separate from `SmartShelf_Analytics_Master_Project_Plan.md`, which remains the human-facing product and delivery source of truth.

## 1. Source of truth

Before implementing a task:
1. Read `README.md` for setup and project overview.
2. Read `SmartShelf_Analytics_Master_Project_Plan.md` for product intent, phase scope, requirements, and acceptance criteria.
3. Read the relevant architecture decision records (ADRs), specifications, and issue.
4. Follow this file for repository workflow and implementation discipline.

If instructions conflict, do not silently choose. Identify the conflict and ask for clarification or propose an ADR.

## 2. Work incrementally

- Implement only the scope of the assigned issue.
- Do not build future phases speculatively.
- Do not refactor unrelated modules unless required for correctness.
- Break large tasks into reviewable steps.
- Before coding, summarize the intended change, files/modules affected, assumptions, and tests.
- If required information is missing, identify the gap instead of inventing product requirements.

## 3. Engineering principles

- Prefer simple, modular, readable implementations.
- Keep data, analytics, mathematical modelling, optimization, simulation, API, persistence, and UI concerns separated.
- Keep solver-specific implementation behind an optimization interface.
- Do not expose solver-specific objects directly to frontend or API contracts.
- Use explicit types and schemas at module boundaries.
- Validate inputs at system boundaries.
- Handle errors explicitly; never disguise infeasibility or solver failure as a successful result.
- Avoid unnecessary dependencies and premature abstractions.
- Do not add credentials, private data, or unlicensed datasets to the repository.

## 4. Mathematical modelling and optimization rules

For every mathematical model:
- Provide a written specification or update the existing one.
- Define notation, units, parameters, variables, assumptions, valid ranges, and limitations.
- Distinguish parameters, decision variables, state variables, and outputs.
- Add deterministic tests, including small hand-verifiable examples.
- Check dimensional consistency and boundary conditions.
- Do not infer causality from correlation or market basket association rules.

For every optimization formulation:
- State the decision problem, index sets, parameters, decision variables, objective(s), and constraints.
- Distinguish hard constraints from soft preferences.
- Validate inputs before solving.
- Independently validate returned solutions against hard constraints.
- Preserve solver status: optimal, feasible/time-limited, infeasible, unbounded, invalid input, or solver error as applicable.
- Never label a time-limited feasible solution as optimal.
- Record solver name/version, configuration, runtime, objective value, and bounds/gap where available.
- Include infeasible and degenerate test cases.
- Compare against a simple baseline or heuristic where practical.
- Keep assumptions and objective weights visible and configurable.

## 5. Simulation and analytical integrity

- Make random seeds explicit and reproducible.
- Store model version and scenario configuration with run results.
- Use comparable random streams when comparing scenarios where appropriate.
- Report repeated-run variability for stochastic results.
- Label observed, derived, synthetic, modelled, optimized, and simulated values distinctly.
- Never present simulated outcomes as guaranteed real-world impact.
- Do not describe association rules as causal effects or direct purchase probabilities.

## 6. Data and privacy

- Document dataset source, licence, extraction date, transformations, and limitations.
- Do not commit personally identifiable customer data.
- Do not fabricate missing values without an explicit, labelled synthetic-data policy.
- Add schema and data-quality validation.
- Keep raw data, derived data, and generated simulation outputs distinguishable.

## 7. Testing and quality

For each issue:
- Add or update unit tests.
- Add integration tests when module boundaries or data contracts change.
- Run relevant tests, linting, type checks, and build commands.
- Report commands run and their results.
- Do not claim tests passed if they were not executed.
- Update documentation and examples when behavior changes.

## 8. Git and pull request discipline

- Use focused branches and commits.
- Keep diffs scoped to the issue.
- Do not commit build outputs, secrets, local environment files, or large raw datasets.
- Include a concise PR summary, rationale, tests, limitations, and screenshots where UI changes warrant them.
- Link the relevant issue and identify any ADR updates.

## 9. Completion report

At the end of a task, report:
1. What changed.
2. Important design or modelling decisions.
3. Files/modules affected.
4. Tests and commands executed, with results.
5. Known limitations or follow-up work.
6. Whether the issue's acceptance criteria are satisfied.
