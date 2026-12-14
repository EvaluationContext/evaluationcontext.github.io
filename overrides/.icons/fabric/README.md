Fabric item icons from `@fabric-msft/svg-icons` 6.1.0 (MIT, Microsoft Corporation; the licence is beside them), the 24px `item` variants renamed to the item's name, with `viewBox` in place of a fixed size so they scale to the text.

Two forms of each, used in the docs as an icon shortcode:

- `:fabric-<name>:` is the coloured item icon as the portal draws it, for where the item is the subject.
- `:fabric-<name>-outline:` is a monochrome version in the text colour, like a Material icon, for running text.

Two more from the same package that are not items: `:fabric-workspace:` (`group_workspace_24_non-item.svg`) and `:fabric-fabric:` (`fabric_24_color.svg` as `fabric.svg`, the Fabric mark; its outline is the package's own `fabric_24_regular.svg`, so `derive.py` skips it).

Renamed from the package: `org-app.svg` is `apps_24_item.svg` and `graph-model.svg` is `graph_model_instance_24_item.svg`. `ontology.svg` is not in 6.1.0 and comes from 13.0.0 (`svg/ontology_24_item.svg`; from 8.x the package keeps its icons under `svg/` rather than `dist/svg/`).

Also from 13.0.0, renamed: `app-backend.svg` is `svg/fabric_apps_24_item.svg` and `mirrored-databricks-catalog.svg` is `svg/mirrored_catalog_24_item.svg`.

`deployment-plan.svg` and `graph-query-set.svg` are not in the package either. They come from the same sprite as the three below (views `c_deployment_plan_24` and `c_graph_queryset_24`, ids prefixed `idpl-` and `igqs-`), and `derive.py` makes their outlines.

`cosmos-db.svg`, `dbt-job.svg` and `map.svg` are not in the package. They come from the Power BI service's sprite (`https://content.powerapps.com/resource/powerbiwfe/images/artifact-colored-icons.9275ac5e8b28c3409a3c.svg`, views `c_azure_cosmos_database_native_24`, `c_dbtitem_24` and `c_map_24`), with the nested `<svg>` for each view cut out and its ids prefixed (`icdb-`, `idbt-`, `imap-`). `cosmos-db-outline.svg` is hand-made: its light sparkles and orbit ring sit on the background, so `derive.py` would knock them out; they are drawn in currentColor, with the ring knocked out only where it crosses the planet.

To add one: copy `<package>/dist/svg/<name>_24_item.svg` here under the item's name, replace its `width` and `height` attributes with `viewBox="0 0 24 24"`, then run `python overrides/.icons/fabric/derive.py` to make the outline. Zensical caches inlined icons in `.cache/` at the repo root; delete it after changing anything here.
