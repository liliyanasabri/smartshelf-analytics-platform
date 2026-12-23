# SmartShelf Analytics

### Retail Intelligence, Mathematical Optimization & Interactive Store Simulation

**Understand the basket. Optimize the shelf. Grow the business.**

SmartShelf Analytics is a retail intelligence and decision-support platform designed to connect transaction analytics with mathematical modelling, operations research, constrained optimization, and interactive supermarket simulation.

The project aims to help users explore retail purchasing patterns, formulate merchandising decisions as mathematical problems, test candidate shelf layouts, and compare potential outcomes through transparent, reproducible simulations.

> **Project status:** Planning and requirements definition. The capabilities described below are the intended product scope; they should not be interpreted as already implemented.

---

## Contents

- [Vision](#vision)
- [Why SmartShelf](#why-smartshelf)
- [Core capabilities](#core-capabilities)
- [How the platform fits together](#how-the-platform-fits-together)
- [Mathematical modelling and operations research](#mathematical-modelling-and-operations-research)
- [Technology direction](#technology-direction)
- [Planned architecture](#planned-architecture)
- [Roadmap](#roadmap)
- [Project documentation](#project-documentation)
- [Analytical integrity](#analytical-integrity)
- [Getting started](#getting-started)
- [Project status and contribution](#project-status-and-contribution)
- [License](#license)

## Vision

Retail data contains signals about what customers buy, which products are associated, and how demand varies across products and categories. Turning those signals into better merchandising decisions requires more than descriptive dashboards.

SmartShelf Analytics is being developed around a connected workflow:

1. Explore and prepare retail transaction data.
2. Discover product associations using Market Basket Analysis.
3. Represent customer, product, shelf, and store behaviour through explicit mathematical models.
4. Formulate merchandising decisions as constrained optimization problems.
5. Design and edit supermarket layouts in an interactive workspace.
6. Evaluate candidate decisions using repeatable customer and revenue simulations.
7. Compare outcomes, constraints, assumptions, and trade-offs.

The goal is to create a practical learning and experimentation environment that brings retail analytics, applied mathematics, operations research, and interactive decision support together.

## Why SmartShelf

Many retail analytics workflows stop at reporting what happened. SmartShelf aims to explore the next question:

**Given what we know about products, baskets, store layout, and customer behaviour, what decisions could we test—and what trade-offs would those decisions create?**

The platform is intended to connect several disciplines:

- **Retail analytics** to understand historical performance.
- **Market Basket Analysis** to discover descriptive product relationships.
- **Mathematical modelling** to represent customer missions, product discovery, demand, and store geometry.
- **Operations research** to formulate decisions, objectives, and constraints.
- **Mathematical optimization** to identify feasible and potentially better product placements or layouts.
- **Simulation** to evaluate candidate decisions under explicit behavioural assumptions.
- **Decision intelligence** to communicate results and trade-offs.

The project is both a professional analytics application and an interactive environment for learning and experimentation.

## Core capabilities

The following capabilities describe the planned product scope. They will be delivered incrementally.

| Module | Planned capability |
|---|---|
| **Retail Intelligence Dashboard** | Explore sales, revenue, basket, product, and category performance. |
| **Data Workspace** | Inspect datasets, ingestion, data quality, preprocessing, and data provenance. |
| **Basket Intelligence** | Discover frequent itemsets and association rules using methods such as Apriori and FP-Growth. |
| **Mathematical Modelling Workbench** | Inspect model assumptions, parameters, variables, equations, and validation results. |
| **Optimization Workbench** | Define and solve constrained decision problems, inspect feasibility, and compare objectives. |
| **ShelfLab** | Create and edit an interactive supermarket layout and assign products to shelf locations. |
| **Customer Simulation** | Simulate customer missions, movement, product discovery, and purchasing behaviour. |
| **Revenue Simulator** | Run repeatable scenarios and compare estimated commercial and customer outcomes. |
| **Decision Intelligence** | Review recommendations, model explanations, constraints, and trade-offs. |
| **Retail Quest** | Complete guided challenges that introduce retail analytics, modelling, and optimization concepts. |

### Planned user experience

SmartShelf is intended to serve both:

- **General users**, through approachable visual interactions and guided challenges.
- **Retail, data, and operations research users**, through transparent data, models, optimization formulations, and scenario results.

Advanced model settings should be available without making the basic experience unnecessarily difficult to use.

## How the platform fits together

The intended analytical workflow is:

```text
                 RETAIL TRANSACTION DATA
                           |
                           v
                DATA ENGINEERING LAYER
           Ingestion / Cleaning / Validation
                           |
                           v
                  ANALYTICS ENGINE
              Retail KPIs / Basket Analysis
                           |
                           v
               MATHEMATICAL MODELLING
          Demand / Missions / Discovery / Layout
                           |
                           v
              OPTIMIZATION ENGINE
          Objectives / Decision Variables /
                 Constraints / Solvers
                           |
                           v
                  SIMULATION ENGINE
         Customer Movement / Purchase Behaviour /
                 Scenario Evaluation
                           |
                           v
                DECISION INTELLIGENCE
           Compare / Explain / Evaluate / Learn
                           |
                           v
                 SMARTSHELF INTERFACE
       Dashboard / Optimization Workbench / ShelfLab
                  / Retail Quest
```

The engines have distinct responsibilities:

| Engine | Main question | Responsibility |
|---|---|---|
| Analytics Engine | What happened? | Summarizes observed data and discovers descriptive patterns. |
| Mathematical Modelling | How can we represent the system? | Defines variables, parameters, relationships, and assumptions. |
| Optimization Engine | What decision is best under the formulation? | Searches for feasible solutions that optimize stated objectives. |
| Simulation Engine | What might happen under these assumptions? | Evaluates candidate decisions through repeatable simulated scenarios. |
| Decision Intelligence | What should we understand about the result? | Explains performance, constraints, uncertainty, and trade-offs. |

An optimization result is only as meaningful as its formulation, data, and assumptions. Simulation can help compare candidate decisions, but it does not by itself establish real-world causal impact.

## Mathematical modelling and operations research

Mathematical modelling and operations research are foundational parts of SmartShelf—not optional add-ons.

Planned problem areas include:

### 1. Product association and basket behaviour

- Frequent itemset mining.
- Association rules and measures such as support, confidence, and lift.
- Basket composition and product affinity exploration.
- Clear separation between descriptive association and causal effects.

### 2. Product-to-shelf allocation

Formulate product placement as a constrained assignment problem. A binary decision variable can represent whether a product is assigned to a particular shelf slot.

Potential considerations include:

- Shelf and slot capacity.
- Product space requirements.
- Product eligibility and placement rules.
- Category or zone requirements.
- Adjacency preferences.
- Estimated product or placement value.

The initial formulation will prioritize feasibility, explainability, and small test cases that can be checked independently.

### 3. Store layout and customer navigation

- Represent walkable store space as a graph.
- Calculate feasible paths and shortest routes.
- Explore multi-stop shopping routes where justified.
- Respect obstacles, reachability, and layout constraints.

More advanced routing formulations will only be introduced when they address a defined product use case.

### 4. Multi-objective decision-making

Retail decisions can involve competing goals, for example:

- Increase estimated revenue or gross profit.
- Improve product exposure.
- Reduce customer walking distance.
- Improve shopping mission completion.

SmartShelf intends to make these trade-offs visible rather than hide them behind one unexplained score. Weighted objectives and Pareto trade-off analysis may be used where appropriate.

### 5. Simulation-based evaluation

Candidate layouts can be evaluated through repeated simulation runs using explicit customer-behaviour assumptions. Results may include:

- Simulated basket and sales outcomes.
- Estimated revenue and gross profit, where input data supports them.
- Customer travel distance.
- Product discovery and exposure.
- Mission completion.
- Variability across repeated runs.

Simulation results will be labelled as estimates, not guaranteed outcomes.

## Technology direction

The technology choices below are the current planning direction, not a claim that the full stack has already been implemented. Final choices will be confirmed through architecture decisions as the project progresses.

| Layer | Planned technologies |
|---|---|
| Frontend | React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Python; FastAPI is a candidate |
| Database | PostgreSQL |
| Data processing | Python, Pandas, NumPy |
| Basket analysis | MLxtend or a tested implementation of selected algorithms |
| Mathematical computing | NumPy, SciPy; SymPy where symbolic mathematics is useful |
| Optimization | Select an appropriate initial solver stack after formulation and benchmarking (candidates include OR-Tools, Pyomo, PuLP, or `scipy.optimize`) |
| Graph modelling | NetworkX |
| Simulation | Python; SimPy only if discrete-event complexity warrants it |
| Testing | Pytest |
| Visualization | Chart.js or an appropriate React charting library |
| Development and deployment | Docker, GitHub Actions |

Dependencies will be selected based on actual requirements. The project will avoid adding multiple overlapping optimization libraries before the first representative problem has been formulated and benchmarked.

## Planned architecture

The repository is expected to evolve toward a modular structure similar to:

```text
smartshelf-analytics-platform/
|
├── README.md
├── AGENTS.md
├── SmartShelf_Analytics_Master_Project_Plan.md
|
├── backend/
│   └── app/
│       ├── data/
│       ├── analytics/
│       │   └── basket_analysis/
│       ├── modeling/
│       │   ├── missions/
│       │   ├── discovery/
│       │   ├── demand/
│       │   └── metrics/
│       ├── optimization/
│       │   ├── formulations/
│       │   ├── objectives/
│       │   ├── constraints/
│       │   ├── solvers/
│       │   ├── validation/
│       │   └── evaluation/
│       ├── simulation/
│       ├── api/
│       └── persistence/
|
├── frontend/
|
├── tests/
│   ├── unit/
│   ├── integration/
│   └── fixtures/
|
├── docs/
│   ├── product/
│   ├── architecture/
│   ├── data/
│   ├── analytics/
│   ├── 04-mathematical-modeling/
│   ├── 05-operations-research/
│   └── 06-simulation-engine/
|
└── .github/
```

This is a target structure for planning. Directories and implementation details will be introduced as the corresponding phases begin.

## Roadmap

SmartShelf will be delivered through 12 phases:

| Phase | Focus | Intended outcome |
|---:|---|---|
| 0 | Product Definition and Project Governance | Product scope, retail decision catalogue, modelling requirements, and dataset criteria. |
| 1 | Data Engineering and Data Foundation | Documented dataset, validated schemas, and reproducible data preparation. |
| 2 | Market Basket Analysis Engine | Frequent itemsets, association rules, and analytical evaluation. |
| 3 | Mathematical Modelling | Explicit and tested models for relevant retail and customer behaviour. |
| 4 | Operations Research and Mathematical Optimization | At least one constrained shelf allocation capability with validated solutions. |
| 5 | Simulation Engine | Repeatable customer and scenario simulation with uncertainty reporting. |
| 6 | Backend Architecture and Service Integration | Application services, APIs, and persistence. |
| 7 | Frontend and Analytics Experience | Interactive retail dashboard and analytics workflows. |
| 8 | ShelfLab Store Layout Designer | Interactive store layout and product placement experience. |
| 9 | Decision Intelligence and Recommendations | Explainable scenario comparisons and decision support. |
| 10 | Gamification and Learning | Guided retail and optimization challenges. |
| 11 | QA, Security, Deployment and Public Release | Tested, documented, and deployable v1.0 release. |

The detailed stages, tasks, deliverables, acceptance criteria, and exit gates are maintained in the **Master Project Plan**.

## Project documentation

| Document | Purpose |
|---|---|
| [`SmartShelf_Analytics_Master_Project_Plan.md`](SmartShelf_Analytics_Master_Project_Plan.md) | Main project scope, detailed 12-phase roadmap, requirements, acceptance criteria, and delivery plan. |
| [`AGENTS.md`](AGENTS.md) | Operational engineering guidance for AI coding agents and automated contributors. |
| `docs/04-mathematical-modeling/` | Mathematical model specifications, assumptions, notation, and validation. |
| `docs/05-operations-research/` | Optimization problem formulations, objectives, constraints, solver decisions, and evaluation. |
| `docs/06-simulation-engine/` | Simulation design, behavioural assumptions, experiments, and uncertainty reporting. |

## Analytical integrity

SmartShelf will distinguish between different types of information and results:

| Classification | Meaning |
|---|---|
| **Observed** | Directly recorded in the selected source dataset. |
| **Derived** | Calculated deterministically from observed or documented inputs. |
| **Synthetic** | Artificially generated and clearly identified as such. |
| **Modelled** | Estimated through a documented mathematical or statistical model. |
| **Optimized** | A decision returned by a solver under a specified formulation. |
| **Simulated** | An outcome produced by running a scenario model. |

Important limitations:

- Association rules describe patterns in historical baskets; they do not prove that placing products together causes customers to buy them.
- A mathematical optimum is optimal only relative to its stated objective, constraints, inputs, and solver result.
- Simulated outcomes depend on model structure and behavioural assumptions.
- Missing values such as product costs, margins, shelf dimensions, or customer paths will not be silently invented.
- Synthetic inputs may be used for controlled demonstrations, but must remain clearly labelled.
- Real-world impact requires appropriate validation, potentially including controlled field experiments.

## Getting started

The project is currently in its planning and requirements-definition stage. Implementation setup instructions will be added when the initial application scaffold and development environment are established.

For now:

1. Review this README for the product overview.
2. Read [`SmartShelf_Analytics_Master_Project_Plan.md`](SmartShelf_Analytics_Master_Project_Plan.md) for the detailed project plan.
3. Review [`AGENTS.md`](AGENTS.md) if you are using an AI coding agent or automated contributor.
4. Begin with **Phase 0 — Product Definition and Project Governance**, especially the retail decision and modelling requirements baseline.
5. Do not select a dataset until the Phase 0 dataset requirements have been reviewed.

No production dataset, API service, or deployed application is implied by this planning document.

## Project status and contribution

SmartShelf Analytics is being planned and built incrementally. Early contributions should focus on clear problem definitions, sound mathematical formulations, data provenance, small verifiable examples, and modular implementation.

Before proposing or implementing a feature:
- Identify the retail decision or user problem it addresses.
- Explain the required data and assumptions.
- Define measurable acceptance criteria.
- Consider how the result will be validated.
- Keep the implementation within the current phase scope.

Issues and contribution guidance will be added as the repository implementation matures.

## License

A project license has not yet been selected. Until a license is added to the repository, do not assume that the source code or other project materials are available for unrestricted reuse.
