# Specification (Draft)

This document describes the intended behavior of Structural Writing LSP. It is
an early draft and may change as implementation details are clarified.

## Semantic objects

The LSP recognizes and works with the following object classes:

### Claims

Atomic assertions referenced in prose. Claims are treated like functions or
propositions: testable units of meaning.

### Evidence

Support objects linked to Claims. Evidence is referenced, not implied, and is
inspectable via hover and navigation.

### Terms

Defined vocabulary with controlled meaning. Terms act like types or symbols
with definitions that anchor shared understanding.

### Placeholders

Explicit markers of incompleteness. Placeholders act like compile errors and
intentional visual pollution to highlight unfinished work.

## Prose annotation model

The LSP operates on lightweight, Markdown-compatible annotations embedded
directly in prose. These annotations are visible in source, render cleanly in
Markdown preview, and are parsed deterministically.

Canonical pattern (examples):

[This is a factual claim][clm:012]

[Quantum Processor][term:042]

[evd:103]

Rules:

- The span is the semantic target.
- The ID is the binding key (prefix:type plus identifier).
- Plain prose is never semantic unless explicitly annotated.
- IDs are resolved against the workspace registry (format TBD).

## Editor experience

### Semantic highlighting

Semantic objects are visually distinguished using layered decorations. Layers
are additive rather than exclusive. Example conceptual layers:

- Base: claim type (background tint)
- Stroke: claim strength (underline style)
- Inline: term reference (subtle emphasis)
- Overlay: errors (squiggles)
- Gutter: status markers

### Hover

Hovering over a semantic span surfaces metadata:

- Claims: type, strength, evidence count, last modified
- Evidence: citation, kind, access
- Terms: definition, scope

Hover content is read-only by default.

### Navigation

The LSP provides:

- Go-to-definition from prose to registry file
- Workspace symbol search across claims, terms, evidence
- Optional find references across documents

Navigation treats meaning objects as first-class symbols.

## Diagnostics (compiler model)

The LSP continuously validates the workspace and emits diagnostics.

### Diagnostic tiers

Errors (blocking):

- Unresolved semantic IDs
- Broken annotation syntax
- Missing required registry objects
- Publishing gates violated (when applicable)

Warnings (non-blocking):

- Claims missing required evidence
- Orphaned registry objects
- Contract or status mismatches

Advisory signals:

- Possible undeclared claims
- Claim density or cognitive load signals
- Epistemic risk heuristics

Only declared semantic objects participate in blocking or warning diagnostics.

### Status-gated behavior

Document frontmatter (for example, status) controls enforcement strictness.

Typical behavior:

- Exploratory: errors visible, not blocking
- Draft / Review: structural errors enforced
- Publishable: zero tolerance for blockers or placeholders

The LSP reflects status via diagnostics and status indicators.

## Code actions

The LSP provides context-aware actions similar to modern IDEs:

- Create claim from selection
- Create term definition
- Create evidence stub and link
- Attach existing evidence to claim
- Convert placeholder to structured placeholder
- Update claim metadata

All actions that create or modify semantic objects:

- Require explicit user invocation
- Write to registry files
- Preserve stable IDs

## Registry integration

The LSP treats the workspace registry as authoritative. It must:

- Watch registry folders for changes
- Build and maintain an in-memory semantic graph
- Resolve all references against this graph
- Detect orphaned or broken objects

Deleting or modifying a registry file immediately propagates diagnostics to all
referencing prose.

Registry file format and layout are intentionally TBD.

## Refactoring awareness

The LSP is meaning-aware, not just text-aware. It supports:

- Detecting semantic breakage during refactors
- Identifying removed or unused objects
- Preparing the ground for future meaning diffs

Refactoring prose without updating semantics is treated as a structural risk.

## Advisory NLP signals (non-authoritative)

The LSP may use heuristic or NLP-based analysis to surface advisory signals,
such as:

- This sentence resembles a factual assertion without a claim ID
- Language suggests certainty, but claim strength is speculative
- This fragment contains many claims

These signals:

- Never block builds
- Never create objects automatically
- Never override declared semantics
- Always require explicit user action to convert into structure

The LSP remains deterministic at its core.
