<div align="center">

![Awesome Data Infrastructure as Code (CI/CD) Banner](assets/banner.svg)

# 🚀 Awesome Data Infrastructure as Code (CI/CD)

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?styee=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Updated-December%202026-blue.svg?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

**Curated List of Data Infrastructure as Code (IaC), DataOps CI/CD Pipelines, Database Schema Migrations, Virtual Data Environments & Automated Data PR Testing**

</div>

---

## 📖 About This Repository

This repository tracks notable **SaaS platforms** and **open-source GitHub projects** for **Data Infrastructure as Code (Data IaC)** and **DataOps CI/CD**. These tools bring software-engineering rigor to modern data platforms—provisioning cloud data warehouses (Snowflake, Databricks, BigQuery), lakehouse catalogs, and Kafka clusters declaratively, automating database schema migrations, running zero-copy CI/CD data diffs on pull requests, and orchestrating reproducible DataOps deployments.

**Last updated:** December 2026

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **DataOps, Infrastructure-as-Code (IaC), and CI/CD automation** market is estimated at **$12B–$18B+ annually** (spanning cloud infrastructure automation, data orchestration, and analytics engineering platforms) and is growing rapidly as enterprises standardize on declarative, Git-driven data stacks. The sector is **moderately fragmented**: while foundational layers like cloud CI/CD (GitHub Actions, GitLab) and enterprise lakehouses (Databricks) exhibit strong platform consolidation, specialized layers—such as schema migrations, data diffs, virtual data environments, and orchestration—remain competitive with vibrant open-source ecosystems.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by Company Size (Valuation / Revenue), descending.*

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[Act (`nektos/act`)](https://github.com/nektos/act)** [![GitHub Repo stars](https://img.shields.io/github/stars/nektos/act?style=social&color=white)](https://github.com/nektos/act/stargazers)  
  Run your GitHub Actions workflows locally using Docker, enabling data engineers to test dbt Slim CI, SQL linters, and Terraform plans before pushing commits.

- **[Apache Airflow (`apache/airflow`)](https://github.com/apache/airflow)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Industry-standard open-source workflow orchestrator for authoring, scheduling, and monitoring complex data pipelines as Python code with Git-sync and CI/CD DAG testing.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process analytical SQL database ideal for running fast, zero-cost unit tests over SQL transformations inside ephemeral GitHub Actions or Woodpecker CI runners.

- **[Gitleaks (`gitleaks/gitleaks`)](https://github.com/gitleaks/gitleaks)** [![GitHub Repo stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  Fast SAST secret scanner used in pre-commit hooks and CI pipelines to detect leaked warehouse credentials, API keys, and tokens in data repositories.

- **[OpenTofu (`opentofu/opentofu`)](https://github.com/opentofu/opentofu)** [![GitHub Repo stars](https://img.shields.io/github/stars/opentofu/opentofu?style=social&color=white)](https://github.com/opentofu/opentofu/stargazers)  
  Linux Foundation open-source fork of Terraform enabling declarative provisioning of Snowflake, Databricks, BigQuery, Kafka, and cloud data infrastructure with state encryption.

- **[TruffleHog (`trufflesecurity/trufflehog`)](https://github.com/trufflesecurity/trufflehog)** [![GitHub Repo stars](https://img.shields.io/github/stars/trufflesecurity/trufflehog?style=social&color=white)](https://github.com/trufflesecurity/trufflehog/stargazers)  
  Deep secret-scanning tool for Git repositories, Jupyter notebooks, and CI/CD pipelines to prevent accidental exposure of cloud data warehouse credentials.

- **[Pulumi (`pulumi/pulumi`)](https://github.com/pulumi/pulumi)** [![GitHub Repo stars](https://img.shields.io/github/stars/pulumi/pulumi?style=social&color=white)](https://github.com/pulumi/pulumi/stargazers)  
  Open-source Infrastructure-as-Code engine allowing data platform teams to write strongly typed Python, TypeScript, or Go infrastructure stacks alongside data pipeline code.

- **[Argo CD (`argoproj/argo-cd`)](https://github.com/argoproj/argo-cd)** [![GitHub Repo stars](https://img.shields.io/github/stars/argoproj/argo-cd?style=social&color=white)](https://github.com/argoproj/argo-cd/stargazers)  
  CNCF-graduated declarative GitOps continuous delivery engine keeping Kubernetes-based data platforms (Airflow, Spark, Trino, Kafka, ClickHouse) synchronized with Git repositories.

- **[Dagger (`dagger/dagger`)](https://github.com/dagger/dagger)** [![GitHub Repo stars](https://img.shields.io/github/stars/dagger/dagger?style=social&color=white)](https://github.com/dagger/dagger/stargazers)  
  Programmable open-source CI/CD engine running containerized pipelines locally and in any CI runner using Python, Go, or TypeScript—eliminating brittle YAML debugging.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub Repo stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Asset-centric open-source data orchestrator supporting declarative asset definitions, containerized CI/CD testing, and automated promotion across dev, staging, and prod.

- **[Pre-commit (`pre-commit/pre-commit`)](https://github.com/pre-commit/pre-commit)** [![GitHub Repo stars](https://img.shields.io/github/stars/pre-commit/pre-commit?style=social&color=white)](https://github.com/pre-commit/pre-commit/stargazers)  
  Multi-language Git hook framework essential for running SQL linters, `dbt-checkpoint` governance checks, YAML validators, and secret scanners prior to every commit.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source analytics engineering CLI empowering teams to define SQL transformations, schema tests, and state-aware Slim CI runs (`state:modified+`) in Git.

- **[Crossplane (`crossplane/crossplane`)](https://github.com/crossplane/crossplane)** [![GitHub Repo stars](https://img.shields.io/github/stars/crossplane/crossplane?style=social&color=white)](https://github.com/crossplane/crossplane/stargazers)  
  CNCF-incubating Kubernetes add-on transforming clusters into universal cloud control planes to provision databases, buckets, and warehouse resources declaratively via YAML CRDs.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com/great-expectations/great_expectations)** [![GitHub Repo stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Open-source data quality and validation framework used in CI/CD pipelines to assert schema and data expectations before promoting datasets to production.

- **[Flyway (`flyway/flyway`)](https://github.com/flyway/flyway)** [![GitHub Repo stars](https://img.shields.io/github/stars/flyway/flyway?style=social&color=white)](https://github.com/flyway/flyway/stargazers)  
  Battle-tested open-source database schema migration tool tracking versioned SQL/Java changesets across relational databases and cloud data warehouses.

- **[SQLFluff (`sqlfluff/sqlfluff`)](https://github.com/sqlfluff/sqlfluff)** [![GitHub Repo stars](https://img.shields.io/github/stars/sqlfluff/sqlfluff?style=social&color=white)](https://github.com/sqlfluff/sqlfluff/stargazers)  
  Dialect-flexible open-source SQL linter and auto-formatter enforced in pull-request CI pipelines to guarantee consistent SQL style across dbt and warehouse repositories.

- **[Atlantis (`runatlantis/atlantis`)](https://github.com/runatlantis/atlantis)** [![GitHub Repo stars](https://img.shields.io/github/stars/runatlantis/atlantis?style=social&color=white)](https://github.com/runatlantis/atlantis/stargazers)  
  Pull-request-driven OpenTofu/Terraform automation server (`tofu plan` and `tofu apply` triggered directly from Git PR comments).

- **[Atlas (`ariga/atlas`)](https://github.com/ariga/atlas)** [![GitHub Repo stars](https://img.shields.io/github/stars/ariga/atlas?style=social&color=white)](https://github.com/ariga/atlas/stargazers)  
  Modern, declarative database schema-as-code and migration CLI (Terraform for databases) supporting automated diffing, linting, and CI/CD rollouts across PostgreSQL, MySQL, ClickHouse, and Snowflake.

- **[Flux (`fluxcd/flux2`)](https://github.com/fluxcd/flux2)** [![GitHub Repo stars](https://img.shields.io/github/stars/fluxcd/flux2?style=social&color=white)](https://github.com/fluxcd/flux2/stargazers)  
  CNCF-graduated GitOps continuous delivery toolset for Kubernetes, automating reconciliation of Helm charts, Kustomize overlays, and data platform workloads.

- **[Woodpecker CI (`woodpecker-ci/woodpecker`)](https://github.com/woodpecker-ci/woodpecker)** [![GitHub Repo stars](https://img.shields.io/github/stars/woodpecker-ci/woodpecker?style=social&color=white)](https://github.com/woodpecker-ci/woodpecker/stargazers)  
  Lightweight, container-native open-source CI/CD engine ideal for self-hosting data validation, dbt builds, and infrastructure pipelines.

- **[Strimzi (`strimzi/strimzi-kafka-operator`)](https://github.com/strimzi/strimzi-kafka-operator)** [![GitHub Repo stars](https://img.shields.io/github/stars/strimzi/strimzi-kafka-operator?style=social&color=white)](https://github.com/strimzi/strimzi-kafka-operator/stargazers)  
  CNCF-incubating Kubernetes operator managing Apache Kafka clusters, topics, users, and Kafka Connect connectors declaratively via GitOps custom resources.

- **[Liquibase (`liquibase/liquibase`)](https://github.com/liquibase/liquibase)** [![GitHub Repo stars](https://img.shields.io/github/stars/liquibase/liquibase?style=social&color=white)](https://github.com/liquibase/liquibase/stargazers)  
  Open-source database schema change management tool supporting versioned SQL, XML, YAML, and JSON changesets with rollback and CI/CD integration.

- **[lakeFS (`treeverse/lakeFS`)](https://github.com/treeverse/lakeFS)** [![GitHub Repo stars](https://img.shields.io/github/stars/treeverse/lakeFS?style=social&color=white)](https://github.com/treeverse/lakeFS/stargazers)  
  Open-source Git-like version control for object-storage data lakes enabling atomic branching, zero-copy CI/CD data testing, and instant rollback over S3, GCS, and Azure Blob.

- **[terraform-docs (`terraform-docs/terraform-docs`)](https://github.com/terraform-docs/terraform-docs)** [![GitHub Repo stars](https://img.shields.io/github/stars/terraform-docs/terraform-docs?style=social&color=white)](https://github.com/terraform-docs/terraform-docs/stargazers)  
  Utility to automatically generate Markdown documentation from Terraform/OpenTofu modules in pre-commit hooks and CI/CD pipelines.

- **[SQLMesh (`TobikoData/sqlmesh`)](https://github.com/TobikoData/sqlmesh)** [![GitHub Repo stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation open-source data transformation framework featuring Virtual Data Environments—creating zero-copy dev and CI/CD staging tables via lightweight views without recomputing history.

- **[Sqitch (`sqitchers/sqitch`)](https://github.com/sqitchers/sqitch)** [![GitHub Repo stars](https://img.shields.io/github/stars/sqitchers/sqitch?style=social&color=white)](https://github.com/sqitchers/sqitch/stargazers)  
  Dependency-driven, VCS-aware database change management application allowing teams to deploy, verify, and revert native SQL schema scripts cleanly.

- **[Soda Core (`sodadata/soda-core`)](https://github.com/sodadata/soda-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Open-source data quality CLI and Python library using SodaCL to run automated data quality checks inside CI/CD pipelines.

- **[schemachange (`Snowflake-Labs/schemachange`)](https://github.com/Snowflake-Labs/schemachange)** [![GitHub Repo stars](https://img.shields.io/github/stars/Snowflake-Labs/schemachange?style=social&color=white)](https://github.com/Snowflake-Labs/schemachange/stargazers)  
  Lightweight Python-based database change management tool designed specifically for managing Snowflake objects in GitOps CI/CD pipelines.

- **[Recce (`DataRecce/recce`)](https://github.com/DataRecce/recce)** [![GitHub Repo stars](https://img.shields.io/github/stars/DataRecce/recce?style=social&color=white)](https://github.com/DataRecce/recce/stargazers)  
  Open-source data validation and pull-request review toolkit for dbt projects comparing row counts, schema diffs, value distributions, and query results between PR and production branches.

- **[SnowDDL (`littleK0i/SnowDDL`)](https://github.com/littleK0i/SnowDDL)** [![GitHub Repo stars](https://img.shields.io/github/stars/littleK0i/SnowDDL?style=social&color=white)](https://github.com/littleK0i/SnowDDL/stargazers)  
  Open-source declarative YAML/JSON tool built specifically for managing Snowflake roles, grants, warehouses, and object schemas as version-controlled code.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Please keep descriptions factual, include official links, and follow the existing formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Data-Infrastructure-As-Code-CI-CD&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Data-Infrastructure-As-Code-CI-CD&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Data Infrastructure as Code (CI/CD)**! If you find this curated list helpful:

- ⭐ **Star** this repository to bookmark it and help others discover it
- 🍴 **Fork** it to customize your own DataOps stack
- 📢 **Share** it with your data engineering and DevOps teams
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing curation and maintenance

---

## ⚠️ Disclaimer

Pricing, free tier limits, company valuations, and GitHub Stars_Counts are point-in-time snapshots (December 2026) and may change. Always verify current terms on each vendor's official pricing page.
