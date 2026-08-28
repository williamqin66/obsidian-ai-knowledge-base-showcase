# Lint Workflow V1

Use this workflow to assess the health of the knowledge base. Lint is report-first and non-destructive by default.

## Inputs

- Scope: whole Vault / domain / selected pages
- Mode: report only / approved safe fixes
- Freshness cutoff if relevant:
- User's current concern:

## 1. Preflight

1. Read root `AGENTS.md`.
2. Run `git status --short --branch`.
3. Preserve unrelated changes.
4. Ensure a Git snapshot before any broad fix pass.
5. In report-only mode, do not edit files.

## 2. Structural checks

Check for:

- Wiki files outside the intended domain structure.
- Missing or inconsistent YAML properties.
- Duplicate filenames, titles, aliases, or substantially overlapping pages.
- Detailed knowledge stored only in a MOC.
- Durable knowledge stored only in a Project.
- Missing MOC entries for important canonical pages.

## 3. Link checks

Check for:

- Broken `[[wikilinks]]`.
- Ambiguous links resolving to multiple pages.
- Orphan Wiki pages with no meaningful inbound links.
- Pages with no useful outgoing connections.
- Source links pointing to missing files.
- Unreferenced assets under `99 Assets/`.

## 4. Evidence checks

Check for:

- Important factual claims without links to `10 Sources/`.
- Wiki pages that cite only other Wiki pages.
- Source links that do not actually support the nearby claim.
- Inference presented as sourced fact.
- Single-source claims that should be labeled as such.

## 5. Consistency and freshness checks

Check for:

- Contradictions across Wiki pages.
- Newer sources that may supersede older claims.
- Stale dates, metrics, versions, roles, laws, prices, or other time-sensitive facts.
- Terminology drift and inconsistent canonical names.
- Important concepts repeatedly mentioned but lacking a canonical page.
- Knowledge gaps that need new sources rather than speculative filling.

## 6. Report

Group findings by severity:

- `P0` — source corruption, data-loss risk, or broken core navigation.
- `P1` — significant contradiction, unsupported important claim, or major duplicate.
- `P2` — broken link, orphan, stale metadata, or missing navigation.
- `P3` — optional cleanup or enhancement.

For every finding include:

- File path and heading.
- Evidence.
- Why it matters.
- Recommended action.
- Whether user judgment is required.

## 7. Fix only when authorized

- Apply only approved fixes.
- Do not delete pages, sources, or assets automatically.
- Do not merge pages without preserving unique content and receiving approval when meaning could change.
- Do not auto-resolve semantic contradictions.
- Re-run relevant checks after fixes.
- Review the Git diff, commit descriptively, and report all changes.
