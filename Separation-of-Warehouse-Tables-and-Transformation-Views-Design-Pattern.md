## Feature Overview

## Design Pattern

1. All transformation models and seed files deployed in separate datasets to main dimensional model tables

```
  ra_data_warehouse:
      adapters:
          materialized: view
          schema: staging
      integration:
          materialized: view
          schema: staging
      warehouse:
          materialized: table
```
#### 