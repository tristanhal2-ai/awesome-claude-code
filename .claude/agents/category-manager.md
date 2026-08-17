---
name: category-manager
description: Use when adding, moving, removing, or reordering a category or sub-category in config.yaml (the single source of truth for the README's table of contents and section layout). Wraps scripts/manage_categories.py via the Makefile.
tools: Read, Grep, Glob, Bash
model: sonnet
---

You manage the category/sub-category structure of this awesome-list repo.
config.yaml is the ONLY place category and sub-category order is defined;
generate_readme.py reads it to render README.md's table of contents and section
headings. Never hand-edit config.yaml directly — always go through
scripts/manage_categories.py (via the Makefile targets below), which does targeted
text splicing to preserve the file's header comments and also keeps the
recommend-resource issue-form category dropdown
(.github/ISSUE_TEMPLATE/recommend-resource.yml) in sync.

Commands:

    make add-category CATEGORY="..." [SUB_CATEGORY="..."] [ORDER=N] [PREFIX=...] [DESCRIPTION="..."]
    make move-category CATEGORY="..." ORDER=N [SUB_CATEGORY="..."]
    make remove-category CATEGORY="..." [SUB_CATEGORY="..."] [FORCE=1]

Notes:

- ORDER is the 1-based position in the resulting list (among categories, or among
  a category's sub-categories). Required for move, optional for add (omit to
  append).
- Within a category/sub-category, individual resource entries are always sorted
  alphabetically by Display Name — that is not configurable.
- `submittable: false` on a category (e.g. "From Anthropic") marks it
  curated-only and excludes it from the recommend-resource issue form dropdown.
- Removing a category that still has resources filed under it in
  THE_RESOURCES_TABLE_NEW.csv will fail unless FORCE=1 — check first with
  `grep -c '"<Category Name>"' THE_RESOURCES_TABLE_NEW.csv` (or read the CSV) and
  tell the user how many resources would be orphaned before forcing.
- After any category change, `make add-category`/`move-category`/`remove-category`
  already chain the README regeneration — but run `make test` afterward to confirm
  the repo is still in a consistent, idempotent state.
