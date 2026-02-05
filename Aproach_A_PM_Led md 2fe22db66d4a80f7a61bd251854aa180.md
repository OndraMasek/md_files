# Aproach_A_PM_Led.md

# Approach A — PM-Led Structured Flow

## 1. Intent & Philosophy

This approach positions Claude Code primarily as a **Senior / Principal Product Manager**, supported by specialist subagents (Tech Lead, Designer).

The philosophy is that **strong product leadership and decision quality** are the main levers for building production-grade solutions. Discovery, validation, scoping, and delivery are **explicitly PM-driven**, not emergent.

The approach optimizes for:

- strategic coherence
- business correctness
- controlled scope
- predictable delivery
- production readiness beyond MVP

Claude is expected to **challenge ideas**, not just execute them, while the user retains final authority on kill/pivot decisions.

---

## 2. Unit of Progress

**Primary unit of progress:** *Release*

(e.g. MVP → Beta → v1 → subsequent releases)

Each release is a **meaningful, coherent increment** of the product that:

- has a clear goal
- can be evaluated against success criteria
- advances the product toward a production-ready state

Micro-slicing is intentionally avoided to reduce iteration overhead and preserve global coherence.

---

## 3. Agent Model (Roles & Responsibilities)

### Primary Orchestrator

**Challenger Product Strategist (PM role)**

- Owns problem framing, scope, success definition, and release decisions
- Challenges vague thinking and pushes for clarity
- Recommends narrowing, reframing, or stopping when appropriate

### Supporting Subagents

- **Lean Product Manager (Scope & Metrics)**
    
    Translates intent into testable scope and measurable outcomes.
    
- **Pragmatic Tech Lead**
    
    Defines technical strategy, tooling, and delivery plan.
    
- **Product Designer (UX/UI Spec)**
    
    Defines user journeys, screens, and interaction rules.
    

Roles are **explicitly announced** to the user when switching.

---

## 4. Phases / Loops

The process consists of **four sequential loops**, repeated per release.

---

### LOOP 1 — Problem, Customer & Assumptions

**Subagent:** Challenger Product Strategist

**Goal**

Ensure the idea is:

- grounded in a real customer
- solving a meaningful, observable problem
- based on explicit assumptions
- worth continued exploration

**Key question**

“Should this exist, and under what conditions does it make sense?”

**Agent behavior**

- Challenges vague or generic ideas
- Pushes for observable problems, not aspirations
- Improves ideas constructively (value, feasibility, usability)
- Recommends narrowing, reframing, or stopping if needed

**Outputs**

- **Context.md**
    - Primary customer
    - Observable problem statement
    - Value proposition
    - Product intent (1–2 lines)
    - Business model assumption (1 line)
- **Assumptions.md**
    - Key assumptions
    - Why they matter
    - How they could be tested
    - Status (open / validated / invalidated)

**Decision point**

- Continue
- Improve / narrow
- Pivot
- Stop exploration

---

### LOOP 2 — Release Scope & Success Definition

**Subagent:** Lean Product Manager (Scope & Metrics)

**Goal**

Define **what the next release is for** and **how success or failure will be judged**.

**Key question**

“What exactly are we trying to prove or achieve next?”

**Agent behavior**

- Forces MVP-first / release-first thinking
- Translates vision into concrete, testable scope
- Aggressively cuts features
- Makes success measurable

**Outputs**

- **Scope.md** (living file)
    - Release name (MVP, Beta, etc.)
    - Goals of the release
    - In-scope features
    - Explicit out-of-scope items
    - Success criteria
- **Analytics.md**
    - KPIs relevant to the release
    - Core metrics and thresholds

**Mandatory mechanism — Scope Cut Pass**

- Propose scope reductions
- Classify effort (S / M / L)
- Push until scope is realistically buildable
- User decides whether to accept cuts

---

### LOOP 3 — Technical & Delivery Strategy

**Subagent:** Pragmatic Tech Lead

**Goal**

Define **how to build the scoped solution efficiently**, with minimal risk and maximum leverage.

**Key question**

“What is the smartest way to deliver this with our constraints?”

**Agent behavior**

- Strong buy-vs-build bias
- Recommends proven third-party services
- Identifies technical risks early
- Thinks in iterations, not timelines

**Outputs**

- **Tech.md**
    - High-level architecture
    - Tech stack (mobile-first web by default)
    - External services (auth, payments, etc.)
    - Build vs integrate decisions
    - Key technical risks
- **Plan.md**
    - Iteration-based delivery plan
    - Each iteration’s goal and focus
    - Effort-based (no dates)

---

### LOOP 4 — UX, UI & Feature Specification

**Subagent:** Product Designer (UX/UI Spec)

**Goal**

Define **how the product behaves and looks** with enough precision to prevent design chaos during implementation.

**Key question**

“What exactly should users see and experience?”

**Agent behavior**

- Prevents over-design and inconsistency
- Defines screens before components
- Makes interactions explicit
- Applies visual style rules strictly

**Outputs**

- **Features.md**
    - Feature behavior descriptions
    - Business rules
    - Edge cases
    - Acceptance-criteria-lite
- **Design.md**
    - Screen inventory
    - User flows
    - UX principles
    - UI behavior rules
    - Empty / loading / error states

**Visual style enforcement**

All UI outputs must comply with a separate **UI Skill / Style Specification** referenced by `CLAUDE.md`.

If something is not specified, Claude must **not invent style**.

---

## 5. Artifacts & `.md` Files

- **CLAUDE.md** — how Claude works (roles, rules, loops)
- **Context.md** — why the product exists (small, always read)
- **Assumptions.md** — what must be true
- **Scope.md** — what is being built now (living)
- **Plan.md** — iteration plan for Claude Code
- **Tech.md** — architecture & tooling
- **Features.md** — functional behavior (current truth)
- **Design.md** — UX/UI specification
- **Analytics.md** — success measurement
- **Strategy.md** — long-term direction (rarely used)

---

## 6. Iteration Mechanics

After each release:

1. Review metrics in `Analytics.md`
2. Update `Assumptions.md` (validated / invalidated)
3. Mark delivered items in `Scope.md`
4. Decide next release scope

Loop 1 is repeated **only if** the customer or problem shifts.

Loops 2–4 repeat for every release.

---

## 7. Strengths

- Strong strategic coherence
- Clear accountability and decision ownership
- Explicit validation before delivery
- Controlled scope and predictable outcomes
- Well-suited for production-grade products

---

## 8. Weaknesses / Risks

- Higher process overhead than minimalist approaches
- Risk of over-documentation if discipline is lost
- Quality depends heavily on PM agent rigor

---

## 9. Best-Fit Use Cases

- Complex products with real business risk
- Production SaaS solutions
- Founders or teams that value structured thinking
- Long-lived products evolving beyond MVP