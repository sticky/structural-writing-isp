# Roadmap

Status: Draft

## MVP (required for v1)

1. Parse semantic annotations in Markdown
2. Registry resolution for Claims, Evidence, and Terms
3. Semantic highlighting via LSP semantic tokens
4. Diagnostics for:
   - unresolved references
   - missing required evidence
   - placeholders in publishable documents
5. Hover and go-to-definition
6. Code actions to create missing registry objects

## Near-term milestones (proposed)

### 0.1 - Parsing and resolution

- Define registry layout and file format
- Parse annotations deterministically
- Resolve IDs against registry
- Emit basic diagnostics

### 0.2 - Editor surface

- Semantic tokens for Claims, Evidence, Terms, Placeholders
- Hover metadata for resolved objects
- Go-to-definition to registry entries

### 0.3 - Authoring workflows

- Code actions to create and link objects
- Registry write operations with stable IDs
- Find references across prose

### 0.4 - Status gating

- Frontmatter status parsing
- Enforcement tiers (exploratory, draft, publishable)

## Out of scope for v1 (future directions)

- Meaning-aware diffs
- Graph visualization of claim-evidence networks
- Multi-client support beyond Cursor and VS Code
- CI integration for content builds
