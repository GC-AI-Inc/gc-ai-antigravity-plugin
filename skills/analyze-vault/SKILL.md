---
name: analyze-vault
description: Query, analyze, and manage GC AI Contract Intelligence vaults—filter and sort extracted contract fields, ask cross-contract questions across a vault, upload contracts into a vault, define custom extraction columns, or correct extracted cell values. Use whenever the user asks about a contract portfolio, renewal dates, obligations across agreements, or managing a GC AI vault.
---

# Analyze and manage a GC AI Contract Intelligence vault

Work with a Contract Intelligence vault—both its structured extraction table and the underlying contract text—on the user's behalf.

## Steps

1. **Locate the vault and read its schema first.**
   - Call `get_vaults` (with `q` if the user named a vault) to get the `vault_id`. If the user wants a new vault, call `create_vault` first.
   - Always call `get_vault_columns({ vault_id })` before querying rows, filtering, or editing cells. Use the returned `field_key`, `field_type`, `kind`, and `editable` fields—never guess column keys.

2. **Choose the right query path.**
   - **Structured portfolio questions** (expiring this quarter, contracts with a counterparty, missing values, sorting/counting across agreements): call `get_vault_documents({ vault_id, filters, sort })`. Combine `filters` with AND using exact `field_key`s and valid operators (`contains`, `equals`, `in`, `date_range`, `is_before`, `is_after`, `number_range`, `boolean`, `list_length`, `equals_only`, `party_contains`, `not_contains`, `not_equals`, `is_empty`, `is_not_empty`). Page with `cursor` only when needed.
   - **Questions about contract text not captured in columns**: call `ask_gcai({ vault_id, message })` and poll `ask_gcai_status` until terminal status (`succeeded`, `failed`, or `canceled`).

3. **Manage vault documents, columns, and cells when requested.**
   - **Add contracts:** Upload with `upload_file` (or `start_file_upload` + `finish_file_upload` for sandbox files) passing `vault_id`. Confirm upload readiness with `get_files({ id })`, not `get_vaults.document_count`.
   - **Add or edit columns:** Call `create_vault_column` (providing `instructions` for `ai` columns and `field_meta` for `enum`/`multi_enum`) or `update_vault_column` (only on `custom` columns where `editable: true`).
   - **Correct or revert a cell:** Call `update_vault_document_cell` with `vault_id`, `document_id`, `field_key`, and either `value` (in the column's format; empty string clears) or `revert: true` to restore the AI-extracted value.
   - **Rename, describe, change visibility, or archive/restore a vault:** Call `update_vault` (owner only).

4. **Present clear, structured findings.**
   - Format structured values cleanly (`date` is `YYYY-MM-DD`, `currency` is `{"amount","currency"}`, `multi_enum` is a JSON array, `null` means no value found).
   - Call out any caveats that affect what the user sees next (such as scan lag or manual backfill).

## Notes

- **No auto-backfill on new columns:** `create_vault_column` starts empty for documents already in the vault and only extracts automatically for documents added afterward. Tell the user to trigger a backfill in the GC AI app if they want existing documents populated—do not wait for values to appear.
- **Scan lag after upload:** A newly uploaded contract appears in `get_vault_documents` a few minutes after upload once its initial scan writes values. A missing row right after `upload_file` is expected, not a failed upload.
- **Built-in vs. custom columns:** Only `custom` columns can be modified with `update_vault_column`; `built_in` and `system` columns are managed by GC AI.
- **Complete async work in one turn:** When using `ask_gcai` with a `vault_id`, poll `ask_gcai_status` yourself until finished.
