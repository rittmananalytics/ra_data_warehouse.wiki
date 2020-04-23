# Setting up a dev environment

From the Terminal CLI, run the following dbt run operation command supplying values for these parameters:

- prefix : dataset name prefix, for example `mark`
- staging : staging dataset suffix, typically `staging`
- seed : seed dataset suffix, typically `seed`
- logs : logs dataset suffix, typically `logs`

```
dbt run-operation bootstrap_schemas --args '{prefix: mark, staging: staging, seed: seed,  logs: logs, reset: true}' --profile ra_data_warehouse --target ra_dw_dev
```

To drop all schemas, run this dbt run operation command:

```
dbt run-operation drop_schemas --args '{prefix: mark, staging: staging, seed: seed,  logs: logs}' --profile ra_data_warehouse --target ra_dw_dev
```