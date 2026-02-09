# Structural Writing LSP
Semantic structure for serious prose.

Status: Draft  
Scope: Language Server (Cursor-first; intended to work in VS Code)

Structural Writing LSP brings IDE-grade semantic awareness to prose. It treats
meaning structures (Claims, Evidence, Terms, Placeholders) as first-class
symbols so they can be highlighted, validated, navigated, and refactor-safe.

The system is explicit and deterministic: only annotated spans are semantic, and
only declared registry objects participate in validation.

## Documents

- docs/vision.md - Purpose, principles, and non-goals
- docs/spec.md - Draft specification and behavior
- docs/roadmap.md - MVP scope and future direction

## Core idea

Writing is linear. Thinking is not.

This LSP lets authors work non-linearly on meaning while still producing clean,
linear prose for readers. It does this by resolving semantic references in
prose against a workspace registry and surfacing errors, warnings, and
advisories in real time.

## Annotation model (example)

[This is a factual claim][clm:012]

[Quantum Processor][term:042]

[evd:103]

The span is the semantic target. The ID is the binding key.

## Editor experience (high level)

- Semantic highlighting via LSP semantic tokens
- Diagnostics for unresolved IDs, broken syntax, and missing evidence
- Hover details for claims, evidence, and terms
- Go-to-definition and workspace symbol search
- Code actions to create or link registry objects

## MVP (must-have)

1. Parse semantic annotations in Markdown
2. Resolve Claims, Evidence, and Terms from registry
3. Semantic highlighting (LSP semantic tokens)
4. Diagnostics for:
   - unresolved references
   - missing required evidence
   - placeholders in publishable documents
5. Hover and go-to-definition
6. Code actions to create missing registry objects

## Non-goals

- Writing assistance or rewriting
- Grammar checking
- NLP-first inference of intent
- Replacing editorial judgment

## Implementation note

Initial target runtime: Node.js + TypeScript (tentative).
Registry format is intentionally TBD.

## License

No public license yet (all rights reserved).
