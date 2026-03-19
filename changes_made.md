# changes_made.md

## Outcome
Made this dbt project compatible with the Fusion authoring layer such that `dbtf compile` now finishes with **0 errors** (warnings remain).

## Errors encountered and fixes applied
1. **Invalid `persist_docs` config types in `dbt_project.yml`**
   - **Error(s):** `dbt1013: Invalid model definition ... persist_docs.columns/relation ... invalid type: boolean 'true'`
   - **Fix:** Applied `dbt-autofix deprecations` refactor to restructure the `persist_docs` configuration to the expected Fusion schema (including adding the required `+` prefixing).
   - **Why:** The Fusion parser requires `persist_docs` to match its expected config shape; refactoring the config avoids unsupported boolean typing.

2. **Multiple `dbt1060: Ignored unexpected key` errors from unsupported custom config keys**
   - **Error(s):** `dbt1060` across model SQL files and model YAML files for keys such as `customer_id_column`, `email_column`, `tier_column`, `materialised`, `tag`, `access`, `contract`, `group`, `access_level`, `restrict_access`, `period`, `timestamp_field`, `deprecation_date`, `deprecation_reason`, `add_hash_key`, `add_row_number`, `business_unit`, `enable_audit_fields`, etc.
   - **Fix:** Applied `dbt-autofix deprecations` refactors that move unsupported custom config keys under `config.meta` / `meta` (and updated related macro config lookups to be meta-aware).
   - **Why:** Per the workshop instructions, unsupported config keys must be moved under `meta` so Fusion can parse the project.

3. **Deprecated test argument format**
   - **Error(s):** `dbt0102: Deprecated test arguments: [...] at top-level detected... migrate to the new format under 'arguments'`
   - **Fix:** Applied `dbt-autofix deprecations` to restructure affected generic test arguments (e.g., `values`, `min_value`, `max_value`, `pk_table_name`, `pk_column_name`, `field`, `to`, `expression`) under the `arguments` field.
   - **Why:** Fusion expects the newer Generic Test schema; moving to `arguments` resolves the parse/validation failures.

4. **Fusion static-analysis failure for dynamic SQL: `PIVOT ... IN (ANY)`**
   - **Error(s):** `dbt0432: Dynamic PIVOT with ANY is not supported by dbt static analysis. Set static_analysis = 'off' for this model`
   - **Fix:** Updated `models/marts/agg/monthly_payment_analysis_pivot_any.sql` to set `static_analysis='off'` in the model `config()` (and kept `meta` static-analysis hint).
   - **Why:** The model’s output schema is non-deterministic under static analysis; opting out allows compilation while preserving the model logic.

5. **Jinja rendering failure in `dbt_constraints` due to `config.meta` being `None`**
   - **Error(s):** `dbt1501: Failed to render SQL ... unknown method: none has no method named get` (triggered inside `dbt_constraints` macros).
   - **Fix:** Patched `dbt_packages/dbt_constraints/macros/create_constraints.sql` to make `config.meta` accesses null-safe before calling `.get(...)`.
   - **Why:** After custom config refactors, some nodes may not have `meta`; guarding against `None` prevents macro execution from failing.

## Notes on remaining warnings
`dbtf compile` now succeeds, but the following warnings remain:
- Package version compatibility warnings for `dbt_utils` / `dbt_date`
- `unused_source` warning (no tables defined)
- `financial_reporting_protected` passed its deprecation date warning

