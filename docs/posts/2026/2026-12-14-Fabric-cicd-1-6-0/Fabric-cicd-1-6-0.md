---
title: Fabric-CICD v1.6.0
description: Deployment plans and App Backends in fabric-cicd v1.6.0
image: fabric-cicd.png
date:
  created: 2026-12-14
authors:
  - jDuddy
comments: true
series: fabric-cicd
categories:
  - CI/CD
tags:
  - Microsoft Fabric
  - fabric-cicd
  - Deployment Plans
  - Fabric App
links:
  - fabric-cicd Docs: https://microsoft.github.io/fabric-cicd/1.6.0/
  - fabric-cicd Changelog: https://microsoft.github.io/fabric-cicd/1.6.0/changelog/
  - Fabric-CICD v1.5.0: https://evaluationcontext.com/posts/Fabric-cicd-1-5-0/
  - Fabric Deployment Plans - Swipe Left or Swipe Right: https://evaluationcontext.com/posts/fabric-deployment-plans/
  - MS Docs - Fabric Apps lifecycle management guide: https://learn.microsoft.com/en-us/fabric/apps/fabric-apps-lifecycle-management
  - MS Docs - Configure Git integration for your Fabric app: https://learn.microsoft.com/en-us/fabric/apps/source-control
slug: posts/Fabric-cicd-1-6-0
---

[fabric-cicd `v1.6.0`](https://pypi.org/project/fabric-cicd/1.6.0) landed on 14 December, less than two weeks after [`v1.5.0`](https://evaluationcontext.com/posts/Fabric-cicd-1-5-0/).

[:material-book-open: Docs](https://microsoft.github.io/fabric-cicd/1.6.0/){ .md-button }
[:material-list-status: Changelog](https://microsoft.github.io/fabric-cicd/1.6.0/changelog/){ .md-button }

## Changes

<div class="ec-log" markdown>

<div class="ec-log__entry ec-log__entry--head" markdown>
<span class="ec-log__dot"></span><span>2026-12-14</span> [v1.6.0](https://microsoft.github.io/fabric-cicd/1.6.0/changelog/#v160-december-09-2026){ .ec-log__hash } <span class="ec-log__ref">HEAD → main</span>
{ .ec-log__meta }

Deployment plans, App Backends and strict environment mapping
{ .ec-log__title }

:material-alert-outline: **Breaking Change**

- **Python:** `3.9` and `3.10` removed, `3.11` is the new minimum
- **Repository parsing:** fails when two items in scope share an item type and name

:material-new-box: **New Items**

- :fabric-deployment-plan-outline: [Deployment Plan](https://microsoft.github.io/fabric-cicd/1.6.0/reference/item_types/#deployment-plan)
- :fabric-app-backend-outline: [App Backend](https://microsoft.github.io/fabric-cicd/1.6.0/reference/item_types/#app-backend)
- :fabric-mirrored-databricks-catalog-outline: [Mirrored Azure Databricks Catalog](https://microsoft.github.io/fabric-cicd/1.6.0/reference/item_types/#mirrored-azure-databricks-catalog)
- :fabric-graph-query-set-outline: [Graph Query Set](https://microsoft.github.io/fabric-cicd/1.6.0/reference/item_types/#graph-query-set)

:octicons-sparkles-fill-16: **New Functionality**

- :fabric-deployment-plan-outline: **Bulk Publish:** [Deployment plan execution](https://microsoft.github.io/fabric-cicd/1.6.0/how_to/optional_feature/#deployment-plan-option)
- :fabric-lakehouse-outline: **Lakehouse:** [Definition deployment](https://microsoft.github.io/fabric-cicd/1.6.0/reference/item_types/#lakehouse) (shipped in `v1.5.0`)
- **Config:** [`enable_strict_environment_mapping`](https://microsoft.github.io/fabric-cicd/1.6.0/how_to/config_deployment/#strict-environment-mapping)
- **Python:** `3.15` support

:material-bug-outline: **Bug Fixes**

- [Various](https://microsoft.github.io/fabric-cicd/1.6.0/changelog/#v160-december-09-2026)

</div>

</div>

### Deployment Plans

The [Deployment Plan](https://microsoft.github.io/fabric-cicd/1.6.0/reference/item_types/#deployment-plan) item can be published like any other item.

Publishing a plan doesn't run it. To run one you give its exact display name, in `config.yml` or as an argument to `#!py publish_all_items()`, and it is [run](https://microsoft.github.io/fabric-cicd/1.6.0/how_to/optional_feature/#deployment-plan-option) as part of a bulk publish, via the [Bulk Import Item Definitions](https://learn.microsoft.com/en-us/rest/api/fabric/core/items/bulk-import-item-definitions) API. Only one plan runs per deployment, but it can be a different one for each environment.

=== "config.yml"

    ```yaml title="config.yml" hl_lines="2"
    publish:
        deployment_plan: <plan_name> # displayName in the plan's .platform, not the folder name

    features:
        - enable_experimental_features
        - enable_bulk_publish
    ```

=== "Per environment"

    ```yaml title="config.yml" hl_lines="3-4"
    publish:
        deployment_plan:
            <env_1>: <plan_name_1> # displayName in the plan's .platform, not the folder name
            <env..>: <plan_name..> # an environment left out publishes without running a plan

    features:
        - enable_experimental_features
        - enable_bulk_publish
    ```

=== "Python"

    ```python hl_lines="15"
    from fabric_cicd import FabricWorkspace, publish_all_items, append_feature_flag
    from azure.identity import AzureCliCredential

    append_feature_flag("enable_experimental_features")
    append_feature_flag("enable_bulk_publish")

    workspace = FabricWorkspace(
        workspace_id="your-workspace-id",
        repository_directory="/path/to/repo",
        item_type_in_scope=["DeploymentPlan", "Notebook", "DataPipeline", "Lakehouse", "Environment"],
        token_credential=AzureCliCredential(),
    )

    # displayName in the plan's .platform, not the folder name
    publish_all_items(workspace, deployment_plan="deployment_plan_ppe")
    ```

Things to watch for:

- :material-package-variant-closed: **Bulk publish only.** If bulk publish is off, or falls back to standard publish, the deployment stops before publishing
- :material-numeric-1-box-outline: **One batch.** A plan can't span [batches](https://microsoft.github.io/fabric-cicd/1.6.0/how_to/optional_feature/#dynamic-replacement-variable-support). An `$items.*` variable pointing at an item not yet in the target workspace adds a batch. There is no dry-run mode, so you only find out by running it
- :fabric-variable-library-outline: **Variable Libraries.** Published first, with the value set named after the target environment activated, even if they aren't in the plan. The fabric-cicd docs say a [value set named in the plan](#active-value-sets) takes precedence over the environment's
- :material-link-variant-off: **Standard publish.** Without bulk publish, a plan's items can show "Removed from workspace" even though they exist in the target
- :material-timer-sand: **Post-deployment steps.** The plan may not wait for fabric-cicd to publish Environments or bind semantic model connections, so a Notebook that needs an Environment's libraries can fail

This isn't ideal, and I hope it improves. The batching is there because Fabric's [auto-binding](https://learn.microsoft.com/en-us/fabric/cicd/cross-workspace-dependency-binding) is incomplete: a reference that isn't stored as a logical id has to be re-pointed with an `$items.*` ([dynamic replacement](https://microsoft.github.io/fabric-cicd/1.6.0/how_to/parameterization/#dynamic-replacement)) variable. It adds a batch when the item it points at is in the same workspace and new to the target. Cross-workspace references use dynamic replacement too (`$workspace.<name>.$items.*`), but those items have to exist already, so they don't add a batch.

#### Active Value Sets

As a side note, not part of the fabric-cicd release but relevant here, active value sets have moved on since I wrote [Swipe Left or Swipe Right](https://evaluationcontext.com/posts/fabric-deployment-plans/). At that time, the docs said a plan couldn't change a Variable Library's active value set, so a plan in a new workspace used **Default value set**. Apparently that changed silently. The limitation was [rewritten in November](https://github.com/MicrosoftDocs/fabric-docs/commit/060aec210d205d10a891d8e19598021751e3b16a), and the plan canvas now lets you pick a value set for a library in the plan:

!!! quote "Microsoft Docs: What is a deployment plan in Microsoft Fabric?"

    When a deployment plan specifies an active value set for a Variable Library, that value set is applied in the target workspace when you use the plan. You can't override this selection during deployment. To use a different value set, edit the deployment plan.
    -- <cite>[Microsoft Docs: What is a deployment plan in Microsoft Fabric?](https://learn.microsoft.com/en-us/fabric/cicd/deployment-plan/deployment-plan-overview#limitations-for-plan-actions)</cite>

I can't find an announcement on the Fabric blog, and that line is about all the docs say. There is no how-to, the `plan.yml` reference doesn't list the option, and the [Variable Library CI/CD](https://learn.microsoft.com/en-us/fabric/cicd/variable-library/variable-library-cicd#use-variable-library-values-in-a-deployment-plan) page still says a deployment doesn't change the active value set.

That being said, a value set named in the plan is fixed, so that plan only suits one environment. You are better off leaving it out and letting fabric-cicd handle it for you: before it runs the plan, fabric-cicd activates the value set named after the target environment on every library in scope, so one plan works for every environment. The names have to match exactly, otherwise it falls back to the default value set. The exception is if you want a plan per environment anyway, which might be the case if each one needs different pre-deploy and post-deploy actions.

### Lakehouse Definitions

`enable_lakehouse_definition_publish` was already in `v1.5.0`, and I covered it in the [last post](https://evaluationcontext.com/posts/Fabric-cicd-1-5-0/#lakehouse-definitions), where I noted it was missing from the changelog. It has now appeared in the [changelog](https://microsoft.github.io/fabric-cicd/1.6.0/changelog/#v160-december-09-2026), under `v1.6.0`.

### App Backends

A [Fabric app](https://learn.microsoft.com/en-us/fabric/apps/overview) is an `AppBackend` item, and fabric-cicd can now [deploy one](https://microsoft.github.io/fabric-cicd/1.6.0/reference/item_types/#app-backend). I've been deploying Fabric apps with `rayfin up`, so this is the change I'm most interested in.

Git integration commits the built app, not its source: the frontend and functions as ZIP files, plus `rayfin.yml` ([source control for Fabric apps](https://learn.microsoft.com/en-us/fabric/apps/source-control)). fabric-cicd deploys that as it is. It can't do the build, because the Fabric APIs only accept the built ZIP.

I'm not impressed. A built ZIP in the repo isn't source control: there is no diff to review, and the source has to live somewhere else. I wouldn't deploy a Fabric app this way at this time, and it is another strike against git integration.

Microsoft's own [Fabric Apps lifecycle management guide](https://learn.microsoft.com/en-us/fabric/apps/fabric-apps-lifecycle-management) recommends keeping the source in git and having a pipeline run the Rayfin CLI.

!!! quote "Microsoft Docs: Fabric Apps lifecycle management guide"

    The Fabric Apps product team recommends this code-first path for developer teams today because Fabric's native ALM doesn't build your app: it copies an already built definition between workspaces.
    -- <cite>[Microsoft Docs: Fabric Apps lifecycle management guide](https://learn.microsoft.com/en-us/fabric/apps/fabric-apps-lifecycle-management)</cite>

There is a middle route, which I haven't tried. The documented Rayfin CLI only builds as part of `rayfin up`, so you would create your own build command, run it in the pipeline, then zip the output into the item folder for fabric-cicd to deploy. The ZIP never goes into git. But I would want to keep git integration away from it, as a commit from the workspace could add it back. `Rayfin CLI 2.1.0` does have a `rayfin pack` command that "produces a target-free build artifact", which looks to be meant for this, but it is a preview hidden behind `RAYFIN_FEATURE_FLAGS=pack` and isn't in the docs.

From there it is like any other fabric-cicd item. Connectors in `rayfin.yml` keep pointing at the source items, so they need rules in `parameter.yml` ([docs](https://microsoft.github.io/fabric-cicd/1.6.0/how_to/parameterization/#app-backends)):

```yaml title="parameter.yml" hl_lines="3-6 11-14"
key_value_replace:
    # Workspace that contains the connected Semantic Model
    - find_key: $.connectors.salesmodel.config.workspaceId
      replace_value:
          PPE: "$workspace.$id"
          PROD: "$workspace.$id"
      item_type: AppBackend
      item_name: sales-report
      file_path: "/sales-report.AppBackend/rayfin.yml"
    # Connected Semantic Model, deployed in the same run before the App Backend
    - find_key: $.connectors.salesmodel.config.itemId
      replace_value:
          PPE: "$items.SemanticModel.Sales.$id"
          PROD: "$items.SemanticModel.Sales.$id"
      item_type: AppBackend
      item_name: sales-report
      file_path: "/sales-report.AppBackend/rayfin.yml"
```

Things to watch for:

- :material-web: **Frontend config.** With `rayfin up` each environment gets its own build, so this doesn't come up. With fabric-cicd one build is copied to every environment. If the backend URL and key are compiled into the frontend, the copy keeps calling the app in the environment it was built for. The frontend has to read them at startup from `rayfin.config.json`, which Fabric regenerates for each target, using `resolveRayfinConfig`. The current Rayfin template does this, but an app scaffolded from an older one may not
- :material-zip-box-outline: **ZIP bundles.** `parameter.yml` doesn't reach inside them
- :material-key-outline: **Secrets.** Names are deployed, values aren't, so set them by hand in each environment
- :material-database-alert-outline: **Schema changes.** The fabric-cicd docs warn that schema changes are applied to the target's database, and that removing or changing an entity or field can be destructive. The fabric-cicd team might be hedging, and I haven't tested it personally, but it is something to keep in mind. `rayfin up` refuses a destructive change unless you pass `--force`
- :material-file-tree-outline: **Child items.** The app creates its own SQL Database and User Data Functions. Exclude them from unpublish, or they are deleted as orphans
- :material-delete-alert-outline: **Unpublish.** Off unless you set `enable_appbackend_unpublish`. Deleting the app also deletes its database, users, files and secrets
- :material-timer-outline: **Timeout.** A new app can take several minutes to provision. Raise `FABRIC_CICD_RETRY_API_MAX_DURATION_SECONDS` if it times out

### Strict Environment Mapping

Most settings in `config.yml` can be mapped per environment. If an environment is missing from a mapping, fabric-cicd doesn't stop. It logs a warning at most and falls back to the default, and for some settings the default is the widest behaviour:

- :material-file-multiple-outline: **`item_types_in_scope`**: every item type is deployed
- :material-delete-outline: **`unpublish.skip`**: unpublish runs
- :material-delete-sweep-outline: **`unpublish.exclude_regex`**: every orphan item in scope can be deleted

So a typo in an environment name, or a new environment you forgot to add to one mapping, turns a narrow deployment into a wide one, and the pipeline still goes green.

[`enable_strict_environment_mapping`](https://microsoft.github.io/fabric-cicd/1.6.0/how_to/config_deployment/#strict-environment-mapping) makes a missing environment fail validation, before anything is published. Where you do want the default, you say so with `null`:

```yaml title="config.yml" hl_lines="2 7 8"
features:
    - enable_strict_environment_mapping

unpublish:
    exclude_regex:
        dev: "^DEBUG.*"
        test: null
        prod: null
```

## Conclusion

This release feels very meh, and there are a bunch of gotchas. Strict environment mapping is welcome, and the fabric-cicd team are doing their best to work around what the platform gives them. But the same problems keep resurfacing and causing continued pain. Until the fundamental issues are fixed in Fabric itself, they remain a problem.
