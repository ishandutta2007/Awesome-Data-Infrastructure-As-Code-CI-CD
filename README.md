# Awesome-Data-Infrastructure-As-Code-CI-CD

## Top Data Infrastructure as Code (CI/CD) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Declarative Data Infrastructure-as-Code, Database Schema Migrations, DataOps CI/CD Pipelines, Virtual Data Environments & Automated Data PR Testing*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Data Infrastructure as Code (CI/CD)**. These tools bring software-engineering rigor to data platforms—provisioning cloud warehouses, lakehouse catalogs, and Kafka clusters declaratively, automating database schema migrations, running zero-copy CI/CD data diffs on pull requests, and orchestrating reproducible DataOps deployments.



**Examples** include Databricks Asset Bundles (DABs), dbt Cloud, HCP Terraform (Terraform Cloud), Pulumi Cloud, GitHub Actions, GitLab CI/CD, Dagster+ (Dagster Cloud), Prefect Cloud, Astronomer (Astro), and Tobiko SQLMesh (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for infrastructure-as-code & GitOps (`OpenTofu`, `Pulumi OSS`, `Crossplane`, `Argo CD`, `Flux`), data transformation & virtual CI/CD environments (`dbt Core`, `SQLMesh`, `Recce`, `Data-diff`), declarative database & warehouse schema migrations (`Atlas`, `Liquibase`, `Flyway`, `Sqitch`, `Permifrost`), and self-hosted CI/CD runners & orchestrators (`Woodpecker CI`, `Dagger`, `Dagster`, `Apache Airflow`, `LakeFS`) — ideal for data platform engineers, analytics engineers, and DevOps teams building reproducible DataOps stacks.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Paid Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Asset Bundles (DABs)](https://databricks.com)** | Declarative YAML-based Infrastructure-as-Code framework natively integrated with Databricks CLI and Git providers to package, validate, and deploy notebooks, jobs, Delta Live Tables, and ML models across environments. | Pay-as-you-go DBU consumption (e.g., Serverless SQL/Jobs starting around $0.07–$0.15/DBU+ depending on cloud & workload) | **Databricks Free Edition** (forever free, serverless only, 1 2X-Small SQL warehouse, max 5 concurrent job tasks, 3 apps) + **Free Trial** ($400 DBU credits over 14–30 days; cloud infra billed separately) | **$190B** valuation (Aug 2026); **>$7B** revenue run-rate |
| **[GitHub Actions](https://github.com)** | Event-driven CI/CD automation platform deeply integrated into GitHub repositories for running SQL linters, dbt Slim CI checks, Terraform plans, and data quality gates on pull requests. | **$4/user/month** (Pro) or **$4/user/month** (Team); overages at $0.006/min (2-core Linux) | **Free forever**: Unlimited minutes on public repos; **$12/mo** compute allowance (~2,000 2-core Linux mins) on private repos, **500 MB** artifact storage, **10 GB** cache/repo | **$15B–$20B+** implicit valuation (acquired by Microsoft for $7.5B); **>$2B** ARR |
| **[GitLab CI/CD](https://gitlab.com)** | All-in-one DevSecOps and CI/CD platform providing built-in container registries, Terraform state backends, and multi-stage data deployment pipelines. | **$29/user/month** (Premium, billed annually) | **Free forever**: **400 compute minutes/month** on shared runners (unlimited on self-hosted), **10 GiB** storage/project, up to **5 users** per private group | **~$7.7B–$8.1B** market cap; **>$1B** ARR ($955M FY26) |
| **[HCP Terraform (Terraform Cloud)](https://hashicorp.com)** | Managed Infrastructure-as-Code collaboration and state-management platform for provisioning Snowflake, Databricks, BigQuery, AWS, and Confluent resources via HCL. | **Essentials** pay-as-you-go per resource-hour beyond 500 managed resources | **Free forever**: Up to **500 managed resources**, **unlimited users**, **1 concurrent run** | **$6.4B** acquisition by IBM (Feb 2025); **$583M–$646M** revenue |
| **[dbt Cloud (dbt Labs)](https://getdbt.com)** | Managed cloud analytics engineering platform featuring Slim CI pull-request builds, automated staging schemas, Git synchronization, and scheduled production job runs. | **$100/developer seat/month** (Starter, up to 5 seats, 15,000 models/mo) | **Developer tier (Free forever)**: **1 developer seat**, **1 project**, up to **3,000 successful model builds/month** | **$4.2B** valuation (merged with Fivetran in 2026); **>$100M** ARR |
| **[Astronomer (Astro)](https://astronomer.io)** | Enterprise managed Apache Airflow platform providing Astro CLI preview environments, GitHub/GitLab CI/CD templates, and automated DAG deployments. | **$0.35/hour** per deployment (Developer Plan, pay-as-you-go) | **14-day free trial**: Sandbox limits of **1 workspace**, **1 deployment**, small worker sizing, and promotional trial credits (~$20–$300) | **~$775M–$778M** Series D valuation ($2.1B+ secondary); **~$39.5M** est. ARR |
| **[Pulumi Cloud](https://pulumi.com)** | Modern Infrastructure-as-Code platform allowing data engineers to define cloud warehouses, Kubernetes clusters, and data pipelines in Python, TypeScript, Go, or YAML. | **Essentials** paid team tier (per-resource/credit pricing beyond free tier) | **Free forever**: **1 user**, unlimited projects/stacks/updates, **500 deployment workflow minutes/month** (concurrency 1) | **~$390M** est. valuation; **~$17M–$25M** est. ARR |
| **[Dagster+ (Dagster Cloud)](https://dagster.io)** | Cloud orchestration platform featuring ephemeral Branch Deployments that automatically spin up isolated staging environments for every pull request. | **$10/month** base (Solo: 1 user, 1 code location) + $0.04/credit & $0.01/min serverless compute | **30-day free trial** on paid tiers (no permanent free cloud tier; Dagster OSS is Apache 2.0) | **~$100M–$135M** est. valuation (acquired by Prefect in 2026); **$7M–$14M** est. ARR |
| **[Prefect Cloud](https://prefect.io)** | Managed workflow orchestration control plane supporting Git-based deployments, event-driven triggers, CI/CD blocks, and hybrid work-pool execution. | **$100/month** (Starter: 3 users, 20 deployments, 75 hrs serverless compute) | **Hobby tier (Free forever)**: Up to **2 users**, **5 active deployments**, **500 serverless compute minutes/month**, **7-day** log retention | **~$44M–$47M** total funding; **~$13M–$15M** est. ARR |
| **[Tobiko Cloud (Managed SQLMesh)](https://tobikodata.com)** | Cloud transformation platform delivering Virtual Data Environments, zero-copy CI/CD plan previews, and automated column-level impact analysis. | **Custom platform fee + usage** (no seat/project limits; quote-only) | **Custom sales-led PoC/trial only** (no self-serve free cloud tier; SQLMesh OSS is Apache 2.0) | **$21.8M** total funding (acquired by Fivetran in 2025) |



## Open-Source GitHub Projects



- **[OpenTofu](https://github.com)**  

  Linux Foundation open-source fork of Terraform enabling declarative provisioning of Snowflake, Databricks, BigQuery, Kafka, and cloud data infrastructure with state encryption.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source analytics engineering CLI empowering teams to define SQL transformations, schema tests, and state-aware Slim CI runs (`state:modified+`) in Git.



- **[SQLMesh](https://github.com)**  

  Next-generation open-source data transformation framework featuring Virtual Data Environments—creating zero-copy dev and CI/CD staging tables via lightweight views without recomputing history.



- **[Atlas (Ariga)](https://github.com)**  

  Modern, declarative database schema-as-code and migration CLI (Terraform for databases) supporting automated diffing, linting, and CI/CD rollouts across PostgreSQL, MySQL, ClickHouse, and Snowflake.



- **[Pulumi (Open Source SDK)](https://github.com)**  

  Open-source Infrastructure-as-Code engine allowing data platform teams to write strongly typed Python or TypeScript infrastructure stacks alongside data pipeline code.



- **[Dagger](https://github.com)**  

  Programmable open-source CI/CD engine running containerized pipelines locally and in any CI runner using Python, Go, or TypeScript—eliminating brittle YAML debugging.



- **[Recce](https://github.com)**  

  Open-source data validation and pull-request review toolkit for dbt projects comparing row counts, schema diffs, value distributions, and query results between PR and production branches.



- **[Liquibase](https://github.com)** & **[Flyway](https://github.com)**  

  Battle-tested open-source database schema migration tools tracking versioned SQL/XML/YAML changesets across relational databases and cloud data warehouses.



- **[LakeFS](https://github.com)**  

  Open-source Git-like version control for object-storage data lakes enabling atomic branching, zero-copy CI/CD data testing, and instant rollback over S3, GCS, and Azure Blob.



- **[Argo CD](https://github.com)** & **[Flux](https://github.com)**  

  CNCF-graduated declarative GitOps continuous delivery engines keeping Kubernetes-based data platforms (Airflow, Spark, Trino, Kafka, ClickHouse) synchronized with Git repositories.



- **[Crossplane](https://github.com)**  

  CNCF-incubating Kubernetes add-on transforming clusters into universal cloud control planes to provision databases, buckets, and warehouse resources declaratively via YAML CRDs.



- **[Dagster](https://github.com)** & **[Apache Airflow](https://github.com)**  

  Leading open-source data orchestrators supporting declarative asset definitions, containerized CI/CD testing, and automated promotion across dev, staging, and prod.



- **[Strimzi](https://github.com)**  

  CNCF-incubating Kubernetes operator managing Apache Kafka clusters, topics, users, and Kafka Connect connectors declaratively via GitOps custom resources.



- **[SQLFluff](https://github.com)**  

  Dialect-flexible open-source SQL linter and auto-formatter enforced in pull-request CI pipelines to guarantee consistent SQL style across dbt and warehouse repositories.



- **[Permifrost](https://github.com)** & **[SnowDDL](https://github.com)**  

  Open-source declarative YAML/JSON tools built specifically for managing Snowflake roles, grants, warehouses, and object schemas as version-controlled code.



- **[Woodpecker CI](https://github.com)** & **[Gitea Actions / Act](https://github.com)**  

  Lightweight open-source container-native CI/CD engine and local GitHub Actions runner enabling developers to test data CI workflows locally before pushing commits.



- **[Sqitch](https://github.com)**  

  Dependency-driven, VCS-aware database change management application allowing teams to deploy, verify, and revert native SQL schema scripts cleanly.



- **[Pre-commit](https://github.com)**  

  Multi-language Git hook framework essential for running SQL linters, `dbt-checkpoint` governance checks, YAML validators, and secret scanners prior to every commit.



### Additional Strong Open-Source Options



- **[Atlantis](https://github.com)** for pull-request-driven OpenTofu/Terraform automation (`tofu plan` and `tofu apply` triggered directly from Git PR comments).

- **[Great Expectations](https://github.com)** and **[Soda Core](https://github.com)** for automated CI/CD data quality assertions blocking bad data from promoting to production.

- **[Gitleaks](https://github.com)** and **[TruffleHog](https://github.com)** for scanning data repositories and Jupyter notebooks in CI to prevent accidental warehouse credential leaks.

- **[DuckDB](https://github.com)** for running fast, zero-cost unit tests over SQL transformations inside ephemeral GitHub Actions / Woodpecker CI runners.

- Many community **GitHub Actions for dbt, SQLMesh, and OpenTofu** automating ephemeral PR staging environments and automated teardown on merge.
