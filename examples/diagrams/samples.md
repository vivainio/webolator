## Basic flowchart

```mermaid
flowchart LR
    A[Draft] --> B{Approved?}
    B -->|Yes| C[Publish]
    B -->|Needs changes| A
```

## Payment sequence

```mermaid
sequenceDiagram
    autonumber
    actor Buyer
    participant Shop
    participant Gateway
    participant Bank
    Buyer->>Shop: Submit order
    Shop->>Gateway: Request payment
    Gateway->>Bank: Authorize purchase
    Bank-->>Gateway: Return decision
    alt Authorized
        Gateway-->>Shop: Payment confirmed
        Shop-->>Buyer: Send receipt
    else Declined
        Gateway-->>Shop: Payment declined
        Shop-->>Buyer: Request another payment method
    end
```

## Order data model

```mermaid
erDiagram
    CUSTOMER ||--o{ PURCHASE : places
    PURCHASE ||--|{ LINE_ITEM : includes
    PURCHASE ||--o| INVOICE : generates
    PRODUCT ||--o{ LINE_ITEM : appears_in
    CATEGORY ||--o{ PRODUCT : groups
    PURCHASE {
        int id PK
        int customer_id FK
        date placed_on
    }
    LINE_ITEM {
        int purchase_id FK
        int product_id FK
        int quantity
    }
```

## Release schedule

```mermaid
gantt
    title Documentation release
    dateFormat YYYY-MM-DD
    todayMarker off
    section Draft
    Audit existing pages       :audit, 2026-09-01, 2d
    Write migration guide      :guide, after audit, 4d
    Update code samples        :samples, after audit, 3d
    section Review
    Technical review           :crit, review, after guide samples, 2d
    Accessibility review       :a11y, after guide, 2d
    Resolve feedback           :fixes, after review a11y, 2d
    section Publish
    Publish the documentation  :milestone, after fixes, 0d
```

## Build and deployment flow

```mermaid
flowchart TD
    subgraph Change
        Push[Push commit] --> Build[Build site]
        Build --> Links[Check links]
        Build --> Tests[Run browser tests]
    end
    Links --> Verify{All checks passed?}
    Tests --> Verify
    Verify -->|No| Fix[Revise commit]
    Fix --> Push
    Verify -->|Yes| Preview
    subgraph Release
        Preview[Deploy preview] --> Review{Review approved?}
        Review -->|Yes| Publish[Deploy to production]
        Publish --> Smoke{Smoke checks passed?}
        Smoke -->|Yes| Done[Record release]
        Smoke -->|No| Revert[Restore previous release]
    end
    Review -->|No| Fix
```

Samples draw on the upstream [Mermaid diagram examples](https://mermaid.ai/open-source/syntax/all-examples.html).
