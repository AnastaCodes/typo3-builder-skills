---
name: t3sbootstrap
description: "Use BEFORE generating TYPO3 + t3sbootstrap content structure. Covers allowed element vocabulary (background_wrapper, two_columns, four_columns, card_wrapper, bs_card, bs_button, html), Bootstrap-5-only utility rules, FlexForm value patterns, and section layout conventions. Use together with typo3-mcp-workflow when writing content records."
---

# t3sbootstrap element vocabulary & patterns

## Allowed CTypes

| CType                  | Purpose                                       |
|------------------------|-----------------------------------------------|
| background_wrapper     | One full-width section (= one `<section>`)    |
| two_columns            | Two-column row, `md_one + md_two = 12`        |
| four_columns           | Four equal or weighted columns                |
| card_wrapper           | Container for one or more `bs_card` children  |
| bs_card                | Single Bootstrap card                         |
| bs_button              | Primary/secondary/outline button              |
| html                   | Raw HTML with inline styles (custom layouts)  |
| text                   | Plain rich-text block                         |
| textmedia              | Text + media element                          |

## Golden rules

### 1. Bootstrap 5 utilities only — no custom CSS classes
TYPO3 sitepackage renders with the installed theme. Custom classes like `.hero-card`, `.service-box`, `.section-divider` do not exist in the sitepackage and are ignored.

**Allowed:** `bg-white`, `bg-dark`, `text-white`, `py-5`, `px-4`, `mb-3`, `d-flex`, `align-items-center`, `gap-3`, `fw-bold`, `fs-5`, `rounded`, `border`, `shadow-sm`, `.card`, `.card-body`, `.btn`, `.btn-primary`, `.progress`, `.badge`, `.alert`, `.accordion`, `.container`, `.row`, `.col-lg-*`, `.col-md-*`.

**Forbidden:** any custom class, `<style>` blocks with complex selectors, external CSS file references.

### 2. Inline styles only for brand values without a Bootstrap equivalent
Example:
```html
<div style="background: linear-gradient(135deg, #002d80, #007bff);" class="py-5">
```

### 3. Section = background_wrapper
Every top-level section of the page maps to one `background_wrapper` record with `py-5` padding and a `container` inner wrap.

### 4. Two-column layouts — use two_columns CType
```
two_columns md_one=5, md_two=7
```
Sum must be 12. Columns always specified as `col-lg-*`.

### 5. Cards — use card_wrapper + bs_card
No custom card classes. Icons either as emoji `<span>` or Bootstrap Icons `<i class="bi bi-*">`.

### 6. Buttons — use bs_button
Variants: `btn btn-primary`, `btn btn-outline-light`, `btn btn-lg`.

### 7. Section-header pattern (badge + heading + underline)
Use html CType for this pattern when the sitepackage doesn't provide it natively:
```html
<div class="text-center mb-5">
  <span class="badge text-bg-warning text-uppercase fw-bold mb-3 px-3 py-2">…</span>
  <h2 class="fw-bold mb-3">…</h2>
  <div style="width:60px;height:3px;background:#007bff;margin:0 auto;"></div>
</div>
```

### 8. No custom JavaScript
Bootstrap 5 JS components (accordion, modal) are fine — nothing else.

## FlexForm value patterns

### background_wrapper
```xml
<T3FlexForms><data><sheet index="sDEF"><language index="lDEF">
  <field index="bg_color"><value index="vDEF">bg-white</value></field>
  <field index="inner_wrap"><value index="vDEF">container</value></field>
  <field index="padding_top"><value index="vDEF">py-5</value></field>
  <field index="padding_bottom"><value index="vDEF">py-5</value></field>
</language></sheet></data></T3FlexForms>
```

### two_columns
```xml
<T3FlexForms><data><sheet index="sDEF"><language index="lDEF">
  <field index="md_one"><value index="vDEF">5</value></field>
  <field index="md_two"><value index="vDEF">7</value></field>
</language></sheet></data></T3FlexForms>
```

### bs_card (typical field layout)

`bs_card` typically does not use FlexForm — its visuals come from the standard card fields (`header`, `subheader`, `bodytext`, `image`) plus layout-level Bootstrap classes on the parent `card_wrapper`. When the site package does add FlexForm to `bs_card` (e.g. for card variant or icon), verify with `GetFlexFormSchema(CType="bs_card")`.

Common non-FlexForm fields on a `bs_card` record: `header`, `subheader`, `bodytext`, `image`, `header_link`.

**Note:** field names (`bg_color`, `inner_wrap`, `md_one`, …) differ across t3sbootstrap versions. Always verify with `GetFlexFormSchema(CType=...)` before writing.

## colPos convention

| Position                           | colPos |
|------------------------------------|--------|
| Root page children                 | 0      |
| Children of background_wrapper     | 273    |
| Left column of two_columns         | 221    |
| Right column of two_columns        | 222    |
| Column 1 of four_columns           | 241    |
| Column 2 of four_columns           | 242    |
| Column 3 of four_columns           | 243    |
| Column 4 of four_columns           | 244    |

These are instance-specific; verify with an existing `GetFlexFormSchema` call.

## Sorting

TYPO3 lists content by ascending `sorting` — without explicit values, last-created appears first.

- Root sections: 100, 200, 300, 400…
- Children within a container: 128, 256, 384…
- Always set `sorting` explicitly in every WriteTable call.
- Combine with `position: "after:UID"` for maximum control.

## Creation order (top-down, never reverse)

**Definition:** `tx_container_parent` is a `tt_content` database column. On a child record it holds the UID of the container CType (e.g. a `background_wrapper` or `two_columns` record) that owns it. Set on every child record — when unset, the child renders outside the intended container.

1. Root-level background_wrapper (colPos=0)
2. Children of bg_wrapper (two_columns / four_columns / html) with `tx_container_parent=<bg_wrapper_uid>`, colPos=273
3. Children of two_columns with `tx_container_parent=<two_columns_uid>`, colPos=221 (left) or 222 (right)
4. Children of four_columns with `tx_container_parent=<four_columns_uid>`, colPos=241, 242, 243, 244

Record each UID before moving on; children depend on parent UIDs.

## html CType usage

When a section has visual patterns not expressible in native t3sbootstrap elements (custom badge + underline, gradient borders, icon rows), use `html` CType with full inline styles. Rules:
- Self-contained HTML — all styles inline.
- No external class references.
- No external resources (no CDN, no data URIs beyond small icons).
- Images: use TYPO3 internal paths or placeholders only.

## Common mistakes

| Mistake                                        | Cause                                         | Fix                                          |
|------------------------------------------------|-----------------------------------------------|----------------------------------------------|
| Container renders empty                        | FlexForm missing or wrong field names         | Run GetFlexFormSchema first                  |
| Child not inside container                     | `tx_container_parent` not set                 | Set on every child record                    |
| Wrong column widths                            | md_one/md_two wrong                           | Read intended split from brief, sum must be 12 |
| Custom CSS class has no effect                 | Class not in sitepackage                      | Convert to inline styles in html CType       |
| Update has no visible effect                   | Workspace record from other session           | DELETE + CREATE instead of UPDATE            |
| Elements appear in reverse order               | `sorting` not set explicitly                  | Set sorting in 100-step increments           |
