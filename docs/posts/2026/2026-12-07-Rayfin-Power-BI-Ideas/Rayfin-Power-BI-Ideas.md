---
title: Power BI Ideas, Built with Fabric Apps
description: Testing whether Fabric Apps can deliver the most-voted outstanding Power BI visual ideas on Fabric Ideas
image: hero.png
date:
  created: 2026-12-07
authors:
  - jDuddy
comments: true
categories:
  - Fabric
tags:
  - Power BI
  - Fabric App
  - Rayfin
links:
  - Power BI Desktop for Apps: https://evaluationcontext.com/posts/Power-BI-Desktop-For-Apps/
  - Data app template: https://learn.microsoft.com/en-us/fabric/apps/data-apps-template
slug: posts/rayfin-power-bi-ideas
---

[Fabric Ideas](https://community.fabric.microsoft.com/category/fbc_ideas/ideas/fbc_ideas) is where the community votes on what Microsoft should build next. I was interested to see whether a Fabric App could deliver the [20 most-voted Power BI ideas](https://community.fabric.microsoft.com/category/fbc_ideas/ideas/fbc_ideas?ideas.widget.ideamessageswidget-tab-main-idea-widgets-2=mostKudoed&ideas.widget.ideamessageswidget-tagsfilter-main-idea-widgets-2=power+bi) about how Power BI visuals look, behave or are used.

## Fabric Ideas

So I asked a friendly LLM to gather a list of appropriate ideas:

!!! prompt "1. Find the ideas"

    Find the 20 most-voted Fabric Ideas about Power BI visuals that still have a product gap. Include charts, cards, tables, matrices, slicers and interactions with visuals. Leave out connectors, refresh, licensing, administration and other platform requests. Rank by votes first, then assess which ideas a Rayfin dashboard could demonstrate.

Giving us the following contenders, some of which Power BI already mostly covers:

??? info "Fabric Ideas"

    *:material-check-bold: build it · :material-circle-half-full: partly · :material-approximately-equal: Power BI mostly covers it · :material-close: not pursued*

    *Votes are a snapshot from 4 December 2026.*

    | Rank | Idea | Votes | Rayfin fit |
    |---:|---|---|---|
    | <span id="idea-1">1</span> | [Hide, show, expand and collapse tabular columns](https://community.fabric.microsoft.com/idea/fbc_ideas/epic-idea-hide-show-expand-and-collapse-tabular-columns/4542315) | <span class="ec-votebar" style="--f: 100%">5,349</span> | :material-circle-half-full: Expanding a category adds its detail columns. Power BI's matrix can already show each level in its own column. |
    | <span id="idea-2">2</span> | [Custom legend order](https://community.fabric.microsoft.com/idea/fbc_ideas/custom-order-for-legend/4452512) | <span class="ec-votebar" style="--f: 96%">5,155</span> | :material-check-bold: |
    | <span id="idea-3">3</span> | [Custom totals for tabular visuals](https://community.fabric.microsoft.com/idea/fbc_ideas/epic-idea-custom-totals-for-tabular-visuals/4493745) | <span class="ec-votebar" style="--f: 90%">4,829</span> | :material-approximately-equal: Power BI already does this with measures or the custom totals setting. |
    | <span id="idea-4">4</span> | [Apply filter selections automatically](https://community.fabric.microsoft.com/idea/fbc_ideas/epic-idea-apply-filter-selections-automatically/4526879) | <span class="ec-votebar" style="--f: 88%">4,703</span> | :material-check-bold: |
    | <span id="idea-5" class="ec-skip">5</span> | [Global filter for pinned dashboard visuals](https://community.fabric.microsoft.com/idea/fbc_ideas/global-filter-in-dashboards/4429313) | <span class="ec-votebar" style="--f: 73%">3,896</span> | :material-close: About Power BI dashboards (pinned tiles), not report visuals. |
    | <span id="idea-6">6</span> | [Explain conditional formatting in legends and tooltips](https://community.fabric.microsoft.com/idea/fbc_ideas/epic-idea-conditioanl-formatting-parameters-displayed-in-legends-and-tooltips/4523395) | <span class="ec-votebar" style="--f: 63%">3,349</span> | :material-check-bold: |
    | <span id="idea-7" class="ec-skip">7</span> | [Multiple Y-axes on a chart](https://community.fabric.microsoft.com/idea/fbc_ideas/multiple-y-axis-on-a-chart/4436564) | <span class="ec-votebar" style="--f: 54%">2,894</span> | :material-close: Three scales on one chart are easy to misread. A second axis on more chart types would be more useful. |
    | <span id="idea-8">8</span> | [Clustered and stacked chart](https://community.fabric.microsoft.com/idea/fbc_ideas/clusteredstacked-chart/4540673) | <span class="ec-votebar" style="--f: 49%">2,614</span> | :material-check-bold: |
    | <span id="idea-9">9</span> | [Dynamic date slicer](https://community.fabric.microsoft.com/idea/fbc_ideas/dynamic-date-slicer-improve-relative-date-slicer/4471668) | <span class="ec-votebar" style="--f: 49%">2,611</span> | :material-check-bold: |
    | <span id="idea-10">10</span> | [Show the group name on bottom subtotals](https://community.fabric.microsoft.com/idea/fbc_ideas/when-showing-subtotals-at-the-bottom-show-the-attributes-there-as-well-and-not-o/4527524) | <span class="ec-votebar" style="--f: 44%">2,329</span> | :material-check-bold: :material-approximately-equal: |
    | <span id="idea-11">11</span> | [Wrap horizontal bar category labels](https://community.fabric.microsoft.com/idea/fbc_ideas/add-word-wrap-to-bar-chart-y-axis-labels/4428174) | <span class="ec-votebar" style="--f: 39%">2,074</span> | :material-check-bold: |
    | <span id="idea-12">12</span> | [Support custom fonts](https://community.fabric.microsoft.com/idea/fbc_ideas/support-for-custom-fonts/4482045) | <span class="ec-votebar" style="--f: 38%">2,010</span> | :material-check-bold: :material-approximately-equal: |
    | <span id="idea-13">13</span> | [Advanced primary axis](https://community.fabric.microsoft.com/idea/fbc_ideas/epic-idea-advanced-primary-axis/4537379) | <span class="ec-votebar" style="--f: 37%">1,989</span> | :material-circle-half-full: Lets the reader change gridlines, date labels and tick spacing. Report authors can already set these. |
    | <span id="idea-14">14</span> | [Hide a visual based on an expression](https://community.fabric.microsoft.com/idea/fbc_ideas/visibilty-hide-an-item/4501757) | <span class="ec-votebar" style="--f: 36%">1,921</span> | :material-check-bold: |
    | <span id="idea-15" class="ec-skip">15</span> | [Export charts directly to Excel](https://community.fabric.microsoft.com/idea/fbc_ideas/export-charts-directly-to-excel/4432994) | <span class="ec-votebar" style="--f: 32%">1,698</span> | :material-close: The idea wants an Excel chart. The app would only export the numbers. |
    | <span id="idea-16">16</span> | [Show the result of a DAX query in a visual](https://community.fabric.microsoft.com/idea/fbc_ideas/dax-query-language-visual/4429972) | <span class="ec-votebar" style="--f: 32%">1,686</span> | :material-circle-half-full: Runs one read-only DAX query and shows up to 100 rows. Power BI already has DAX query view. |
    | <span id="idea-17">17</span> | [Copy the data behind a visual to the clipboard](https://community.fabric.microsoft.com/idea/fbc_ideas/copypaste-the-data-behind-the-visual-in-power-bi-to-other-applications/4493609) | <span class="ec-votebar" style="--f: 31%">1,673</span> | :material-approximately-equal: Power BI can already copy a table or matrix and export the data behind a chart. |
    | <span id="idea-18">18</span> | [Freeze a column in a table](https://community.fabric.microsoft.com/idea/fbc_ideas/freeze-column-in-a-table-chart/4528929) | <span class="ec-votebar" style="--f: 31%">1,667</span> | :material-check-bold: |
    | <span id="idea-19">19</span> | [Select all matching slicer search results](https://community.fabric.microsoft.com/idea/fbc_ideas/slicer-search---add-select-all-results-option/4455221) | <span class="ec-votebar" style="--f: 27%">1,439</span> | :material-check-bold: |
    | <span id="idea-20">20</span> | [Put the total column first in a table or matrix](https://community.fabric.microsoft.com/idea/fbc_ideas/table--matrix-total-column-on-first-position/4425168) | <span class="ec-votebar" style="--f: 23%">1,239</span> | :material-check-bold: :material-approximately-equal: |

## Fabric App

Fabric Apps are built with Rayfin, and this one was created from the [data app template](https://learn.microsoft.com/en-us/fabric/apps/data-apps-template) with the Rayfin CLI, using an existing Semantic Model (`SVG`). The prompt refers to [Power BI Desktop for Apps](https://evaluationcontext.com/posts/Power-BI-Desktop-For-Apps/), which I covered in the previous post.

!!! prompt "2. Turn the shortlist into a report"

    Use the reporting guidance from Power BI Desktop for Apps and the existing SVG semantic model. Build a polished executive dashboard in navy, slate gray and white, with a 12-column card layout and a summary row at the top. Use bold KPIs with trend arrows and period-over-period changes, and keep the charts conservative. Prioritize delivering the Fabric Ideas over adding decorative visuals.

??? info "How did it do?"

    === "Filter Bar"

        !!! tip "Ideas"

            [\#4](#idea-4) Measure-driven default · [\#9](#idea-9) Fiscal dates · [\#12](#idea-12) Font

        ![Callouts point to the fiscal date preset, selected currency, and bundled font toggle](./01-filters.png)

        A query-scoped measure picks the default currency on first load, and Reset restores it. This could be used to set a date filter to the most recent date, which is sort of possible with Power BI, but requires a less appealing modelling solution.

    === "Search Matches"

        !!! tip "Ideas"

            [\#19](#idea-19) Select search matches

        ![Select all search matches, then clear the search to see that other categories are unchecked](./19-search-matches.gif)

        Select all applies only to the search matches, something Power BI's [List slicer](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-list-slicer) can't do.

    === "RAG Legend"

        !!! tip "Ideas"

            [\#6](#idea-6) RAG · [\#11](#idea-11) Wrapped labels

        ![Move the RAG cutoff to change the bar and matching legend swatch for the same product subcategory](./06-rag-legend.gif)

        Moving the cutoff changes a bar and its legend swatch together. A checkbox shows the full subcategory labels, wrapped over several lines.

    === "Axis Controls"

        !!! tip "Ideas"

            [\#13](#idea-13) Axis controls

        ![The trend chart uses explicit tick intervals and a dashed grid](./02-trend-and-formatting.png)

        ![The status area chart uses month-year dates and a separate grid setting](./13-status-axis.png)

        Readers get the axis and grid settings, including exact day steps on the trend.

    === "Legend Order"

        !!! tip "Ideas"

            [\#2](#idea-2) Legend order · [\#8](#idea-8) Clustered and stacked

        ![Drag Pending from first to third to change the legend and stack order](./02-legend-order.gif)

        ![Product category is the grouping; Current and Prior are the pair; order status determines the stack segments](./03-legend-and-stacks.png)

        Viewers drag the status entries, use the keyboard, or sort by current units; in Power BI the order comes from a sort column in the model. Each category has a Current and a Prior bar, stacked by order status.

    === "Visibility"

        !!! tip "Ideas"

            [\#14](#idea-14) Visibility

        ![The status area chart disappears and the product mix chart takes its space](./07-conditional-visibility.png)

        A rule hides the status area chart when the current period has only one status, and gives its space to the product mix chart.

    === "Expand Columns"

        !!! tip "Ideas"

            [\#1](#idea-1) Dimensional expansion

        ![Expand Electronics to reveal Subcategory and Status in separate columns beside the measures](./01-expand-dimensions.gif)

        Subcategory and Status columns are revealed on demand, and a collapsed parent takes one row. Power BI's [Tabular matrix layout](https://learn.microsoft.com/en-us/power-bi/visuals/power-bi-visualization-matrix-visual-format-settings) already puts hierarchy fields in their own columns.

    === "Freeze Column"

        !!! tip "Ideas"

            [\#18](#idea-18) Freeze a column

        ![Category stays still while the detail dimensions and measures scroll horizontally](./18-freeze-column.gif)

        Category stays still while the other columns scroll.

    === "Pivot"

        !!! tip "Ideas"

            [\#10](#idea-10) Named subtotal · [\#20](#idea-20) Total first

        ![The standalone status pivot names the Electronics subtotal and moves Total units from first to last](./10-status-pivot.gif)

        A separate pivot repeats the group name on each subtotal and lets readers move the total before or after the status columns.

    === "Editable DAX"

        !!! tip "Ideas"

            [\#16](#idea-16) DAX workbench

        ![Run the starter query in Monaco and view the recorded SVG response](./16-dax-workbench.gif)

        A Monaco editor runs one read-only `EVALUATE` and shows up to 100 rows. [Power BI's DAX query view](https://learn.microsoft.com/en-us/power-bi/transform-model/dax-query-view) already covers query authoring; the difference is having it in the app for ad hoc business user queries. Although I would assume they would prefer an AI chat interface.

## Cost and Validation

Realistically I'm not too interested in the exact results. The ideas were minor and didn't really tackle the scope of what Fabric Apps can do. I'm sure you've seen all the showcases people are putting out on social media. This all did prove a point though: Fabric Apps can push beyond the boundaries of what Power BI reports can do. But cost and validation work has to go in to deliver consistently and accurately, and not lose trust with stakeholders.

The cost is mostly rework. Where a prompt is unclear the agent builds the wrong thing, and every correction is another prompt and more tokens. You might end up chasing your tail. The same applies to later development cycles: start a new session and the context is lost, so the agent has to work the project out again before it can change anything.

Before using this for real reports I'd want four things around the agent:

- :material-palette-outline: **Style spec.** The prompt carried the design, which isn't DRY and is a pain to repeat for every report. I'm also not particularly happy with the aesthetics of what came out. A team style spec skill gives every app the same palette, fonts, number formats and chart rules, and saves the agent working the design out on every run. A skill isn't written once though; it needs to be evaluated and refined over time.
- :material-file-document-check-outline: **Behaviour specs.** Every behaviour here lives in a prompt, and the prompt history dies with the chat session. Spec-driven development, like [OpenSpec](https://github.com/Fission-AI/OpenSpec), keeps that record in the repo for the next session, the reviewers and the tests to check against.
- :material-test-tube: **Testing.** A number that looks right in one situation could still be filtered or aggregated in a scope it was not designed for. Each visual should reconcile with the same DAX query run directly against the model. The look and interactions on the report need validating too, so the agent can fix its own failures before a person looks at the output.
- :material-sword-cross: **Adversarial AI.** Testing can cover some of this, but tests written by the agent that wrote the code are still the agent marking its own homework. I'd want a second agent, on a different model, whose only job is to find what is wrong with the output. A review council is one version of this: agents with personas mark the work, such as a stakeholder persona and a Fabric admin persona, each with a narrow brief.

## Conclusion

For me the value of Rayfin is stepping beyond the confines of Power BI without opening the can of worms that is custom visuals. Features that have sat on the ideas board for years, some with thousands of votes, were working in a few minutes. Realistically, until you figure out style spec, behaviour specs and testing I would stick with Power BI and the knowledge you already have. But even without that, now is a good time to start testing and learning what is possible.
