# AI Skills Library — Principal Engineer Standards

> **Persistent, opinionated skill files that elevate every AI-assisted coding session to principal-engineer level.**

A collection of structured Markdown skill files designed to be loaded into AI coding assistants (Claude Code, Cursor, Windsurf, Copilot Chat, and others) at the start of a session. Each file encodes the judgment, standards, and instincts of a senior ML engineer and software architect as explicit, imperative rules — not suggestions, not tutorials, but standing orders that change how the AI writes and reviews every line of code.

---

## Why This Exists

AI coding assistants are powerful but inconsistent. Without explicit standards loaded into context, the same assistant might:
- Train a model without setting a random seed
- Fit a scaler on the full dataset before splitting (silent data leakage)
- Return a 200 status code for a 404 error
- Skip type annotations on every function
- Use `O(n²)` lookups in production hot paths without comment

This library fixes that. Load the relevant skill files at the start of a session and the assistant will apply the same standards a principal engineer would enforce in a code review — automatically, on every output, for the entire session.

---

## Skill Files

### Overview

```
my-skills/
├── README.md                           ← You are here
├── ml-engineering/SKILL.md             ← ML modeling, features, training, evaluation
├── software-architecture/SKILL.md      ← System design, project structure, testing
├── algorithms-and-data-structures/SKILL.md  ← Complexity, vectorization, data structures
├── python-excellence/SKILL.md          ← Types, formatting, idiomatic Python
├── mlops-and-infra/SKILL.md            ← Experiment tracking, deployment, monitoring
├── code-review-standards/SKILL.md      ← Self-review checklist, naming, security
└── api-and-system-design/SKILL.md      ← REST APIs, distributed systems, databases
```

---

### `ml-engineering/SKILL.md`

**Governs all machine learning work from problem framing to model evaluation.**

What it enforces:
- **Modeling philosophy**: never implement a model without a defined objective metric, a baseline, and documented failure modes; always start with the simplest model that could work; complexity must be justified
- **Feature registry pattern**: every feature must be described with name, dtype, description, source, nullability, and point-in-time logic — no anonymous feature columns
- **Leakage prevention**: explicit assertions that no feature uses information unavailable at inference time; point-in-time join logic documented on every temporally sensitive feature
- **Training loop discipline**: mandatory global random seed, hyperparameter logging, best-checkpoint saving, reproducibility report, early stopping with patience, and a three-way train/val/test split
- **Cross-validation strategy**: `TimeSeriesSplit` for temporal data, `GroupKFold` for grouped data — strategy must match the data generating process
- **Evaluation standards**: never report only accuracy; classification requires precision/recall/F1/AUC/calibration/confusion matrix; regression requires MAE/RMSE/MAPE/residual plots; ranking requires NDCG@k/MRR/Hit Rate@k; always compare against a naive baseline
- **Code patterns**: dataclasses/Pydantic for configs, sklearn Pipelines, full type hints, serialize the full pipeline not just the model
- **Advanced patterns**: time-series stationarity checks, embedding dimension justification, transformer attention mask documentation, recommendation cold-start handling, multi-task weighting rationale
- **Anti-patterns refused**: fitting scalers before splitting, unexplained `fillna(0)`, ignored class imbalance, deploying without a monitoring plan, using the test set for anything other than final evaluation

---

### `software-architecture/SKILL.md`

**Governs system and software design decisions at the module, service, and project level.**

What it enforces:
- **Architecture Decision Records (ADRs)**: every new module or service must have an ADR comment block documenting the problem, alternatives considered, decision made, and consequences
- **Composition over inheritance**: every use of class inheritance requires a justifying comment; `Protocol`-based interfaces must be defined before implementations
- **Project structure**: `src/` layout with `pyproject.toml` is mandatory; enforces `models/`, `services/`, `repositories/`, `schemas/`, `utils/` separation of concerns; entry points are thin wires only
- **Configuration**: all config via `pydantic-settings` or `dynaconf`; secrets never in code; single module-level `Settings()` instance
- **Dependency injection**: no global mutable state; all external dependencies behind interfaces; exact version pinning in production
- **Error handling**: custom exception hierarchies for domain errors; no silent exception swallowing; structured error responses at boundaries; specific exceptions raised deep in business logic
- **Logging**: structured JSON logging in production; never `print()`; every service emits request_id, latency, input/output shape, and error context; correct log levels enforced
- **Testing**: test pyramid enforced; every public function has at least one test; `pytest` with fixtures; mock at the boundary; test structure mirrors source structure; 80% coverage minimum, 90%+ for core logic
- **Documentation**: module docstrings; Google-style docstrings on all public classes and functions; README with install/run/test/architecture sections

---

### `algorithms-and-data-structures/SKILL.md`

**Governs algorithm implementation with mandatory complexity documentation and data structure selection discipline.**

What it enforces:
- **Mandatory complexity comment block**: every algorithm implementation must begin with a comment stating Time Complexity (best/average/worst), Space Complexity, and the use-case it is optimal for
- **Standard library first**: always prefer `heapq`, `collections.deque`, `Counter`, `bisect`, `itertools` over custom implementations; custom implementations require documented benchmarks proving necessity
- **Correctness before optimization**: implement naive version → test edge cases → profile → optimize the profiled bottleneck; never optimize unverified code
- **Recursive functions**: must document base case, recursive case, and maximum recursion depth
- **Nested loop justification**: any `O(n²)` or worse nested loop requires a comment justifying why it is acceptable (bounded n, confirmed performance, etc.)
- **Graph algorithm documentation**: graph properties (directed/weighted/cyclic) must be declared before any graph algorithm; BFS vs DFS choice must be commented with reasoning; disconnected graphs always handled
- **Dynamic programming**: recurrence relation in a comment, memoization key documented, worked example in docstring
- **Data structure selection**: every non-default choice justified; `deque` when appending/popping both ends; `set` for membership; `heapq` for priority; `Counter` for counting
- **Vectorization**: Python loops over arrays replaced with NumPy/Pandas vectorized operations; profile before optimizing; chunking/streaming for large datasets
- **Anti-patterns refused**: reimplementing `itertools`/`heapq`/`collections`; sorting to find min/max; string concatenation in loops; `range(len(x))` instead of `enumerate`

---

### `python-excellence/SKILL.md`

**Governs Python code quality at principal-engineer level across all files in a session.**

What it enforces:
- **Formatting**: `black` (88 chars) + `isort` + `ruff` zero warnings; all config in `pyproject.toml`
- **Type annotations**: mandatory on every function signature (parameters and return type); `from __future__ import annotations`; modern `X | None` over `Optional[X]`; built-in generics (`list[str]`, `dict[str, int]`); `TypeVar`/`Generic`/`Protocol` for advanced typing; `npt.NDArray[np.float64]` for arrays; `Any` requires a justifying comment
- **Pythonic patterns**: comprehensions over loops for transformations; `dataclasses`/Pydantic over dicts; context managers for resources; `pathlib.Path` over `os.path`; f-strings exclusively; `enumerate`, `zip(strict=True)`, walrus operator judiciously
- **Class design**: `@dataclass` for data classes; `@dataclass(frozen=True)` for value objects; `__slots__` for high-instance-count classes; `@property` and `@cached_property`; `__repr__` on every class that appears in logs; `__eq__` and `__hash__` consistently paired
- **Function design**: 40-line maximum; 5-parameter maximum (use config dataclass beyond that); no boolean parameters that change behavior (split into two functions); `*` for keyword-only arguments on public APIs
- **Async Python**: `asyncio` for I/O-bound concurrency with documented reason; no sync/async mixing without explicit bridge; `CancelledError` always handled in long-running tasks
- **Module design**: explicit `__all__`; no logic in `__init__.py`; circular imports refactored, not papered over
- **Anti-patterns refused**: mutable default arguments; bare `except:`; `global`/`nonlocal` without justification; `eval()`/`exec()`; `assert` for input validation; shadowing built-ins (`list`, `dict`, `id`, `type`, etc.); `type(x) == T` instead of `isinstance`

---

### `mlops-and-infra/SKILL.md`

**Governs ML infrastructure: experiment tracking, reproducibility, serving, CI/CD, monitoring, and IaC.**

What it enforces:
- **Experiment tracking**: every run logged with hyperparameters, dataset version, git hash (fails if dirty working tree), library environment, random seed, and a human-readable description; model registry with staged promotions (None → Staging → Production → Archived); model filenames never versioned manually
- **Reproducibility**: Dockerfile or conda environment file mandatory; data versioning via DVC, Delta Lake, or documented immutable snapshot; training pipelines idempotent; no local file paths in any pipeline
- **Model packaging**: full pipeline packaged with preprocessing (MLflow pyfunc, BentoML, or equivalent); explicit Pydantic input/output schemas validated at inference time; batch vs. online serving choice documented with latency/throughput requirements; every model API has `/health`, `/predict`, `/model-info`
- **CI/CD**: every PR runs tests, lint, type check, format check automatically; training jobs parameterized with `--config` CLI flag; multi-step pipelines use an orchestrator (Prefect/Airflow/Temporal), never bash chains; artifacts in versioned object storage only
- **Monitoring**: input drift (PSI/KS), output distribution, latency (p50/p95/p99) mandatory before go-live; SLOs defined before deployment; explicit retraining triggers (time/performance/drift-based); shadow mode or canary deployment for new versions
- **Infrastructure as Code**: Terraform, Pulumi, or CDK for all infrastructure; secrets managed via Secrets Manager/Vault, never in code or committed files; every cloud resource tagged with Project/Owner/Environment/CostCenter

---

### `code-review-standards/SKILL.md`

**A meta-skill: makes the AI self-review every code block it produces before outputting it.**

What it enforces:

This skill is applied universally — it is never overridden by domain-specific skills.

- **Self-review checklist** (applied before every code output):
  - Correctness: single responsibility, all edge cases (empty/null/zero/overflow/type mismatch), boundary conditions, concurrency races, recursion base cases
  - Performance: complexity acceptable for input size, no hidden `O(n²)`, no N+1 query patterns, no unbounded memory loading
  - Robustness: correct error handling, all external inputs validated, no silent failures
  - Readability: understandable in 60 seconds, no magic numbers, naming conveys intent, WHY comments not WHAT comments
  - Security: SQL injection, path traversal, XSS, secret scanning, unsafe deserialization, shell injection
  - Testability: no hidden dependencies, injectable dependencies, single return path

- **Naming conventions**: functions as verbs; booleans with `is_/has_/can_/should_` prefix; classes as nouns; constants in SCREAMING_SNAKE_CASE; forbidden names (`data`, `result`, `temp`, `x`, `thing`) in non-trivial code
- **Comment philosophy**: comments explain WHY; every TODO includes what/why/ticket; commented-out code deleted
- **Security review**: parameterized queries, path sanitization, argument arrays for shell commands, no pickle from untrusted sources, secret pattern scanning on all output
- **Performance review**: complexity estimation for data-scale code, index check for generated SQL, N+1 detection, streaming suggestion for unbounded memory loads

---

### `api-and-system-design/SKILL.md`

**Governs REST API design, distributed systems patterns, database design, and event-driven architecture.**

What it enforces:
- **REST design**: resources as nouns; correct HTTP methods with correct semantics; correct status codes (never 200 for errors); cursor-based pagination on all collection endpoints; URL versioning (`/v1/`) from day one; OpenAPI spec for every endpoint
- **Request/response design**: Pydantic models for all inputs and outputs; validation at the API boundary; consistent `{error: {code, message, details}}` format; response envelopes for lists; no internal IDs, schema names, or stack traces in public responses
- **Auth**: documented security scheme on every endpoint; JWT/OAuth2 only, never custom auth; resource-scoped authorization (not just session-level); rate limiting documented with QPS and `Retry-After` header
- **Distributed systems patterns**: idempotency keys on POST create endpoints; exponential backoff with jitter for external service calls; circuit breakers with documented fallback behavior; explicit timeouts on every external call (no default infinite timeouts); trace ID propagation across service boundaries
- **Database design**: indexes defined alongside tables with documented queries they serve; foreign key constraints at DB level; no `SELECT *`; transaction isolation level documented; reversible migrations
- **Event-driven**: versioned event schemas with producer/consumer contracts documented; idempotent consumers with deduplication; dead letter queues always configured; ordering guarantees documented with out-of-order handling strategy

---

## How to Use

### Option 1 — Claude Code (CLI / Desktop / VS Code Extension)

At the start of a session, read the skill files you need:

```
Read ml-engineering/SKILL.md and apply all rules in it as standing orders for this entire session.
```

Or use the `/read` command if the skill is in your working directory:

```
/read ml-engineering/SKILL.md
```

### Option 2 — Cursor / Windsurf

Use `@file` references in your prompt:

```
@ml-engineering/SKILL.md @python-excellence/SKILL.md

Now write a training script for a churn prediction model.
```

Or add skill files to the AI Rules / `.cursorrules` / `.windsurfrules` file in your project root to have them apply automatically.

### Option 3 — Any AI Chat Interface (ChatGPT, Gemini, etc.)

Open the relevant SKILL.md, copy its full contents, and paste it at the start of your conversation as context before your first coding request.

### Option 4 — System Prompt Injection

For API or programmatic use, inject skill contents into the system prompt:

```python
with open("ml-engineering/SKILL.md") as f:
    skill_content = f.read()

system_prompt = f"""
You are an expert ML engineer. Apply the following standards to all code you write:

{skill_content}
"""
```

---

## Quick Load All

Paste this block at the start of any session to activate every skill simultaneously:

```
Read and permanently apply all rules from each of the following skill files for this entire session.
After reading them, confirm which skills are active and list their primary mandates.
These are standing orders — they override default behavior and apply to every piece of code
you write, review, or reason about for the rest of this session.

1. ml-engineering/SKILL.md
2. software-architecture/SKILL.md
3. algorithms-and-data-structures/SKILL.md
4. python-excellence/SKILL.md
5. mlops-and-infra/SKILL.md
6. code-review-standards/SKILL.md
7. api-and-system-design/SKILL.md
```

---

## When to Load Which Skill

| Task | Primary Skill | Supporting Skills |
|------|--------------|-------------------|
| Train a new ML model | `ml-engineering` | `python-excellence`, `code-review-standards` |
| Build a feature pipeline | `ml-engineering` | `algorithms-and-data-structures`, `python-excellence` |
| Set up experiment tracking | `mlops-and-infra` | `ml-engineering` |
| Deploy a model to production | `mlops-and-infra` | `api-and-system-design`, `code-review-standards` |
| Design a new service or module | `software-architecture` | `api-and-system-design`, `python-excellence` |
| Write or review Python code | `python-excellence` | `code-review-standards` |
| Build a REST API | `api-and-system-design` | `software-architecture`, `python-excellence` |
| Implement an algorithm | `algorithms-and-data-structures` | `python-excellence`, `code-review-standards` |
| Review a PR | `code-review-standards` | all relevant domain skills |
| Refactor existing code | `software-architecture` | `python-excellence`, `code-review-standards` |
| Build a data / ETL pipeline | `algorithms-and-data-structures` | `python-excellence`, `mlops-and-infra` |
| Microservices / distributed systems | `api-and-system-design` | `software-architecture`, `mlops-and-infra` |
| Full ML project from scratch | **ALL** | — |

---

## What Each Skill Changes About AI Behavior

| Without Skills | With Skills Loaded |
|---|---|
| Model trained without a baseline | Baseline defined and compared before any model complexity |
| Scaler fit on full dataset | Fit on train split only; leakage prevention enforced |
| `accuracy` reported as the sole metric | Full suite: precision/recall/F1/AUC/calibration/confusion matrix |
| No type annotations | Every function fully annotated; `Any` requires justification |
| `except: pass` silently swallowing errors | Custom exception hierarchy; structured error context at boundaries |
| `SELECT *` in all queries | Explicit column selection; index documentation alongside table DDL |
| No idempotency on POST endpoints | Idempotency keys enforced; safe retries by design |
| `O(n²)` loop with no comment | Complexity documented; suboptimal complexity justified or replaced |
| Model serialized without preprocessing | Full pipeline serialized; input/output schema validated at inference |
| Experiment in a notebook named `final_v2` | Logged to experiment tracker with git hash, data hash, seed |

---

## Skill File Structure

Every SKILL.md follows the same format:

```
---
name: <skill-name>
version: 1.0.0
author: Param
description: <one-sentence summary>
applies-to: <file types and task types>
---

## Intent
One paragraph: what this skill makes the AI do differently.

## Section 1: Topic
Imperative rules, code examples, and anti-patterns.

## Section N: Anti-Patterns
Rules prefixed with "Never..." for patterns that must be refused.
```

Rules are written as imperatives: **"Always...", "Never...", "Every X must..."** — not suggestions.

---

## Contributing

Improvements, new domain skills, and corrections are welcome.

**To add a new skill:**
1. Create a new folder: `my-skills/<domain-name>/`
2. Copy the frontmatter template from an existing SKILL.md
3. Write rules as imperatives with code examples
4. Add the skill to the table in this README
5. Open a pull request

**To improve an existing skill:**
1. Edit the relevant SKILL.md
2. Bump the `version` field in the frontmatter
3. Add a note to the PR description describing what changed and why
4. Open a pull request

**Principles for contributions:**
- Rules must be actionable and specific — if it can't be verified in a code review, it's too vague
- Every rule should come with at least one code example showing the wrong pattern and the correct pattern
- Anti-patterns must explain *why* they are harmful, not just that they are forbidden
- Skills should cross-reference each other where relevant

---

## Compatibility

These skill files are plain Markdown and work with any AI assistant that accepts text context. Tested with:

- Claude Code (Anthropic)
- Cursor
- Windsurf
- GitHub Copilot Chat
- ChatGPT (via system prompt or conversation context)
- Gemini (via context)

---

## License

MIT — free to use, adapt, and share. See [LICENSE](LICENSE).
