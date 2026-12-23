# SmartShelf Analytics — Master Project Plan

**Document:** Master Project Plan and Delivery Roadmap  
**Product:** SmartShelf Analytics  
**Repository:** `smartshelf-analytics-platform`  
**Version:** 2.0  
**Status:** Planning baseline — modelling and optimization requirements defined  
**Last updated:** 24 December 2026

## 1. Purpose

This document is the human-facing source of truth for SmartShelf Analytics: its product scope, delivery sequence, analytical methodology, mathematical modelling and operations research requirements, architecture direction, deliverables, and acceptance gates.

Use it as:
- The primary product and project planning reference.
- The basis for GitHub milestones, epics, issues, and release criteria.
- A record of scope, assumptions, and decisions.
- A progress and acceptance checklist.

The repository may also contain a separate root-level `AGENTS.md` with operational guidance for AI coding agents. That file is supplementary engineering guidance; it does not replace this product plan or its acceptance criteria.

Do not attempt to build the whole platform in one task. Deliver it incrementally, with tested interfaces and explicit phase exit gates.

## 2. Product definition

### 2.1 Vision

SmartShelf Analytics is an interactive retail intelligence and merchandising decision-support platform combining retail transaction data, Market Basket Analysis (MBA), mathematical modelling, operations research (OR), constrained optimization, supermarket layout design, customer-behaviour simulation, and scenario-based business analytics.

Users should be able to:
1. Explore retail transaction and product performance.
2. Discover products frequently purchased together and understand the strength and limitations of those associations.
3. Translate retail questions into explicit mathematical models with documented variables, parameters, objectives, and constraints.
4. Optimize selected merchandising decisions, such as product-to-shelf allocation, within operational constraints.
5. Arrange products in a virtual supermarket.
6. Configure customer shopping missions and transparent simulation assumptions.
7. Evaluate candidate layouts through repeatable simulations.
8. Compare estimated sales, revenue, gross profit, customer experience, and operational trade-offs.
9. Complete guided challenges that teach retail analytics, modelling, optimization, and experimentation.

### 2.2 Positioning

SmartShelf is not intended to be another conventional supermarket management game or a static BI dashboard. Its differentiator is the connection between:
- Observed transaction data.
- Explainable market basket analysis.
- Mathematical representations of retail and customer behaviour.
- Operations research formulations and constrained optimization.
- Interactive merchandising decisions.
- Reproducible scenario simulation.
- Business outcome comparison and decision support.
- Gamified learning and experimentation.

**Tagline:** Understand the basket. Optimize the shelf. Grow the business.

### 2.3 Target audiences

| Audience | Need |
|---|---|
| General users | Enjoyable layout experimentation and guided challenges |
| Retail professionals | Explore product associations and merchandising scenarios |
| Business owners | Understand potential commercial implications and trade-offs |
| Data analysts | Explore transaction data, association rules, and simulation |
| OR / analytics learners | Learn modelling, optimization, constraints, and scenario evaluation |
| Students and educators | Learn retail analytics interactively |

### 2.4 Product principles

1. **Analytical integrity:** distinguish observed facts, synthetic inputs, model estimates, and simulated outputs.
2. **Explainability:** expose why a rule, recommendation, or optimization result was produced.
3. **Mathematical transparency:** document decision variables, objective functions, constraints, parameters, units, and assumptions.
4. **Reproducibility:** persist configuration, model/solver version, dataset version, and random seed where relevant.
5. **Modularity:** separate data, analytics, modelling, optimization, simulation, API, and UI concerns.
6. **Progressive complexity:** accessible defaults with advanced parameters available.
7. **Useful interaction:** game mechanics should reinforce learning rather than obscure the underlying model.
8. **Responsible claims:** simulated uplift is not guaranteed or proven real-world impact.
9. **Feasibility before optimality:** a solver result is not useful unless it satisfies the actual business and physical constraints.
10. **Evidence-led scope:** do not introduce an advanced method merely because it is mathematically interesting; connect it to a defined retail decision and testable value.

### 2.5 Analytical evidence labels

Every data and result surface must make its evidence type clear:

| Label | Meaning | Example |
|---|---|---|
| Observed | Directly present in the selected source dataset | Recorded basket count |
| Derived | Deterministically calculated from observed data | Revenue calculated from price × quantity |
| Synthetic | Artificially generated to fill a clearly identified data gap or support a demo | Simulated product margin |
| Modelled | Estimated using a stated mathematical or statistical model | Purchase propensity |
| Optimized | A decision returned by a solver under a specified formulation | Product-to-slot assignment |
| Simulated | Outcome generated by running a scenario model | Estimated revenue across simulated customer sessions |

Never present synthetic, modelled, optimized, or simulated values as observed business facts.

## 3. Product scope

### 3.1 Core modules

| Module | Purpose |
|---|---|
| Retail Intelligence Dashboard | Sales, revenue, baskets, products, and category performance |
| Data Workspace | Dataset selection, ingestion, validation, preprocessing, and lineage |
| Basket Intelligence | Frequent itemsets, association rules, and product affinity |
| Mathematical Modelling Workbench | Assumptions, parameters, model definitions, and validation |
| Optimization Workbench | Decision variables, objectives, constraints, solver configuration, and solutions |
| ShelfLab | Interactive supermarket layout and product placement |
| Customer Simulation | Missions, navigation, discovery, and purchase decisions |
| Revenue Simulator | Repeatable runs and business outcome comparisons |
| Recommendation Workspace | Merchandising hypotheses, explanations, and trade-offs |
| Retail Quest | Challenges, objectives, scoring, and learning progression |
| Settings | Dataset, model, solver, simulation, and application configuration |

### 3.2 v1.0 non-goals

Do not include without separate approval:
- Live POS integration or real-time inventory synchronization.
- A production-grade digital twin of a physical store.
- Advanced 3D graphics requiring a dedicated game engine.
- National-scale multi-store optimization.
- Causal uplift claims without controlled real-world validation.
- Payment processing or e-commerce checkout.
- Identifiable real customer information.
- A full enterprise workforce, replenishment, or supply-chain optimization suite.
- Sophisticated stochastic programming or reinforcement learning before a deterministic baseline has been validated.

## 4. Delivery methodology

### 4.1 Work hierarchy

Use this hierarchy consistently:
- **Phase:** major delivery capability.
- **Stage:** coherent body of work within a phase.
- **Task:** implementable unit of work.
- **Acceptance criteria:** observable conditions for completion.
- **Deliverable:** code, documentation, dataset, model, test, or release artifact.
- **Exit gate:** evidence required before progressing.

### 4.2 Definition of done

A stage is complete only when:
- Its acceptance criteria are met.
- Tests are added and pass.
- Data assumptions and limitations are documented.
- Interfaces and schemas are documented where relevant.
- Errors and edge cases are handled.
- Reproducibility requirements are met.
- Documentation is updated.
- No unsupported business or causal claims are made.

For mathematical and optimization work, completion additionally requires:
- A written formulation with units and notation.
- Explicit parameters, decision variables, objective(s), and constraints.
- Feasibility and boundary-case tests.
- A documented solver configuration and termination status.
- A clear distinction between infeasible, feasible, optimal, and time-limited solutions.
- Reproducible results for a fixed input and configuration.

### 4.3 Git workflow

Use feature branches and pull requests. Keep commits focused. Link implementation to GitHub issues and milestones. Do not commit credentials, private customer data, large raw datasets, or generated artifacts that should be stored elsewhere.

### 4.4 Modelling and data-first delivery rule

Before dataset research begins, the team must agree on the initial retail decisions SmartShelf intends to support and the minimum data required to model them. Dataset selection must be driven by the analytical and optimization use cases—not by whichever dataset is easiest to download.

The initial use-case shortlist is:
1. Product association discovery from transaction baskets.
2. Product-to-shelf assignment under capacity and placement constraints.
3. Store navigation and customer mission simulation.
4. Scenario comparison using sales, gross profit, distance, and customer-experience metrics.

A candidate dataset may not contain every required field. Record gaps explicitly and decide whether to narrow the use case, derive a defensible variable, or use clearly labelled synthetic parameters. Do not silently invent missing costs, margins, shelf dimensions, customer paths, or behavioural probabilities.

## 5. Technology baseline

Choose dependencies after the relevant problem and interface are specified. Avoid adding multiple libraries that solve the same problem.

| Area | Initial direction | Notes |
|---|---|---|
| Frontend | React, TypeScript | Interactive dashboard and ShelfLab |
| Styling | Tailwind CSS | Shared design system |
| Backend | Python API (FastAPI is a candidate) | Analytics, modelling, optimization, simulation services |
| Database | PostgreSQL | Canonical structured application data |
| Data processing | Python, Pandas, NumPy | Profiling, cleaning, transformations |
| Basket analysis | MLxtend or a small well-tested implementation | Compare Apriori / FP-Growth suitability |
| Mathematical computing | NumPy, SciPy; SymPy when symbolic derivation is useful | Do not add SymPy without a concrete need |
| Optimization | Select one initial solver stack after formulation; candidates include OR-Tools, Pyomo, PuLP, or `scipy.optimize` | Solver choice depends on LP/MILP/CP/nonlinear requirements |
| Graph and network models | NetworkX | Store graph, shortest paths, reachability |
| Simulation | Plain Python initially; SimPy only if discrete-event complexity warrants it | Avoid premature simulation-framework dependency |
| Testing | Pytest; property-based tests if useful | Include mathematical and invariant tests |
| Visualization | Chart.js or a suitable React charting library | Explain uncertainty and trade-offs |
| Deployment | Docker; hosting decision deferred | Reproducible local environment |
| CI | GitHub Actions | Lint, type checks, tests, build |

**Solver selection rule:** formulate a small representative problem first, create hand-verifiable test cases, then benchmark candidate solvers. Do not adopt OR-Tools, Pyomo, PuLP, and SciPy simultaneously by default. Record the choice and rationale in an Architecture Decision Record (ADR).

---

# 6. Phase and stage roadmap

The roadmap contains **12 phases (0–11)**. Mathematical modelling and OR requirements are defined before dataset research; their implementation follows the data and basket-analysis foundations so that models can be calibrated and evaluated using evidence.

## Phase 0 — Product Definition and Project Governance

**Purpose:** Establish what is being built and how work will be managed.

### Stage 0.1 — Product discovery and positioning

Tasks:
- Confirm vision, target users and product problem.
- Document differentiators versus supermarket games and BI dashboards.
- Define key user journeys.
- Identify assumptions requiring research.
- Define v1.0 scope and non-goals.

Deliverables:
- `docs/product/product-vision.md`
- `docs/product/personas.md`
- `docs/product/user-journeys.md`
- `docs/product/scope-and-non-goals.md`

Acceptance:
- Vision and target audiences are clear.
- User journeys are documented.
- Scope and non-goals are agreed.

### Stage 0.2 — Requirements and acceptance criteria

Tasks:
- Convert modules into functional requirements.
- Define non-functional requirements.
- Assign requirement IDs.
- Define testable acceptance criteria.
- Map dependencies and Must/Should/Could priorities.

Deliverables:
- `docs/product/PRD.md`
- `docs/product/functional-requirements.md`
- `docs/product/non-functional-requirements.md`
- `docs/product/acceptance-criteria.md`

Acceptance:
- Every v1.0 feature maps to requirements.
- Every Must requirement has testable acceptance criteria.
- Requirements do not imply unsupported causal claims.

### Stage 0.3 — Repository and governance setup

Tasks:
- Audit existing repository before changing it.
- Preserve useful existing code and docs.
- Confirm visibility and license.
- Establish branches, PR workflow, labels and issue templates.
- Create GitHub milestones and project board.
- Add contribution/security guidance and baseline CI.

Deliverables:
- Updated `README.md`, `CONTRIBUTING.md`, `SECURITY.md`.
- `.gitignore`, `.env.example`.
- GitHub issue and PR templates.
- GitHub Actions workflow.
- Milestones and project board.

Acceptance:
- Contributor can clone and understand the project.
- CI runs on pull requests.
- No credentials or private data are committed.

**Phase exit gate:** Product scope, requirements and governance are approved.

### Stage 0.4 — Retail decision and modelling requirements baseline

**Objective:** define the initial decision problems and their mathematical requirements before selecting datasets.

**Tasks**
- Identify the retail decisions SmartShelf will support in v1.0.
- Define the decision-maker, decision horizon, controllable decisions, and business outcomes for each use case.
- Create a modelling glossary: SKU, category, basket, transaction, shelf, fixture, slot, capacity, adjacency, mission, visit, conversion, revenue, gross profit, and walking distance.
- For each proposed model, list required inputs, units, source expectations, missing-data risks, and whether each input is observed, derived, or synthetic.
- Define a baseline formulation for shelf allocation: product-to-slot assignment, slot capacity, product dimensions or capacity units, category/placement rules, and optional adjacency preferences.
- Define an initial customer navigation abstraction: store represented as a graph, with nodes/edges and a distance or travel-cost metric.
- Define candidate objective metrics: revenue, gross profit, product exposure, customer travel distance, unmet demand, and layout feasibility.
- Decide which metrics are hard constraints and which are soft objectives or reporting metrics.
- Define model validation principles, sensitivity analysis, uncertainty reporting, and reproducibility requirements.
- Create a requirements traceability matrix linking each model requirement to future data fields, tests, UI surfaces, and GitHub issues.

**Deliverables**
- Retail decision/use-case catalogue.
- Mathematical modelling requirements specification.
- Initial notation and data dictionary.
- Modelling assumptions register template.
- Optimization problem statement for the first shelf allocation problem.
- Initial validation and reproducibility strategy.
- Dataset requirement checklist to be used in Phase 1.

**Acceptance criteria**
- At least three use cases are written as explicit decision problems.
- Each use case identifies decisions, inputs, outputs, constraints, and intended users.
- The first shelf allocation problem has a documented preliminary formulation, even if parameters remain unknown.
- All unknown or unavailable data fields are identified rather than assumed.
- Dataset selection criteria are traceable to the use cases.
- The project can explain why each proposed mathematical method is needed.

**Exit gate:** do not begin dataset selection until the decision/use-case catalogue and dataset requirement checklist are reviewed and accepted.

## Phase 1 — Data Engineering and Data Foundation

**Purpose:** Establish trustworthy, reproducible data before analytical development.

### Stage 1.1 — Dataset research and selection against the Phase 0 modelling requirements

Tasks:
- Research public grocery/retail transaction datasets.
- Evaluate license and redistribution rights.
- Check transaction IDs, product IDs/descriptions, quantity, price and timestamps.
- Assess size, completeness, quality and suitability for MBA and simulation.
- Document missing fields and representativeness limitations.
- Decide whether synthetic data is needed for controlled scenarios.

Deliverables:
- `docs/data/dataset-evaluation.md`
- `docs/data/dataset-card.md`
- `datasets/README.md`
- Reproducible download/preparation instructions.

Acceptance:
- Source and license are documented.
- Required fields and limitations are known.
- Sample can be loaded reproducibly.

Important: do not commit a dataset unless its license permits redistribution. If price or quantity is absent, do not silently invent observed values; label supplemental synthetic attributes explicitly.

### Stage 1.2 — Data profiling and quality assessment

Tasks:
- Inspect row counts and distinct entities.
- Check nulls, duplicates and invalid identifiers.
- Validate quantity, price and date distributions.
- Identify returns, cancellations and outliers.
- Examine transaction and product frequency.
- Produce a quality report.

Deliverables:
- `notebooks/01_data_profiling.ipynb`
- `docs/data/data-quality-report.md`
- Reusable profiling code.

Acceptance:
- Issues are quantified.
- Cleaning decisions are documented.
- Raw source data remains unchanged.

### Stage 1.3 — Ingestion and preprocessing pipeline

Tasks:
- Define canonical input format.
- Implement loading and schema validation.
- Normalize product identifiers and labels.
- Handle missing/invalid records using documented rules.
- Handle duplicates according to dataset semantics.
- Separate returns/cancellations where appropriate.
- Produce clean transaction and product datasets.
- Make execution reproducible and testable.

Deliverables:
- `analytics/ingestion/`
- `analytics/preprocessing/`
- `tests/analytics/test_preprocessing.py`
- `docs/data/preprocessing-rules.md`

Acceptance:
- Pipeline runs from documented input to clean output.
- Invalid records are reported, not silently discarded.
- Tests cover nulls, duplicates and invalid quantities.
- Repeated runs produce consistent outputs.

### Stage 1.4 — Canonical data model and database design

Tasks:
- Define entities, relationships, keys and constraints.
- Separate imported/raw data from normalized entities.
- Define transaction, transaction item and product.
- Define store, layout, shelf and placement.
- Define dataset, model and simulation-run metadata.
- Define indexes and migration approach.
- Create ERD and review privacy/retention needs.

Initial entities:
`dataset`, `product`, `product_category`, `transaction`, `transaction_item`, `store`, `store_layout`, `shelf`, `shelf_placement`, `customer_mission`, `simulation_configuration`, `simulation_run`, `simulation_metric`, `association_rule`, `challenge`, `challenge_attempt`.

Deliverables:
- `docs/architecture/database-design.md`
- `docs/architecture/erd.mmd`
- SQLAlchemy models and Alembic migrations.

Acceptance:
- ERD covers required entities.
- Keys and constraints are defined.
- Migrations create schema from an empty database.
- Invalid relationships are prevented.

**Phase exit gate:** Reproducible data pipeline and reviewed canonical data model exist.

## Phase 2 — Market Basket Analysis Engine

**Purpose:** Build and validate analytical capabilities independently of the web UI.

### Stage 2.1 — Transaction basket construction

Tasks:
- Define transaction grain and basket semantics.
- Convert transaction-item rows into baskets.
- Define binary presence versus quantity-aware handling.
- Define treatment of returns/cancellations.
- Define product-frequency filtering.
- Use sparse encoding where appropriate.
- Validate with hand-checkable examples.

Deliverables:
- `analytics/basket_analysis/basket_builder.py`
- `notebooks/02_basket_construction.ipynb`
- Unit tests.

Acceptance:
- Basket construction is deterministic.
- Duplicate item rows follow documented rules.
- Known input produces expected baskets.

### Stage 2.2 — Frequent itemset mining

Tasks:
- Implement Apriori and FP-Growth.
- Expose minimum support configuration.
- Validate outputs against small known datasets.
- Compare runtime and memory behaviour.
- Document parameter trade-offs.

Deliverables:
- `analytics/basket_analysis/apriori.py`
- `analytics/basket_analysis/fpgrowth.py`
- `analytics/basket_analysis/frequent_itemsets.py`
- Tests and benchmark notebook.

Acceptance:
- Both algorithms produce equivalent frequent itemsets for equivalent settings, subject to documented implementation details.
- Edge cases are tested.
- Benchmarks are reproducible.

### Stage 2.3 — Association rule generation

Tasks:
- Generate rules from frequent itemsets.
- Calculate support, confidence and lift.
- Add leverage/conviction only if useful and tested.
- Support configurable thresholds and filters.
- Validate metrics manually on small examples.
- Provide interpretable output.

Deliverables:
- `analytics/basket_analysis/association_rules.py`
- `analytics/basket_analysis/metrics.py`
- `docs/analytics/association-rules.md`
- Unit tests.

Acceptance:
- Definitions and calculations are documented.
- Tests verify metric calculations.
- Rules can be sorted and filtered reproducibly.

### Stage 2.4 — Evaluation and explainability

Tasks:
- Assess rule volume and usefulness at different thresholds.
- Examine base rates, support and potentially misleading rules.
- Assess stability across time periods if timestamps allow.
- Document correlation-versus-causation limitations.
- Generate plain-language rule explanations.
- Convert rules into candidate merchandising hypotheses, not proven effects.

Deliverables:
- `notebooks/03_market_basket_analysis.ipynb`
- `docs/analytics/analysis-report.md`
- `docs/analytics/limitations.md`

Acceptance:
- Analysis is reproducible and supported by observed data.
- Biases and limitations are explicit.
- No causal placement claims are made from association rules alone.

### Stage 2.5 — Analytics package and service contract

Tasks:
- Consolidate reusable functions.
- Define typed inputs/outputs and configuration.
- Define error handling.
- Keep package independent of FastAPI.
- Add usage examples and tests.

Deliverables:
- Standalone analytics package.
- `docs/architecture/analytics-contracts.md`

Acceptance:
- Analytics runs without the web server.
- Contracts are documented.
- Core logic is tested.

**Phase exit gate:** Validated standalone basket-analysis package is ready for integration.

## Phase 3 — Mathematical Modelling

**Purpose:** turn retail concepts and available evidence into explicit, testable mathematical representations. This phase builds the model layer that optimization and simulation will consume.

### Stage 3.1 — Modelling framework and assumptions register

**Tasks**
- Establish a consistent model specification format: purpose, scope, notation, parameters, decision/state variables, equations, units, assumptions, data sources, limitations, and validation plan.
- Separate parameters (inputs), decision variables (choices made by the optimizer), state variables (system state), and outputs (reported results).
- Classify assumptions as evidence-backed, estimated, expert-defined, or synthetic.
- Record parameter ranges and confidence/uncertainty where exact values are unavailable.
- Define model versioning and configuration serialization.
- Document dimensional consistency and valid value ranges.

**Deliverables:** modelling standards, assumptions register, model specification template, model version convention.

**Acceptance criteria:** every implemented model has a specification; parameters have units and provenance; assumptions can be inspected and changed without editing core algorithms.

### Stage 3.2 — Customer mission and demand representation

**Tasks**
- Define shopping mission types (e.g. quick trip, routine top-up, planned basket) only to the level supported by available evidence.
- Represent mission inputs such as intended product/category list, time budget, and shopping priorities.
- Define a baseline demand representation from observed transaction frequencies and product/category mix.
- Distinguish historical purchase frequency from true unmet demand or latent demand.
- If customer-level or temporal information is absent, use aggregated or synthetic mission profiles and label them accordingly.
- Define how basket composition and mission completion will be measured.

**Deliverables:** mission model specification, demand parameter schema, baseline mission profiles.

**Acceptance criteria:** mission profiles are configurable, traceable to evidence or clearly labelled assumptions, and tested against edge cases.

### Stage 3.3 — Product discovery, exposure, and purchase propensity

**Tasks**
- Define a transparent baseline model linking product availability/exposure to discovery probability.
- Define conditional purchase propensity separately from association-rule metrics.
- Treat MBA confidence/lift as descriptive relationships, not direct causal estimates of purchase probability.
- Specify how price, category, mission intent, availability, and exposure may enter a purchase model if supported.
- Establish a simple baseline before considering logistic regression or more complex probabilistic models.
- Bound probabilities to [0, 1], validate monotonicity only where theoretically justified, and document calibration limits.
- Identify potential double-counting between basket associations and purchase propensity.

**Deliverables:** discovery model specification, purchase propensity baseline, parameter documentation, tests.

**Acceptance criteria:** the model is interpretable, bounded, testable, and does not infer causal effects from association rules.

### Stage 3.4 — Store geometry and customer movement model

**Tasks**
- Define a two-dimensional or grid-based store representation for v1.0.
- Specify fixtures, aisles, entrances, checkout points, shelf faces, slots, and blocked cells.
- Define a graph representation for walkable space and a consistent distance/travel-cost metric.
- Establish reachability and collision/obstacle rules.
- Define how product locations map to customer navigation targets.
- Keep geometric layout representation separate from the graph/pathfinding implementation.

**Deliverables:** store geometry specification, layout schema, graph conversion rules, navigation invariants.

**Acceptance criteria:** valid layouts can be converted to a navigable graph; invalid or disconnected layouts are detected.

### Stage 3.5 — Revenue, margin, and operational outcome model

**Tasks**
- Define revenue calculations and quantity units.
- Define gross profit only where cost or margin inputs are available and credible.
- Separate sales value, revenue, gross profit, contribution margin, and proxy metrics.
- Specify stock/availability assumptions and whether lost sales or stockouts are represented.
- Define customer-level and aggregate KPIs with exact formulas.
- Create synthetic examples only when necessary, with explicit labelling and configurable values.

**Deliverables:** business metric dictionary, revenue/profit equations, data provenance rules.

**Acceptance criteria:** all KPIs have documented formulas and units; missing costs are not silently replaced with assumed margins.

### Stage 3.6 — Model validation, sensitivity, and uncertainty

**Tasks**
- Create hand-calculable toy examples for each model.
- Test boundary cases, invalid inputs, invariants, and numerical stability.
- Define parameter sensitivity experiments (one-at-a-time initially; global methods only if justified).
- Document structural uncertainty (model form), parameter uncertainty, and data uncertainty.
- Define calibration and validation splits where data supports them.
- Create model cards documenting intended use, limitations, validation evidence, and known failure modes.

**Deliverables:** model test suite, validation report, sensitivity notebook/report, model cards.

**Acceptance criteria:** models pass deterministic tests; sensitive parameters are identified; unsupported precision is avoided.

**Phase exit gate:** model specifications and tests are sufficiently stable to be consumed by the optimization and simulation engines.

## Phase 4 — Operations Research and Mathematical Optimization

**Purpose:** formulate retail decisions as constrained mathematical problems and solve them transparently. Optimization is a first-class product capability, not merely a recommendation label.

### Stage 4.1 — OR problem formulation standards

**Tasks**
- For each problem, define the decision-maker, planning horizon, scope, inputs, decisions, objective(s), constraints, and assumptions.
- Distinguish hard constraints (must be satisfied) from soft constraints (penalized or relaxed).
- Specify units, index sets, parameter domains, variable domains, and boundary conditions.
- Define baseline/current-layout comparison and a simple heuristic benchmark.
- Document feasibility, optimality, solver termination, runtime, and reproducibility expectations.
- Define how the UI will explain the formulation and solution in accessible language.

**Deliverables:** OR formulation standard, problem catalogue, baseline benchmark protocol.

**Acceptance criteria:** no optimization task enters implementation without a written formulation and testable acceptance criteria.

### Stage 4.2 — Shelf allocation and product-to-slot assignment

**Initial flagship optimization problem.**

Let:
- \(i \in I\) represent products.
- \(j \in J\) represent available shelf slots.
- \(x_{ij} \in \{0,1\}\) indicate whether product \(i\) is assigned to slot \(j\).
- \(v_{ij}\) represent the estimated value or score of assigning product \(i\) to slot \(j\).
- \(c_j\) represent slot capacity and \(s_i\) represent product space requirement, where appropriate.

A simple assignment formulation may maximize:
\[
\max \sum_{i \in I}\sum_{j \in J} v_{ij}x_{ij}
\]

subject to assignment and capacity constraints such as:
\[
\sum_{j \in J}x_{ij} \leq 1 \quad \forall i
\]
\[
\sum_{i \in I}s_i x_{ij} \leq c_j \quad \forall j
\]

This is a starting formulation, not a final universal model. The actual objective and constraints must reflect the chosen store abstraction and available evidence.

**Tasks**
- Define product and slot eligibility.
- Define one-product-per-slot or multi-facing rules as appropriate.
- Add shelf capacity, dimensions, category zones, temperature/safety/placement rules only when represented by data or explicit configuration.
- Model adjacency preferences as soft scores or linearizable constraints where justified.
- Prevent duplicate assignment and enforce required product coverage rules.
- Compare a solver result against a simple baseline/heuristic.
- Explain why a product was assigned to a slot and identify binding constraints where possible.

**Deliverables:** shelf allocation formulation, solver implementation, feasibility checker, explanation payload, benchmark cases.

**Acceptance criteria**
- Every returned assignment satisfies all hard constraints.
- Infeasible instances return a clear infeasibility status, not a fabricated layout.
- Small cases match hand-calculated expected results.
- Solver status, objective value, runtime, and configuration are recorded.
- The result can be reproduced from the same input and solver configuration.

### Stage 4.3 — Assortment selection and resource allocation

**Tasks**
- Evaluate a knapsack-style assortment or space allocation problem only if the selected data supports meaningful item values and resource limits.
- Define whether the objective represents revenue, gross profit, demand coverage, or a weighted proxy.
- Model minimum/maximum category coverage and resource limits where appropriate.
- Compare assortment recommendations with the observed/current assortment.
- Explain trade-offs and omitted factors.

**Deliverables:** optional assortment optimization formulation and evaluation.

**Acceptance criteria:** the problem is only included in v1.0 if it adds a distinct decision capability and has credible input data.

### Stage 4.4 — Store layout and customer route optimization

**Tasks**
- Implement shortest-path routing on the store graph as the baseline navigation method.
- Define path costs (distance initially; time or congestion only when modelled).
- Evaluate route planning for a shopping mission with multiple destinations.
- Treat multi-stop routing as a separate problem from shortest path between two nodes.
- Consider TSP-style formulations only for small, well-defined route planning cases.
- Defer vehicle-routing, congestion-aware routing, and large-scale routing unless the product scope requires them.
- Validate paths for reachability, obstacle avoidance, and cost consistency.

**Deliverables:** route model specification, shortest-path implementation, route validation tests, optional multi-stop formulation.

**Acceptance criteria:** paths are feasible, reproducible, and measured using documented cost units; advanced routing is not added without a justified use case.

### Stage 4.5 — Multi-objective optimization and trade-off analysis

**Tasks**
- Identify conflicting objectives such as estimated gross profit, product exposure, customer walking distance, and mission completion.
- Start with transparent weighted-sum scenarios only when weights can be explained.
- Add Pareto-frontier analysis for a small number of objectives when it provides decision value.
- Show trade-offs rather than hiding them in a single unexplained score.
- Record normalization and weight selection methods.
- Keep business preferences configurable and versioned.

**Deliverables:** multi-objective formulation, scenario comparison, trade-off visualization requirements.

**Acceptance criteria:** users can inspect objective values and understand how changing preferences changes the solution.

### Stage 4.6 — Solver integration, robustness, and infeasibility handling

**Tasks**
- Select one initial solver stack after benchmarking representative formulations.
- Isolate solver-specific code behind a stable optimization interface.
- Define statuses for optimal, feasible/time-limited, infeasible, unbounded, invalid input, and solver error.
- Set configurable time limits and sensible size limits.
- Capture solver version, parameters, seed (if applicable), runtime, objective, bounds/gap where available.
- Add model validation before solver invocation.
- Test infeasible, degenerate, empty, and unusually large inputs.
- Explore robust or stochastic optimization only after deterministic models are validated and uncertainty distributions are defensible.

**Deliverables:** solver adapter, result schema, solver diagnostics, reproducibility tests, ADR.

**Acceptance criteria:** solver failures are explicit; feasible solutions are independently checked; time-limited results are not mislabeled as optimal.

**Phase exit gate:** at least one constrained shelf allocation problem can be solved, independently validated, explained, and compared with a baseline.

## Phase 5 — Simulation Engine

**Purpose:** evaluate candidate decisions under explicit behavioural assumptions and uncertainty. Simulation does not replace optimization; it provides an evaluation environment for candidate decisions.

### Stage 5.1 — Simulation architecture and conceptual model

**Tasks**
- Define entities, state, events, time progression, and run lifecycle.
- Separate simulation inputs from model parameters and optimization outputs.
- Define random-number generation and seed management.
- Specify run configuration, scenario identifier, model version, and result schema.
- Start with a simple discrete or event-loop implementation; adopt a simulation framework only if complexity justifies it.

**Deliverables:** simulation design, run schema, seed strategy, model boundaries.

### Stage 5.2 — Customer mission, movement, discovery, and purchase

**Tasks**
- Implement customer mission generation from observed distributions or labelled synthetic profiles.
- Navigate using the store graph and route logic.
- Represent discovery and purchase using the Phase 3 model.
- Generate baskets and shopping outcomes without treating MBA rules as causal effects.
- Handle unavailable products, abandoned missions, repeated visits, and invalid layouts.
- Make behavioural parameters configurable and visible.

**Deliverables:** customer session engine, behavioural model integration, tests.

### Stage 5.3 — Revenue and customer outcome aggregation

**Tasks**
- Aggregate basket quantity, sales value, revenue, gross profit where supported, mission completion, travel distance, and product/category exposure.
- Keep per-customer and aggregate metrics consistent.
- Define how stockouts and unmet demand are handled if included.
- Include data provenance and evidence labels in output metadata.

**Deliverables:** KPI aggregation module, metric validation tests, result schema.

### Stage 5.4 — Repeated runs and uncertainty reporting

**Tasks**
- Run repeated trials with controlled seeds.
- Use common random numbers or comparable seed streams when comparing candidate layouts, where appropriate, to reduce noise in pairwise comparisons.
- Report means, dispersion, quantiles, and confidence intervals only when statistical assumptions and sample sizes support them.
- Distinguish stochastic variability from parameter uncertainty and model uncertainty.
- Define minimum run counts and convergence/stability checks for selected metrics.

**Deliverables:** batch runner, uncertainty summaries, experiment comparison report.

### Stage 5.5 — Optimization–simulation evaluation loop

**Tasks**
- Accept a candidate layout from the optimization engine.
- Validate hard constraints before simulation.
- Evaluate candidate and baseline layouts under comparable scenarios and random streams.
- Return performance metrics, uncertainty summaries, and constraint/operational diagnostics.
- Allow iteration: optimizer proposes → simulator evaluates → decision-maker inspects trade-offs → revised parameters or constraints.
- Do not claim that simulated improvements prove real-world causal uplift.

**Deliverables:** optimizer/simulator integration contract, scenario evaluation workflow, benchmark report.

**Acceptance criteria**
- Candidate layouts are validated before simulation.
- Comparisons use consistent assumptions and reproducible seeds.
- Results clearly distinguish simulated estimates from observed data.
- Repeated runs expose variability rather than reporting a single lucky outcome.

**Phase exit gate:** SmartShelf can compare a baseline layout with at least one alternative layout through repeatable simulation and explain the uncertainty and assumptions.

### Stage 5.6–5.10 implementation details

**Purpose:** Run reproducible customer simulations against store layouts.

#### Stage 5.6 — Simulation orchestration

Tasks:
- Define run lifecycle and status.
- Accept layout version and configuration.
- Validate parameters.
- Generate/load customer missions.
- Set random seed.
- Execute simulation and persist metadata/results.
- Handle errors and failed runs.

Acceptance:
- Each run is traceable to inputs.
- Fixed configuration/seed is reproducible within documented constraints.
- Failures return actionable details.

#### Stage 5.7 — Customer movement and shopping sessions

Tasks:
- Generate customer entry and mission.
- Navigate relevant store areas.
- Track visited shelves and discovered products.
- Track session completion.
- Record events at a configurable level to control storage.

Acceptance:
- Sessions follow valid paths.
- Movement assumptions are documented.
- Sample sessions can be inspected.

#### Stage 5.8 — Purchase and basket generation

Tasks:
- Evaluate discovery and purchase probabilities.
- Apply mission relevance and model parameters.
- Apply budget/basket constraints if included.
- Generate baskets.
- Apply documented price/quantity assumptions.
- Prevent impossible outcomes.

Acceptance:
- Baskets follow configured rules.
- Probabilities and quantities are tested.
- Model version and parameters are stored.

#### Stage 5.9 — Business metrics

Tasks:
- Calculate units sold and revenue.
- Calculate gross profit only where cost data exists.
- Calculate average basket value and items per basket.
- Calculate attach rate, discovery and conversion rates.
- Aggregate by product, category, mission and scenario.
- Label outputs as simulated.

Formulas:
- `Revenue = sum(unit_price * quantity)`
- `Gross Profit = sum((unit_price - unit_cost) * quantity)`

Acceptance:
- Metrics reconcile to generated baskets.
- Formulas are tested.
- Missing cost data never produces invented gross profit.

#### Stage 5.10 — Experiment comparison and uncertainty

Tasks:
- Compare baseline and alternative layouts under comparable conditions.
- Support repeated runs.
- Report distributions and suitable intervals, not only one result.
- Add sensitivity analysis.
- Explain key differences and assumptions.

Acceptance:
- Comparisons use documented equivalent settings.
- Results include run count and uncertainty.
- A single-run uplift is not presented as proof.

**Phase exit gate:** Platform runs and compares reproducible simulations with transparent assumptions.

## Phase 6 — Backend Architecture and Service Integration

**Purpose:** Expose data and analytical capabilities through maintainable APIs.

### Stage 6.1 — Backend scaffold

Tasks:
- Create FastAPI structure.
- Configure settings and environment variables.
- Add structured logging and error handling.
- Add health/readiness endpoints.
- Configure local CORS.
- Use `/api/v1`.
- Configure Pytest.

Acceptance:
- API starts locally and health endpoint responds.
- Invalid requests return consistent errors.
- No secrets are hard-coded.

### Stage 6.2 — Database integration

Tasks:
- Configure SQLAlchemy and PostgreSQL.
- Configure Alembic migrations.
- Implement repositories/data-access services.
- Add development seed scripts.
- Add integration tests.
- Document local reset procedures.

Acceptance:
- Fresh database can be migrated.
- Seed data loads.
- Application reads/writes expected entities.

### Stage 6.3 — Analytics API integration

Tasks:
- Define dataset and analysis endpoints.
- Add validation schemas.
- Add run metadata for expensive calculations.
- Expose itemsets and association rules.
- Add filters and integration tests.

Potential endpoints:
- `GET /api/v1/datasets`
- `POST /api/v1/analyses/basket`
- `GET /api/v1/analyses/{analysis_id}`
- `GET /api/v1/analyses/{analysis_id}/rules`
- `GET /api/v1/analyses/{analysis_id}/itemsets`

Acceptance:
- API results match standalone analytics.
- Schemas are documented.
- Invalid thresholds/dataset references are rejected.

### Stage 6.4 — Layout and simulation API contracts

Tasks:
- Define layout CRUD contracts.
- Define shelf and placement operations.
- Define simulation configuration and run schemas.
- Define run status and comparison responses.
- Validate parameter bounds.
- Document contracts before UI integration.

Acceptance:
- Frontend can build against stable contracts.
- Configuration, execution and result schemas are distinct.
- Results include seed, model version and assumptions.

**Phase exit gate:** Backend, database and analytics integration are operational.

## Phase 7 — Frontend and Analytics Experience

**Purpose:** Build the web application shell and analytical user experience.

### Stage 7.1 — UX and design system

Tasks:
- Define navigation and information architecture.
- Design responsive desktop/tablet layouts.
- Define typography, spacing, colour and components.
- Define chart/table conventions.
- Define loading, empty, error and success states.
- Define accessibility expectations.
- Wireframe all major modules.

Deliverables:
- `docs/design/information-architecture.md`
- `docs/design/design-system.md`
- Wireframes and interaction specs.

Acceptance:
- Core journeys have defined interfaces.
- Components are consistent and accessible.

### Stage 7.2 — Frontend scaffold

Tasks:
- Create React + TypeScript + Vite application.
- Configure routing and API client.
- Configure environment variables.
- Add shared layout/navigation.
- Add error/loading patterns.
- Configure Vitest, linting and formatting.

Acceptance:
- App starts locally.
- Routes and shared layout work.
- Tests and lint run in CI.

### Stage 7.3 — Retail Intelligence Dashboard

Tasks:
- Build KPI cards and sales/revenue trends.
- Build product/category performance.
- Show dataset context and date range.
- Distinguish observed metrics from simulated metrics.
- Add filters and empty states.
- Connect to backend.

Acceptance:
- Values come from API responses.
- Metric definitions are documented.
- Demo values are not presented as real data.

### Stage 7.4 — Basket Intelligence UI

Tasks:
- Build analysis configuration.
- Display frequent itemsets and association rules.
- Add support/confidence/lift filters.
- Add association network or matrix.
- Explain metrics in plain language.
- Display dataset and analysis metadata.
- Show analytical caveats.

Acceptance:
- Users can run or inspect analysis.
- Results match backend.
- Non-technical users can interpret rules.

**Phase exit gate:** Users can explore the dataset and basket analysis through the web app.

## Phase 8 — ShelfLab Store Layout Designer

**Purpose:** Let users create, edit and save virtual supermarket layouts.

### Stage 8.1 — Layout editor foundation

Tasks:
- Render store boundaries and grid.
- Render aisles and shelves.
- Define coordinate and snapping rules.
- Add selection/editing states.
- Add layout validation feedback.
- Add zoom/pan only if usability requires it.

Acceptance:
- Layout renders from persisted data.
- Coordinates remain consistent after save/load.
- Invalid placements are communicated.

### Stage 8.2 — Product placement interaction

Tasks:
- Build searchable product catalogue.
- Support drag/drop onto shelf slots.
- Support moving/removing products.
- Add category filters.
- Show product attributes where available.
- Validate shelf capacity and duplicate placement.
- Support keyboard interaction where practical.

Acceptance:
- Placement interactions work.
- Changes save and restore.
- Frontend and backend enforce validation.

### Stage 8.3 — Persistence and versioning

Tasks:
- Create, rename, duplicate and archive layouts.
- Save immutable layout versions.
- Track placement changes.
- Support baseline designation.
- Store metadata and timestamps.

Acceptance:
- Simulations reference immutable layout versions.
- Editing a layout does not alter previous simulation inputs.

### Stage 8.4 — Usability and polish

Tasks:
- Add product icons/placeholders and shelf/aisle labels.
- Add hints without implying proven uplift.
- Add responsive and accessibility checks.
- Add interaction tests.

**Phase exit gate:** Users can create, edit, save and compare valid layouts.

## Phase 9 — Decision Intelligence and Recommendations

### Stage 9.1 — Recommendation logic

Tasks:
- Convert association rules into candidate hypotheses.
- Consider support, confidence and lift together.
- Consider category, price and margin where available.
- Respect layout constraints and availability.
- Rank opportunities using documented logic.
- Explain why each recommendation appears.
- Label recommendations as hypotheses to test.

Acceptance:
- Recommendations trace to source rules and inputs.
- Low-support or unstable associations are flagged.
- No causal certainty is claimed.

### Stage 9.2 — Scenario insights

Tasks:
- Compare baseline and alternative layouts.
- Identify changes in simulated discovery and purchases.
- Explain metric differences.
- Show revenue/profit/basket trade-offs.
- Show assumptions and uncertainty.
- Save comparisons.

Acceptance:
- Insights link to scenario and model configuration.
- Explanations reflect computed results.
- Trade-offs are visible.

**Phase exit gate:** Users can turn basket insights into testable merchandising hypotheses.

## Phase 10 — Gamification and Learning

### Stage 10.1 — Challenge framework

Tasks:
- Define challenge templates and difficulty.
- Define starting layout, products, objective and constraints.
- Define transparent scoring and completion conditions.
- Add instructions and learning objectives.

Example challenges:
- Improve simulated product discovery under shelf constraints.
- Achieve a gross-profit target.
- Improve one metric without breaching another threshold.
- Identify misleading low-support association rules.

Acceptance:
- Challenges have measurable objectives.
- Scoring is transparent.
- Each challenge teaches a retail/analytical concept.

### Stage 10.2 — Scoring and progression

Tasks:
- Calculate scores from configured objectives.
- Add badges and achievements.
- Track attempts.
- Provide feedback.
- Avoid rewarding simulation luck; use repeated-run or risk-aware scoring where appropriate.

Acceptance:
- Scores are reproducible.
- Scoring logic is documented.
- Users understand how to improve.

### Stage 10.3 — Guided learning

Tasks:
- Add onboarding.
- Explain support, confidence and lift.
- Explain observed versus simulated data.
- Add contextual tips and post-challenge summaries.

**Phase exit gate:** Users can complete challenges and learn from results.

## Phase 11 — QA, Security, Deployment and Public Release

### Stage 11.1 — Quality assurance

Tasks:
- Unit tests for analytics/simulation.
- API integration and contract tests.
- Frontend component tests.
- End-to-end tests for core journeys.
- Data validation and migration tests.
- Simulation reproducibility tests.
- Performance checks on documented dataset sizes.
- Responsive and cross-browser checks.

Acceptance:
- Critical journeys pass.
- Core calculations are tested.
- Known defects are triaged.
- CI is required for protected branches.

### Stage 11.2 — Security and privacy

Tasks:
- Review dependency vulnerabilities.
- Validate inputs.
- Protect secrets through environment variables.
- Configure CORS and security headers.
- Apply least-privilege database access.
- Minimize personal data.
- Add rate limits if public endpoints require them.
- Add security reporting instructions.

Acceptance:
- No secrets in source.
- Security checks meet agreed baseline.
- Data handling is documented.

### Stage 11.3 — Deployment and operations

Tasks:
- Finalize Docker images.
- Define production environment variables.
- Provision database and migrations.
- Configure frontend/backend hosting.
- Add health checks and structured logs.
- Add monitoring where appropriate.
- Document deployment and rollback.
- Configure HTTPS/domain if available.

Acceptance:
- Deployment is reproducible.
- Health checks work.
- Secrets are outside source control.
- Rollback and migration procedures are documented.

### Stage 11.4 — Public documentation and release

Tasks:
- Finalize README, architecture diagrams and screenshots.
- Add demo video and example workflows.
- Add dataset/model cards.
- Add setup and deployment instructions.
- Document limitations.
- Create v1.0 release notes and tag.

Acceptance:
- New users can understand and run the project.
- Screenshots match actual implementation.
- Demo distinguishes observed data from simulation.
- v1.0 release is tagged.

**Phase exit gate:** Product is publicly demonstrable, documented, tested and deployable.

---

# 7. Cross-phase workstreams

## Documentation
Maintain product requirements, architecture decisions, data provenance, analytical methodology, simulation assumptions, API contracts, database schema, setup/deployment guides and release notes. Record consequential decisions as ADRs under `docs/adr/`.

## Testing
Develop tests alongside implementation:
- Unit, integration and API contract tests.
- Data quality tests.
- Analytical correctness tests.
- Simulation reproducibility tests.
- Frontend interaction and end-to-end tests.

## Reproducibility
For every simulation run, retain:
- Dataset ID/version.
- Layout ID/version.
- Model version.
- Configuration parameters.
- Random seed.
- Number of customers/sessions.
- Run timestamp.
- Software version or commit.
- Outcome metrics and run status.

## Design and accessibility
Maintain consistent visual tokens, keyboard support where practical, focus states, readable chart labels, loading/empty/error states and responsive layouts.

---

# 8. Suggested repository structure

```text
smartshelf-analytics-platform/
├── frontend/
│   └── src/
│       ├── app/
│       ├── components/
│       ├── features/
│       │   ├── dashboard/
│       │   ├── data-workspace/
│       │   ├── basket-intelligence/
│       │   ├── shelflab/
│       │   ├── simulation/
│       │   ├── recommendations/
│       │   └── retail-quest/
│       ├── services/
│       ├── hooks/
│       └── routes/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── repositories/
│   │   └── services/
│   ├── migrations/
│   └── tests/
├── analytics/
│   ├── ingestion/
│   ├── preprocessing/
│   ├── basket_analysis/
│   └── evaluation/
├── modeling/
│   ├── missions/
│   ├── discovery/
│   ├── demand/
│   └── metrics/
├── optimization/
│   ├── formulations/
│   ├── objectives/
│   ├── constraints/
│   ├── solvers/
│   ├── validation/
│   └── evaluation/
├── simulation/
│   ├── customer_behavior/
│   ├── store_layout/
│   ├── purchase_model/
│   ├── orchestration/
│   └── metrics/
├── database/
│   ├── seeds/
│   └── diagrams/
├── datasets/
│   ├── raw/
│   ├── interim/
│   ├── processed/
│   └── README.md
├── notebooks/
├── docs/
│   ├── product/
│   ├── data/
│   ├── analytics/
│   ├── 04-mathematical-modeling/
│   ├── 05-operations-research/
│   ├── 06-simulation-engine/
│   ├── simulation/
│   ├── architecture/
│   ├── design/
│   ├── adr/
│   └── deployment/
├── tests/
├── scripts/
├── .github/
├── AGENTS.md
├── .env.example
├── .gitignore
├── docker-compose.yml
├── CONTRIBUTING.md
└── LICENSE
```

Do not create every empty directory immediately. Add folders when their first artifact is ready.

### Required modular boundaries

The implementation should keep these responsibilities independently testable (exact file layout may evolve through ADRs):

```text
backend/
  app/
    data/
    analytics/
      basket_analysis/
    modeling/
      missions/
      discovery/
      demand/
      metrics/
    optimization/
      formulations/
      objectives/
      constraints/
      solvers/
      validation/
      evaluation/
    simulation/
      customers/
      navigation/
      experiments/
    api/
    persistence/
tests/
  unit/
    modeling/
    optimization/
    simulation/
  integration/
  fixtures/
docs/
  04-mathematical-modeling/
  05-operations-research/
  06-simulation-engine/
```

Do not couple solver-specific data structures to API response schemas or frontend components. Optimization formulations should be independently testable and should return a stable, solver-neutral result structure.

# 9. GitHub milestone mapping

| Milestone | Phase | Target outcome |
|---|---:|---|
| v0.1 | 0 | Product, modelling and OR requirements baseline approved |
| v0.2 | 1 | Data foundation and canonical schema |
| v0.3 | 2 | Market Basket Analysis engine |
| v0.4 | 3 | Mathematical modelling foundation |
| v0.5 | 4 | First constrained optimization capability |
| v0.6 | 5 | Repeatable customer and scenario simulation |
| v0.7 | 6 | Backend services and persistence |
| v0.8 | 7 | Retail analytics frontend |
| v0.9 | 8 | Interactive ShelfLab |
| v0.10 | 9 | Decision intelligence and recommendations |
| v0.11 | 10 | Retail Quest and guided learning |
| v1.0 | 11 | QA, deployment, documentation, and public release |

Milestones may overlap in calendar time, but phase exit gates must remain explicit. A milestone should close only when its acceptance evidence is attached to the relevant issues or pull requests.

# 10. Initial GitHub epics and issues

Create one epic per phase. The following initial issues should be created before implementation begins.

### Epic: Phase 0 — Product Definition and Governance
- Approve product vision, target users, scope, and v1.0 non-goals.
- Create retail decision/use-case catalogue.
- Define mathematical modelling requirements and glossary.
- Define shelf allocation problem statement and preliminary constraints.
- Define dataset requirement checklist and traceability matrix.
- Create ADR process and repository governance.

### Epic: Phase 1 — Data Engineering and Foundation
- Research candidate datasets against required use cases.
- Profile candidate datasets and document data quality.
- Define canonical transaction, product, category, store, and layout schemas.
- Implement ingestion, cleaning, and validation pipeline.
- Document missing fields and synthetic-data policy.

### Epic: Phase 2 — Market Basket Analysis
- Build transaction basket construction.
- Implement frequent itemset mining.
- Generate association rules and metrics.
- Add evaluation, edge-case tests, and explainability.
- Expose a stable analytics interface.

### Epic: Phase 3 — Mathematical Modelling
- Establish model specification and assumptions register.
- Define customer mission and demand representation.
- Implement product discovery and purchase propensity baseline.
- Define store geometry and navigation representation.
- Define revenue/profit metrics and model validation.

### Epic: Phase 4 — Operations Research and Optimization
- Implement solver-neutral formulation interfaces.
- Implement shelf allocation formulation and feasibility checker.
- Benchmark solver candidates on small representative cases.
- Add baseline heuristic and solution explanation.
- Implement route optimization baseline.
- Evaluate multi-objective trade-off presentation.

### Epic: Phase 5 — Simulation Engine
- Implement simulation run configuration and seed management.
- Implement customer mission and session execution.
- Integrate discovery, navigation, and purchase models.
- Aggregate business and customer metrics.
- Add repeated-run uncertainty reporting.
- Connect optimizer output to scenario evaluation.

### Epic: Phases 6–11 — Productization and Release
- Backend services and persistence.
- Frontend dashboard and Basket Intelligence.
- ShelfLab layout editor.
- Decision intelligence and recommendations.
- Retail Quest and learning content.
- QA, security, deployment, and public release.

# 12. Risks and controls

| Risk | Impact | Control |
|---|---|---|
| Dataset lacks price/quantity | Misleading revenue estimates | Select suitable data or label synthetic attributes |
| Restrictive dataset license | Cannot redistribute data | Verify license; provide download instructions |
| Association misinterpreted | Incorrect merchandising claims | Explain metrics and causation limits |
| Unrealistic simulation assumptions | Misleading results | Assumptions register, sensitivity and repeated runs |
| Excessive scope | Delivery stalls | Stage gates and issue-level scope |
| UI precedes model contracts | Rework | Define data/API contracts first |
| Infrastructure over-engineered | Slower delivery | Modular monolith; scale based on evidence |
| Game rewards simulation luck | Poor learning | Transparent scoring and repeated-run metrics |
| Results not reproducible | Weak credibility | Persist seed, configuration and model version |

Additional modelling and optimization risks:
| Risk | Control |
|---|---|
| Dataset lacks cost, margin, dimensions, shelf capacity, or customer paths | Treat as a data gap; narrow scope or use labelled synthetic parameters |
| Association rules are interpreted as causal effects | Explicitly separate descriptive MBA from purchase-propensity models |
| Optimizer returns mathematically valid but operationally unrealistic layouts | Encode domain constraints and independently validate solutions |
| Objective weights hide business trade-offs | Expose objective components, weights, and Pareto alternatives |
| Solver times out or reports infeasibility | Preserve solver status, bounds/gap where available, and diagnostics |
| Simulation noise creates misleading comparisons | Use repeated runs, comparable seeds, and uncertainty reporting |
| Model overfits a small public dataset | Use simple baselines, sensitivity analysis, and explicit limitations |
| Synthetic data is mistaken for observed data | Enforce evidence labels throughout storage, API, and UI |

# 13. Decisions to resolve as ADRs

| Decision | Proposed default | Resolve by |
|---|---|---|
| Application architecture | Modular monolith | Phase 0 |
| Primary dataset | Research first | Phase 1 |
| Data redistribution | Do not commit until license verified | Phase 1 |
| Transaction grain | One transaction-item row | Phase 1 |
| Basket representation | Binary presence for standard MBA; retain quantity separately | Phase 2 |
| Algorithms | Apriori and FP-Growth | Phase 2 |
| Store geometry | 2D grid or graph initially | Phase 3 |
| Navigation | Deterministic graph pathfinding baseline | Phase 3 |
| Customer behaviour | Configurable probabilistic model | Phase 3 |
| Simulation execution | Synchronous for small runs; background only when justified | Phases 4–7 |
| Frontend rendering | 2D/top-down or isometric web UI | Phases 5–6 |
| 3D engine | Not required for v1.0 | Revisit only if justified |
| Authentication | Defer until user accounts/workspaces require it | Phase 4 |
| Deployment provider | Decide when hosting constraints are known | Phase 10 |

---

Additional ADRs to resolve:
- ADR: Initial optimization solver and formulation abstraction.
- ADR: Shelf-slot representation and capacity units.
- ADR: Store geometry and graph conversion.
- ADR: Deterministic versus stochastic simulation baseline.
- ADR: Random seed and experiment reproducibility strategy.
- ADR: Objective weighting and multi-objective reporting.
- ADR: Synthetic parameter governance and evidence labels.

# 14. First execution sequence

Do not start by downloading a dataset and retrofitting a project around its columns. Begin with the decision problems and data requirements.

1. Review and approve the product scope, target audiences, and v1.0 non-goals.
2. Complete Phase 0 Stage 0.4: retail decision catalogue, mathematical modelling requirements, preliminary shelf allocation formulation, and dataset checklist.
3. Define the minimum viable product and slot schemas, including units and provenance.
4. Identify candidate public datasets and assess them against the Phase 0 checklist.
5. Select a dataset only after recording its strengths, missing fields, licence, and permitted use.
6. Build the data foundation and transaction basket model.
7. Implement and validate MBA.
8. Implement the first mathematical model baselines.
9. Implement and validate the first shelf allocation optimization.
10. Build the simulation engine and evaluate baseline versus optimized layouts.
11. Productize through backend, frontend, ShelfLab, decision intelligence, and learning modules.
12. Complete QA, documentation, deployment, and v1.0 release.

**Immediate next action:** complete and review the Phase 0 modelling and OR requirements before conducting dataset research.

# 15. v1.0 success definition

SmartShelf v1.0 is successful when:
- A user can load and explore a documented retail dataset.
- Data quality and provenance are visible.
- A user can inspect frequent itemsets and association rules with appropriate explanations and limitations.
- At least one mathematical model is documented, tested, and configurable.
- At least one constrained shelf allocation problem is solved by an optimization engine.
- Every returned optimization solution is independently checked against hard constraints.
- Solver status and relevant diagnostics are retained.
- A user can create and save a valid store layout in ShelfLab.
- A user can compare a baseline and alternative layout through repeatable simulation.
- Simulation outputs expose assumptions, seeds, run counts, and uncertainty.
- The product distinguishes observed, derived, synthetic, modelled, optimized, and simulated information.
- Core workflows have automated tests and user-facing documentation.
- The application can be run from a clean setup using documented instructions.

### Mathematical and OR quality bar

The first optimization feature must demonstrate more than a solver call:
- A written formulation with decision variables, objective, and constraints.
- A small hand-verifiable test case.
- Feasibility validation independent of the solver.
- A baseline/heuristic comparison.
- Clear handling of infeasible and time-limited cases.
- Reproducible inputs, configuration, and outputs.
- An explanation of what the result means and what it does not mean.

### Simulation quality bar

Simulation results must:
- Be repeatable with a fixed seed and configuration.
- Use transparent assumptions.
- Include multiple runs for stochastic comparisons.
- Report variability, not just a single output.
- Avoid claiming real-world causal uplift without a controlled field experiment.
