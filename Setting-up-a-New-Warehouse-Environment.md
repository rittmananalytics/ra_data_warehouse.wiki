## 1. Clone the Warehouse Git Repo

Using Github Desktop or the git CLI on Terminal, clone the git repo:

```
git clone git@github.com:rittmananalytics/ra_data_warehouse.git
```

Then cd to the project directory:

```
cd ra_dw
```

## 2. Configure your profiles.yml file

From the Terminal command-line, type in:

```
vi $HOME/.dbt/profiles.yml
```

then add the following entries to this file, substituting the private key appropriately:

```
ra_data_warehouse:
  outputs:
    ra_dw:
      type: bigquery
      method: service-account-json
      project: ra-development
      dataset: bi_apps_dev
      location: europe-west2
      threads: 1
      timeout_seconds: 300
      keyfile_json:
        type: service_account
        project_id: ra-development
        private_key_id: f14ff3e3f832464e2f02f6cc964e1bdcf1ca4fb4
        private_key: "...PRIVATE_KEY_FILE_HERE..."
        client_email: dbt-578@ra-development.iam.gserviceaccount.com
        client_id: 100669809469159724177
        auth_uri: https://accounts.google.com/o/oauth2/auth
        token_uri: https://oauth2.googleapis.com/token
        auth_provider_x509_cert_url: https://www.googleapis.com/oauth2/v1/certs
        client_x509_cert_url: https://www.googleapis.com/robot/v1/metadata/x509/dbt-578%40ra-development.iam.gserviceaccount.com

```

## 3. Bootstrap Required Database Schemas

From the Terminal CLI, set the `schema_prefix` env variable:

```
export schema_prefix=test_dev
```

Now run the following `dbt run operation` command supplying values for these parameters:

- staging : staging dataset suffix, typically `staging`
- seed : seed dataset suffix, typically `seed`
- logs : logs dataset suffix, typically `logs`

```
dbt run-operation bootstrap_schemas --args '{staging_schema_name: staging, seed_schema_name: seed,  logs_schema_name: logs, reset : true}' --profile ra_data_warehouse --target ra_dw
```

To drop all schemas, first set the `schema_prefix` env variable:

```
export schema_prefix=test_dev
```

Then run this `dbt run operation` command:

```
dbt run-operation drop_schemas --args '{staging_schema_name: staging, seed_schema_name: seed,  logs_schema_name: logs}' --profile ra_data_warehouse --target ra_dw
```

## 4. Enable or Disable Data Sources and Warehouse Modules

Using a text editor, edit the dbt_project.yml config file to enable/disable individual data sources or warehouse modules

```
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
```



## 5. Deploy the dbt Package

From the Terminal command line, type in (replace schema_prefix with your own prefix, e.g. rob, test, demo):

```
export schema_prefix=test_dev
dbt deps
dbt seed --profile ra_data_warehouse --target ra_dw
dbt run --profile ra_data_warehouse --target ra_dw
```