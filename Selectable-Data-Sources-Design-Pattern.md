## Feature Overview

The particular data sources enabled for a client implementation can be enabled or disabled by the setting of a flag in the dbt_project.yml configuration file:

```
vars:
    enable_harvest_projects_source:      true
    enable_hubspot_crm_source:           true
    enable_asana_projects_source:        true
    enable_jira_projects_source:         true
    enable_stripe_payments_source:       true
    enable_xero_accounting_source:       true
    enable_mailchimp_email_source:       true
    enable_segment_events_source:        true
    enable_crm_warehouse:                true
    enable_finance_warehouse:            true
    enable_projects_warehouse:           true
    enable_marketing_warehouse:          true

## Design Pattern

1. sta_ t_ transformation views reference these flags in the dbt jinja template code:

![](https://github.com/rittmananalytics/ra_data_warehouse/blob/master/ra_dw/img/models_can_be_disabled_by_data_source.png)

2. int_ i_ merge and deduplication views also reference these flags in their jinja template code:

![](https://github.com/rittmananalytics/ra_data_warehouse/blob/master/ra_dw/img/integrations_also_check_data_source_enablement.png)

3. wh_ dimension and fact tables reference these flags for both sources and warehouse modules:

![](https://github.com/rittmananalytics/ra_data_warehouse/blob/master/ra_dw/img/wh_load_models_also_check_source_and_wh_flags.png)