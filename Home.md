## # Introduction

This dbt package contains a set of pre-built, pre-integrated Load and Transform dbt models for common SaaS applications. 

### ## Design Goals

1. To standardise how we source and model SaaS data sources in-general
2. To make it simpler to run data quality tests than to not, by defining these tests in-advance
3. To enable merging of customer, product, contact and other shared entity data with no single authoratitive source
4. To pre-create derived analytics measures for individual and combinations of sources
5. In-time, to create a means of selecting sources or subject areas ("modules") and have just those sources/modules loaded (and deployed for a customer)
6. To do all of this in a way that embraces, rather than avoids, community additions to these sources and derived analytics models


1. Overall Design Approach

* [Overall Design and Transform Approach](https://github.com/rittmananalytics/ra_bi_apps/wiki/Stages-in-Data-Transformation-from-Source-to-Target-Warehouse)

2. Source Transform Adapters
* [SDE Extract, Transform and Rename Model Format](https://github.com/rittmananalytics/ra_bi_apps/wiki/SDE-Extract,-Transform-and-Rename-Model-Format)
* [SDE Adapter schema.yml Format](https://github.com/rittmananalytics/ra_bi_apps/wiki/SDE-Adapter-schema.yml-Format)

3. Integrations

* [Dimension Merge and Deduplicate Design Pattern](https://github.com/rittmananalytics/ra_data_warehouse/wiki/Dimension-Merge-and-Deduplicate-Design-Pattern)

3. Warehouse Modules
