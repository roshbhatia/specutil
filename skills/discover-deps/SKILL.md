---
name: discover-deps
description: Find candidate ordering constraints between OpenSpec changes using shared capabilities or a configured suggestion provider. Review the evidence before recording an edge.
license: MIT
compatibility: Requires specutil on PATH. Semantic suggestions also require an installed suggestion provider.
allowed-tools: Bash(specutil:*) AskUserQuestion
metadata:
  author: specutil
  version: "1.0"
---

# Discover inter-change dependency edges

This skill finds implied dependency relationships between OpenSpec changes and
helps you record them in `openspec/specutil.yaml`.

Run this before planning multi-change work, so the graph reflects actual
ordering constraints. A missing edge means `specutil next` reports a change as
runnable when a prerequisite is still open.

## Flow

### 1. Heuristic discovery (always)

```bash
specutil graph --suggest
```

This finds changes that share capabilities, where one change adds a capability
and another modifies it, a dependency is implied. Review the output.

### 2. Optional semantic suggestions

When semantic analysis is wanted, select an installed suggestion provider. For the optional command provider, pass an executable configured to handle its prompt and return the expected JSON.

```sh
specutil graph --suggest --provider command --command my-agent
```

Both the heuristic and provider results use `candidates`. Each candidate names the prerequisite in `from`, the dependent change in `to`, and the reason in `capability`.

### 3. Review the candidates

Show new edges with their evidence. A request to discover dependencies ends with the proposed edges. If the user asks to apply particular edges, use that selection.

### 4. Apply accepted edges

For each accepted candidate `{from, to}`, add it to `openspec/specutil.yaml`.
The manifest accepts two equivalent spellings. Match whichever the file already
uses; use `changes:` for a new file.

```yaml
changes:
  <to>:
    depends_on:
      - <from>
```

```yaml
edges:
  - from: <from>
    to: <to>
```

Edit the file directly. If the change entry already exists, append to its
`depends_on` list rather than adding a second entry.

### 5. Verify

```bash
specutil graph --as mermaid
```

Confirm the new edges appear and there are no cycles (reported as warnings).

## Guardrails

- Never add a self-edge (from == to).
- Never add an edge that creates a cycle, `specutil graph` reports cycles as
  warnings; if you see one after applying, remove the offending edge.
- Show the `capability` field (reason string) to help users evaluate each edge.
