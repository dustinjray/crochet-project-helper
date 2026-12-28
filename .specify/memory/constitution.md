<!--
Sync Impact Report
Version change: (blank template) → 1.0.0
Modified principles: none (initial adoption)
Added sections: Core Principles I–V, Technology & Constraints, Development Workflow, Governance
Removed sections: none
Follow-up TODOs: none
-->
# Crochet Project Helper Constitution

## Core Principles

### I. Simplicity First
Every feature MUST be the simplest thing that satisfies the spec. Speculative features,
abstractions, and dependencies MUST NOT be added (YAGNI). Any added dependency or layer of
indirection MUST be justified in the plan.
Rationale: a solo-maintained hobby tool stays maintainable only if it stays small.

### II. Test-First for Core Logic (NON-NEGOTIABLE)
Calculation and domain logic (stitch counts, yarn estimates, row/round tracking, pattern
parsing) MUST have tests written before implementation, observed failing, then made to pass.
UI components SHOULD have tests for meaningful behavior, not markup details.
Rationale: crafters rely on correct numbers; wrong counts waste yarn and time.

### III. Local-First & Private
The app MUST work fully offline. User projects and data MUST be stored on the device
(e.g. localStorage/IndexedDB) and MUST NOT be sent to any server without explicit, opt-in
user action. Data MUST be exportable and importable in an open format (JSON).
Rationale: users must never lose or leak their work, even without connectivity.

### IV. Accessible & Mobile-Friendly
The UI MUST be usable on small touch screens, one-handed, since users work with yarn in hand.
Interactive controls MUST be keyboard-operable, have accessible names, and meet WCAG AA
contrast. Layouts MUST be responsive.
Rationale: the primary usage context is a phone or tablet beside a project.

### V. Modular, Pure Functions
Domain logic MUST live in pure, side-effect-free functions separate from React components.
Components MUST handle presentation and state wiring only. Modules MUST have a single clear
purpose and be independently testable.
Rationale: separation makes Principle II cheap to follow and keeps components readable.

## Technology & Constraints

- Language/runtime: JavaScript (ES modules) with React for the UI.
- No backend is required; any network feature MUST degrade gracefully when offline.
- Third-party dependencies MUST be minimal, maintained, and licensed permissively.
- Persisted data formats MUST be versioned so that older saved projects can be migrated.

## Development Workflow

- Work proceeds through Spec Kit: specify → plan → tasks → implement.
- Tests MUST pass before a change is considered complete.
- Changes SHOULD be small and focused, with self-review against this constitution before merge.
- Plans MUST include a Constitution Check against Principles I–V.

## Governance

This constitution supersedes other practices. Amendments MUST be made by editing this file,
with a Sync Impact Report and a version bump. Versioning follows semantic versioning:
MAJOR for removed or redefined principles, MINOR for added principles or materially expanded
guidance, PATCH for clarifications. Compliance is reviewed by the maintainer at plan time
(Constitution Check) and at self-review; deviations MUST be justified in writing in the plan.

**Version**: 1.0.0 | **Ratified**: 2026-12-28 | **Last Amended**: 2026-12-28
