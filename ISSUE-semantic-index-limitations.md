# Semantic Index: No Incremental Updates, Stale Vectors, and Resolution Limitations

## Summary

This issue documents several architectural limitations discovered during code analysis that affect the usability and accuracy of llm-tldr's semantic search and call graph features.

---

## 1. Semantic Index: Full Rebuild Only (No Incremental Updates)

### Current Behavior
`tldr semantic index` rebuilds **all vectors from scratch** every time. There is no incremental update path.

### Code Location
`semantic.py:612-722` - `build_semantic_index()`

```python
def build_semantic_index(project_path, lang="python", ...):
    # Extracts ALL units every time
    units = extract_units_from_project(str(project), lang=lang)

    # Computes embedding for EVERY unit
    for unit in units:
        text = build_embedding_text(unit)
        embedding = compute_embedding(text, model_name=model)
        embeddings.append(embedding)
```

### Impact
- Re-indexing a large codebase after editing 1 file requires recomputing all embeddings
- Expensive for large projects (embedding computation is the bottleneck)

### Suggested Fix
Use `dirty_flag.py` infrastructure (which already exists but is unused) to track changed files and only recompute embeddings for modified functions.

---

## 2. Stale Vectors Used After Code Edits

### Current Behavior
`semantic_search()` loads the cached index without checking if source files have been modified since indexing.

### Code Location
`semantic.py:725-810` - `semantic_search()`

```python
def semantic_search(project_path, query, ...):
    # Loads cached index
    index = faiss.read_index(str(index_file))
    metadata = json.loads(metadata_file.read_text())
    # <- No freshness check! Uses stale vectors if files changed
```

### Impact
- User edits `config.py`, adds new method `getPort()`
- Runs `tldr semantic search "get port"`
- **New method is NOT found** because vectors are stale

### Suggested Fix
Option A: Check file mtimes vs index creation time, warn user if stale
Option B: Auto-rebuild dirty files before search (using dirty_flag.py)
Option C: At minimum, add `--check-fresh` flag to warn about staleness

---

## 3. dirty_flag.py Exists But Is Not Wired In

### Current Behavior
The `dirty_flag.py` module provides infrastructure for tracking changed files:

```python
# dirty_flag.py:50-91
def mark_dirty(project_path, edited_file):
    data["dirty_files"].append(edited_file)

def is_dirty(project_path) -> bool:
    return dirty_path.exists()
```

But `semantic.py` **never imports or uses this module**.

### Suggested Fix
Wire `dirty_flag` into:
1. `build_semantic_index()` - to enable incremental rebuilds
2. `semantic_search()` - to check/warn about staleness

---

## 4. Name-Based Resolution Cannot Handle Overloads

### Current Behavior
Function index uses `(module_name, function_name)` as key - no parameter types.

### Code Location
`cross_file_calls.py:1774-1787`

```python
def _index_python_file(...):
    for node in ast.walk(tree):
        if isinstance(node, ast.FunctionDef):
            # Only stores name, not signature
            index[(module_name, node.name)] = str(rel_path)
```

### Impact
```python
# If you have overloaded functions:
def process(x: int) -> int: ...
def process(x: str, y: str) -> str: ...

# Index only stores ONE entry:
index[("module", "process")] = "file.py"  # Second overwrites first
```

### Suggested Fix
For languages with overloading, store full signature hash or parameter arity:
```python
index[(module_name, func_name, param_count)] = file_path
# or
index[(module_name, func_name, param_types_hash)] = file_path
```

---

## 5. No Type Inference for Unannotated Code

### Current Behavior
Signature extraction only reads explicit type annotations, no inference.

### Code Location
`semantic.py:556-562`

```python
for arg in node.args.args:
    arg_str = arg.arg
    if arg.annotation:  # <- ONLY explicit annotations
        arg_str += f": {ast.unparse(arg.annotation)}"
    # No inference for unannotated params
```

### Impact
```python
# Unannotated code:
def get_port(config):
    return config.port

# Extracted signature: "def get_port(config)"  <- No type info
# LLM has no idea config is a Configuration object
```

### Context
This is a significant limitation for the stated use case of helping LLMs understand code structure. Without type info, the LLM may generate `config.port` instead of `config.getPort()`.

### Suggested Fix (Long-term)
Consider integrating with type inference tools:
- Python: `pyright --outputjson` or `mypy --show-column-numbers`
- TypeScript: Already has types via tree-sitter
- Alternatively: Use heuristics from call sites and attribute access patterns

---

## 6. Single Project Root Only (No Multi-Root Workspaces)

### Current Behavior
`build_project_call_graph()` takes a single `root` path.

### Code Location
`cross_file_calls.py:2836-2860`

```python
def build_project_call_graph(root: str | Path, ...):
    root = Path(root)  # <- Single root only
    for src_file in scan_project(root, language):
        # Only scans within this one root
```

### Impact
In a monorepo with:
```
/projects/frontend/
/projects/backend/
/projects/shared-lib/
```

If you index `/projects/frontend`, imports from `/projects/shared-lib` are **unresolved**.

### Suggested Fix
Support workspace config with multiple roots:
```json
{
  "workspaceRoots": [
    "packages/frontend",
    "packages/backend",
    "packages/shared"
  ]
}
```

---

## Summary Table

| Issue | Severity | Effort | File |
|-------|----------|--------|------|
| No incremental index | High | Medium | `semantic.py` |
| Stale vectors used | High | Low | `semantic.py` |
| dirty_flag unused | Medium | Low | `semantic.py` |
| Name-only resolution | Medium | Medium | `cross_file_calls.py` |
| No type inference | Medium | High | `semantic.py` |
| Single root only | Low | Medium | `cross_file_calls.py` |

---

## Related: `tldr warm` vs `tldr semantic index` Separation

These are currently **completely separate commands**:
- `tldr warm` -> builds `call_graph.json` only
- `tldr semantic index` -> builds `index.faiss` + `metadata.json`

Consider:
1. Having `tldr warm` optionally build semantic index too (`--with-semantic`)
2. Or a unified `tldr index` command that does both
