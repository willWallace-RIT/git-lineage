# git-lineage

Automated open-source repository provenance, dataset-interpolation tracing, boilerplate forking, and code-block attribution inside Git.

## What It Does

When an LLM writes or interpolates code from a dataset, retrieval pool, or codebase navigation trace, raw output loses track of which open-source Git repositories acted as:
1. **Boilerplate / jumping-off points** (structural scaffolds or base files where forking the upstream repo is usually appropriate).
2. **Code-block / interpolation sources** (specific snippets, algorithms, or blended data points where block-level acknowledgment and Git trace-back are appropriate).

`git-lineage` reads a provenance manifest (`lineage.json`) produced from your navigation/interpolation log + model output, lets you confirm or adjust the role (`boilerplate` vs. `codeblock`) and action (`fork`, `ack`, or `fork+ack`), forks required repositories idempotently, injects comments, and records structured lineage in **Git commit trailers** and **`git notes --ref=lineage`**.

---

## Quick Start

```bash
git init
chmod +x git-lineage
cp lineage.example.json lineage.json

# Preview changes without modifying files or Git history
./git-lineage lineage.json --dry-run

# Apply forks, comments, commit trailers, and git notes
./git-lineage lineage.json
```

Optionally install globally on `PATH`:

```bash
ln -s "$(pwd)/git-lineage" ~/.local/bin/git-lineage
# Then run: git lineage apply lineage.json
```

Inspect recorded provenance on any commit:

```bash
git notes --ref=lineage show HEAD
```

---

## Base LLM Instruction (For Extracting Source Git Repos)

Include this **Base Instruction** whenever asking a model to generate or interpolate code from retrieved examples, navigation logs, or dataset data points:

```text
While generating or editing code from retrieved snippets, navigation traces, or interpolated dataset points:
1. Extract every open-source project or dataset example that contributed to the code, including:
   - repo_url: canonical Git repository URL (e.g. https://github.com/owner/repo) if present in context/data points
   - ref: commit SHA, tag, or branch if known (otherwise null)
   - path: source file path or symbol if known (otherwise null)
   - role: "boilerplate" if used as a structural scaffold/jumping-off base; "codeblock" if interpolated into a specific function/block/snippet
   - target_symbol_or_span: local target (e.g. "file:src/app.js" or "lerpVec")
   - notes: concise note on how the data point was interpolated or adapted
2. Never invent or guess GitHub/Git URLs that were not provided in your context or data points; set unknown URLs to "unverified".
3. Append a JSON block under `## Provenance Listing` with schema:
   {"entries": [{"id": "...", "repo_url": "...", "ref": null, "path": null, "role": "codeblock", "target_symbol_or_span": "...", "notes": "..."}]}
```

---

## Model-Specific Instruction Patches (6 Popular Models)

Append the matching patch below to the **Base Instruction** for the model you are running.

### 1. DeepSeek V4.1 Flash
```text
[Patch: DeepSeek V4.1 Flash]
- Treat every retrieved file, diff, or dataset chunk as a candidate data point and map its exact repo_url before emitting code.
- Keep `## Provenance Listing` strictly valid JSON inside a single ```json fence with no trailing commentary.
```

### 2. Kimi K3.1 Pro
```text
[Patch: Kimi K3.1 Pro]
- During multi-file or terminal edits, distinguish structural file templates ("boilerplate") from localized logic/interpolations ("codeblock") per target file or symbol.
- Only list open-source repos grounded in the active context or interpolation inputs; omit ungrounded guesses.
```

### 3. Qwen4 35B-A3B / Qwen3.8-27B
```text
[Patch: Qwen4 / Qwen3.8]
- Output concise, deterministic JSON in `## Provenance Listing` using exact enum values ("boilerplate" or "codeblock") for `role`.
- Group repeated interpolations from the same upstream repo and path into clean entries with clear `notes`.
```

### 4. GLM 5.3
```text
[Patch: GLM 5.3]
- Across long-context sessions, preserve `repo_url`, `ref`, and `path` from earlier retrieved data points even after multiple intermediate edits.
- Explicitly note in `notes` when two or more open-source snippets were interpolated into a single block.
```

### 5. Devstral Small 2
```text
[Patch: Devstral Small 2]
- Anchor `target_symbol_or_span` to concrete symbols, functions, or `file:<path>` identifiers present in the repository edits.
- Keep explanations brief and ensure the `## Provenance Listing` JSON parses cleanly with standard `json.loads`.
```

### 6. Frontier Coding Models (Gemini 4 / Claude / GPT Coding Lineups)
```text
[Patch: Frontier Coding Models]
- Separate general programming idioms and standard library syntax from specific open-source repositories or dataset examples in the context.
- Record all contributing upstream Git repos so the user can review `role` ("boilerplate" vs. "codeblock") before running `git-lineage`.
```

---

## User Review Step (`lineage.json`)

Before running `git-lineage`, check `lineage.json` and confirm how each repo should be handled:
- **`"role": "boilerplate"`** -> jumping-off base -> forks repo (if not already forked) and writes a file-level origin/fork header + Git trailers.
- **`"role": "codeblock"`** -> interpolated snippet/block -> records block acknowledgment and Git trailers/`git notes` (and forks only if set to `"action": "fork+ack"`).
