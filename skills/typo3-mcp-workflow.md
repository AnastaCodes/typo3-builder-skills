---
name: typo3-mcp-workflow
description: "Use BEFORE any call to a TYPO3 MCP tool (ListTables, GetTableSchema, ReadTable, WriteTable, GetPage, GetPageTree, GetFlexFormSchema, Search). Covers hard rules, create/update/delete/translate operations, visibility fields, FlexForm plugins, workspace publish, error decoding, verified quirks. Per-project site map (domains, pids) lives in memory/project_typo3_mcp_access.md — read it first if present."
---

# TYPO3 MCP Workflow

## Hard rules (never break)

1. **Never invent field names.** Confirm via `GetTableSchema`, `GetFlexFormSchema`, or by reading an existing record.
2. **Never write to tables not in the current `ListTables` output.** That allowlist is project-specific and is the ground truth for this session.
3. **Never claim a change is live.** Every `WriteTable` creates a workspace version; tell the user in their language that it needs publishing in the TYPO3 backend (Workspaces module).
4. **For translations, use `action="translate"` — never `"create"`.** `"create"` produces an unlinked duplicate with no `l10n_parent`.
5. **`pid` vs `uid`:** `pid` = page the record sits on (target for `create`); `uid` = record identifier (required for `update`, `delete`, `translate`). Mixing them is the most common self-inflicted error. Double-check before every write.
6. **Never hardcode pids or domains in this skill.** Those are per-project and live in `memory/project_typo3_mcp_access.md`.

## Per-project site map — check FIRST

Before any MCP call, read the project's `memory/project_typo3_mcp_access.md`. It holds:

- Writable vs. blocked tables for this TYPO3 install
- Domain root pids
- Special pids to avoid (Papierkorb / Recycler, dev/unused folders, Content Library, test folders, hidden roots)
- Cross-refs to project-level skills (e.g. `t3sbootstrap` for colPos slot conventions if present)

**If the file is missing**, build it:

1. `ListTables` → writable tables + read-only/blocked ones
2. `GetPageTree(startPage=0, depth=2)` → domain roots + dangerous folders (`[RECYCLER]`, `[HIDDEN]` System Folders named "Test*", "Nicht verwendet", "Content Library", "Papierkorb", or similar)
3. Save to `memory/project_typo3_mcp_access.md` with `type: project` frontmatter, `**Why:**` / `**How to apply:**` blocks
4. Add one-line entry to `memory/MEMORY.md`

The `/typo3-map` slash command runs exactly this workflow.

## Verified quirks (from real MCP runs, 2026-04-23)

These are bugs/limits of the MCP servers, not TYPO3 itself:

- **`GetTableSchema(table="tt_content")` returns a generic error for every `type` we tried** (`text`, `textpic`, `header`, `list`). `pages`, `tx_news_domain_model_news`, `tt_address` work fine. **Workaround:** reverse-engineer tt_content fields by reading an existing record of the same `CType` — output is the source of truth for field names and value shapes.
- **`where` clause rejects the `deleted` column** with "The condition contains disallowed SQL keywords". MCP already auto-excludes soft-deleted rows, so you never need `deleted=0`. Other columns (`hidden`, `pid`, `CType`, `colPos`, `starttime`, `list_type`, `uid`) work, including `AND`, `>`, `<`, `=`.
- **`colPos` is validated against a strict allowlist at write time.** Writing an out-of-list value returns: `Validation error: Field 'colPos' value '<N>' must be one of: …` — the error message *lists every valid colPos for this TYPO3 install*. On pixelegg the allowlist is `0, 1, 2, 3, 221, 222, 231–233, 241–244, 261–266, 270–283, 290, 300, 310`. Other projects will have their own list. **Tip:** if you don't know the valid colPos, attempt a write with `colPos=9999` and parse the allowlist from the error message.
- **`position="after:<uid>"` / `"before:<uid>"` does NOT reliably inherit the anchor's `colPos` or even its `pid`** (contrary to intuition). Verified: passing `pid=1177` + `position="after:<anchor_on_pid_1177_with_colPos_2>"` + no colPos in `data` → record landed on **pid=1, colPos=0**. **Rule:** always pass `pid` and `colPos` explicitly in `data`; treat `position` only as a sorting hint when both records are already co-located on the same pid+colPos. Use `position="top"` / `"bottom"` only for the default pid+colPos=0 case.
- **`action="delete"` is immediate in workspace context** — the record becomes invisible to `ReadTable` instantly, even before publishing (ReadTable by `uid` or `where` returns zero records right after delete succeeds). This confirms MCP's auto-exclusion of soft-deleted rows.
- **`GetFlexFormSchema` returns "FlexForm schema not found"** when the plugin isn't registered in TCA (e.g. some third-party blog plugins like `blog_header`). Verified working: `*,news_pi1`. **Fallback:** read an existing record of that `list_type` and reverse-engineer the `pi_flexform` JSON structure from what's stored there.
- **Some `GetTableSchema` outputs are minimal** — e.g. `tt_address` returns "No field layout defined for this type". ReadTable on an existing record is always a reliable fallback.
- **Schema output marks which fields have display conditions** (e.g. `Field 'tx_t3sbootstrap_bgcolor' has display conditions`) but does **not** show the actual condition rule. To know when a field is accepted, look at existing records and see what values the condition-controlling field has when the dependent field is set.

## Core rules

### 1. Inspect before writing

Before any `WriteTable` on `tt_content`:

1. `GetPage(uid=X)` — confirm page exists, see layout
2. `ReadTable(table="tt_content", pid=X)` — see existing `CType`, `colPos`, `hidden`, `tx_t3sbootstrap_*`, `tx_container_parent` settings
3. **If writing a specific CType, read at least one existing record of that CType** (on this or another page) — that's your field map when `GetTableSchema(tt_content, ...)` fails

Match the page's existing tone, header hierarchy, and t3sbootstrap settings unless told otherwise.

### 2. Filter reads with `where`

`ReadTable` accepts a SQL `where` clause (without the `WHERE` keyword). Use it for targeted reads; otherwise you get blanket paginated results.

```
ReadTable(table="tt_content", pid=X, where="CType='list' AND list_type='news_pi1'")
ReadTable(table="pages", where="doktype=1 AND hidden=0")
ReadTable(table="tt_content", where="tx_container_parent=32353")
```

Do **not** include `deleted` — MCP rejects it and excludes soft-deleted rows automatically.

### 3. Visibility fields — check before reporting "it's there"

On `pages` and `tt_content`, these fields hide a record without deleting it:

- `hidden=1` — not rendered
- `starttime` (unix timestamp) — hidden until that date
- `endtime` — hidden after that date
- `deleted=1` — soft-deleted (row still exists, never rendered; MCP excludes from reads)
- `fe_group` — access restricted to frontend user groups

When user says "I saved it but can't see it", check these **before** blaming workspace.

### 4. `colPos` and `position` in `tt_content`

- **Always pass `colPos` explicitly in `data`.** MCP validates it against a project-specific allowlist and raises a clear error with the full valid set if your value isn't listed
- **`position="after:<uid>"` and `"before:<uid>"` are unreliable for placement.** Verified: they do NOT inherit the anchor's `colPos` and do NOT necessarily follow the anchor's `pid` (a test on pid=1177 with an anchor at colPos=2 landed the new record on pid=1, colPos=0). Treat `position` only as a sort hint *within* the pid+colPos you already set explicitly
- `position="top"` / `"bottom"` targets `colPos=0` unless you pass `colPos: N` in `data`
- **Nested containers** (e.g. t3sbootstrap) use dedicated colPos slots and link child → parent via `tx_container_parent=<parent_uid>`. To put content inside a container, always read the container's `uid` and pass both `colPos` (matching the slot) and `tx_container_parent` explicitly
- If a project-level `t3sbootstrap` skill exists, consult it for the exact slot map

### 5. FlexForm plugins

Plugin records have `CType="list"` and store settings as XML in `pi_flexform`. MCP returns the parsed JSON on read.

Workflow:

1. `ReadTable` the record → note `list_type`
2. `GetFlexFormSchema(identifier="*,<list_type>")` — **verified working pattern** for TCA-registered plugins (e.g. `*,news_pi1`)
3. If the schema returns "FlexForm schema not found", the plugin isn't registered — read another existing record of the same `list_type` and reverse-engineer the JSON shape from its `pi_flexform`
4. Build nested JSON from the schema's dot-paths (`settings.orderBy`, `settings.list.paginate.itemsPerPage` → nested objects)

Note: t3sbootstrap also uses its own `tx_t3sbootstrap_flexform` field (separate from `pi_flexform`) for per-element settings.

### 6. Translations

- `action="translate"` requires `uid` of the original record + `data={sys_language_uid: <code>, ...}`
- `sys_language_uid` accepts ISO codes (`"de"`, `"fr"`) **but only for languages actually configured on this site**. Schema output shows valid codes as `[ISO codes accepted: de]` — check there first
- Never use `action="create"` for a translation

### 7. Relations

- `group` fields (e.g. `content_from_pid`, `fe_group`, `tx_container_parent`): array of UIDs
- `category` fields: array of `sys_category` UIDs
- Inline fields (e.g. news `content_elements`, `related_links`): array of foreign UIDs or embedded records
- `sys_file_reference` (images/files on tt_content): **not writable via MCP** — requires backend upload

### 8. Common name pitfalls

- News table is **`tx_news_domain_model_news`** (with `tx_` prefix), not `tt_news_*`
- Category records live in `sys_category`, referenced by UID
- CSSEO is `tx_csseo_domain_model_meta` only on sites with the csseo extension installed

## Write operations

### `create`

Always pass `pid` and `colPos` explicitly in `data`. Treat `position` only as a sort hint, not a placement mechanism.

```
WriteTable(
  action="create",
  table="tt_content",
  pid=X,
  data={ CType: "...", header: "...", bodytext: "...", colPos: 0, ... },
  position="bottom"    # or "after:<uid>" only if that uid is already on the same pid+colPos
)
```

**After create, ALWAYS `ReadTable` the new `uid`** and confirm `pid` and `colPos` match your intent. MCP sometimes routes records elsewhere when `position` can't be resolved.

### `update`

Requires `uid`. Only fields in `data` change; the rest are preserved.

```
WriteTable(action="update", table="tt_content", uid=Y, data={ header: "new text" })
```

### `delete`

Requires `uid`. Soft-delete: on publish, the record gets `deleted=1` and disappears from reads.

```
WriteTable(action="delete", table="tt_content", uid=Y)
```

### `translate`

See core rule 6.

```
WriteTable(
  action="translate", table="tt_content", uid=Y,   # original record uid
  data={ sys_language_uid: "de", header: "...", bodytext: "...", ... }
)
```

## User-facing message after a successful write

Always include the workspace note. Template (translate to the user's language):

> "Saved in workspace: `tt_content` uid=`<uid>` on page `<pid>`. This is a staged version — publish via the **Workspaces** module in the TYPO3 backend so it goes live."

German: *"Im Workspace gespeichert: `tt_content` uid=`<uid>` auf Seite `<pid>`. Das ist eine Staging-Version — bitte über das **Workspaces**-Modul im TYPO3-Backend publizieren, damit sie live geht."*

## Common workflows

### Duplicate-check before creating pages/news

```
Search(terms=["<title keyword>", "<synonym>"], termLogic="OR")
# default termLogic is "OR" — set "AND" for narrow searches
```

### Find where a plugin is used

```
ReadTable(table="tt_content", where="CType='list' AND list_type='<plugin_name>'")
```

### SEO updates

The `pages` table has `seo_title`, `description`, `og_*`, `twitter_*`, `canonical_link` fields — standard SEO. Extension-specific SEO tables (e.g. `tx_csseo_domain_model_meta`) only exist if the extension is installed — check per-project site map and `ListTables`.

## Error decoding

### "An unexpected error occurred" — generic

Likelihood order:

1. `GetTableSchema(tt_content, ...)` — known broken in this MCP, use ReadTable instead
2. Field doesn't exist for the CType you're writing (wrong type, or CType doesn't support it)
3. Display condition not satisfied (the field only activates when a parent field has a specific value — `[has display conditions]` marker in schema)
4. Invalid relation target (non-existent UID, wrong foreign table)
5. Required field missing on `create`
6. Attempted write to a table not in the current `ListTables` output

Try a focused retry (drop one field, verify relation UID, read an existing record for reference) before reporting failure. Tell the user what was tried.

### "The condition contains disallowed SQL keywords"

Your `where` clause uses a blocked column (confirmed: `deleted`) or disallowed operator. Remove the blocked column — MCP already excludes soft-deleted rows.

### "FlexForm schema not found for identifier: …"

Plugin isn't registered in TCA for this install. Read an existing record of that `list_type` and model your XML from the returned `pi_flexform` JSON.

### "Cannot access table '…': Table does not exist in TCA"

Wrong table name. Common mistake: `tt_news_domain_model_news` instead of `tx_news_domain_model_news`. Verify via `ListTables`.

### Permission / read-only errors

Message mentions "read-only" or permission. Table is flagged `[READ-ONLY]` for this user/workspace. Don't retry; tell the user MCP can't write that table.

### FlexForm XML malformation

Message mentions "XML" or "parse". Re-run `GetFlexFormSchema` and rebuild from scratch; don't patch the broken string.

## "It didn't work" — checklist

In likelihood order:

1. Was the workspace published?
2. `ReadTable` the record again — did the write land where expected, with the values you sent?
3. Check visibility fields: `hidden`, `starttime`, `endtime`, `deleted`, `fe_group`
4. Did the write land on the wrong pid (recycler / dev / hidden folder — see per-project site map)?
5. Did you confuse `pid` with `uid`?
6. Check display-condition markers on the "missing" field; find a record where that field is set and see which parent-field value enables it
7. For plugins: is `pi_flexform` JSON valid and does it match the FlexForm schema (or reverse-engineered shape)?
