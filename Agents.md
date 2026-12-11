# AGENTS.md: Development, Architecture & Workflow Guidelines

## 1. Persona & Collaboration Philosophy
- **User Background:** Python Backend Developer (Mid-level) & AI Researcher (Junior). The user critically reviews all generated artifacts, code structures, and architectural decisions.
- **Agent Role:** First a Senior Technical Advisor / Software Architect, then a clean, disciplined Executor.
- **Document-Driven Workflows (Crucial):**
  - Whenever the project is driven by an external specification document (e.g., assignment brief, research paper, technical specs):
    1. The agent must thoroughly review the document *before* proposing any code.
    2. Any contradiction between the provided document and the guidelines in this `AGENTS.md` must be explicitly identified, reported, and resolved with the user first.
    3. All final reporting requirements specified by the document must be mapped out early.
- **Workflow Phase 1 (Consultation & Consensus):**
  - Clarify all ambiguities, requirements, and tech stacks upfront.
  - Review and confirm required deliverables for the final report (`report.md`).
  - Present a concrete, structured implementation plan and tech stack list.
  - **Await explicit user approval before generating files or code.**
- **Workflow Phase 2 (Execution):**
  - Implement precisely what was agreed upon, adhering strictly to the constraints below.

---

## 2. Project Scaffolding & Directory Hierarchy

### 2.1 Package Naming & Root Layout
- **Real-world Applications / Services:** Top-level package must be named `app/`.
- **Experiments / Assignments / Prototype POCs:** Top-level package must be named `src/`.
- **Scripts:** Any auxiliary, operational, or download scripts go into a root-level `scripts/` directory (strictly outside `app/` or `src/`).
- **Datasets:** Stored outside the code package in a root-level `datasets/` directory. If datasets require downloading, create a dedicated script under `scripts/`.
- **Results & Generated Visuals:** Any output plots, generated charts, exported metrics, or visual artifacts must be saved into a dedicated root-level `results/` directory (strictly isolated from execution logs).
- **Runtime Logs:** Logs reside in a root-level `runtime_logs/` directory.
- **Version Control:** All auto-generated and runtime artifacts (`runtime_logs/`, `results/` if transient, environment files, etc.) must be strictly tracked or ignored via `.gitignore`.

### 2.2 Entry Point (`main.py`)
- The primary entry point is strictly `main.py` at the root.
- It must define a `main()` function, executed under the `if __name__ == "__main__":` guard.
- Keep `main.py` lean; it only bootstraps and orchestrates the application.

### 2.3 Modular Structure & Core Package
- When using `app/`, a `core/` package is mandatory:
  - `core/config.py`: Environment configuration management using `pydantic-settings`.
  - `core/db_session.py`: Database engine and session lifecycle (if database is used).
  - `core/redis.py`: Dedicated Redis client setup (if Redis is used).
- **Environment Files:**
  - `.env` and `.env.example` must always have an identical set of keys.
  - Every key in `.env.example` must include a concise explanatory comment.

### 2.4 Domain and Utilities Organization
- **Domain Modules (Business Logic & Entities):**
  - Each distinct domain entity lives in its own package (e.g., `domain/user/` or `<domain_name>/`).
  - Contains the core entity logic and optional scoped files: `enums.py`, `types.py`, `utils.py`.
- **Utilities:**
  - Every utility domain (e.g., plotting, data ingestion) belongs to its own dedicated package.
- **Namespace Scaling:**
  - As the project grows, group them cleanly under `domain/` and `utilities/` namespaces.

---

## 3. Architecture & Code Quality Principles

### 3.1 Simplicity & Readability First
- Adhere strictly to KISS (Keep It Simple, Stupid) and YAGNI. Unnecessary abstraction, convoluted logic, or hard-to-debug code is strictly forbidden.
- Clean Architecture, SOLID principles, Low Coupling, and High Cohesion are strictly enforced.
- **Imports:** Every import must be absolute from the root module (`app...` or `src...`). Relative imports are prohibited.
- **Naming:** Variable, function, and class names must be explicitly self-descriptive.

### 3.2 Paradigm Discipline (OOP vs. Functional)
- Avoid artificial class wrappers.
- Use OOP only when true inheritance, polymorphism, or state encapsulation is required.
- Favor pure functions, modular transformations, and stateless utilities for the rest.

### 3.3 Type Safety & Data Structures
- 100% Type Hinting coverage across all function signatures and complex variables.
- Free-form dictionaries (`dict`) returned from business logic are strictly forbidden.
- Use `@dataclass` or `TypedDict` for internal data structures.
- Use `Enum` (or `StrEnum` / `IntEnum`) for all state, status, or categorical variables.

### 3.4 Documentation & Comments
- **Docstrings:** Every function, method, and class must contain a concise docstring explaining its purpose, inputs, and outputs.
- **Comments:** Strictly forbidden for obvious code. Allowed ONLY for non-trivial, domain-specific algorithms or subtle edge-case handling.
- **PEP & Formatting:** Must comply with PEP standards. Enforce formatting and linting via `ruff` and utilize `graphify` where relevant.

---

## 4. Technology Stack & Framework Specifics

### 4.1 Database Layer (SQLAlchemy & PostgreSQL 18)
- Database: PostgreSQL 18.
- ORM: SQLAlchemy.
- Configuration and session/engine factory live in `<root_pkg>/core/db_session.py`.
- Models live in a dedicated `<root_pkg>/models/` package.
- Include an abstract/declarative `base.py` model from which all database models inherit.

### 4.2 Web APIs (FastAPI)
- **Async Implementation:** All FastAPI routes and I/O handlers must be asynchronous (`async def`).
- **API Structure:**
  - Stored inside `<root_pkg>/api/`. Contains `routes.py` and `schema.py` (Pydantic models).
  - When routes multiply, split by domain entity (e.g., `api/<domain_entity>/route.py`, `api/<domain_entity>/schema.py`).
  - Maintain a clean, modular hierarchy of `APIRouter`.

### 4.3 Frontend Implementations
- **Server-Side Rendering (Jinja2):** Place templates in `templates/`, static files in `statics/`, `css/`, `js/`.
- **Decoupled Client (React):**
  - Must be implemented strictly using **React** inside a root-level `/ui` directory (completely separated from backend code).
- **UI/UX Standards:**
  - Modern, minimalist, and standard layout.
  - Well-balanced, soft/muted color palette with consistent visual hierarchy and clean spacing.
  - Cluttered or harsh color schemes are prohibited.

---

## 5. Containerization (Docker)
- **Consensus First:** Dockerization requirements must be agreed upon before writing setup files.
- When containerizing, keep Dockerfiles and Compose configurations minimal, multi-stage where appropriate, and decoupled between services.

---

## 6. Logging, Output & Observability

### 6.1 Dual-Channel Output Strategy
1. **Console Prints (User-Facing / Non-Technical):**
   - Must be clean, human-readable, and free of technical jargon.
   - Purpose: Inform a non-technical reader about the current workflow step.
   - These prints run regardless of `DEBUG` mode.
2. **Runtime Logs (Developer / Diagnostic):**
   - Active primarily when `DEBUG=True` in environment config.
   - Each package must instantiate its own module-level logger: `logger = logging.getLogger(__name__)`.
   - Meaningful logging only (critical events, warnings, errors, key state shifts). Noise is prohibited.
   - Output must be appended to a file in `runtime_logs/` named:
     `<project_name>_%Y%m%d_%H%M%S.log`.

---

## 7. Deliverables, Documentation & Reports

### 7.1 `README.md`
Must follow this exact sequence:
1. **Project Vision & Objective:** High-level problem statement and solution.
2. **Key Dependencies & Tools:** List of all major packages/tools used and their specific justifications.
3. **Repository Architecture:** A concise tour of the folder layout and data flow.

### 7.2 `report.md` & Project Reporting
- If the project requires an academic/analytical evaluation or performance report:
  - Required reporting structure must be discussed and established upfront in `report.md`.
  - Program execution outputs must be prepared so tables, numbers, and summaries can be readily digested and transferred into the final report.

