# SFMS Database Schema Conventions

This document outlines the strict database design principles (DB-PRIN-001 through DB-PRIN-007) and naming conventions (Section 33.2) required for all schema modifications in the SFMS application.

## 1. Naming Conventions
* **Tables:** Plural, `snake_case` (e.g., `users`, `user_roles`, `config_parameters`).
* **Columns:** `snake_case` (e.g., `google_subject_id`, `effective_from`).
* **Foreign Keys:** Must end with `_id` and clearly reference the target table (e.g., `assigned_by` maps to `users(id)`).
* **Indexes:** Prefixed with `idx_` followed by table and column names (e.g., `idx_users_email`).
* **Constraints:** Unique constraints must be prefixed with `uq_` (e.g., `uq_user_id_role_code`).

## 2. Structural Requirements
* **Primary Keys:** Every table must have an `id` column of type `UUID`.
* **Audit Columns:** All core domain tables must include `created_at` and `updated_at` (type `TIMESTAMP WITH TIME ZONE`). Mapping tables (like `user_roles`) must track the assignment timeline (e.g., `assigned_at`, `assigned_by`).
* **Monetary Values:** Must strictly use `NUMERIC(14,2)` to prevent floating-point precision loss. Never use `FLOAT` or `DOUBLE`.
* **Immutability:** Financial and Audit records (introduced in later sprints) are insert-only. Hard deletes (`DELETE`) are strictly prohibited for core domain entities unless implemented as cascading removals for join tables.

## 3. Migration Policy
* **Tooling:** Flyway is the exclusive migration engine.
* **Format:** `V<Version>__<Description>.sql` (e.g., `V2__create_iam_schema.sql`).
* **No Raw Concatenation:** Application code must never use string concatenation for queries to prevent SQL injection (SEC-021); rely exclusively on Spring Data JPA and parameterized queries.