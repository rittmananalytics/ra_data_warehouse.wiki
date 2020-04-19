## Feature Overview

## Design Pattern

1. All transformation models and seed files deployed in separate datasets to main dimensional model tables

```
models:
  ra_bi_apps:
      # Applies to all files under models/example/
      t_adapters:
          materialized: view
          schema: staging
      wh_marts:
          materialized: table
seeds:
  ra_bi_apps:
      schema: seed_data
```
#### 