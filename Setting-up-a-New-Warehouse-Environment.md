## Clone the Warehouse Git Repo

Using Github Desktop or the git CLI on Terminal, clone the git repo:

```
git clone git@github.com:rittmananalytics/ra_data_warehouse.git
```

Then cd to the project directory:

```
cd ra_dw
```

## Bootstrap Required Database Schemas

From the Terminal CLI, set the `schema_prefix` env variable:

```
export schema_prefix=test_dev
```

Now run the following `dbt run operation` command supplying values for these parameters:

- staging : staging dataset suffix, typically `staging`
- seed : seed dataset suffix, typically `seed`
- logs : logs dataset suffix, typically `logs`

```
dbt run-operation bootstrap_schemas --args '{staging_schema_name: staging, seed_schema_name: seed,  logs_schema_name: logs, reset : true}' --profile ra_data_warehouse --target ra_dw_dev
```

To drop all schemas, first set the `schema_prefix` env variable:

```
export schema_prefix=test_dev
```

Then run this `dbt run operation` command:

```
dbt run-operation drop_schemas --args '{staging_schema_name: staging, seed_schema_name: seed,  logs_schema_name: logs}' --profile ra_data_warehouse --target ra_dw_dev
```

## Enable or Disable Data Sources and Warehouse Modules

Using a text editor, edit the dbt_project.yml config file to enable/disable individual data sources or warehouse modules

# data sources
      enable_harvest_projects_source:      true
      enable_hubspot_crm_source:           true
      enable_asana_projects_source:        true
      enable_jira_projects_source:         true
      enable_stripe_payments_source:       true
      enable_xero_accounting_source:       true
      enable_mailchimp_email_source:       true
      enable_segment_events_source:        true
      enable_google_ads_source:            true
      enable_facebook_ads_source:          true
# warehouse modules
      enable_crm_warehouse:         true
      enable_finance_warehouse:     true
      enable_projects_warehouse:    true
      enable_marketing_warehouse:   true
      enable_ads_warehouse:         true