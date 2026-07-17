# SFMS Entity-Relationship Diagram (ERD)

This ERD represents the current physical database schema for the SFMS application. It is maintained incrementally as new Flyway migrations are merged.

## Current Schema Topology (Day 3)

```mermaid
erDiagram
    users {
        UUID id PK
        VARCHAR google_subject_id UK
        VARCHAR email UK
        VARCHAR display_name
        VARCHAR status "DEFAULT 'PENDING_ROLE_ASSIGNMENT'"
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    user_roles {
        UUID id PK
        UUID user_id FK
        VARCHAR role_code
        UUID assigned_by FK
        TIMESTAMPTZ assigned_at
    }

    config_parameters {
        UUID id PK
        VARCHAR parameter_key
        NUMERIC value
        DATE effective_from
        UUID set_by FK
        TIMESTAMPTZ set_at
    }

    %% Relationships
    users ||--o{ user_roles : "owns (Cascade Delete)"
    users ||--o{ user_roles : "assigned by (Set Null)"
    users ||--o{ config_parameters : "configured by (Set Null)"


#### `sfms-docs/CONTRIBUTING.md` (Appended Section)
Updating the contribution guide to ensure PR reviewers enforce the living documentation requirement.

```markdown
### Database Migration Gates
If your Pull Request introduces a new Flyway migration script (e.g., `V4__...sql`), you **MUST** include the following in the same PR:
1. The JPA Entity representing the new table.
2. The Spring Data Repository.
3. `@DataJpaTest` integration tests verifying any custom constraints.
4. An update to `docs/database/erd.md` mapping your new table into the Mermaid diagram. 

**PRs modifying the database without updating the living ERD will be rejected.**


