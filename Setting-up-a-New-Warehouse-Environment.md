1. Clone the Warehouse Git Repo

Using Github Desktop or the git CLI on Terminal, clone the git repo:

```
git clone git@github.com:rittmananalytics/ra_data_warehouse.git
```

2. Create or edit `profiles.yml` with the following content and place it under `~/.dbt/` on your machine. For safety, `dev` is a default target.

```yaml
ra_data_warehouse:
  outputs:
    dev:
      type: bigquery
      method: service-account-json
      project: [your GCP project id]
      dataset: analytics_dev
      location: [your GCP data location]
      threads: 1
      timeout_seconds: 300
      keyfile_json:
        type: service_account
        project_id: [your GCP project id]
        private_key_id: [your private key id]
        private_key: [your private key, with quotes (") aroumd key]
        client_email: [your client_email]
        client_id: [your client ID]
        auth_uri: https://accounts.google.com/o/oauth2/auth
        token_uri: https://oauth2.googleapis.com/token
        auth_provider_x509_cert_url: https://www.googleapis.com/oauth2/v1/certs
        client_x509_cert_url: [your GCP pclient_x509_cert_url]
    prd:
      type: bigquery
      method: service-account-json
      project: [your GCP project id]
      dataset: analytics
      location: [your GCP data location]
      threads: 1
      timeout_seconds: 300
      keyfile_json:
        type: service_account
        project_id: [your GCP project id]
        private_key_id: [your private key id]
        private_key: [your private key, with quotes (") aroumd key]
        client_email: [your client_email]
        client_id: [your client ID]
        auth_uri: https://accounts.google.com/o/oauth2/auth
        token_uri: https://oauth2.googleapis.com/token
        auth_provider_x509_cert_url: https://www.googleapis.com/oauth2/v1/certs
        client_x509_cert_url: [your GCP pclient_x509_cert_url]
```

4. Enable or Disable Data Sources and Warehouse Modules

Using a text editor, edit the dbt_project.yml config file to enable/disable individual data sources or warehouse modules

```yaml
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



4. In the command line, with current directory set to be in the root of the project (`~/dbt`), run [dbt deps](https://docs.getdbt.com/docs/deps) to collect latest versions of dependencies, open-source dbt packages etc.

5. [Other information on setting up machine](https://discourse.getdbt.com/t/how-we-set-up-our-computers-for-working-on-dbt-projects/243)

4. Optionally set a schema prefix (for example `mark` to create `mark_analytics`, `mark_analytics_staging` etc.

```
export schema_prefix=mark
```

## 5. Deploy the dbt Package

From the Terminal command line, type in (replace schema_prefix with your own prefix, e.g. rob, test, demo):

```
export schema_prefix=test_dev
dbt deps
dbt seed --profile ra_data_warehouse --target ra_dw
dbt run --profile ra_data_warehouse --target ra_dw
```