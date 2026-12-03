---
title: Fabric-CICD v1.5.0 - Catching Up
description: Round-up of fabric-cicd changes from v0.3.0 to v1.5.0
image: fabric-cicd.png
date:
  created: 2026-12-03
authors:
  - jDuddy
comments: true
series: fabric-cicd
categories:
  - CI/CD
tags:
  - Microsoft Fabric
  - fabric-cicd
  - Python
links:
  - fabric-cicd Docs: https://microsoft.github.io/fabric-cicd/1.5.0/
  - fabric-cicd Changelog: https://microsoft.github.io/fabric-cicd/1.5.0/changelog/
slug: posts/Fabric-cicd-1-5-0
---

[fabric-cicd `v1.5.0`](https://pypi.org/project/fabric-cicd/1.5.0) came out on 2 December. My last round-up was [`v0.2.0`](https://evaluationcontext.com/posts/Fabric-cicd-0-2-0/) in February, and there have been eight releases since. For me the three biggest changes are:

- :fabric-org-app-outline: **Org Apps:** can now be deployed, so apps can be part of CI/CD
- :fabric-warehouse-outline: **Warehouses:** can now be deployed from their SQL project instead of as empty shells
- :material-package-variant-closed: **Bulk publish:** how fabric-cicd will run deployment plans

[:material-book-open: Docs](https://microsoft.github.io/fabric-cicd/1.5.0/){ .md-button }
[:material-list-status: Changelog](https://microsoft.github.io/fabric-cicd/1.5.0/changelog/){ .md-button }

## Changes

<div class="ec-log" markdown>

<div class="ec-log__entry ec-log__entry--head" markdown>
<span class="ec-log__dot"></span><span>2026-12-02</span> [v1.5.0](https://microsoft.github.io/fabric-cicd/latest/changelog/#v150-december-2-2026){ .ec-log__hash } <span class="ec-log__ref">HEAD → main</span>
{ .ec-log__meta }

Org Apps, Warehouse SQL projects and strict binding
{ .ec-log__title }

:material-new-box: **New Items**

- :fabric-org-app-outline: [Org App](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#org-app)
- :fabric-org-app-outline: [Org App Audience](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#org-app-audience)

:octicons-sparkles-fill-16: **New Functionality**

- :fabric-warehouse-outline: **Warehouse:** [SQL project deployment](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#warehouse)
- :fabric-lakehouse-outline: **Lakehouse:** [Definition deployment](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#lakehouse)
- :fabric-semantic-model-outline: **Semantic Model Binding:** [Strict binding](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#binding-failures)
- **Parameterization:** [`$sqlendpointfqdn`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#dynamic-replacement)
- **Constants:** [`EXTRA_HEADERS`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#custom-http-headers)

</div>

<div class="ec-log__entry" markdown>
<span class="ec-log__dot"></span><span>2026-10-07</span> [v1.4.0](https://microsoft.github.io/fabric-cicd/latest/changelog/#v140-october-07-2026){ .ec-log__hash }
{ .ec-log__meta }

Graph Model, Cosmos DB and dynamic variables in bulk publish
{ .ec-log__title }

:material-new-box: **New Items**

- :fabric-graph-model-outline: [Graph Model](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#graph-model)
- :fabric-cosmos-db-outline: [Cosmos DB](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#cosmos-db-database)

:octicons-sparkles-fill-16: **New Functionality**

- **Bulk Publish:** [Dynamic variables](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#dynamic-replacement-variable-support)
- **Python:** `3.14` support

</div>

<div class="ec-log__entry" markdown>
<span class="ec-log__dot"></span><span>2026-08-10</span> [v1.3.0](https://microsoft.github.io/fabric-cicd/latest/changelog/#v130-august-10-2026){ .ec-log__hash }
{ .ec-log__meta }

API duration limit and feature flag helpers
{ .ec-log__title }

:octicons-sparkles-fill-16: **New Functionality**

- **Parameterization:** :fabric-mirrored-database-outline: [Mirrored Database `$sqlendpoint`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#dynamic-replacement)
- **Feature Flags**
    - [`get_supported_feature_flags()`](https://microsoft.github.io/fabric-cicd/1.5.0/reference/code_reference/#fabric_cicd.get_supported_feature_flags)
    - [`remove_feature_flag()`](https://microsoft.github.io/fabric-cicd/1.5.0/reference/code_reference/#fabric_cicd.remove_feature_flag)
- **Environment Variables:** API duration limit

</div>

<div class="ec-log__entry" markdown>
<span class="ec-log__dot"></span><span>2026-06-30</span> [v1.2.0](https://microsoft.github.io/fabric-cicd/latest/changelog/#v120-june-30-2026){ .ec-log__hash }
{ .ec-log__meta }

Bulk publish, Map and Paginated Report
{ .ec-log__title }

:material-new-box: **New Items**

- :fabric-map-outline: [Map](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#map)
- :fabric-paginated-report-outline: [Paginated Report](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#paginated-report)

:octicons-sparkles-fill-16: **New Functionality**

- **Bulk Publish:** [Bulk import API](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#bulk-publish)
- :fabric-semantic-model-outline: **Semantic Model Binding:** [Multiple connections](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#semantic_model_binding)
- **Parameterization**
    - [`ignore_case`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#ignore_case)
    - [Dynamic `find_value`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#dynamic-replacement)

</div>

<div class="ec-log__entry" markdown>
<span class="ec-log__dot"></span><span>2026-05-27</span> [v1.1.0](https://microsoft.github.io/fabric-cicd/latest/changelog/#v110-may-27-2026){ .ec-log__hash }
{ .ec-log__meta }

dbt Job, workspace name variables and private links
{ .ec-log__title }

:material-new-box: **New Items**

- :fabric-dbt-job-outline: [dbt Job](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#data-build-tool-job)

:octicons-sparkles-fill-16: **New Functionality**

- **Parameterization:** [`$workspace.$name`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#dynamic-replacement)
- **Private Link:** [`configure_fabric_fqdn()`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/troubleshooting/#private-link-connection-failures)

</div>

<div class="ec-log__entry" markdown>
<span class="ec-log__dot"></span><span>2026-04-20</span> [v1.0.0](https://microsoft.github.io/fabric-cicd/latest/changelog/#v100-april-20-2026){ .ec-log__hash } <span class="ec-log__ref">breaking</span>
{ .ec-log__meta }

Explicit credentials, change detection and Ontology
{ .ec-log__title }

:material-alert-outline: **Breaking Change**

- **`FabricWorkspace` and `deploy_with_config()`**
    - [`token_credential` required](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/getting_started/#authentication)
    - [Keyword-only arguments](https://microsoft.github.io/fabric-cicd/1.5.0/reference/code_reference/#fabric_cicd.FabricWorkspace)

:material-new-box: **New Items**

- :fabric-ontology-outline: [Ontology](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#ontology)

:octicons-sparkles-fill-16: **New Functionality**

- **Selective Deployment:** [`get_changed_items()`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#git-based-change-detection)
- **`deploy_with_config()`:** [Success and failure reporting](https://microsoft.github.io/fabric-cicd/1.5.0/reference/code_reference/#fabric_cicd.deploy_with_config)
- **`unpublish_all_orphan_items()`:** [API response collection](https://microsoft.github.io/fabric-cicd/1.5.0/reference/code_reference/#fabric_cicd.unpublish_all_orphan_items)

</div>

<div class="ec-log__entry" markdown>
<span class="ec-log__dot"></span><span>2026-03-09</span> [v0.3.0](https://microsoft.github.io/fabric-cicd/latest/changelog/#v030-march-09-2026){ .ec-log__hash }
{ .ec-log__meta }

Folder inclusion and `.ipynb` Notebooks
{ .ec-log__title }

:octicons-sparkles-fill-16: **New Functionality**

- **Selective Deployment:** [Folder inclusion](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#folder-level-filtering)
- :fabric-notebook-outline: **Notebook:** [`.ipynb` format](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#notebook)
- **Logging:** [Logging options](https://microsoft.github.io/fabric-cicd/1.5.0/reference/code_reference/#fabric_cicd.configure_external_file_logging)
- **Environment Variables:** Version check opt-out

</div>

</div>

!!! info "Bug Fixes and Optimizations"

    The list above only has the headline features. I've left bug fixes and optimizations out, and [`v0.3.1`](https://microsoft.github.io/fabric-cicd/latest/changelog/#v031-march-12-2026) only had bug fixes. You can find them all in the [changelog](https://microsoft.github.io/fabric-cicd/1.5.0/changelog/).

### Explicit Authentication

`v1.0.0` removed the automatic login fallback, which could pick "an unexpected identity". You now have to pass a `token_credential`, and `FabricWorkspace` and `#!py deploy_with_config()` only accept keyword arguments. The [authentication examples](https://microsoft.github.io/fabric-cicd/1.5.0/example/authentication/) cover service principals and managed identities.

```python hl_lines="1 9"
from azure.identity import AzureCliCredential
from fabric_cicd import FabricWorkspace

workspace = FabricWorkspace(
    workspace_id="your-workspace-id",
    environment="PPE",
    repository_directory="your-repository-directory",
    item_type_in_scope=["Notebook", "DataPipeline", "Environment"],
    token_credential=AzureCliCredential(),
)
```

### Bulk Publish

[Bulk publish](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#bulk-publish) (`v1.2.0`, experimental) sends every item in one call to the [Bulk Import Item Definitions](https://learn.microsoft.com/en-us/rest/api/fabric/core/items/bulk-import-item-definitions) API, instead of publishing them one at a time by item type. Fabric creates or updates each item and uses a dependency graph to work out the order, so fabric-cicd's item type order doesn't apply. It only covers publishing; unpublish works as before. It matters more now because it's how deployment plans will run; support for them is merged into `main` but isn't in `v1.5.0`.

Since `v1.4.0` it also works with [dynamic variables](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#dynamic-replacement-variable-support). An `$items.*` variable needs the ID of an item that might not exist yet, so fabric-cicd splits the deployment into batches. Referenced items go in an earlier batch, each batch is its own bulk call, and deployed items are refreshed between batches so later batches resolve against real IDs.

```yaml title="config.yml"
features:
    - enable_experimental_features
    - enable_bulk_publish
```

Things to watch for:

- :material-link-variant: **References.** Fabric only re-points references stored as logical IDs; the [dependency binding matrix](https://learn.microsoft.com/en-us/fabric/cicd/cross-workspace-dependency-binding) lists which. The rest still need `parameter.yml`, which runs before the bulk call
- :material-call-split: **Fallback.** If bulk publish can't be used, fabric-cicd logs a `"Falling back to standard deployment..."` warning and publishes the normal way. That includes unsupported item types, and a `$items.*` `replace_value` with no `item_type`, `item_name` or `file_path` filter
- :material-counter: **Limits.** fabric-cicd allows at most [1,000 items](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#bulk-publish) in a bulk call and raises an error above that, and the API caps the request at 128 MB
- :material-flask-outline: **Preview items.** Supported item types that are still in preview, such as Ontology, may fail for some definitions
- :material-robot-outline: **All-or-nothing auth.** If any item can't be deployed by a service principal, such as a [GraphQL API](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#api-for-graphql) reading from a SQL analytics endpoint, the [whole call fails](https://learn.microsoft.com/en-us/rest/api/fabric/core/items/bulk-import-item-definitions)
- :material-identifier: **Logical IDs.** Items exported with the [Get Item Definition](https://learn.microsoft.com/en-us/rest/api/fabric/core/items/get-item-definition) API have an all-zeros `logicalId`, which bulk publish rejects

### Selective Deployment

Selective deployment is an experimental feature that lets you publish part of the repository instead of all of it. There are two additions since `v0.2.0`:

- :material-folder-outline: **[`folder_path_to_include`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#folder-level-filtering)** (**`v0.3.0`**): only publish items in the listed workspace folders (needs `enable_include_folder`)
- :material-source-commit: **[`get_changed_items()`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#git-based-change-detection)** (**`v1.0.0`**): uses `git diff` to list the items changed since a commit (`HEAD~1` by default), ready to pass to `items_to_include` (needs `enable_items_to_include`)

```python
append_feature_flag("enable_experimental_features")
append_feature_flag("enable_items_to_include")

changed = get_changed_items(workspace.repository_directory, git_compare_ref="main")

if changed:
    publish_all_items(workspace, items_to_include=changed)
```

!!! warning "Empty lists"

    Keep the `if changed` check: an empty list means no filter, so a commit with no item changes would redeploy everything. And if `git diff` fails, for example because the pipeline only fetched one commit, you get an empty list and just a warning, so fetch enough history.

### Parameterization

New [dynamic replacement](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#dynamic-replacement) options:

- :material-variable: `$workspace.$name` and `$workspace.$name_encoded` for the target workspace name (**`v1.1.0`**)
- :material-magnify: `$workspace.*` variables in `find_value`, to find the dev workspace ID by name (**`v1.2.0`**)
- :material-format-letter-case: [`ignore_case`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#ignore_case) on `find_replace` (**`v1.2.0`**)
- :fabric-mirrored-database-outline: `$sqlendpoint` and `$sqlendpointid` for Mirrored Databases (**`v1.3.0`**)
- :fabric-sql-database-outline: `$sqlendpointfqdn` for a SQL Database server name without the `,1433` port (**`v1.5.0`**)
- :material-check-decagram-outline: Variables are checked for typos before anything is published (**`v1.4.0`**)

### Pipeline Settings

- :material-delete-forever-outline: [`enable_hard_delete`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#feature-flags) makes unpublish skip the recycle bin (**`v1.0.0`**)
- :material-timer-outline: Long-running operations time out; raise `FABRIC_CICD_RETRY_API_MAX_DURATION_SECONDS` (default 300 seconds) for slow items such as Environments (**`v1.0.0`**, **`v1.3.0`**)
- :material-file-document-outline: `fabric_cicd.error.log` is only written if you set [`FABRIC_CICD_FILE_LOGGING_ENABLED`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#debugging) (**`v1.2.0`**)
- :material-web-off: No PyPI version check on import (**`v1.1.0`**)
- :material-shield-lock-outline: [`#!py configure_fabric_fqdn()`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/troubleshooting/#private-link-connection-failures) for workspaces behind private links (**`v1.1.0`**)
- :material-code-braces: [`EXTRA_HEADERS`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/optional_feature/#custom-http-headers) adds custom HTTP headers to every API call (**`v1.5.0`**)
- :material-flag-outline: [`#!py get_supported_feature_flags()`](https://microsoft.github.io/fabric-cicd/1.5.0/reference/code_reference/#fabric_cicd.get_supported_feature_flags) and [`#!py remove_feature_flag()`](https://microsoft.github.io/fabric-cicd/1.5.0/reference/code_reference/#fabric_cicd.remove_feature_flag) (**`v1.3.0`**)
- :material-language-python: Python 3.13 (**`v0.3.0`**) and 3.14 (**`v1.4.0`**)

### New Item Types

| Item Type | Version |
|-----------|---------|
| :fabric-ontology-outline: [Ontology](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#ontology) | [`v1.0.0`](https://microsoft.github.io/fabric-cicd/latest/changelog/#v100-april-20-2026) |
| :fabric-dbt-job-outline: [dbt Job](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#data-build-tool-job) | [`v1.1.0`](https://microsoft.github.io/fabric-cicd/latest/changelog/#v110-may-27-2026) |
| :fabric-map-outline: [Map](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#map) | [`v1.2.0`](https://microsoft.github.io/fabric-cicd/latest/changelog/#v120-june-30-2026) |
| :fabric-paginated-report-outline: [Paginated Report](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#paginated-report) | [`v1.2.0`](https://microsoft.github.io/fabric-cicd/latest/changelog/#v120-june-30-2026) |
| :fabric-graph-model-outline: [Graph Model](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#graph-model) | [`v1.4.0`](https://microsoft.github.io/fabric-cicd/latest/changelog/#v140-october-07-2026) |
| :fabric-cosmos-db-outline: [Cosmos DB Database](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#cosmos-db-database) | [`v1.4.0`](https://microsoft.github.io/fabric-cicd/latest/changelog/#v140-october-07-2026) |
| :fabric-org-app-outline: [Org App](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#org-app) | [`v1.5.0`](https://microsoft.github.io/fabric-cicd/latest/changelog/#v150-december-2-2026) |
| :fabric-org-app-outline: [Org App Audience](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#org-app-audience) | [`v1.5.0`](https://microsoft.github.io/fabric-cicd/latest/changelog/#v150-december-2-2026) |

`v0.3.0` also added Notebooks in `.ipynb` format. Graph Models and Cosmos DB databases aren't deleted by unpublish unless you set `enable_graphmodel_unpublish` or `enable_cosmosdbdatabase_unpublish`.

### Org Apps

Workspace apps belong to their workspace rather than being an item in it, so they can't be committed or deployed and have to be updated by hand. [Org apps](https://learn.microsoft.com/en-us/power-bi/consumer/org-app-items/org-app-items) are items, so they can be committed and deployed like anything else. You can also have several per workspace, and include more content (such as notebooks, maps and real-time dashboards), and deploy them like anything else.

fabric-cicd first added Org Apps before the Fabric API supported them, so `v0.2.0` removed them. `v1.5.0` finally brings them back.

### Warehouse SQL Projects

Until `v1.5.0`, fabric-cicd only created empty Warehouses, so the tables and views needed a separate dacpac and SqlPackage step. Git integration already saves the Warehouse as a SQL project, and now that the [Warehouse item definition](https://learn.microsoft.com/en-us/rest/api/fabric/articles/item-management/definitions/warehouse-definition) accepts `sqlproj`, fabric-cicd sends it straight to Fabric. Your pipeline doesn't need the .NET SDK or SqlPackage.

```yaml title="config.yml"
features:
    - enable_warehouse_definition_publish
```

!!! example "Testing"

    Before the feature shipped, I tested the API myself with a service principal:

    - :material-database-plus-outline: **New Warehouse:** the tables and views were created, and the [pre- and post-deployment scripts](https://learn.microsoft.com/en-us/fabric/data-warehouse/deployment-scripts) (preview) ran
    - :material-database-edit-outline: **Existing Warehouse:** changes were applied, but any change that would lose data was blocked
    - :material-database-eye-outline: **Objects not in the project:** kept, not dropped, so removing a table or view from the repo doesn't remove it from the target

!!! warning "Still deployed empty"

    A Warehouse is still deployed [empty](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#warehouse), with only a warning, if it has no `.sqlproj` or its `.platform` file has a `creationPayload`. That's where a case-insensitive Warehouse stores its collation, so it's easy to miss. An empty Warehouse in scope also turns bulk publish off for the whole deployment.

### Lakehouse Definitions

Lakehouses were also created empty until `v1.5.0`. `enable_lakehouse_definition_publish` now deploys the Lakehouse [definition](https://learn.microsoft.com/en-us/rest/api/fabric/articles/item-management/definitions/lakehouse-definition), its metadata and settings including data access roles, but not tables or data. It's missing from the changelog but covered in the [item type docs](https://microsoft.github.io/fabric-cicd/1.5.0/reference/item_types/#lakehouse).

```yaml title="config.yml"
features:
    - enable_lakehouse_definition_publish
```

### Semantic Model Binding

[`semantic_model_binding`](https://microsoft.github.io/fabric-cicd/1.5.0/how_to/parameterization/#semantic_model_binding) connects deployed semantic models to existing connections. Since `v1.2.0` it takes a list of connection IDs per environment, for models with more than one source. Failed bindings used to be only warnings; `v1.5.0` adds a flag to fail the pipeline instead.

```yaml title="config.yml"
features:
    - enable_strict_semantic_model_binding
```

!!! warning "Nothing is rolled back"

    A failed binding stops the deployment after the semantic models are published, so later item types and unpublish are skipped. A model with no existing connections is skipped rather than failed, and only the first page of connections is checked.

`v1.5.0` also adds `enable_purge_data`. Without it, a model change that would delete loaded data, such as removing a column, fails to deploy. With it, the change goes through but the data is dropped, so the model is empty until you refresh it. It applies to every semantic model in the deployment.
