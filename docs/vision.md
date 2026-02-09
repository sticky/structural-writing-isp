# Vision: Structural Writing LSP

Status: Draft  
Scope: Language Server (Cursor-first; intended to work in VS Code)

## Purpose

This project implements a Language Server that brings IDE-grade semantic
awareness to prose. The goal is to make meaning structures visible, navigable,
and testable inside natural-language documents without rewriting prose or
guessing intent.

The system treats semantic objects (Claims, Evidence, Terms, Placeholders) the
way programming languages treat symbols:

- Highlighted
- Validated
- Navigable
- Refactor-safe
- Fail-fast when broken

This LSP is designed for serious writing where correctness, traceability, and
epistemic clarity matter (research, policy, technical documentation, long-form
reasoning).

## Core idea

Writing is linear. Thinking is not.

This LSP allows authors to work non-linearly on meaning while still producing
clean, linear prose for readers. It treats semantic references in prose as
symbols, resolves those symbols against a workspace registry, and surfaces
errors, warnings, and advisory signals in real time.

The editor becomes an IDE for meaning, not just text.

## What this LSP is

- A Language Server, not a plugin hack
- Deterministic and inspectable
- Registry-backed (semantic objects live outside prose)
- Explicit-first (declared semantics are authoritative)
- Editor-facing (highlighting, diagnostics, navigation, actions)

## What this LSP is not

- Not a writing assistant
- Not an auto-rewriter
- Not a grammar checker
- Not an NLP-first system
- Not a replacement for version control or review

The LSP does not try to decide what the author "meant." It enforces what the
author has declared.

## Success criteria

This project is successful if:

- Unsupported meaning is noticed immediately
- Broken references are caught at write-time, not review-time
- Publishing failures are structural, not surprising
- Refactoring prose does not silently change meaning
- The system feels like superpowers, not bureaucracy

## Long-term direction (non-binding)

Possible future directions include:

- Meaning-aware diffs
- Graph visualization of claim-evidence networks
- Multi-client support beyond Cursor
- CI integration for content builds

None of these are required for v1.
