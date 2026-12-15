# Ticket Analysis Workflow

General instructions for agents on how to analyze a ticket and produce useful information about it.

Placeholders used in this document:

| Placeholder | Meaning |
|---|---|
| `{board}` | Issue-tracker project key (e.g. `PROJ`). |
| `{xyz}` | Ticket number. A ticket is named `{board}-{xyz}`. |
| `{repo}` | Path of the main clone of the repository that belongs to `{board}`. |
| `{wt_root}` | Folder where per-ticket worktrees live. |
| `{remote_url}` | Web URL of the repository on the git host (e.g. `https://github.com/<org>/<repo>`). |

## 1. Setting Up Folders for Working on a Ticket

1. Tickets to work on follow the name format `{board}-{xyz}`.
2. Go to the main clone of the repository that belongs to `{board}` (`{repo}`). Keep a mapping of board → repository in the project's own notes.
3. Create a worktree at `{wt_root}/{board}-{xyz}/{xyz}`.
4. Create a symbolic link:

   ```bash
   ln -s {wt_root}/{board}-{xyz}/{xyz} {wt_root}/{board}-{xyz}/src
   ```

   Then check whether the repository uses submodules, and initialize them only if it does. A repo uses submodules when it has a `.gitmodules` file at its root; `git submodule status` then lists them (a leading `-` means not initialized yet):

   ```bash
   cd {wt_root}/{board}-{xyz}/src
   if [ -f .gitmodules ]; then
     git submodule status
     git submodule update --init --recursive
   else
     echo "No submodules: skipping submodule init"
   fi
   ```

   Do not run `git submodule update` in a repo without `.gitmodules`; it does nothing useful and hides the fact that the step was not needed. Note in `rationale.html` (or in your report) whether submodules were initialized.

5. Create a build folder (if the project is built out of source):

   ```bash
   mkdir -p {wt_root}/{board}-{xyz}/bld
   ```

## 2. Analyzing the Ticket

> **NO CODE CHANGES HERE, JUST PURE ANALYSIS.**

Using the issue tracker CLI (e.g. `acli` for Jira), go and read `{board}-{xyz}`.

1. Extract the description and the key details.
2. Get a link to the attachments.
3. **READ THE HISTORY OF COMMENTS.**
4. Check out who the reporter is and when the ticket was created.
5. Try to track down backwards — check linked tickets (cloned ticket, parent tickets in the case of an epic, or if the ticket is a subtask, even if it comes from other boards).
6. Using all this information, create an HTML document called `rationale.html`.


### 2.1. Building `rationale.html`

The `rationale.html` document is the **entry point for any agent**, so it needs to be formatted accordingly. It should be stored at `{wt_root}/{board}-{xyz}`.

1. **Explain the ticket in simple words**: Why the ticket? Who is the stakeholder? Try to cross-reference the description info with the source code at `{board}-{xyz}/src`.
2. **Use tables and mermaid diagrams** (with zoom and pan controls) to provide information on the Task and the Task solution.
3. **Header**: The document must have a header summarizing **EVERYTHING**: the Task chapter, the Solution chapter, and the Tests to Provide. Use the chapter names from the naming rule below, not a generic "Task".
   - **Chapter naming depends on the issue type.** "Task" is also an issue type, so do not use it as a heading for other types:

     | Issue type | Chapter 1 (item 4) | Chapter 2 (item 5) |
     |---|---|---|
     | Bug | **The Problem (as reported)** | **Proposed fix** (or **The Fix** once implemented) |
     | Story / Feature / Improvement | **The Feature** | **Proposed implementation** (or **The Implementation**) |
     | Task / Sub-task / Spike | **The Task** | **Task Solution** |

     In this document, "Task chapter" and "Task Solution chapter" mean chapters 1 and 2 with the name from this table.
   - **Classify every reported symptom (Bug tickets).** Tickets often bundle several symptoms with different status. Label each one separately, in the header and in chapter 1:
     - `confirmed defect`: traced to specific code (file and line) or reproduced.
     - `unconfirmed`: plausible but not proven, and say what is likely instead (e.g. "likely configuration + poor error reporting") and what evidence would settle it (log, repro, customer data).
     - `not a product defect`: environment, configuration, user error, or a missing feature (then say it is a feature gap, not a bug).

     Never present an unconfirmed symptom as a bug. The fix plan must say which symptom each change addresses.
   - **Terminology (ALWAYS, part of the header):** right after the summary, add a `Terminology` table (anchor `id="terminology"`), and link to it from the top of the page. List every domain or technical term the page relies on (protocols, libraries, product components, internal jargon), each in plain words and **as it applies to this ticket** (e.g. "the source of the export"). Where the term maps to code, name the class and link it (filename + line). Do not assume the reader knows the protocol, library or product names.
   - **Code references:** every file:line reference must be a link, not plain text. Use a permalink pinned to the worktree commit (`{remote_url}/blob/<full-sha>/<path>#L<a>-L<b>`) plus a small local link (`vscode://file/<abs-path>:<line>`). For the key spots (the root cause, the lines the fix will touch), also embed the real source lines as a collapsible `<details>` snippet with line numbers. Pull the lines from the file; never retype them.
   - **Typography:** body text is at least 16px with a line-height of about 1.7. Prose (`p`, `li`, `dd`) is justified with `hyphens:auto` and `text-wrap:pretty`, and the page sets `lang="en"`. Inline code and reference chips must be allowed to wrap (`white-space:normal; overflow-wrap:anywhere`), or justification leaves big gaps. Tables stay left-aligned.
   - **Responsive layout (use the whole screen):** no fixed content width. `main` takes the full width beside the side panel (`width:100%; max-width:none`), with a small side margin on wide screens (e.g. `padding: 0 3vw` above 1400px). Tables and code blocks stretch with it; wide tables use `table-layout:fixed` with column widths so no column is pushed off-screen, and long code scrolls inside its own box. Diagram viewports scale with the window height (e.g. `height: clamp(420px, 55vh, 900px)`). On narrow screens (≤ 700px): less padding, status tags allowed to wrap, prose left-aligned instead of justified. Check with headless screenshots at a wide (≈3000px) and a narrow (≈500px) window: nothing may run off the right edge.
4. **Task chapter** (named per the table in item 3; IN SUPER SIMPLE TERMS):
   - What is the Task (for a Bug: what was reported, each symptom with its classification).
   - What are the reproduction steps in the case of a bug, the specifications in the case of a feature. If none of the mentioned exist and the task scope requires them for better understanding, mark that.
   - Who is the main stakeholder. Who are the other stakeholders.
   - The Task should reference code snippets with filename and line numbers (linked, see the code-references rule in item 3).
5. **Task Solution chapter** (named per the table in item 3; IN SUPER SIMPLE TERMS):
   - Why it covers the Task (for a Bug: which symptom each change fixes, makes diagnosable, or leaves out of scope).
   - How it implements the Task solution.
   - What tests are proposed for the Task Solution verification OR validation.

     > Tests are not necessarily integration, unit, or end-to-end tests — the nature of the tests will depend on the case and the nature of the Task solution. However, tests are **ALWAYS** required except for: one-liner Task solutions, or simple changes of a behavior (not a bug, not a feature request). A one-liner for a bug may require a unit test, but not always. Apply your best criteria.
6. If the ticket status is `code review` / `peer review` / `ready for testing` (or the equivalent in your tracker), `rationale.html` is expected to include:
    - The solved scope.
    - The solution scope.
    - An explanation of every hunk changed => Filename and line number expected to be in the reference.
    - Suggested Reviews.
    - Test steps to test (manually) and a folder with valid synthetic data if required by the test nature.


## Appendix A. Mermaid errors and pitfalls

Diagrams in `rationale.html` are Mermaid blocks (`<pre class="mermaid">`) rendered by `mermaid.min.js` from a CDN. The most common failure is the generic **"Syntax error in text"**; the two causes marked **common** below account for most of them. Check every page with the headless command at the end before handing it over.

| Pitfall | Symptom | Fix |
|---|---|---|
| **Parentheses inside a flowchart edge label**, e.g. `A -.->\|getEnabled()\| B` **(common)** | "Syntax error in text" for the whole flowchart. The `\|…\|` label is parsed with the node grammar, where `(` starts a shape. | Quote the label: `A -. "if getEnabled" .-> B`, or drop the parentheses. |
| **Semicolon inside a sequence-diagram message**, e.g. `A->>B: cache.clear(); update()` **(common)** | "Syntax error in text". `;` ends a statement in every Mermaid grammar, so the rest of the line is parsed as a new statement. | Rewrite as prose ("clears the cache and calls update()"), or use `#59;`. |
| **Parentheses in a `subgraph` title or in a `participant … as` alias**, e.g. `subgraph P["Repaint (update(i))"]` | Usually renders, but depends on the Mermaid version; nested parentheses and `::` in a subgraph id have failed in 10.x. | Keep the subgraph id a plain word, put prose in the quoted title without brackets, and keep `participant` aliases free of `(` `)` `:`. |
| **Unquoted node text with `->`, `::`, `(`, `[`, `\|`** | `op->render()` outside quotes is read as an edge; `[` or `(` starts a new shape. | Always write node text as `ID["…"]`. Inside the quotes, arrows and colons are fine. |
| **`<pre class="mermaid">` inside HTML** | The browser parses the block as HTML first: `<br/>` becomes an element, `&` and `<` can be swallowed, a literal `</pre>` in the text ends the block. | Use `<br/>` only as a line break (Mermaid accepts it), escape `<` as `&lt;`, never put HTML tags in labels. Alternative: keep the source in `<script type="text/plain">` and call `mermaid.render` yourself. |
| **One bad diagram hides the others** | `mermaid.run()` over all nodes rejects on the first failure, so later diagrams and any code after `.then()` (e.g. zoom/pan setup) never run. | Render per element: `await mermaid.parse(src)` then `mermaid.run({ nodes: [el] })` inside `try/catch`, and print `err.message` plus the source under the failed diagram (as `<pre class="callout bad">Mermaid failed …</pre>`). Attach zoom/pan regardless. |
| **Dark mode** | Theme chosen once at load; a later OS theme switch leaves black text on a dark background. | Read `prefers-color-scheme` at init. Full fidelity needs a re-render on `matchMedia.onchange`. |
| **CDN dependency** | No network → no diagrams, only an empty box. | Accept it for internal pages, or inline `mermaid.min.js` (~2.5 MB) when the page must work offline. |
| **Curly quotes in labels** | Unicode arrows (`→`) and curly quotes are fine *inside* a quoted label; the problem is an editor auto-converting the straight `"` delimiter into a curly one. | Keep straight quotes for label delimiters. |

**Headless check (Chrome or Chromium installed; adjust the binary path for your OS):**

```bash
CH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"   # macOS; on Linux e.g. CH=google-chrome
"$CH" --headless=new --disable-gpu --virtual-time-budget=8000 \
      --dump-dom "file://$PWD/rationale.html" 2>/dev/null > /tmp/dom.html
grep -c 'class="node default' /tmp/dom.html   # > 0 when a flowchart rendered
grep -c 'class="actor'        /tmp/dom.html   # > 0 when a sequence diagram rendered
grep -c '<pre class="callout bad">Mermaid failed' /tmp/dom.html   # must be 0 (rendered error box; a bare 'Mermaid failed' also matches the page's own <script>)
```

Do not grep for `Syntax error` or `error-icon`: every Mermaid SVG embeds those strings in its CSS, so they match even when the diagram is fine.
