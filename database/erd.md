# SFMS Entity-Relationship Diagram (ERD)

This ERD represents the physical database schema for the SFMS application.

## Current Schema Topology (Day 5)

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

    audit_log_entries {
        UUID id PK
        VARCHAR action_type
        VARCHAR entity_name
        VARCHAR entity_id
        JSONB changes_payload
        UUID performed_by FK
        TIMESTAMPTZ performed_at
    }

    %% Relationships
    users ||--o{ user_roles : "owns (Cascade Delete)"
    users ||--o{ user_roles : "assigned by (Set Null)"
    users ||--o{ config_parameters : "configured by (Set Null)"
    users ||--o{ audit_log_entries : "performed by (Set Null)"


# SFMS Entity-Relationship Diagram (ERD)

This ERD represents the physical database schema for the SFMS application.

## Current Schema Topology (Day 6)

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

    audit_log_entries {
        UUID id PK
        VARCHAR action_type
        VARCHAR entity_name
        VARCHAR entity_id
        JSONB changes_payload
        UUID performed_by FK
        TIMESTAMPTZ performed_at
    }

    %% Day 6 Additions
    contributors {
        UUID id PK
        UUID user_id FK "UK"
        DATE join_date
        VARCHAR status
        TIMESTAMPTZ created_at
        TIMESTAMPTZ updated_at
    }

    payment_cycles {
        UUID id PK
        VARCHAR cycle_label
        DATE start_date
        DATE end_date "UK with start_date"
        TIMESTAMPTZ created_at
    }

    contribution_obligations {
        UUID id PK
        UUID contributor_id FK "UK with payment_cycle_id"
        UUID payment_cycle_id FK
        NUMERIC amount
        TIMESTAMPTZ generated_at
    }

    %% Relationships
    users ||--o{ user_roles : "owns (Cascade Delete)"
    users ||--o| contributors : "1:1 profile (Restrict Delete)"
    users ||--o{ config_parameters : "configured by (Set Null)"
    users ||--o{ audit_log_entries : "performed by (Set Null)"
    
    contributors ||--o{ contribution_obligations : "owes (Restrict Delete)"
    payment_cycles ||--o{ contribution_obligations : "contains (Restrict Delete)"


# SFMS Entity-Relationship Diagram (ERD)

This ERD represents the physical database schema for the SFMS application.

## Current Schema Topology (Day 7)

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

    contributors {
        UUID id PK
        UUID user_id FK "UK"
        DATE join_date
        VARCHAR status
    }

    payment_cycles {
        UUID id PK
        VARCHAR cycle_label
        DATE start_date
        DATE end_date "UK with start_date"
    }

    documents {
        UUID id PK
        VARCHAR document_type
        VARCHAR reference_entity_type
        VARCHAR reference_entity_id "Polymorphic Link"
        VARCHAR storage_key "UK"
        UUID uploaded_by FK
        TIMESTAMPTZ uploaded_at
    }

    payments {
        UUID id PK
        UUID contributor_id FK
        UUID payment_cycle_id FK
        NUMERIC amount
        DATE transaction_date
        VARCHAR transaction_id
        UUID screenshot_document_id FK
        VARCHAR status "DEFAULT 'PENDING_VERIFICATION'"
        TIMESTAMPTZ created_at
    }

    %% Core Relationships
    users ||--o| contributors : "1:1 profile"
    users ||--o{ documents : "uploads (Restrict Delete)"
    
    contributors ||--o{ payments : "submits (Restrict Delete)"
    payment_cycles ||--o{ payments : "contains (Restrict Delete)"
    
    %% Document linkages
    documents ||--o| payments : "validates (via screenshot_id FK)"