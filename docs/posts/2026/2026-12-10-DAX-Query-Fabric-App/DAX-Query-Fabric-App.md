---
title: Explore+, a DAX Query Builder as a Fabric App
description: Explore+ is an open source Fabric App for exploring a semantic model and taking the query to Excel
image: hero.png
date:
  created: 2026-12-10
authors:
  - jDuddy
comments: true
categories:
  - Fabric
tags:
  - Fabric App
  - Rayfin
  - DAX
  - Semantic Model
links:
  - Explore+ Docs: https://evaluationcontext.com/explore-plus/
  - Explore+ Repo: https://github.com/EvaluationContext/explore-plus
  - Power BI Ideas, Built with Fabric Apps: https://evaluationcontext.com/posts/rayfin-power-bi-ideas/
slug: posts/explore-plus
---

In the [last post](https://evaluationcontext.com/posts/rayfin-power-bi-ideas/) I tried building the [top 20 Power BI ideas on Fabric Ideas](https://community.fabric.microsoft.com/category/fbc_ideas/ideas/fbc_ideas?ideas.widget.ideamessageswidget-tab-main-idea-widgets-2=mostKudoed&ideas.widget.ideamessageswidget-tagsfilter-main-idea-widgets-2=power+bi) as a Fabric App. One of them was a Monaco editor that allowed a user to run DAX queries. [Marco Russo](https://www.linkedin.com/in/sqlbi/) left a comment with a direction to progress this idea.

!!! quote "Marco Russo"

    Actually, the writeable DAX gave me another idea: a Fabric App could create the DAX query to get data in a table in Excel. It could be a two-way tool, in the sense that it could keep the query created (with a query builder - similar to what Excel does losing the ability to edit what you just built), modify it, and ship it again.

    Running it inside Fabric is the most logical place to avoid concerns about security of a third-party tool...

    I hope someone will experiment it as an open source project, so I'll just use it / fork it / contribute to it :)
    -- <cite>[Comment on Power BI Ideas, Built with Fabric Apps](https://evaluationcontext.com/posts/rayfin-power-bi-ideas/)</cite>

So I had a stab at it. **Explore+** is an open source Fabric App: a Fabric native way to explore a semantic model and take the query to Excel. It sits somewhere between the [DAX Studio's query builder](https://daxstudio.org/docs/features/query-builder/) and the [Explore](https://learn.microsoft.com/en-us/power-bi/explore-reports/explore-data-service) item, with the query kept in view so you can edit it, save it and open it again.

[:material-book-open: Docs](https://evaluationcontext.com/explore-plus/){ .md-button }
[:material-play: Try It](https://evaluationcontext.com/explore-plus/try-it/){ .md-button }
[:octicons-mark-github-16: Repo](https://github.com/EvaluationContext/explore-plus){ .md-button }

## Models

A Fabric App can't pick a semantic model at run time. Each model is a connector that is registered **when the app is deployed**. The picker at the top of the Queries pane lists them by workspace, shows how many queries you have saved against each, and greys out any you can't query. Queries run as you, so you need Read and Build permission on the semantic models. *Seen some comment online that build not required to query, but might be required to get measure definitions but not tested.*

![Model picker listing the registered models by workspace, with a count of saved queries and one model that needs Build permission](model-picker.png)

[:material-book-open: Register semantic models](https://evaluationcontext.com/explore-plus/get-started/models/)

## Builder

The builder is inspired by the one in DAX Studio: :material-table-column: **columns** and :material-calculator: **measures**, :material-filter-outline: **filters**, :material-function-variant: **query measures** and :material-swap-vertical: **sort**. You tick fields in the Data pane or drag them in, and it writes the DAX as you go. *Edit the DAX by hand and the query becomes DAX only, until it is back in a form the builder can read.*

**:material-function-variant: Define measure**, **:material-function-variant: Define dependent measures** and **:material-function-variant: Define and expand measure** are carried over from DAX Studio, so you can easily adjust a model measure definition in the scope of the query.

=== "Builder and DAX"

    ![The builder beside the DAX it generated, with the result below as a table and a chart](builder-dax.png)

=== "Pick Values"

    ![An In filter on Year with the column's values loaded from the model to tick](pick-values.png)

=== "Define Measure"

    ![The Define measure menu on the ribbon](define-measure.png)

[:material-book-open: Building a query](https://evaluationcontext.com/explore-plus/using/builder/)

## DAX Editor

The editor is Monaco, with :material-auto-fix: **code completion**, :material-unfold-less-horizontal: **folding**, :material-find-replace: **find and replace with regex**, :material-cursor-text: **multiple cursors** and :material-play: **`Ctrl+Enter` to run**. **:material-format-align-left: Format** sends the query to [DAX Formatter](https://www.daxformatter.com) after asking first. It is the one place the query text leaves Fabric.

[:material-book-open: The DAX editor](https://evaluationcontext.com/explore-plus/using/editor/) · [:material-keyboard: Keyboard shortcuts](https://evaluationcontext.com/explore-plus/shortcuts/)

## Model View

The model view can sit beside the builder and the editor. Tables start collapsed to their relationship fields, hidden tables and fields are greyed out, and whatever the current query uses is highlighted. Clicking a field marks it in the Data pane, and a field can be dragged from the diagram into the query.

![The model view with every table collapsed to its relationship fields, and a field clicked in the diagram marked in the Data pane](model-collapsed.png)

[:material-book-open: The screen](https://evaluationcontext.com/explore-plus/using/screen/)

## Results

Results come back as a table, a chart or both. In the table you can sort and filter from the column headers without running the query again, move that sort or filter into the query, and select cells to copy. Every query is sent with a row limit, 1,000 by default.

![The column menu on a result column, with sort and a list of values to filter by](result-filter.png)

The connector returns no timings, so there is nothing like Server Timings. The app shows the round trip in milliseconds and leaves it there.

[:material-book-open: Results and visuals](https://evaluationcontext.com/explore-plus/using/results/)

## Visual

The chart is a :material-chart-bar: **stacked or clustered column**, a :material-align-horizontal-left: **stacked or clustered bar**, or a :material-chart-line: **line**, with the axis, legend and values picked from the query's own fields.

!!! info "Non-additive measures"

    The chart never adds values up, as that is wrong for any measure that isn't additive. If required it runs an extra query instead:

    - :material-table: **Every column of the query.** The chart is drawn from the rows in the table.
    - :material-database-search-outline: **Leaves a column out.** Say the date when the axis is the quarter. The chart sends its own query to the model at that grain, with the same filters and query measures, so a ratio or an average comes back right.

![The results with the table by year and category, and beside it a column chart by category drawn from the visual's own query](result-visual.png)

A change of fields waits for **:material-refresh: Refresh**, because each one is another query against the model, unless you turn **Auto refresh** on. **View query** shows the DAX the chart sent and **Open as a query** puts it in a new tab. The charts are styled on the Fluent 2 theme Power BI gives a new report.

[:material-book-open: The visual](https://evaluationcontext.com/explore-plus/using/results/#the-visual)

## Saved Queries

Saved queries can be renamed and given a description, and saving over one keeps the five versions before it. Each run is listed too, so you can get back to the DAX exactly as it ran.

![A saved query's menu open on version history, showing the current version and the five before it](saved-queries.png)

!!! warning "Saved queries are kept in your browser"

    The app has no database, for two reasons: to keep its capacity (CU) cost low, and so it can run in a Power BI Pro workspace, which has no capacity at all. The catch is that clearing the browser's cache or site data deletes your saved queries, and they don't follow you to another device.

[:material-book-open: Saved queries](https://evaluationcontext.com/explore-plus/using/saved-queries/)

## Excel

This is Marco's two-way idea. The **:material-file-export-outline: Export** menu has **:material-content-copy: Copy to clipboard**, a **:material-file-excel-outline: Static workbook** with a copy of the result, a **:material-link-variant: Linked table** and a **:material-table-pivot: PivotTable** on the model. The last two are workbooks that hold a connection to the model, which works the same way Power BI's own `Analyze in Excel`. The **:material-link-variant: Linked table** workbook carries the query and the builder's state, and **:material-tray-arrow-up: Open from Excel** reads the query back out of it into a new tab.

[:material-book-open: Excel](https://evaluationcontext.com/explore-plus/using/excel/)

## How It Was Built

The last post ended on two guidelines: plan before building, and use a spec-driven framework so behaviours outlive the chat session they were agreed in. So this time nothing was built until it had been planned, drawn and specced.

### Plan

Before any code I had the agent work out from the docs what a Fabric App can and can't do with a semantic model. That is where the model picker became a list of registered models, because Rayfin needs a connector per semantic model. I wanted to include Server Timings, that that was dropped, because the connector has no way to collect them. Anything the docs didn't settle went on a list of things to test once deployed, such as whether the app could call DAX Formatter and whether Excel would accept the connection files.

### Wireframe

Then a wireframe, so the plan came from both directions: what the semantic model can give, and what the app's frontend needs, informing for requirements for what needs to happen inbetween. In an app this small that layer is thin, but on a full data engineering project planning from both ends is essential. An agent can draw a dummy page as SVG or HTML in minutes, which is far cheaper than reworking a built app later.

![Wireframe of Explore+ with numbered notes on what is documented, what needs a test and what is not available](wireframe.png)

### Spec

The behaviours went into an [OpenSpec](https://github.com/Fission-AI/OpenSpec) change in the repo: nine capability specs, a design and a task list. The tasks did everything they could locally against made-up data first, then deployed. The specs are in the `openspec` folder of the repo and every change since has gone through them. So when I, or anyone else, start a new session, the agent picks up from the specs rather than from scratch.

### Result

The first deployment was close to a one shot. The app opened in Fabric, read the model, and every shape of DAX the builder generates ran against a real model without error. 

What was broken:

- :daxformatter-logo: **DAX Formatter.** The address redirects, and a browser drops the body of a redirected POST, so Format needed a different address.
- :material-microsoft-excel: **Excel exports.** Excel refused the connection files, so those exports became workbooks in the format `Analyze in Excel` uses.

After that there was some refinement work, from playing with it:

- :material-checkbox-marked-outline: **Filter values.** The builder runs a query to get a column's values, so you can pick them rather than type them.
- :material-drag: **Drag and drop.** Fields can be dragged into the builder.
- :material-arrow-collapse-vertical: **Collapsible tables.** Tables in the model view collapse to their relationship fields.
- :material-table-column-width: **Column widths.** Result columns are sized to their content.
- :material-chart-bar: **Result visual.** The first version drew from the rows the query returned, so a chart by quarter over a query by date summed the values, which is wrong for any measure that isn't additive. It had to be updated to send its own query at the chart's grain.
- :material-test-tube: **Fewer tests.** The agents over-tested, so pruning took **776** unit tests to **626** and **184** browser tests to **112** without losing anything I'd miss.

There were a few explorations that didn't make it:

- :material-database-outline: **Saved queries in a database.** PostgreSQL was doesn't seem to be my region for a Pro workspace, and Fabric SQL costs excessive capacity (CU) for this application, which I wanted to keep low, so they stay in the browser. It could be worth exploring if you want long term storage or a way to share queries.
- :material-timer-outline: **Server Timings** I couldn't find a easy way to run it from a Fabric App.

## Next Steps

This is first iteration with room for improvement, and there are also a few things I haven't confirmed in a deployed app yet, such as what a viewer with only Build permission sees. Those are on the [limits](https://evaluationcontext.com/explore-plus/reference/limits/#platform-checks) page.

The app is open source so use it, fork it or contribute. If something doesn't work on your tenant open a issue.

[:material-download: Install in Fabric](https://evaluationcontext.com/explore-plus/get-started/){ .md-button }
[:octicons-mark-github-16: Report an issue](https://github.com/EvaluationContext/explore-plus/issues/new){ .md-button }
