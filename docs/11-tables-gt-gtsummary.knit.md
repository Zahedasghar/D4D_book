# Beautiful Tables with gt and gtsummary {#sec-tables}

## Introduction

Tables are the backbone of research communication. In this chapter, you'll learn to create **publication-ready tables** that would fit perfectly in academic papers, policy reports, or presentations about Pakistan.

::: {.callout-note}
## What You'll Learn

- Create summary statistics tables with `gtsummary`
- Design beautiful tables with `gt`
- Apply professional themes (NYTimes, 538, Guardian)
- Create custom Pakistani-themed tables
- Export tables for Word, PDF, HTML
- Build cross-tabulation tables with statistical tests
:::

## Why Tables Matter

::: {.callout-important}
## Tables vs Figures

**Use tables when:**
- Exact numbers are important
- Comparing many variables
- Reporting statistical test results
- Creating reference material

**Use figures when:**
- Showing trends or patterns
- Making comparisons visual
- Emphasizing relationships
- Engaging general audience
:::

## Setup


::: {.cell}

```{.r .cell-code}
# Core packages
library(tidyverse)
library(gt)          # Grammar of tables
library(gtExtras)    # Extended gt functionality
library(gtsummary)   # Summary tables

# Helper packages
library(gapminder)   # Example data
library(janitor)     # Clean names
```
:::


## Part 1: gtsummary for Summary Statistics

### Basic Summary Table


::: {.cell}

```{.r .cell-code}
# Built-in CO2 dataset
data(CO2)

# Basic summary table
CO2 %>% 
  select(!c(Plant, conc)) %>% 
  tbl_summary()
```

::: {.cell-output-display}

```{=html}
<div id="qimuehxmpb" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#qimuehxmpb table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#qimuehxmpb thead, #qimuehxmpb tbody, #qimuehxmpb tfoot, #qimuehxmpb tr, #qimuehxmpb td, #qimuehxmpb th {
  border-style: none;
}

#qimuehxmpb p {
  margin: 0;
  padding: 0;
}

#qimuehxmpb .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#qimuehxmpb .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#qimuehxmpb .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#qimuehxmpb .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#qimuehxmpb .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#qimuehxmpb .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#qimuehxmpb .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#qimuehxmpb .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#qimuehxmpb .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#qimuehxmpb .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#qimuehxmpb .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#qimuehxmpb .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#qimuehxmpb .gt_spanner_row {
  border-bottom-style: hidden;
}

#qimuehxmpb .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#qimuehxmpb .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#qimuehxmpb .gt_from_md > :first-child {
  margin-top: 0;
}

#qimuehxmpb .gt_from_md > :last-child {
  margin-bottom: 0;
}

#qimuehxmpb .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#qimuehxmpb .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#qimuehxmpb .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#qimuehxmpb .gt_row_group_first td {
  border-top-width: 2px;
}

#qimuehxmpb .gt_row_group_first th {
  border-top-width: 2px;
}

#qimuehxmpb .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#qimuehxmpb .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#qimuehxmpb .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#qimuehxmpb .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#qimuehxmpb .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#qimuehxmpb .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#qimuehxmpb .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#qimuehxmpb .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#qimuehxmpb .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#qimuehxmpb .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#qimuehxmpb .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#qimuehxmpb .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#qimuehxmpb .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#qimuehxmpb .gt_left {
  text-align: left;
}

#qimuehxmpb .gt_center {
  text-align: center;
}

#qimuehxmpb .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#qimuehxmpb .gt_font_normal {
  font-weight: normal;
}

#qimuehxmpb .gt_font_bold {
  font-weight: bold;
}

#qimuehxmpb .gt_font_italic {
  font-style: italic;
}

#qimuehxmpb .gt_super {
  font-size: 65%;
}

#qimuehxmpb .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#qimuehxmpb .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#qimuehxmpb .gt_indent_1 {
  text-indent: 5px;
}

#qimuehxmpb .gt_indent_2 {
  text-indent: 10px;
}

#qimuehxmpb .gt_indent_3 {
  text-indent: 15px;
}

#qimuehxmpb .gt_indent_4 {
  text-indent: 20px;
}

#qimuehxmpb .gt_indent_5 {
  text-indent: 25px;
}

#qimuehxmpb .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#qimuehxmpb div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="label"><span data-qmd-base64="KipDaGFyYWN0ZXJpc3RpYyoq"><span class='gt_from_md'><strong>Characteristic</strong></span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_0"><span data-qmd-base64="KipOID0gODQqKg=="><span class='gt_from_md'><strong>N = 84</strong></span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left">Type</td>
<td headers="stat_0" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Quebec</td>
<td headers="stat_0" class="gt_row gt_center">42 (50%)</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Mississippi</td>
<td headers="stat_0" class="gt_row gt_center">42 (50%)</td></tr>
    <tr><td headers="label" class="gt_row gt_left">Treatment</td>
<td headers="stat_0" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    nonchilled</td>
<td headers="stat_0" class="gt_row gt_center">42 (50%)</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    chilled</td>
<td headers="stat_0" class="gt_row gt_center">42 (50%)</td></tr>
    <tr><td headers="label" class="gt_row gt_left">uptake</td>
<td headers="stat_0" class="gt_row gt_center">28 (18, 37)</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="2"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="biAoJSk7IE1lZGlhbiAoUTEsIFEzKQ=="><span class='gt_from_md'>n (%); Median (Q1, Q3)</span></span></td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


**What we see:**
- Categorical variables: frequencies and percentages
- Continuous variables: median and IQR
- Missing data noted automatically

### Summary by Groups


::: {.cell}

```{.r .cell-code}
# Split by a categorical variable
CO2 %>% 
  select(!c(Plant, conc)) %>% 
  tbl_summary(by = Type)
```

::: {.cell-output-display}

```{=html}
<div id="xnfxfpgftv" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#xnfxfpgftv table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#xnfxfpgftv thead, #xnfxfpgftv tbody, #xnfxfpgftv tfoot, #xnfxfpgftv tr, #xnfxfpgftv td, #xnfxfpgftv th {
  border-style: none;
}

#xnfxfpgftv p {
  margin: 0;
  padding: 0;
}

#xnfxfpgftv .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#xnfxfpgftv .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#xnfxfpgftv .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#xnfxfpgftv .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#xnfxfpgftv .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#xnfxfpgftv .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xnfxfpgftv .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#xnfxfpgftv .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#xnfxfpgftv .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#xnfxfpgftv .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#xnfxfpgftv .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#xnfxfpgftv .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#xnfxfpgftv .gt_spanner_row {
  border-bottom-style: hidden;
}

#xnfxfpgftv .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#xnfxfpgftv .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#xnfxfpgftv .gt_from_md > :first-child {
  margin-top: 0;
}

#xnfxfpgftv .gt_from_md > :last-child {
  margin-bottom: 0;
}

#xnfxfpgftv .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#xnfxfpgftv .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#xnfxfpgftv .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#xnfxfpgftv .gt_row_group_first td {
  border-top-width: 2px;
}

#xnfxfpgftv .gt_row_group_first th {
  border-top-width: 2px;
}

#xnfxfpgftv .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#xnfxfpgftv .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#xnfxfpgftv .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#xnfxfpgftv .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xnfxfpgftv .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#xnfxfpgftv .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#xnfxfpgftv .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#xnfxfpgftv .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#xnfxfpgftv .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xnfxfpgftv .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#xnfxfpgftv .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#xnfxfpgftv .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#xnfxfpgftv .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#xnfxfpgftv .gt_left {
  text-align: left;
}

#xnfxfpgftv .gt_center {
  text-align: center;
}

#xnfxfpgftv .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#xnfxfpgftv .gt_font_normal {
  font-weight: normal;
}

#xnfxfpgftv .gt_font_bold {
  font-weight: bold;
}

#xnfxfpgftv .gt_font_italic {
  font-style: italic;
}

#xnfxfpgftv .gt_super {
  font-size: 65%;
}

#xnfxfpgftv .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#xnfxfpgftv .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#xnfxfpgftv .gt_indent_1 {
  text-indent: 5px;
}

#xnfxfpgftv .gt_indent_2 {
  text-indent: 10px;
}

#xnfxfpgftv .gt_indent_3 {
  text-indent: 15px;
}

#xnfxfpgftv .gt_indent_4 {
  text-indent: 20px;
}

#xnfxfpgftv .gt_indent_5 {
  text-indent: 25px;
}

#xnfxfpgftv .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#xnfxfpgftv div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="label"><span data-qmd-base64="KipDaGFyYWN0ZXJpc3RpYyoq"><span class='gt_from_md'><strong>Characteristic</strong></span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_1"><span data-qmd-base64="KipRdWViZWMqKiAgCk4gPSA0Mg=="><span class='gt_from_md'><strong>Quebec</strong><br />
N = 42</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_2"><span data-qmd-base64="KipNaXNzaXNzaXBwaSoqICAKTiA9IDQy"><span class='gt_from_md'><strong>Mississippi</strong><br />
N = 42</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left">Treatment</td>
<td headers="stat_1" class="gt_row gt_center"><br /></td>
<td headers="stat_2" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    nonchilled</td>
<td headers="stat_1" class="gt_row gt_center">21 (50%)</td>
<td headers="stat_2" class="gt_row gt_center">21 (50%)</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    chilled</td>
<td headers="stat_1" class="gt_row gt_center">21 (50%)</td>
<td headers="stat_2" class="gt_row gt_center">21 (50%)</td></tr>
    <tr><td headers="label" class="gt_row gt_left">uptake</td>
<td headers="stat_1" class="gt_row gt_center">37 (30, 40)</td>
<td headers="stat_2" class="gt_row gt_center">19 (14, 28)</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="3"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="biAoJSk7IE1lZGlhbiAoUTEsIFEzKQ=="><span class='gt_from_md'>n (%); Median (Q1, Q3)</span></span></td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


Now we can **compare** Quebec vs Mississippi CO2 uptake!

### Adding Statistical Tests


::: {.cell}

```{.r .cell-code}
# Add p-values for group comparisons
CO2 %>% 
  select(!c(Plant, conc)) %>% 
  tbl_summary(by = Type) %>% 
  add_p()
```

::: {.cell-output-display}

```{=html}
<div id="seogkgjksh" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#seogkgjksh table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#seogkgjksh thead, #seogkgjksh tbody, #seogkgjksh tfoot, #seogkgjksh tr, #seogkgjksh td, #seogkgjksh th {
  border-style: none;
}

#seogkgjksh p {
  margin: 0;
  padding: 0;
}

#seogkgjksh .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#seogkgjksh .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#seogkgjksh .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#seogkgjksh .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#seogkgjksh .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#seogkgjksh .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#seogkgjksh .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#seogkgjksh .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#seogkgjksh .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#seogkgjksh .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#seogkgjksh .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#seogkgjksh .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#seogkgjksh .gt_spanner_row {
  border-bottom-style: hidden;
}

#seogkgjksh .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#seogkgjksh .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#seogkgjksh .gt_from_md > :first-child {
  margin-top: 0;
}

#seogkgjksh .gt_from_md > :last-child {
  margin-bottom: 0;
}

#seogkgjksh .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#seogkgjksh .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#seogkgjksh .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#seogkgjksh .gt_row_group_first td {
  border-top-width: 2px;
}

#seogkgjksh .gt_row_group_first th {
  border-top-width: 2px;
}

#seogkgjksh .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#seogkgjksh .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#seogkgjksh .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#seogkgjksh .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#seogkgjksh .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#seogkgjksh .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#seogkgjksh .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#seogkgjksh .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#seogkgjksh .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#seogkgjksh .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#seogkgjksh .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#seogkgjksh .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#seogkgjksh .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#seogkgjksh .gt_left {
  text-align: left;
}

#seogkgjksh .gt_center {
  text-align: center;
}

#seogkgjksh .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#seogkgjksh .gt_font_normal {
  font-weight: normal;
}

#seogkgjksh .gt_font_bold {
  font-weight: bold;
}

#seogkgjksh .gt_font_italic {
  font-style: italic;
}

#seogkgjksh .gt_super {
  font-size: 65%;
}

#seogkgjksh .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#seogkgjksh .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#seogkgjksh .gt_indent_1 {
  text-indent: 5px;
}

#seogkgjksh .gt_indent_2 {
  text-indent: 10px;
}

#seogkgjksh .gt_indent_3 {
  text-indent: 15px;
}

#seogkgjksh .gt_indent_4 {
  text-indent: 20px;
}

#seogkgjksh .gt_indent_5 {
  text-indent: 25px;
}

#seogkgjksh .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#seogkgjksh div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="label"><span data-qmd-base64="KipDaGFyYWN0ZXJpc3RpYyoq"><span class='gt_from_md'><strong>Characteristic</strong></span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_1"><span data-qmd-base64="KipRdWViZWMqKiAgCk4gPSA0Mg=="><span class='gt_from_md'><strong>Quebec</strong><br />
N = 42</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_2"><span data-qmd-base64="KipNaXNzaXNzaXBwaSoqICAKTiA9IDQy"><span class='gt_from_md'><strong>Mississippi</strong><br />
N = 42</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="p.value"><span data-qmd-base64="KipwLXZhbHVlKio="><span class='gt_from_md'><strong>p-value</strong></span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>2</sup></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left">Treatment</td>
<td headers="stat_1" class="gt_row gt_center"><br /></td>
<td headers="stat_2" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center">>0.9</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    nonchilled</td>
<td headers="stat_1" class="gt_row gt_center">21 (50%)</td>
<td headers="stat_2" class="gt_row gt_center">21 (50%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    chilled</td>
<td headers="stat_1" class="gt_row gt_center">21 (50%)</td>
<td headers="stat_2" class="gt_row gt_center">21 (50%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">uptake</td>
<td headers="stat_1" class="gt_row gt_center">37 (30, 40)</td>
<td headers="stat_2" class="gt_row gt_center">19 (14, 28)</td>
<td headers="p.value" class="gt_row gt_center"><0.001</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="4"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="biAoJSk7IE1lZGlhbiAoUTEsIFEzKQ=="><span class='gt_from_md'>n (%); Median (Q1, Q3)</span></span></td>
    </tr>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="4"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>2</sup></span> <span data-qmd-base64="UGVhcnNvbidzIENoaS1zcXVhcmVkIHRlc3Q7IFdpbGNveG9uIHJhbmsgc3VtIGV4YWN0IHRlc3Q="><span class='gt_from_md'>Pearson’s Chi-squared test; Wilcoxon rank sum exact test</span></span></td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


::: {.callout-tip}
## Automatic Test Selection

`add_p()` automatically chooses:
- Chi-square test for categorical variables
- Wilcoxon test for continuous variables (non-parametric)
- Or specify: `add_p(test = list(all_continuous() ~ "t.test"))`
:::

### Custom Statistics and Labels


::: {.cell}

```{.r .cell-code}
# Customize what to show
CO2 %>% 
  select(!c(Plant, conc)) %>%
  tbl_summary(
    by = Type,
    statistic = list(
      all_continuous() ~ "{mean} ({sd})",
      all_categorical() ~ "{n} / {N} ({p}%)"
    ),
    digits = all_continuous() ~ 2
  ) %>% 
  add_p() %>% 
  add_overall() %>%
  modify_spanning_header(c("stat_1", "stat_2") ~ "**Location**")
```

::: {.cell-output-display}

```{=html}
<div id="ggxhxuylzv" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#ggxhxuylzv table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#ggxhxuylzv thead, #ggxhxuylzv tbody, #ggxhxuylzv tfoot, #ggxhxuylzv tr, #ggxhxuylzv td, #ggxhxuylzv th {
  border-style: none;
}

#ggxhxuylzv p {
  margin: 0;
  padding: 0;
}

#ggxhxuylzv .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#ggxhxuylzv .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#ggxhxuylzv .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#ggxhxuylzv .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#ggxhxuylzv .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#ggxhxuylzv .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ggxhxuylzv .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#ggxhxuylzv .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#ggxhxuylzv .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#ggxhxuylzv .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#ggxhxuylzv .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#ggxhxuylzv .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#ggxhxuylzv .gt_spanner_row {
  border-bottom-style: hidden;
}

#ggxhxuylzv .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#ggxhxuylzv .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#ggxhxuylzv .gt_from_md > :first-child {
  margin-top: 0;
}

#ggxhxuylzv .gt_from_md > :last-child {
  margin-bottom: 0;
}

#ggxhxuylzv .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#ggxhxuylzv .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#ggxhxuylzv .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#ggxhxuylzv .gt_row_group_first td {
  border-top-width: 2px;
}

#ggxhxuylzv .gt_row_group_first th {
  border-top-width: 2px;
}

#ggxhxuylzv .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#ggxhxuylzv .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#ggxhxuylzv .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#ggxhxuylzv .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ggxhxuylzv .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#ggxhxuylzv .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#ggxhxuylzv .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#ggxhxuylzv .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#ggxhxuylzv .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ggxhxuylzv .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#ggxhxuylzv .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#ggxhxuylzv .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#ggxhxuylzv .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#ggxhxuylzv .gt_left {
  text-align: left;
}

#ggxhxuylzv .gt_center {
  text-align: center;
}

#ggxhxuylzv .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#ggxhxuylzv .gt_font_normal {
  font-weight: normal;
}

#ggxhxuylzv .gt_font_bold {
  font-weight: bold;
}

#ggxhxuylzv .gt_font_italic {
  font-style: italic;
}

#ggxhxuylzv .gt_super {
  font-size: 65%;
}

#ggxhxuylzv .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#ggxhxuylzv .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#ggxhxuylzv .gt_indent_1 {
  text-indent: 5px;
}

#ggxhxuylzv .gt_indent_2 {
  text-indent: 10px;
}

#ggxhxuylzv .gt_indent_3 {
  text-indent: 15px;
}

#ggxhxuylzv .gt_indent_4 {
  text-indent: 20px;
}

#ggxhxuylzv .gt_indent_5 {
  text-indent: 25px;
}

#ggxhxuylzv .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#ggxhxuylzv div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings gt_spanner_row">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="2" colspan="1" scope="col" id="label"><span data-qmd-base64="KipDaGFyYWN0ZXJpc3RpYyoq"><span class='gt_from_md'><strong>Characteristic</strong></span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" scope="col" id="stat_0"><span data-qmd-base64="KipPdmVyYWxsKiogIApOID0gODQ="><span class='gt_from_md'><strong>Overall</strong><br />
N = 84</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
      <th class="gt_center gt_columns_top_border gt_column_spanner_outer" rowspan="1" colspan="2" scope="colgroup" id="level 1; stat_1">
        <div class="gt_column_spanner"><span data-qmd-base64="KipMb2NhdGlvbioq"><span class='gt_from_md'><strong>Location</strong></span></span></div>
      </th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" scope="col" id="p.value"><span data-qmd-base64="KipwLXZhbHVlKio="><span class='gt_from_md'><strong>p-value</strong></span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>2</sup></span></th>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_1"><span data-qmd-base64="KipRdWViZWMqKiAgCk4gPSA0Mg=="><span class='gt_from_md'><strong>Quebec</strong><br />
N = 42</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_2"><span data-qmd-base64="KipNaXNzaXNzaXBwaSoqICAKTiA9IDQy"><span class='gt_from_md'><strong>Mississippi</strong><br />
N = 42</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left">Treatment</td>
<td headers="stat_0" class="gt_row gt_center"><br /></td>
<td headers="stat_1" class="gt_row gt_center"><br /></td>
<td headers="stat_2" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center">>0.9</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    nonchilled</td>
<td headers="stat_0" class="gt_row gt_center">42 / 84 (50%)</td>
<td headers="stat_1" class="gt_row gt_center">21 / 42 (50%)</td>
<td headers="stat_2" class="gt_row gt_center">21 / 42 (50%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    chilled</td>
<td headers="stat_0" class="gt_row gt_center">42 / 84 (50%)</td>
<td headers="stat_1" class="gt_row gt_center">21 / 42 (50%)</td>
<td headers="stat_2" class="gt_row gt_center">21 / 42 (50%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">uptake</td>
<td headers="stat_0" class="gt_row gt_center">27.21 (10.81)</td>
<td headers="stat_1" class="gt_row gt_center">33.54 (9.67)</td>
<td headers="stat_2" class="gt_row gt_center">20.88 (7.82)</td>
<td headers="p.value" class="gt_row gt_center"><0.001</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="5"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="biAvIE4gKCUpOyBNZWFuIChTRCk="><span class='gt_from_md'>n / N (%); Mean (SD)</span></span></td>
    </tr>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="5"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>2</sup></span> <span data-qmd-base64="UGVhcnNvbidzIENoaS1zcXVhcmVkIHRlc3Q7IFdpbGNveG9uIHJhbmsgc3VtIGV4YWN0IHRlc3Q="><span class='gt_from_md'>Pearson’s Chi-squared test; Wilcoxon rank sum exact test</span></span></td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


**Improvements:**
- Mean and SD instead of median
- Total column added
- Custom header span
- Controlled decimal places

## Part 2: Cross-Tabulation Tables

### Basic Cross-Tab


::: {.cell}

```{.r .cell-code}
# Frequency table
CO2 %>%
  tbl_cross(
    row = Type,
    col = Treatment,
    percent = "cell"
  )
```

::: {.cell-output-display}

```{=html}
<div id="eerhcwgaxj" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#eerhcwgaxj table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#eerhcwgaxj thead, #eerhcwgaxj tbody, #eerhcwgaxj tfoot, #eerhcwgaxj tr, #eerhcwgaxj td, #eerhcwgaxj th {
  border-style: none;
}

#eerhcwgaxj p {
  margin: 0;
  padding: 0;
}

#eerhcwgaxj .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#eerhcwgaxj .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#eerhcwgaxj .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#eerhcwgaxj .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#eerhcwgaxj .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#eerhcwgaxj .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#eerhcwgaxj .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#eerhcwgaxj .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#eerhcwgaxj .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#eerhcwgaxj .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#eerhcwgaxj .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#eerhcwgaxj .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#eerhcwgaxj .gt_spanner_row {
  border-bottom-style: hidden;
}

#eerhcwgaxj .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#eerhcwgaxj .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#eerhcwgaxj .gt_from_md > :first-child {
  margin-top: 0;
}

#eerhcwgaxj .gt_from_md > :last-child {
  margin-bottom: 0;
}

#eerhcwgaxj .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#eerhcwgaxj .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#eerhcwgaxj .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#eerhcwgaxj .gt_row_group_first td {
  border-top-width: 2px;
}

#eerhcwgaxj .gt_row_group_first th {
  border-top-width: 2px;
}

#eerhcwgaxj .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#eerhcwgaxj .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#eerhcwgaxj .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#eerhcwgaxj .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#eerhcwgaxj .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#eerhcwgaxj .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#eerhcwgaxj .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#eerhcwgaxj .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#eerhcwgaxj .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#eerhcwgaxj .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#eerhcwgaxj .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#eerhcwgaxj .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#eerhcwgaxj .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#eerhcwgaxj .gt_left {
  text-align: left;
}

#eerhcwgaxj .gt_center {
  text-align: center;
}

#eerhcwgaxj .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#eerhcwgaxj .gt_font_normal {
  font-weight: normal;
}

#eerhcwgaxj .gt_font_bold {
  font-weight: bold;
}

#eerhcwgaxj .gt_font_italic {
  font-style: italic;
}

#eerhcwgaxj .gt_super {
  font-size: 65%;
}

#eerhcwgaxj .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#eerhcwgaxj .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#eerhcwgaxj .gt_indent_1 {
  text-indent: 5px;
}

#eerhcwgaxj .gt_indent_2 {
  text-indent: 10px;
}

#eerhcwgaxj .gt_indent_3 {
  text-indent: 15px;
}

#eerhcwgaxj .gt_indent_4 {
  text-indent: 20px;
}

#eerhcwgaxj .gt_indent_5 {
  text-indent: 25px;
}

#eerhcwgaxj .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#eerhcwgaxj div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings gt_spanner_row">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="2" colspan="1" scope="col" id="label"></th>
      <th class="gt_center gt_columns_top_border gt_column_spanner_outer" rowspan="1" colspan="2" scope="colgroup" id="level 1; stat_1">
        <div class="gt_column_spanner"><span data-qmd-base64="VHJlYXRtZW50"><span class='gt_from_md'>Treatment</span></span></div>
      </th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" scope="col" id="stat_0"><span data-qmd-base64="VG90YWw="><span class='gt_from_md'>Total</span></span></th>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_1"><span data-qmd-base64="bm9uY2hpbGxlZA=="><span class='gt_from_md'>nonchilled</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_2"><span data-qmd-base64="Y2hpbGxlZA=="><span class='gt_from_md'>chilled</span></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left">Type</td>
<td headers="stat_1" class="gt_row gt_center"><br /></td>
<td headers="stat_2" class="gt_row gt_center"><br /></td>
<td headers="stat_0" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Quebec</td>
<td headers="stat_1" class="gt_row gt_center">21 (25%)</td>
<td headers="stat_2" class="gt_row gt_center">21 (25%)</td>
<td headers="stat_0" class="gt_row gt_center">42 (50%)</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Mississippi</td>
<td headers="stat_1" class="gt_row gt_center">21 (25%)</td>
<td headers="stat_2" class="gt_row gt_center">21 (25%)</td>
<td headers="stat_0" class="gt_row gt_center">42 (50%)</td></tr>
    <tr><td headers="label" class="gt_row gt_left">Total</td>
<td headers="stat_1" class="gt_row gt_center">42 (50%)</td>
<td headers="stat_2" class="gt_row gt_center">42 (50%)</td>
<td headers="stat_0" class="gt_row gt_center">84 (100%)</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


### With Statistical Test


::: {.cell}

```{.r .cell-code}
CO2 %>%
  tbl_cross(
    row = Type,
    col = Treatment,
    percent = "cell"
  ) %>%
  add_p()
```

::: {.cell-output-display}

```{=html}
<div id="rjhhnbfsqa" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#rjhhnbfsqa table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#rjhhnbfsqa thead, #rjhhnbfsqa tbody, #rjhhnbfsqa tfoot, #rjhhnbfsqa tr, #rjhhnbfsqa td, #rjhhnbfsqa th {
  border-style: none;
}

#rjhhnbfsqa p {
  margin: 0;
  padding: 0;
}

#rjhhnbfsqa .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#rjhhnbfsqa .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#rjhhnbfsqa .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#rjhhnbfsqa .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#rjhhnbfsqa .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#rjhhnbfsqa .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#rjhhnbfsqa .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#rjhhnbfsqa .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#rjhhnbfsqa .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#rjhhnbfsqa .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#rjhhnbfsqa .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#rjhhnbfsqa .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#rjhhnbfsqa .gt_spanner_row {
  border-bottom-style: hidden;
}

#rjhhnbfsqa .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#rjhhnbfsqa .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#rjhhnbfsqa .gt_from_md > :first-child {
  margin-top: 0;
}

#rjhhnbfsqa .gt_from_md > :last-child {
  margin-bottom: 0;
}

#rjhhnbfsqa .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#rjhhnbfsqa .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#rjhhnbfsqa .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#rjhhnbfsqa .gt_row_group_first td {
  border-top-width: 2px;
}

#rjhhnbfsqa .gt_row_group_first th {
  border-top-width: 2px;
}

#rjhhnbfsqa .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#rjhhnbfsqa .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#rjhhnbfsqa .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#rjhhnbfsqa .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#rjhhnbfsqa .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#rjhhnbfsqa .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#rjhhnbfsqa .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#rjhhnbfsqa .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#rjhhnbfsqa .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#rjhhnbfsqa .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#rjhhnbfsqa .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#rjhhnbfsqa .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#rjhhnbfsqa .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#rjhhnbfsqa .gt_left {
  text-align: left;
}

#rjhhnbfsqa .gt_center {
  text-align: center;
}

#rjhhnbfsqa .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#rjhhnbfsqa .gt_font_normal {
  font-weight: normal;
}

#rjhhnbfsqa .gt_font_bold {
  font-weight: bold;
}

#rjhhnbfsqa .gt_font_italic {
  font-style: italic;
}

#rjhhnbfsqa .gt_super {
  font-size: 65%;
}

#rjhhnbfsqa .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#rjhhnbfsqa .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#rjhhnbfsqa .gt_indent_1 {
  text-indent: 5px;
}

#rjhhnbfsqa .gt_indent_2 {
  text-indent: 10px;
}

#rjhhnbfsqa .gt_indent_3 {
  text-indent: 15px;
}

#rjhhnbfsqa .gt_indent_4 {
  text-indent: 20px;
}

#rjhhnbfsqa .gt_indent_5 {
  text-indent: 25px;
}

#rjhhnbfsqa .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#rjhhnbfsqa div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings gt_spanner_row">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="2" colspan="1" scope="col" id="label"></th>
      <th class="gt_center gt_columns_top_border gt_column_spanner_outer" rowspan="1" colspan="2" scope="colgroup" id="level 1; stat_1">
        <div class="gt_column_spanner"><span data-qmd-base64="VHJlYXRtZW50"><span class='gt_from_md'>Treatment</span></span></div>
      </th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" scope="col" id="stat_0"><span data-qmd-base64="VG90YWw="><span class='gt_from_md'>Total</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" scope="col" id="p.value"><span data-qmd-base64="cC12YWx1ZQ=="><span class='gt_from_md'>p-value</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_1"><span data-qmd-base64="bm9uY2hpbGxlZA=="><span class='gt_from_md'>nonchilled</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_2"><span data-qmd-base64="Y2hpbGxlZA=="><span class='gt_from_md'>chilled</span></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left">Type</td>
<td headers="stat_1" class="gt_row gt_center"><br /></td>
<td headers="stat_2" class="gt_row gt_center"><br /></td>
<td headers="stat_0" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center">>0.9</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Quebec</td>
<td headers="stat_1" class="gt_row gt_center">21 (25%)</td>
<td headers="stat_2" class="gt_row gt_center">21 (25%)</td>
<td headers="stat_0" class="gt_row gt_center">42 (50%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    Mississippi</td>
<td headers="stat_1" class="gt_row gt_center">21 (25%)</td>
<td headers="stat_2" class="gt_row gt_center">21 (25%)</td>
<td headers="stat_0" class="gt_row gt_center">42 (50%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">Total</td>
<td headers="stat_1" class="gt_row gt_center">42 (50%)</td>
<td headers="stat_2" class="gt_row gt_center">42 (50%)</td>
<td headers="stat_0" class="gt_row gt_center">84 (100%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="5"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="UGVhcnNvbidzIENoaS1zcXVhcmVkIHRlc3Q="><span class='gt_from_md'>Pearson’s Chi-squared test</span></span></td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


### Pakistani Example: Birth Weight and Smoking


::: {.cell}

```{.r .cell-code}
# North Carolina birth data (we'll adapt to Pakistani context)
nc <- read_csv("https://docs.google.com/spreadsheets/d/e/2PACX-1vTm2WZwNBoQdZhMgot7urbtu8eG7tzAq-60ZJsQ_nupykCAcW0OXebVpHksPWyR4x8xJTVQ8KAulAFS/pub?gid=202410847&single=true&output=csv")

# Cross-tabulation: smoking and low birth weight
nc %>%
  tbl_cross(
    row = habit,
    col = lowbirthweight,
    percent = "cell"
  ) %>% 
  add_p()
```

::: {.cell-output-display}

```{=html}
<div id="itmlhwmdfl" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#itmlhwmdfl table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#itmlhwmdfl thead, #itmlhwmdfl tbody, #itmlhwmdfl tfoot, #itmlhwmdfl tr, #itmlhwmdfl td, #itmlhwmdfl th {
  border-style: none;
}

#itmlhwmdfl p {
  margin: 0;
  padding: 0;
}

#itmlhwmdfl .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#itmlhwmdfl .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#itmlhwmdfl .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#itmlhwmdfl .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#itmlhwmdfl .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#itmlhwmdfl .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#itmlhwmdfl .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#itmlhwmdfl .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#itmlhwmdfl .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#itmlhwmdfl .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#itmlhwmdfl .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#itmlhwmdfl .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#itmlhwmdfl .gt_spanner_row {
  border-bottom-style: hidden;
}

#itmlhwmdfl .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#itmlhwmdfl .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#itmlhwmdfl .gt_from_md > :first-child {
  margin-top: 0;
}

#itmlhwmdfl .gt_from_md > :last-child {
  margin-bottom: 0;
}

#itmlhwmdfl .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#itmlhwmdfl .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#itmlhwmdfl .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#itmlhwmdfl .gt_row_group_first td {
  border-top-width: 2px;
}

#itmlhwmdfl .gt_row_group_first th {
  border-top-width: 2px;
}

#itmlhwmdfl .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#itmlhwmdfl .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#itmlhwmdfl .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#itmlhwmdfl .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#itmlhwmdfl .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#itmlhwmdfl .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#itmlhwmdfl .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#itmlhwmdfl .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#itmlhwmdfl .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#itmlhwmdfl .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#itmlhwmdfl .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#itmlhwmdfl .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#itmlhwmdfl .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#itmlhwmdfl .gt_left {
  text-align: left;
}

#itmlhwmdfl .gt_center {
  text-align: center;
}

#itmlhwmdfl .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#itmlhwmdfl .gt_font_normal {
  font-weight: normal;
}

#itmlhwmdfl .gt_font_bold {
  font-weight: bold;
}

#itmlhwmdfl .gt_font_italic {
  font-style: italic;
}

#itmlhwmdfl .gt_super {
  font-size: 65%;
}

#itmlhwmdfl .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#itmlhwmdfl .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#itmlhwmdfl .gt_indent_1 {
  text-indent: 5px;
}

#itmlhwmdfl .gt_indent_2 {
  text-indent: 10px;
}

#itmlhwmdfl .gt_indent_3 {
  text-indent: 15px;
}

#itmlhwmdfl .gt_indent_4 {
  text-indent: 20px;
}

#itmlhwmdfl .gt_indent_5 {
  text-indent: 25px;
}

#itmlhwmdfl .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#itmlhwmdfl div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings gt_spanner_row">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="2" colspan="1" scope="col" id="label"></th>
      <th class="gt_center gt_columns_top_border gt_column_spanner_outer" rowspan="1" colspan="2" scope="colgroup" id="level 1; stat_1">
        <div class="gt_column_spanner"><span data-qmd-base64="bG93YmlydGh3ZWlnaHQ="><span class='gt_from_md'>lowbirthweight</span></span></div>
      </th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" scope="col" id="stat_0"><span data-qmd-base64="VG90YWw="><span class='gt_from_md'>Total</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" scope="col" id="p.value"><span data-qmd-base64="cC12YWx1ZQ=="><span class='gt_from_md'>p-value</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_1"><span data-qmd-base64="bG93"><span class='gt_from_md'>low</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_2"><span data-qmd-base64="bm90IGxvdw=="><span class='gt_from_md'>not low</span></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left">habit</td>
<td headers="stat_1" class="gt_row gt_center"><br /></td>
<td headers="stat_2" class="gt_row gt_center"><br /></td>
<td headers="stat_0" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center">0.092</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    nonsmoker</td>
<td headers="stat_1" class="gt_row gt_center">62 (7.8%)</td>
<td headers="stat_2" class="gt_row gt_center">654 (82%)</td>
<td headers="stat_0" class="gt_row gt_center">716 (90%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    smoker</td>
<td headers="stat_1" class="gt_row gt_center">12 (1.5%)</td>
<td headers="stat_2" class="gt_row gt_center">72 (9.0%)</td>
<td headers="stat_0" class="gt_row gt_center">84 (11%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">Total</td>
<td headers="stat_1" class="gt_row gt_center">74 (9.3%)</td>
<td headers="stat_2" class="gt_row gt_center">726 (91%)</td>
<td headers="stat_0" class="gt_row gt_center">800 (100%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="5"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="UGVhcnNvbidzIENoaS1zcXVhcmVkIHRlc3Q="><span class='gt_from_md'>Pearson’s Chi-squared test</span></span></td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


::: {.callout-warning}
## Interpreting p-values

p < 0.05 suggests a **statistically significant** association between smoking and low birth weight. This doesn't prove causation, but strongly suggests a relationship.
:::

## Part 3: gt Package for Custom Tables

### From Summary Tables to gt


::: {.cell}

```{.r .cell-code}
# Convert gtsummary to gt for further customization
nc %>%
  tbl_cross(
    row = habit,
    col = lowbirthweight,
    percent = "cell"
  ) %>% 
  add_p() %>% 
  as_gt()
```

::: {.cell-output-display}

```{=html}
<div id="xwfitzilbr" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#xwfitzilbr table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#xwfitzilbr thead, #xwfitzilbr tbody, #xwfitzilbr tfoot, #xwfitzilbr tr, #xwfitzilbr td, #xwfitzilbr th {
  border-style: none;
}

#xwfitzilbr p {
  margin: 0;
  padding: 0;
}

#xwfitzilbr .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#xwfitzilbr .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#xwfitzilbr .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#xwfitzilbr .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#xwfitzilbr .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#xwfitzilbr .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xwfitzilbr .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#xwfitzilbr .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#xwfitzilbr .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#xwfitzilbr .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#xwfitzilbr .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#xwfitzilbr .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#xwfitzilbr .gt_spanner_row {
  border-bottom-style: hidden;
}

#xwfitzilbr .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#xwfitzilbr .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#xwfitzilbr .gt_from_md > :first-child {
  margin-top: 0;
}

#xwfitzilbr .gt_from_md > :last-child {
  margin-bottom: 0;
}

#xwfitzilbr .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#xwfitzilbr .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#xwfitzilbr .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#xwfitzilbr .gt_row_group_first td {
  border-top-width: 2px;
}

#xwfitzilbr .gt_row_group_first th {
  border-top-width: 2px;
}

#xwfitzilbr .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#xwfitzilbr .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#xwfitzilbr .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#xwfitzilbr .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xwfitzilbr .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#xwfitzilbr .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#xwfitzilbr .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#xwfitzilbr .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#xwfitzilbr .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xwfitzilbr .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#xwfitzilbr .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#xwfitzilbr .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#xwfitzilbr .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#xwfitzilbr .gt_left {
  text-align: left;
}

#xwfitzilbr .gt_center {
  text-align: center;
}

#xwfitzilbr .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#xwfitzilbr .gt_font_normal {
  font-weight: normal;
}

#xwfitzilbr .gt_font_bold {
  font-weight: bold;
}

#xwfitzilbr .gt_font_italic {
  font-style: italic;
}

#xwfitzilbr .gt_super {
  font-size: 65%;
}

#xwfitzilbr .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#xwfitzilbr .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#xwfitzilbr .gt_indent_1 {
  text-indent: 5px;
}

#xwfitzilbr .gt_indent_2 {
  text-indent: 10px;
}

#xwfitzilbr .gt_indent_3 {
  text-indent: 15px;
}

#xwfitzilbr .gt_indent_4 {
  text-indent: 20px;
}

#xwfitzilbr .gt_indent_5 {
  text-indent: 25px;
}

#xwfitzilbr .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#xwfitzilbr div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings gt_spanner_row">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="2" colspan="1" scope="col" id="label"></th>
      <th class="gt_center gt_columns_top_border gt_column_spanner_outer" rowspan="1" colspan="2" scope="colgroup" id="level 1; stat_1">
        <div class="gt_column_spanner"><span data-qmd-base64="bG93YmlydGh3ZWlnaHQ="><span class='gt_from_md'>lowbirthweight</span></span></div>
      </th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" scope="col" id="stat_0"><span data-qmd-base64="VG90YWw="><span class='gt_from_md'>Total</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" scope="col" id="p.value"><span data-qmd-base64="cC12YWx1ZQ=="><span class='gt_from_md'>p-value</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_1"><span data-qmd-base64="bG93"><span class='gt_from_md'>low</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="stat_2"><span data-qmd-base64="bm90IGxvdw=="><span class='gt_from_md'>not low</span></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left">habit</td>
<td headers="stat_1" class="gt_row gt_center"><br /></td>
<td headers="stat_2" class="gt_row gt_center"><br /></td>
<td headers="stat_0" class="gt_row gt_center"><br /></td>
<td headers="p.value" class="gt_row gt_center">0.092</td></tr>
    <tr><td headers="label" class="gt_row gt_left">    nonsmoker</td>
<td headers="stat_1" class="gt_row gt_center">62 (7.8%)</td>
<td headers="stat_2" class="gt_row gt_center">654 (82%)</td>
<td headers="stat_0" class="gt_row gt_center">716 (90%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">    smoker</td>
<td headers="stat_1" class="gt_row gt_center">12 (1.5%)</td>
<td headers="stat_2" class="gt_row gt_center">72 (9.0%)</td>
<td headers="stat_0" class="gt_row gt_center">84 (11%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left">Total</td>
<td headers="stat_1" class="gt_row gt_center">74 (9.3%)</td>
<td headers="stat_2" class="gt_row gt_center">726 (91%)</td>
<td headers="stat_0" class="gt_row gt_center">800 (100%)</td>
<td headers="p.value" class="gt_row gt_center"><br /></td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="5"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="UGVhcnNvbidzIENoaS1zcXVhcmVkIHRlc3Q="><span class='gt_from_md'>Pearson’s Chi-squared test</span></span></td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


Now we can use **all gt functions** for styling!

### Adding Title and Theme


::: {.cell}

```{.r .cell-code}
nc %>%
  tbl_cross(
    row = habit,
    col = lowbirthweight,
    percent = "cell"
  ) %>% 
  add_p() %>% 
  as_gt() %>%
  gt_theme_nytimes() %>%
  tab_header(
    title = "Relationship between Birth Weight and Smoking Habits"
  )
```

::: {.cell-output-display}

```{=html}
<div id="pvfudxoqkx" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Libre+Franklin:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#pvfudxoqkx table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#pvfudxoqkx thead, #pvfudxoqkx tbody, #pvfudxoqkx tfoot, #pvfudxoqkx tr, #pvfudxoqkx td, #pvfudxoqkx th {
  border-style: none;
}

#pvfudxoqkx p {
  margin: 0;
  padding: 0;
}

#pvfudxoqkx .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#pvfudxoqkx .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#pvfudxoqkx .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#pvfudxoqkx .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#pvfudxoqkx .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#pvfudxoqkx .gt_bottom_border {
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#pvfudxoqkx .gt_col_headings {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#pvfudxoqkx .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#pvfudxoqkx .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#pvfudxoqkx .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#pvfudxoqkx .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#pvfudxoqkx .gt_column_spanner {
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#pvfudxoqkx .gt_spanner_row {
  border-bottom-style: hidden;
}

#pvfudxoqkx .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#pvfudxoqkx .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#pvfudxoqkx .gt_from_md > :first-child {
  margin-top: 0;
}

#pvfudxoqkx .gt_from_md > :last-child {
  margin-bottom: 0;
}

#pvfudxoqkx .gt_row {
  padding-top: 7px;
  padding-bottom: 7px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#pvfudxoqkx .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#pvfudxoqkx .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#pvfudxoqkx .gt_row_group_first td {
  border-top-width: 2px;
}

#pvfudxoqkx .gt_row_group_first th {
  border-top-width: 2px;
}

#pvfudxoqkx .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#pvfudxoqkx .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#pvfudxoqkx .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#pvfudxoqkx .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#pvfudxoqkx .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#pvfudxoqkx .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#pvfudxoqkx .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#pvfudxoqkx .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#pvfudxoqkx .gt_table_body {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #FFFFFF;
}

#pvfudxoqkx .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#pvfudxoqkx .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#pvfudxoqkx .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#pvfudxoqkx .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#pvfudxoqkx .gt_left {
  text-align: left;
}

#pvfudxoqkx .gt_center {
  text-align: center;
}

#pvfudxoqkx .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#pvfudxoqkx .gt_font_normal {
  font-weight: normal;
}

#pvfudxoqkx .gt_font_bold {
  font-weight: bold;
}

#pvfudxoqkx .gt_font_italic {
  font-style: italic;
}

#pvfudxoqkx .gt_super {
  font-size: 65%;
}

#pvfudxoqkx .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#pvfudxoqkx .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#pvfudxoqkx .gt_indent_1 {
  text-indent: 5px;
}

#pvfudxoqkx .gt_indent_2 {
  text-indent: 10px;
}

#pvfudxoqkx .gt_indent_3 {
  text-indent: 15px;
}

#pvfudxoqkx .gt_indent_4 {
  text-indent: 20px;
}

#pvfudxoqkx .gt_indent_5 {
  text-indent: 25px;
}

#pvfudxoqkx .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#pvfudxoqkx div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="5" class="gt_heading gt_title gt_font_normal gt_bottom_border" style="font-family: 'Libre Franklin'; font-weight: 800;">Relationship between Birth Weight and Smoking Habits</td>
    </tr>
    
    <tr class="gt_col_headings gt_spanner_row">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="2" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="label"></th>
      <th class="gt_center gt_columns_top_border gt_column_spanner_outer" rowspan="1" colspan="2" scope="colgroup" id="level 1; stat_1">
        <div class="gt_column_spanner"><span data-qmd-base64="bG93YmlydGh3ZWlnaHQ="><span class='gt_from_md'>lowbirthweight</span></span></div>
      </th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="stat_0"><span data-qmd-base64="VG90YWw="><span class='gt_from_md'>Total</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="p.value"><span data-qmd-base64="cC12YWx1ZQ=="><span class='gt_from_md'>p-value</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="stat_1"><span data-qmd-base64="bG93"><span class='gt_from_md'>low</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="stat_2"><span data-qmd-base64="bm90IGxvdw=="><span class='gt_from_md'>not low</span></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">habit</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td>
<td headers="stat_0" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">0.092</td></tr>
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">    nonsmoker</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">62 (7.8%)</td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">654 (82%)</td>
<td headers="stat_0" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">716 (90%)</td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">    smoker</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">12 (1.5%)</td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">72 (9.0%)</td>
<td headers="stat_0" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">84 (11%)</td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Total</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">74 (9.3%)</td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">726 (91%)</td>
<td headers="stat_0" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">800 (100%)</td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="5"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="UGVhcnNvbidzIENoaS1zcXVhcmVkIHRlc3Q="><span class='gt_from_md'>Pearson’s Chi-squared test</span></span></td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


### With Source Note


::: {.cell}

```{.r .cell-code}
nc %>%
  tbl_cross(
    row = habit,
    col = lowbirthweight,
    percent = "cell"
  ) %>% 
  add_p() %>% 
  as_gt() %>%
  gt_theme_nytimes() %>%
  tab_header(
    title = "Relationship between Birth Weight and Smoking Habits"
  ) %>%
  tab_source_note(
    source_note = "Source: NC data on birth weights"
  )
```

::: {.cell-output-display}

```{=html}
<div id="dpzykvqwvb" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Libre+Franklin:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#dpzykvqwvb table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#dpzykvqwvb thead, #dpzykvqwvb tbody, #dpzykvqwvb tfoot, #dpzykvqwvb tr, #dpzykvqwvb td, #dpzykvqwvb th {
  border-style: none;
}

#dpzykvqwvb p {
  margin: 0;
  padding: 0;
}

#dpzykvqwvb .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#dpzykvqwvb .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#dpzykvqwvb .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#dpzykvqwvb .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#dpzykvqwvb .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#dpzykvqwvb .gt_bottom_border {
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#dpzykvqwvb .gt_col_headings {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#dpzykvqwvb .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#dpzykvqwvb .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#dpzykvqwvb .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#dpzykvqwvb .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#dpzykvqwvb .gt_column_spanner {
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#dpzykvqwvb .gt_spanner_row {
  border-bottom-style: hidden;
}

#dpzykvqwvb .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#dpzykvqwvb .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#dpzykvqwvb .gt_from_md > :first-child {
  margin-top: 0;
}

#dpzykvqwvb .gt_from_md > :last-child {
  margin-bottom: 0;
}

#dpzykvqwvb .gt_row {
  padding-top: 7px;
  padding-bottom: 7px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#dpzykvqwvb .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#dpzykvqwvb .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#dpzykvqwvb .gt_row_group_first td {
  border-top-width: 2px;
}

#dpzykvqwvb .gt_row_group_first th {
  border-top-width: 2px;
}

#dpzykvqwvb .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#dpzykvqwvb .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#dpzykvqwvb .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#dpzykvqwvb .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#dpzykvqwvb .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#dpzykvqwvb .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#dpzykvqwvb .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#dpzykvqwvb .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#dpzykvqwvb .gt_table_body {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #FFFFFF;
}

#dpzykvqwvb .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#dpzykvqwvb .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#dpzykvqwvb .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#dpzykvqwvb .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#dpzykvqwvb .gt_left {
  text-align: left;
}

#dpzykvqwvb .gt_center {
  text-align: center;
}

#dpzykvqwvb .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#dpzykvqwvb .gt_font_normal {
  font-weight: normal;
}

#dpzykvqwvb .gt_font_bold {
  font-weight: bold;
}

#dpzykvqwvb .gt_font_italic {
  font-style: italic;
}

#dpzykvqwvb .gt_super {
  font-size: 65%;
}

#dpzykvqwvb .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#dpzykvqwvb .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#dpzykvqwvb .gt_indent_1 {
  text-indent: 5px;
}

#dpzykvqwvb .gt_indent_2 {
  text-indent: 10px;
}

#dpzykvqwvb .gt_indent_3 {
  text-indent: 15px;
}

#dpzykvqwvb .gt_indent_4 {
  text-indent: 20px;
}

#dpzykvqwvb .gt_indent_5 {
  text-indent: 25px;
}

#dpzykvqwvb .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#dpzykvqwvb div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="5" class="gt_heading gt_title gt_font_normal gt_bottom_border" style="font-family: 'Libre Franklin'; font-weight: 800;">Relationship between Birth Weight and Smoking Habits</td>
    </tr>
    
    <tr class="gt_col_headings gt_spanner_row">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="2" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="label"></th>
      <th class="gt_center gt_columns_top_border gt_column_spanner_outer" rowspan="1" colspan="2" scope="colgroup" id="level 1; stat_1">
        <div class="gt_column_spanner"><span data-qmd-base64="bG93YmlydGh3ZWlnaHQ="><span class='gt_from_md'>lowbirthweight</span></span></div>
      </th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="stat_0"><span data-qmd-base64="VG90YWw="><span class='gt_from_md'>Total</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="2" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="p.value"><span data-qmd-base64="cC12YWx1ZQ=="><span class='gt_from_md'>p-value</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="stat_1"><span data-qmd-base64="bG93"><span class='gt_from_md'>low</span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="stat_2"><span data-qmd-base64="bm90IGxvdw=="><span class='gt_from_md'>not low</span></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">habit</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td>
<td headers="stat_0" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">0.092</td></tr>
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">    nonsmoker</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">62 (7.8%)</td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">654 (82%)</td>
<td headers="stat_0" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">716 (90%)</td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">    smoker</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">12 (1.5%)</td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">72 (9.0%)</td>
<td headers="stat_0" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">84 (11%)</td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td></tr>
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Total</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">74 (9.3%)</td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">726 (91%)</td>
<td headers="stat_0" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">800 (100%)</td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><br /></td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="5"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="UGVhcnNvbidzIENoaS1zcXVhcmVkIHRlc3Q="><span class='gt_from_md'>Pearson’s Chi-squared test</span></span></td>
    </tr>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="5">Source: NC data on birth weights</td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


## Part 4: Creating Tables from Scratch with gt

### Simple Data Table


::: {.cell}

```{.r .cell-code}
# Pakistan economic hemorrhaging (from your data)
sector <- c(
  "Power (2-decades)", 
  "Gas (2-decades)", 
  "Commodity operations (2-decades)",
  "PIA per year",
  "PSMill per year", 
  "Textile cartel (subsidies couple of yrs)", 
  "Fertilizer cartel (per year)"
)

losses_billions <- c(2500, 1500, 800, 67, 134, 1000, 150)

economy_table <- tibble(
  sector = sector,
  Rs_in_bill = losses_billions
)

# Basic table
economy_table %>%
  gt()
```

::: {.cell-output-display}

```{=html}
<div id="ondnxohqkd" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#ondnxohqkd table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#ondnxohqkd thead, #ondnxohqkd tbody, #ondnxohqkd tfoot, #ondnxohqkd tr, #ondnxohqkd td, #ondnxohqkd th {
  border-style: none;
}

#ondnxohqkd p {
  margin: 0;
  padding: 0;
}

#ondnxohqkd .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#ondnxohqkd .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#ondnxohqkd .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#ondnxohqkd .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#ondnxohqkd .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#ondnxohqkd .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ondnxohqkd .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#ondnxohqkd .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#ondnxohqkd .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#ondnxohqkd .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#ondnxohqkd .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#ondnxohqkd .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#ondnxohqkd .gt_spanner_row {
  border-bottom-style: hidden;
}

#ondnxohqkd .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#ondnxohqkd .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#ondnxohqkd .gt_from_md > :first-child {
  margin-top: 0;
}

#ondnxohqkd .gt_from_md > :last-child {
  margin-bottom: 0;
}

#ondnxohqkd .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#ondnxohqkd .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#ondnxohqkd .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#ondnxohqkd .gt_row_group_first td {
  border-top-width: 2px;
}

#ondnxohqkd .gt_row_group_first th {
  border-top-width: 2px;
}

#ondnxohqkd .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#ondnxohqkd .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#ondnxohqkd .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#ondnxohqkd .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ondnxohqkd .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#ondnxohqkd .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#ondnxohqkd .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#ondnxohqkd .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#ondnxohqkd .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#ondnxohqkd .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#ondnxohqkd .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#ondnxohqkd .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#ondnxohqkd .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#ondnxohqkd .gt_left {
  text-align: left;
}

#ondnxohqkd .gt_center {
  text-align: center;
}

#ondnxohqkd .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#ondnxohqkd .gt_font_normal {
  font-weight: normal;
}

#ondnxohqkd .gt_font_bold {
  font-weight: bold;
}

#ondnxohqkd .gt_font_italic {
  font-style: italic;
}

#ondnxohqkd .gt_super {
  font-size: 65%;
}

#ondnxohqkd .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#ondnxohqkd .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#ondnxohqkd .gt_indent_1 {
  text-indent: 5px;
}

#ondnxohqkd .gt_indent_2 {
  text-indent: 10px;
}

#ondnxohqkd .gt_indent_3 {
  text-indent: 15px;
}

#ondnxohqkd .gt_indent_4 {
  text-indent: 20px;
}

#ondnxohqkd .gt_indent_5 {
  text-indent: 25px;
}

#ondnxohqkd .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#ondnxohqkd div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="sector">sector</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Rs_in_bill">Rs_in_bill</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="sector" class="gt_row gt_left">Power (2-decades)</td>
<td headers="Rs_in_bill" class="gt_row gt_right">2500</td></tr>
    <tr><td headers="sector" class="gt_row gt_left">Gas (2-decades)</td>
<td headers="Rs_in_bill" class="gt_row gt_right">1500</td></tr>
    <tr><td headers="sector" class="gt_row gt_left">Commodity operations (2-decades)</td>
<td headers="Rs_in_bill" class="gt_row gt_right">800</td></tr>
    <tr><td headers="sector" class="gt_row gt_left">PIA per year</td>
<td headers="Rs_in_bill" class="gt_row gt_right">67</td></tr>
    <tr><td headers="sector" class="gt_row gt_left">PSMill per year</td>
<td headers="Rs_in_bill" class="gt_row gt_right">134</td></tr>
    <tr><td headers="sector" class="gt_row gt_left">Textile cartel (subsidies couple of yrs)</td>
<td headers="Rs_in_bill" class="gt_row gt_right">1000</td></tr>
    <tr><td headers="sector" class="gt_row gt_left">Fertilizer cartel (per year)</td>
<td headers="Rs_in_bill" class="gt_row gt_right">150</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


### Styled with Theme


::: {.cell}

```{.r .cell-code}
economy_table %>%
  gt() %>%
  tab_header(
    title = 'Haemorrhaging Pak Economy',
    subtitle = 'Exact sources of bleeding are known, but surgeons are missing'
  ) %>% 
  tab_footnote(
    footnote = 'Public Sector Enterprises (PSEs) debt now stands at Rs2 trillion'
  ) %>%
  gt_theme_pff() %>%
  tab_source_note("Source: After the IMF by Dr. Farrukh Saleem")
```

::: {.cell-output-display}

```{=html}
<div id="toanctiqtk" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#toanctiqtk table {
  font-family: Roboto, system-ui, 'Segoe UI', Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#toanctiqtk thead, #toanctiqtk tbody, #toanctiqtk tfoot, #toanctiqtk tr, #toanctiqtk td, #toanctiqtk th {
  border-style: none;
}

#toanctiqtk p {
  margin: 0;
  padding: 0;
}

#toanctiqtk .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 12px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 3px;
  border-top-color: rgba(255, 255, 255, 0);
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#toanctiqtk .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#toanctiqtk .gt_title {
  color: #333333;
  font-size: 30px;
  font-weight: bold;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#toanctiqtk .gt_subtitle {
  color: #333333;
  font-size: 16px;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#toanctiqtk .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#toanctiqtk .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#toanctiqtk .gt_col_headings {
  border-top-style: solid;
  border-top-width: 3px;
  border-top-color: rgba(255, 255, 255, 0);
  border-bottom-style: solid;
  border-bottom-width: 3px;
  border-bottom-color: rgba(255, 255, 255, 0);
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#toanctiqtk .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 6px;
  padding-bottom: 7px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#toanctiqtk .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#toanctiqtk .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#toanctiqtk .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#toanctiqtk .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 3px;
  border-bottom-color: rgba(255, 255, 255, 0);
  vertical-align: bottom;
  padding-top: 6px;
  padding-bottom: 6px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#toanctiqtk .gt_spanner_row {
  border-bottom-style: hidden;
}

#toanctiqtk .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#toanctiqtk .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#toanctiqtk .gt_from_md > :first-child {
  margin-top: 0;
}

#toanctiqtk .gt_from_md > :last-child {
  margin-bottom: 0;
}

#toanctiqtk .gt_row {
  padding-top: 6px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: rgba(255, 255, 255, 0);
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#toanctiqtk .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#toanctiqtk .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#toanctiqtk .gt_row_group_first td {
  border-top-width: 2px;
}

#toanctiqtk .gt_row_group_first th {
  border-top-width: 2px;
}

#toanctiqtk .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#toanctiqtk .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#toanctiqtk .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#toanctiqtk .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#toanctiqtk .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#toanctiqtk .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#toanctiqtk .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#toanctiqtk .gt_striped {
  background-color: #F5F5F5;
}

#toanctiqtk .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#toanctiqtk .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#toanctiqtk .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#toanctiqtk .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#toanctiqtk .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#toanctiqtk .gt_left {
  text-align: left;
}

#toanctiqtk .gt_center {
  text-align: center;
}

#toanctiqtk .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#toanctiqtk .gt_font_normal {
  font-weight: normal;
}

#toanctiqtk .gt_font_bold {
  font-weight: bold;
}

#toanctiqtk .gt_font_italic {
  font-style: italic;
}

#toanctiqtk .gt_super {
  font-size: 65%;
}

#toanctiqtk .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#toanctiqtk .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#toanctiqtk .gt_indent_1 {
  text-indent: 5px;
}

#toanctiqtk .gt_indent_2 {
  text-indent: 10px;
}

#toanctiqtk .gt_indent_3 {
  text-indent: 15px;
}

#toanctiqtk .gt_indent_4 {
  text-indent: 20px;
}

#toanctiqtk .gt_indent_5 {
  text-indent: 25px;
}

#toanctiqtk .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#toanctiqtk div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="2" class="gt_heading gt_title gt_font_normal" style>Haemorrhaging Pak Economy</td>
    </tr>
    <tr class="gt_heading">
      <td colspan="2" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style>Exact sources of bleeding are known, but surgeons are missing</td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" style="background-color: #585D63; color: #FFFFFF; font-size: 10px; font-weight: bold; border-bottom-width: 2.5px; border-bottom-style: solid; border-bottom-color: #585d63;" scope="col" id="sector">sector</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="background-color: #585D63; color: #FFFFFF; font-size: 10px; font-weight: bold; border-bottom-width: 2.5px; border-bottom-style: solid; border-bottom-color: #585d63;" scope="col" id="Rs_in_bill">Rs_in_bill</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="sector" class="gt_row gt_left">Power (2-decades)</td>
<td headers="Rs_in_bill" class="gt_row gt_right">2500</td></tr>
    <tr><td headers="sector" class="gt_row gt_left gt_striped">Gas (2-decades)</td>
<td headers="Rs_in_bill" class="gt_row gt_right gt_striped">1500</td></tr>
    <tr><td headers="sector" class="gt_row gt_left">Commodity operations (2-decades)</td>
<td headers="Rs_in_bill" class="gt_row gt_right">800</td></tr>
    <tr><td headers="sector" class="gt_row gt_left gt_striped">PIA per year</td>
<td headers="Rs_in_bill" class="gt_row gt_right gt_striped">67</td></tr>
    <tr><td headers="sector" class="gt_row gt_left">PSMill per year</td>
<td headers="Rs_in_bill" class="gt_row gt_right">134</td></tr>
    <tr><td headers="sector" class="gt_row gt_left gt_striped">Textile cartel (subsidies couple of yrs)</td>
<td headers="Rs_in_bill" class="gt_row gt_right gt_striped">1000</td></tr>
    <tr><td headers="sector" class="gt_row gt_left">Fertilizer cartel (per year)</td>
<td headers="Rs_in_bill" class="gt_row gt_right">150</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="2"> Public Sector Enterprises (PSEs) debt now stands at Rs2 trillion</td>
    </tr>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="2">Source: After the IMF by Dr. Farrukh Saleem</td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


### Another Example: Blood Transfusion


::: {.cell}

```{.r .cell-code}
# Pakistan's external borrowing
transfusion_provider <- c(
  "United States",
  "Multilaterals", 
  "China", 
  "International bonds", 
  "IMF outstanding with 23 prog"
)

amount_bill_USD <- c(78.3, 60, 37, 10, 7.8)

transfusion_table <- tibble(
  `Transfusion Provider` = transfusion_provider,
  `Amount (Billion USD)` = amount_bill_USD
)

transfusion_table %>%
  gt() %>% 
  tab_header(
    title = 'Blood Transfusion: Pak Haemorrhaging Economy',
    subtitle = 'No more blood available and urgent need to have surgery to stop haemorrhaging'
  ) %>% 
  tab_footnote(
    footnote = 'Are there competent surgeons available?'
  ) %>%
  gt_theme_pff() %>%
  tab_source_note("Source: After the IMF by Dr. Farrukh Saleem")
```

::: {.cell-output-display}

```{=html}
<div id="xgzityrxni" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Roboto:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#xgzityrxni table {
  font-family: Roboto, system-ui, 'Segoe UI', Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#xgzityrxni thead, #xgzityrxni tbody, #xgzityrxni tfoot, #xgzityrxni tr, #xgzityrxni td, #xgzityrxni th {
  border-style: none;
}

#xgzityrxni p {
  margin: 0;
  padding: 0;
}

#xgzityrxni .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 12px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 3px;
  border-top-color: rgba(255, 255, 255, 0);
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#xgzityrxni .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#xgzityrxni .gt_title {
  color: #333333;
  font-size: 30px;
  font-weight: bold;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#xgzityrxni .gt_subtitle {
  color: #333333;
  font-size: 16px;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#xgzityrxni .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#xgzityrxni .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xgzityrxni .gt_col_headings {
  border-top-style: solid;
  border-top-width: 3px;
  border-top-color: rgba(255, 255, 255, 0);
  border-bottom-style: solid;
  border-bottom-width: 3px;
  border-bottom-color: rgba(255, 255, 255, 0);
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#xgzityrxni .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 6px;
  padding-bottom: 7px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#xgzityrxni .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#xgzityrxni .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#xgzityrxni .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#xgzityrxni .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 3px;
  border-bottom-color: rgba(255, 255, 255, 0);
  vertical-align: bottom;
  padding-top: 6px;
  padding-bottom: 6px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#xgzityrxni .gt_spanner_row {
  border-bottom-style: hidden;
}

#xgzityrxni .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#xgzityrxni .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#xgzityrxni .gt_from_md > :first-child {
  margin-top: 0;
}

#xgzityrxni .gt_from_md > :last-child {
  margin-bottom: 0;
}

#xgzityrxni .gt_row {
  padding-top: 6px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: rgba(255, 255, 255, 0);
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#xgzityrxni .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#xgzityrxni .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#xgzityrxni .gt_row_group_first td {
  border-top-width: 2px;
}

#xgzityrxni .gt_row_group_first th {
  border-top-width: 2px;
}

#xgzityrxni .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#xgzityrxni .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#xgzityrxni .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#xgzityrxni .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xgzityrxni .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#xgzityrxni .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#xgzityrxni .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#xgzityrxni .gt_striped {
  background-color: #F5F5F5;
}

#xgzityrxni .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xgzityrxni .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#xgzityrxni .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#xgzityrxni .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#xgzityrxni .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#xgzityrxni .gt_left {
  text-align: left;
}

#xgzityrxni .gt_center {
  text-align: center;
}

#xgzityrxni .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#xgzityrxni .gt_font_normal {
  font-weight: normal;
}

#xgzityrxni .gt_font_bold {
  font-weight: bold;
}

#xgzityrxni .gt_font_italic {
  font-style: italic;
}

#xgzityrxni .gt_super {
  font-size: 65%;
}

#xgzityrxni .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#xgzityrxni .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#xgzityrxni .gt_indent_1 {
  text-indent: 5px;
}

#xgzityrxni .gt_indent_2 {
  text-indent: 10px;
}

#xgzityrxni .gt_indent_3 {
  text-indent: 15px;
}

#xgzityrxni .gt_indent_4 {
  text-indent: 20px;
}

#xgzityrxni .gt_indent_5 {
  text-indent: 25px;
}

#xgzityrxni .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#xgzityrxni div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="2" class="gt_heading gt_title gt_font_normal" style>Blood Transfusion: Pak Haemorrhaging Economy</td>
    </tr>
    <tr class="gt_heading">
      <td colspan="2" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style>No more blood available and urgent need to have surgery to stop haemorrhaging</td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" style="background-color: #585D63; color: #FFFFFF; font-size: 10px; font-weight: bold; border-bottom-width: 2.5px; border-bottom-style: solid; border-bottom-color: #585d63;" scope="col" id="Transfusion-Provider">Transfusion Provider</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="background-color: #585D63; color: #FFFFFF; font-size: 10px; font-weight: bold; border-bottom-width: 2.5px; border-bottom-style: solid; border-bottom-color: #585d63;" scope="col" id="Amount-(Billion-USD)">Amount (Billion USD)</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="Transfusion Provider" class="gt_row gt_left">United States</td>
<td headers="Amount (Billion USD)" class="gt_row gt_right">78.3</td></tr>
    <tr><td headers="Transfusion Provider" class="gt_row gt_left gt_striped">Multilaterals</td>
<td headers="Amount (Billion USD)" class="gt_row gt_right gt_striped">60.0</td></tr>
    <tr><td headers="Transfusion Provider" class="gt_row gt_left">China</td>
<td headers="Amount (Billion USD)" class="gt_row gt_right">37.0</td></tr>
    <tr><td headers="Transfusion Provider" class="gt_row gt_left gt_striped">International bonds</td>
<td headers="Amount (Billion USD)" class="gt_row gt_right gt_striped">10.0</td></tr>
    <tr><td headers="Transfusion Provider" class="gt_row gt_left">IMF outstanding with 23 prog</td>
<td headers="Amount (Billion USD)" class="gt_row gt_right">7.8</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="2"> Are there competent surgeons available?</td>
    </tr>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="2">Source: After the IMF by Dr. Farrukh Saleem</td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


## Part 5: Advanced gt Features

### Life Expectancy Data


::: {.cell}

```{.r .cell-code}
# Prepare gapminder data
gapminder_data <- gapminder::gapminder %>% 
  janitor::clean_names() %>% 
  select(continent, country, year, life_exp) %>% 
  mutate(
    year = as.character(year),
    country = as.character(country) 
  )

# Sample selection: 2 countries per continent
selected_countries <- gapminder_data %>% 
  filter(str_ends(year, "7")) %>%  # Years ending in 7
  group_by(continent, country) %>% 
  nest() %>% 
  group_by(continent) %>% 
  slice_sample(n = 2) %>% 
  ungroup() %>% 
  unnest(data) %>% 
  pivot_wider(
    names_from = year, 
    names_prefix = 'year', 
    values_from = life_exp
  )

selected_countries
```

::: {.cell-output .cell-output-stdout}

```
# A tibble: 10 × 8
   continent country       year1957 year1967 year1977 year1987 year1997 year2007
   <fct>     <chr>            <dbl>    <dbl>    <dbl>    <dbl>    <dbl>    <dbl>
 1 Africa    Morocco           45.4     50.3     55.7     62.7     67.7     71.2
 2 Africa    Sudan             39.6     42.9     47.8     51.7     55.4     58.6
 3 Americas  Guatemala         44.1     50.0     56.0     60.8     66.3     70.3
 4 Americas  Trinidad and…     61.8     65.4     68.3     69.6     69.5     69.8
 5 Asia      Sri Lanka         61.5     64.3     65.9     69.0     70.5     72.4
 6 Asia      Nepal             37.7     41.5     46.7     52.5     59.4     63.8
 7 Europe    Montenegro        61.4     67.2     73.1     74.9     75.4     74.5
 8 Europe    Finland           67.5     69.8     72.5     74.8     77.1     79.3
 9 Oceania   New Zealand       70.3     71.5     72.2     74.3     77.6     80.2
10 Oceania   Australia         70.3     71.1     73.5     76.3     78.8     81.2
```


:::
:::


### Summary Plot Table


::: {.cell}

```{.r .cell-code}
# Visual summary of data
gapminder_data %>%
  gt_plt_summary()
```

::: {.cell-output-display}

```{=html}
<div id="rxlujovibk" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Lato:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#rxlujovibk table {
  font-family: Lato, system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#rxlujovibk thead, #rxlujovibk tbody, #rxlujovibk tfoot, #rxlujovibk tr, #rxlujovibk td, #rxlujovibk th {
  border-style: none;
}

#rxlujovibk p {
  margin: 0;
  padding: 0;
}

#rxlujovibk .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 3px;
  border-top-color: #FFFFFF;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#rxlujovibk .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#rxlujovibk .gt_title {
  color: #333333;
  font-size: 24px;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#rxlujovibk .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#rxlujovibk .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#rxlujovibk .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 0px;
  border-bottom-color: #D3D3D3;
}

#rxlujovibk .gt_col_headings {
  border-top-style: solid;
  border-top-width: 0px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#rxlujovibk .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#rxlujovibk .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#rxlujovibk .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#rxlujovibk .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#rxlujovibk .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#rxlujovibk .gt_spanner_row {
  border-bottom-style: hidden;
}

#rxlujovibk .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#rxlujovibk .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#rxlujovibk .gt_from_md > :first-child {
  margin-top: 0;
}

#rxlujovibk .gt_from_md > :last-child {
  margin-bottom: 0;
}

#rxlujovibk .gt_row {
  padding-top: 7px;
  padding-bottom: 7px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #F6F7F7;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#rxlujovibk .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 80%;
  font-weight: bolder;
  text-transform: uppercase;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#rxlujovibk .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#rxlujovibk .gt_row_group_first td {
  border-top-width: 2px;
}

#rxlujovibk .gt_row_group_first th {
  border-top-width: 2px;
}

#rxlujovibk .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#rxlujovibk .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#rxlujovibk .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#rxlujovibk .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#rxlujovibk .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#rxlujovibk .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#rxlujovibk .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#rxlujovibk .gt_striped {
  background-color: #FAFAFA;
}

#rxlujovibk .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#rxlujovibk .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#rxlujovibk .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#rxlujovibk .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#rxlujovibk .gt_sourcenote {
  font-size: 12px;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#rxlujovibk .gt_left {
  text-align: left;
}

#rxlujovibk .gt_center {
  text-align: center;
}

#rxlujovibk .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#rxlujovibk .gt_font_normal {
  font-weight: normal;
}

#rxlujovibk .gt_font_bold {
  font-weight: bold;
}

#rxlujovibk .gt_font_italic {
  font-style: italic;
}

#rxlujovibk .gt_super {
  font-size: 65%;
}

#rxlujovibk .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#rxlujovibk .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#rxlujovibk .gt_indent_1 {
  text-indent: 5px;
}

#rxlujovibk .gt_indent_2 {
  text-indent: 10px;
}

#rxlujovibk .gt_indent_3 {
  text-indent: 15px;
}

#rxlujovibk .gt_indent_4 {
  text-indent: 20px;
}

#rxlujovibk .gt_indent_5 {
  text-indent: 25px;
}

#rxlujovibk .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#rxlujovibk div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="7" class="gt_heading gt_title gt_font_normal" style>.</td>
    </tr>
    <tr class="gt_heading">
      <td colspan="7" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style>1704 rows x 4 cols</td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="type"></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="name">Column</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" scope="col" id="value">Plot Overview</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="n_missing">Missing</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Mean">Mean</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="Median">Median</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="SD">SD</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="type" class="gt_row gt_left"><svg aria-hidden="true" role="img" viewBox="0 0 512 512" style="height:20px;width:20px;vertical-align:-0.125em;margin-left:auto;margin-right:auto;font-size:inherit;fill:#4e79a7;overflow:visible;position:relative;"><path d="M40 48C26.7 48 16 58.7 16 72v48c0 13.3 10.7 24 24 24H88c13.3 0 24-10.7 24-24V72c0-13.3-10.7-24-24-24H40zM192 64c-17.7 0-32 14.3-32 32s14.3 32 32 32H480c17.7 0 32-14.3 32-32s-14.3-32-32-32H192zm0 160c-17.7 0-32 14.3-32 32s14.3 32 32 32H480c17.7 0 32-14.3 32-32s-14.3-32-32-32H192zm0 160c-17.7 0-32 14.3-32 32s14.3 32 32 32H480c17.7 0 32-14.3 32-32s-14.3-32-32-32H192zM16 232v48c0 13.3 10.7 24 24 24H88c13.3 0 24-10.7 24-24V232c0-13.3-10.7-24-24-24H40c-13.3 0-24 10.7-24 24zM40 368c-13.3 0-24 10.7-24 24v48c0 13.3 10.7 24 24 24H88c13.3 0 24-10.7 24-24V392c0-13.3-10.7-24-24-24H40z"/></svg></td>
<td headers="name" class="gt_row gt_left" style="font-weight: bold;"><div style='max-width: 150px;'>
    <details style='font-weight: normal !important;'>
    <summary style='font-weight: bold !important;'>continent</summary>
Africa, Asia, Europe, Americas and Oceania
</details></div></td>
<td headers="value" class="gt_row gt_center"><?xml version='1.0' encoding='UTF-8' ?><svg xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' width='141.73pt' height='34.02pt' viewBox='0 0 141.73 34.02'><g class='svglite'><defs>  <style type='text/css'><![CDATA[    .svglite line, .svglite polyline, .svglite polygon, .svglite path, .svglite rect, .svglite circle {      fill: none;      stroke: #000000;      stroke-linecap: round;      stroke-linejoin: round;      stroke-miterlimit: 10.00;    }    .svglite text {      white-space: pre;    }    .svglite g.glyphgroup path {      fill: inherit;      stroke: none;    }  ]]></style></defs><rect width='100%' height='100%' style='stroke: none; fill: none;'/><defs>  <clipPath id='cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg=='>    <rect x='0.00' y='0.00' width='141.73' height='34.02' />  </clipPath></defs><g clip-path='url(#cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg==)'><rect x='0.00' y='0.00' width='141.73' height='34.02' style='stroke-width: 0.00; stroke: none;' /></g><defs>  <clipPath id='cpMS4wMHwxNDAuNzR8Mi45OXwyMy42MQ=='>    <rect x='1.00' y='2.99' width='139.74' height='20.62' />  </clipPath></defs><g clip-path='url(#cpMS4wMHwxNDAuNzR8Mi45OXwyMy42MQ==)'><rect x='138.77' y='3.93' width='1.97' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #DDEAF7;' /><rect x='114.17' y='3.93' width='24.60' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B7CFE9;' /><rect x='84.64' y='3.93' width='29.52' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #91B4DA;' /><rect x='52.17' y='3.93' width='32.47' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #679ACC;' /><rect x='1.00' y='3.93' width='51.17' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3181BD;' /></g><g clip-path='url(#cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg==)'><text x='1.00' y='30.18' style='font-size: 8.00px; font-family: "Arial";' textLength='43.61px' lengthAdjust='spacingAndGlyphs'>5 categories</text></g></g></svg></td>
<td headers="n_missing" class="gt_row gt_right">0.0%</td>
<td headers="Mean" class="gt_row gt_right">—</td>
<td headers="Median" class="gt_row gt_right">—</td>
<td headers="SD" class="gt_row gt_right">—</td></tr>
    <tr><td headers="type" class="gt_row gt_left gt_striped"><svg aria-hidden="true" role="img" viewBox="0 0 512 512" style="height:20px;width:20px;vertical-align:-0.125em;margin-left:auto;margin-right:auto;font-size:inherit;fill:#4e79a7;overflow:visible;position:relative;"><path d="M40 48C26.7 48 16 58.7 16 72v48c0 13.3 10.7 24 24 24H88c13.3 0 24-10.7 24-24V72c0-13.3-10.7-24-24-24H40zM192 64c-17.7 0-32 14.3-32 32s14.3 32 32 32H480c17.7 0 32-14.3 32-32s-14.3-32-32-32H192zm0 160c-17.7 0-32 14.3-32 32s14.3 32 32 32H480c17.7 0 32-14.3 32-32s-14.3-32-32-32H192zm0 160c-17.7 0-32 14.3-32 32s14.3 32 32 32H480c17.7 0 32-14.3 32-32s-14.3-32-32-32H192zM16 232v48c0 13.3 10.7 24 24 24H88c13.3 0 24-10.7 24-24V232c0-13.3-10.7-24-24-24H40c-13.3 0-24 10.7-24 24zM40 368c-13.3 0-24 10.7-24 24v48c0 13.3 10.7 24 24 24H88c13.3 0 24-10.7 24-24V392c0-13.3-10.7-24-24-24H40z"/></svg></td>
<td headers="name" class="gt_row gt_left gt_striped" style="font-weight: bold;"><div style='max-width: 150px;'>
    <details style='font-weight: normal !important;'>
    <summary style='font-weight: bold !important;'>country</summary>
Afghanistan, Albania, Algeria, Angola, Argentina, Australia, Austria, Bahrain, Bangladesh, Belgium, Benin, Bolivia, Bosnia and Herzegovina, Botswana, Brazil, Bulgaria, Burkina Faso, Burundi, Cambodia, Cameroon, Canada, Central African Republic, Chad, Chile, China, Colombia, Comoros, Congo, Dem. Rep., Congo, Rep., Costa Rica, Cote d'Ivoire, Croatia, Cuba, Czech Republic, Denmark, Djibouti, Dominican Republic, Ecuador, Egypt, El Salvador, Equatorial Guinea, Eritrea, Ethiopia, Finland, France, Gabon, Gambia, Germany, Ghana, Greece, Guatemala, Guinea, Guinea-Bissau, Haiti, Honduras, Hong Kong, China, Hungary, Iceland, India, Indonesia, Iran, Iraq, Ireland, Israel, Italy, Jamaica, Japan, Jordan, Kenya, Korea, Dem. Rep., Korea, Rep., Kuwait, Lebanon, Lesotho, Liberia, Libya, Madagascar, Malawi, Malaysia, Mali, Mauritania, Mauritius, Mexico, Mongolia, Montenegro, Morocco, Mozambique, Myanmar, Namibia, Nepal, Netherlands, New Zealand, Nicaragua, Niger, Nigeria, Norway, Oman, Pakistan, Panama, Paraguay, Peru, Philippines, Poland, Portugal, Puerto Rico, Reunion, Romania, Rwanda, Sao Tome and Principe, Saudi Arabia, Senegal, Serbia, Sierra Leone, Singapore, Slovak Republic, Slovenia, Somalia, South Africa, Spain, Sri Lanka, Sudan, Swaziland, Sweden, Switzerland, Syria, Taiwan, Tanzania, Thailand, Togo, Trinidad and Tobago, Tunisia, Turkey, Uganda, United Kingdom, United States, Uruguay, Venezuela, Vietnam, West Bank and Gaza, Yemen, Rep., Zambia and Zimbabwe
</details></div></td>
<td headers="value" class="gt_row gt_center gt_striped"><?xml version='1.0' encoding='UTF-8' ?><svg xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' width='141.73pt' height='34.02pt' viewBox='0 0 141.73 34.02'><g class='svglite'><defs>  <style type='text/css'><![CDATA[    .svglite line, .svglite polyline, .svglite polygon, .svglite path, .svglite rect, .svglite circle {      fill: none;      stroke: #000000;      stroke-linecap: round;      stroke-linejoin: round;      stroke-miterlimit: 10.00;    }    .svglite text {      white-space: pre;    }    .svglite g.glyphgroup path {      fill: inherit;      stroke: none;    }  ]]></style></defs><rect width='100%' height='100%' style='stroke: none; fill: none;'/><defs>  <clipPath id='cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg=='>    <rect x='0.00' y='0.00' width='141.73' height='34.02' />  </clipPath></defs><g clip-path='url(#cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg==)'><rect x='0.00' y='0.00' width='141.73' height='34.02' style='stroke-width: 0.00; stroke: none;' /></g><defs>  <clipPath id='cpMS4wMHwxNDAuNzR8Mi45OXwyMy42MQ=='>    <rect x='1.00' y='2.99' width='139.74' height='20.62' />  </clipPath></defs><g clip-path='url(#cpMS4wMHwxNDAuNzR8Mi45OXwyMy42MQ==)'><rect x='139.75' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #DDEAF7;' /><rect x='138.77' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #DCE9F7;' /><rect x='137.78' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #DBE8F6;' /><rect x='136.80' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #DAE8F6;' /><rect x='135.82' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #D9E7F5;' /><rect x='134.83' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #D8E6F5;' /><rect x='133.85' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #D7E5F5;' /><rect x='132.86' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #D6E4F4;' /><rect x='131.88' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #D4E4F4;' /><rect x='130.90' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #D3E3F3;' /><rect x='129.91' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #D2E2F3;' /><rect x='128.93' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #D1E1F2;' /><rect x='127.94' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #D0E1F2;' /><rect x='126.96' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #CFE0F2;' /><rect x='125.97' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #CEDFF1;' /><rect x='124.99' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #CDDEF1;' /><rect x='124.01' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #CCDDF0;' /><rect x='123.02' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #CBDDF0;' /><rect x='122.04' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #CADCF0;' /><rect x='121.05' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C9DBEF;' /><rect x='120.07' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C8DAEF;' /><rect x='119.09' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C7DAEE;' /><rect x='118.10' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C6D9EE;' /><rect x='117.12' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C4D8EE;' /><rect x='116.13' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C3D7ED;' /><rect x='115.15' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C2D6ED;' /><rect x='114.17' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C1D6EC;' /><rect x='113.18' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C0D5EC;' /><rect x='112.20' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #BFD4EC;' /><rect x='111.21' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #BED3EB;' /><rect x='110.23' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #BDD3EB;' /><rect x='109.25' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #BCD2EA;' /><rect x='108.26' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #BBD1EA;' /><rect x='107.28' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #BAD0E9;' /><rect x='106.29' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B9D0E9;' /><rect x='105.31' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B8CFE9;' /><rect x='104.32' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B6CEE8;' /><rect x='103.34' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B5CDE8;' /><rect x='102.36' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B4CCE7;' /><rect x='101.37' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B3CCE7;' /><rect x='100.39' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B2CBE7;' /><rect x='99.40' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B1CAE6;' /><rect x='98.42' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B0C9E6;' /><rect x='97.44' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #AFC9E5;' /><rect x='96.45' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #AEC8E5;' /><rect x='95.47' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #ADC7E5;' /><rect x='94.48' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #ACC6E4;' /><rect x='93.50' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #ABC6E4;' /><rect x='92.52' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A9C5E3;' /><rect x='91.53' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A8C4E3;' /><rect x='90.55' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A7C3E2;' /><rect x='89.56' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A6C3E2;' /><rect x='88.58' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A5C2E2;' /><rect x='87.60' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A4C1E1;' /><rect x='86.61' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A3C0E1;' /><rect x='85.63' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A2C0E0;' /><rect x='84.64' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A1BFE0;' /><rect x='83.66' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A0BEE0;' /><rect x='82.68' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #9FBDDF;' /><rect x='81.69' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #9DBCDF;' /><rect x='80.71' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #9CBCDE;' /><rect x='79.72' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #9BBBDE;' /><rect x='78.74' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #9ABADE;' /><rect x='77.75' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #99B9DD;' /><rect x='76.77' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #98B9DD;' /><rect x='75.79' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #97B8DC;' /><rect x='74.80' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #96B7DC;' /><rect x='73.82' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #95B6DB;' /><rect x='72.83' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #93B6DB;' /><rect x='71.85' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #92B5DB;' /><rect x='70.87' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #91B4DA;' /><rect x='69.88' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #90B3DA;' /><rect x='68.90' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #8FB3D9;' /><rect x='67.91' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #8EB2D9;' /><rect x='66.93' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #8DB1D9;' /><rect x='65.95' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #8BB1D8;' /><rect x='64.96' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #8AB0D8;' /><rect x='63.98' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #89AFD7;' /><rect x='62.99' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #88AED7;' /><rect x='62.01' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #87AED7;' /><rect x='61.03' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #86ADD6;' /><rect x='60.04' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #85ACD6;' /><rect x='59.06' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #83ABD5;' /><rect x='58.07' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #82ABD5;' /><rect x='57.09' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #81AAD4;' /><rect x='56.10' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #80A9D4;' /><rect x='55.12' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #7FA8D4;' /><rect x='54.14' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #7EA8D3;' /><rect x='53.15' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #7CA7D3;' /><rect x='52.17' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #7BA6D2;' /><rect x='51.18' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #7AA5D2;' /><rect x='50.20' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #79A5D2;' /><rect x='49.22' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #78A4D1;' /><rect x='48.23' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #77A3D1;' /><rect x='47.25' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #75A3D0;' /><rect x='46.26' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #74A2D0;' /><rect x='45.28' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #73A1D0;' /><rect x='44.30' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #72A0CF;' /><rect x='43.31' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #70A0CF;' /><rect x='42.33' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6F9FCE;' /><rect x='41.34' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6E9ECE;' /><rect x='40.36' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6D9DCD;' /><rect x='39.38' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6C9DCD;' /><rect x='38.39' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6A9CCD;' /><rect x='37.41' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #699BCC;' /><rect x='36.42' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #689BCC;' /><rect x='35.44' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #679ACB;' /><rect x='34.46' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6599CB;' /><rect x='33.47' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6498CB;' /><rect x='32.49' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6398CA;' /><rect x='31.50' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6197CA;' /><rect x='30.52' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6096C9;' /><rect x='29.53' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5F95C9;' /><rect x='28.55' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5D95C9;' /><rect x='27.57' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5C94C8;' /><rect x='26.58' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5B93C8;' /><rect x='25.60' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5993C7;' /><rect x='24.61' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5892C7;' /><rect x='23.63' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5791C6;' /><rect x='22.65' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5590C6;' /><rect x='21.66' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5490C6;' /><rect x='20.68' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #528FC5;' /><rect x='19.69' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #518EC5;' /><rect x='18.71' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #508EC4;' /><rect x='17.73' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #4E8DC4;' /><rect x='16.74' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #4D8CC4;' /><rect x='15.76' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #4B8CC3;' /><rect x='14.77' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #4A8BC3;' /><rect x='13.79' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #488AC2;' /><rect x='12.81' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #4689C2;' /><rect x='11.82' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #4589C2;' /><rect x='10.84' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #4388C1;' /><rect x='9.85' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #4287C1;' /><rect x='8.87' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #4087C0;' /><rect x='7.88' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3E86C0;' /><rect x='6.90' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3C85BF;' /><rect x='5.92' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3B84BF;' /><rect x='4.93' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3984BF;' /><rect x='3.95' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3783BE;' /><rect x='2.96' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3582BE;' /><rect x='1.98' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3382BD;' /><rect x='1.00' y='3.93' width='0.98' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3181BD;' /></g><g clip-path='url(#cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg==)'><text x='1.00' y='30.18' style='font-size: 8.00px; font-family: "Arial";' textLength='52.52px' lengthAdjust='spacingAndGlyphs'>142 categories</text></g></g></svg></td>
<td headers="n_missing" class="gt_row gt_right gt_striped">0.0%</td>
<td headers="Mean" class="gt_row gt_right gt_striped">—</td>
<td headers="Median" class="gt_row gt_right gt_striped">—</td>
<td headers="SD" class="gt_row gt_right gt_striped">—</td></tr>
    <tr><td headers="type" class="gt_row gt_left"><svg aria-hidden="true" role="img" viewBox="0 0 512 512" style="height:20px;width:20px;vertical-align:-0.125em;margin-left:auto;margin-right:auto;font-size:inherit;fill:#4e79a7;overflow:visible;position:relative;"><path d="M40 48C26.7 48 16 58.7 16 72v48c0 13.3 10.7 24 24 24H88c13.3 0 24-10.7 24-24V72c0-13.3-10.7-24-24-24H40zM192 64c-17.7 0-32 14.3-32 32s14.3 32 32 32H480c17.7 0 32-14.3 32-32s-14.3-32-32-32H192zm0 160c-17.7 0-32 14.3-32 32s14.3 32 32 32H480c17.7 0 32-14.3 32-32s-14.3-32-32-32H192zm0 160c-17.7 0-32 14.3-32 32s14.3 32 32 32H480c17.7 0 32-14.3 32-32s-14.3-32-32-32H192zM16 232v48c0 13.3 10.7 24 24 24H88c13.3 0 24-10.7 24-24V232c0-13.3-10.7-24-24-24H40c-13.3 0-24 10.7-24 24zM40 368c-13.3 0-24 10.7-24 24v48c0 13.3 10.7 24 24 24H88c13.3 0 24-10.7 24-24V392c0-13.3-10.7-24-24-24H40z"/></svg></td>
<td headers="name" class="gt_row gt_left" style="font-weight: bold;"><div style='max-width: 150px;'>
    <details style='font-weight: normal !important;'>
    <summary style='font-weight: bold !important;'>year</summary>
1952, 1957, 1962, 1967, 1972, 1977, 1982, 1987, 1992, 1997, 2002 and 2007
</details></div></td>
<td headers="value" class="gt_row gt_center"><?xml version='1.0' encoding='UTF-8' ?><svg xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' width='141.73pt' height='34.02pt' viewBox='0 0 141.73 34.02'><g class='svglite'><defs>  <style type='text/css'><![CDATA[    .svglite line, .svglite polyline, .svglite polygon, .svglite path, .svglite rect, .svglite circle {      fill: none;      stroke: #000000;      stroke-linecap: round;      stroke-linejoin: round;      stroke-miterlimit: 10.00;    }    .svglite text {      white-space: pre;    }    .svglite g.glyphgroup path {      fill: inherit;      stroke: none;    }  ]]></style></defs><rect width='100%' height='100%' style='stroke: none; fill: none;'/><defs>  <clipPath id='cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg=='>    <rect x='0.00' y='0.00' width='141.73' height='34.02' />  </clipPath></defs><g clip-path='url(#cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg==)'><rect x='0.00' y='0.00' width='141.73' height='34.02' style='stroke-width: 0.00; stroke: none;' /></g><defs>  <clipPath id='cpMS4wMHwxNDAuNzR8Mi45OXwyMy42MQ=='>    <rect x='1.00' y='2.99' width='139.74' height='20.62' />  </clipPath></defs><g clip-path='url(#cpMS4wMHwxNDAuNzR8Mi45OXwyMy42MQ==)'><rect x='129.09' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #DDEAF7;' /><rect x='117.45' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #CFE0F2;' /><rect x='105.80' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #C2D6EC;' /><rect x='94.16' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #B4CCE7;' /><rect x='82.51' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #A6C2E2;' /><rect x='70.87' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #98B9DD;' /><rect x='59.22' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #89AFD7;' /><rect x='47.58' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #7AA6D2;' /><rect x='35.93' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #6B9CCD;' /><rect x='24.29' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #5A93C8;' /><rect x='12.64' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #488AC2;' /><rect x='1.00' y='3.93' width='11.64' height='18.75' style='stroke-width: 1.07; stroke: none; stroke-linecap: butt; stroke-linejoin: miter; fill: #3181BD;' /></g><g clip-path='url(#cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg==)'><text x='1.00' y='30.18' style='font-size: 8.00px; font-family: "Arial";' textLength='48.06px' lengthAdjust='spacingAndGlyphs'>12 categories</text></g></g></svg></td>
<td headers="n_missing" class="gt_row gt_right">0.0%</td>
<td headers="Mean" class="gt_row gt_right">—</td>
<td headers="Median" class="gt_row gt_right">—</td>
<td headers="SD" class="gt_row gt_right">—</td></tr>
    <tr><td headers="type" class="gt_row gt_left gt_striped"><svg aria-hidden="true" role="img" viewBox="0 0 640 512" style="height:20px;width:25px;vertical-align:-0.125em;margin-left:auto;margin-right:auto;font-size:inherit;fill:#f18e2c;overflow:visible;position:relative;"><path d="M576 0c17.7 0 32 14.3 32 32V480c0 17.7-14.3 32-32 32s-32-14.3-32-32V32c0-17.7 14.3-32 32-32zM448 96c17.7 0 32 14.3 32 32V480c0 17.7-14.3 32-32 32s-32-14.3-32-32V128c0-17.7 14.3-32 32-32zM352 224V480c0 17.7-14.3 32-32 32s-32-14.3-32-32V224c0-17.7 14.3-32 32-32s32 14.3 32 32zM192 288c17.7 0 32 14.3 32 32V480c0 17.7-14.3 32-32 32s-32-14.3-32-32V320c0-17.7 14.3-32 32-32zM96 416v64c0 17.7-14.3 32-32 32s-32-14.3-32-32V416c0-17.7 14.3-32 32-32s32 14.3 32 32z"/></svg></td>
<td headers="name" class="gt_row gt_left gt_striped" style="font-weight: bold;">life_exp</td>
<td headers="value" class="gt_row gt_center gt_striped"><?xml version='1.0' encoding='UTF-8' ?><svg xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' width='141.73pt' height='34.02pt' viewBox='0 0 141.73 34.02'><g class='svglite'><defs>  <style type='text/css'><![CDATA[    .svglite line, .svglite polyline, .svglite polygon, .svglite path, .svglite rect, .svglite circle {      fill: none;      stroke: #000000;      stroke-linecap: round;      stroke-linejoin: round;      stroke-miterlimit: 10.00;    }    .svglite text {      white-space: pre;    }    .svglite g.glyphgroup path {      fill: inherit;      stroke: none;    }  ]]></style></defs><rect width='100%' height='100%' style='stroke: none; fill: none;'/><defs>  <clipPath id='cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg=='>    <rect x='0.00' y='0.00' width='141.73' height='34.02' />  </clipPath></defs><g clip-path='url(#cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg==)'><rect x='0.00' y='0.00' width='141.73' height='34.02' style='stroke-width: 0.00; stroke: none;' /></g><defs>  <clipPath id='cpMS4wMHwxNDAuNzR8MS4wMHwyMi42Mw=='>    <rect x='1.00' y='1.00' width='139.74' height='21.63' />  </clipPath></defs><g clip-path='url(#cpMS4wMHwxNDAuNzR8MS4wMHwyMi42Mw==)'><rect x='7.35' y='22.54' width='7.47' height='0.083' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='14.82' y='22.63' width='7.47' height='0.00' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='22.29' y='21.63' width='7.47' height='1.00' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='29.77' y='20.13' width='7.47' height='2.50' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='37.24' y='16.80' width='7.47' height='5.82' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='44.71' y='11.15' width='7.47' height='11.48' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='52.18' y='10.90' width='7.47' height='11.73' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='59.66' y='10.73' width='7.47' height='11.90' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='67.13' y='12.73' width='7.47' height='9.90' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='74.60' y='11.48' width='7.47' height='11.15' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='82.08' y='12.73' width='7.47' height='9.90' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='89.55' y='12.31' width='7.47' height='10.32' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='97.02' y='7.40' width='7.47' height='15.22' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='104.49' y='1.00' width='7.47' height='21.63' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='111.97' y='9.90' width='7.47' height='12.73' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='119.44' y='16.64' width='7.47' height='5.99' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><rect x='126.91' y='22.21' width='7.47' height='0.42' style='stroke-width: 1.07; stroke: #FFFFFF; stroke-linecap: butt; stroke-linejoin: miter; fill: #F8BB87;' /><circle cx='11.59' cy='22.54' r='0.46' style='stroke-width: 0.71; stroke: none;' /><circle cx='11.59' cy='22.54' r='0.46' style='stroke-width: 0.71; stroke: none;' /><line x1='85.88' y1='22.63' x2='85.88' y2='1.00' style='stroke-width: 1.07; stroke-linecap: butt;' /></g><g clip-path='url(#cpMC4wMHwxNDEuNzN8MC4wMHwzNC4wMg==)'><polyline points='1.00,22.63 140.74,22.63 ' style='stroke-width: 0.75;' /><polyline points='12.75,25.46 12.75,22.63 ' style='stroke-width: 0.75;' /><polyline points='129.02,25.46 129.02,22.63 ' style='stroke-width: 0.75;' /><text x='12.75' y='33.56' text-anchor='middle' style='font-size: 6.00px; font-family: "Arial";' textLength='20.06px' lengthAdjust='spacingAndGlyphs'>24 auto</text><text x='129.02' y='33.56' text-anchor='middle' style='font-size: 6.00px; font-family: "Arial";' textLength='20.06px' lengthAdjust='spacingAndGlyphs'>83 auto</text></g></g></svg></td>
<td headers="n_missing" class="gt_row gt_right gt_striped">0.0%</td>
<td headers="Mean" class="gt_row gt_right gt_striped">59.5</td>
<td headers="Median" class="gt_row gt_right gt_striped">60.7</td>
<td headers="SD" class="gt_row gt_right gt_striped">12.9</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


::: {.callout-tip}
## Quick Data Overview

`gt_plt_summary()` gives you instant insight into your data:
- Variable types
- Missing values
- Distributions
- Outliers

Perfect for initial data exploration!
:::

### Formatted Table with Groups


::: {.cell}

```{.r .cell-code}
# Clean column names
new_colnames <- colnames(selected_countries) %>% 
  str_remove('(country|year)')

names(new_colnames) <- colnames(selected_countries)

# Create grouped table
selected_countries %>%
  gt(groupname_col = 'continent') %>%
  tab_header(
    title = 'Life Expectancies over time',
    subtitle = 'Data is courtesy of the Gapminder foundation'
  ) %>%
  cols_label(.list = new_colnames) %>%
  fmt_number(columns = where(is.numeric), decimals = 2) %>%
  gt_theme_nytimes()
```

::: {.cell-output-display}

```{=html}
<div id="kxecqbqijv" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Libre+Franklin:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#kxecqbqijv table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#kxecqbqijv thead, #kxecqbqijv tbody, #kxecqbqijv tfoot, #kxecqbqijv tr, #kxecqbqijv td, #kxecqbqijv th {
  border-style: none;
}

#kxecqbqijv p {
  margin: 0;
  padding: 0;
}

#kxecqbqijv .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#kxecqbqijv .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#kxecqbqijv .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#kxecqbqijv .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#kxecqbqijv .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#kxecqbqijv .gt_bottom_border {
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#kxecqbqijv .gt_col_headings {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#kxecqbqijv .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#kxecqbqijv .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#kxecqbqijv .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#kxecqbqijv .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#kxecqbqijv .gt_column_spanner {
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#kxecqbqijv .gt_spanner_row {
  border-bottom-style: hidden;
}

#kxecqbqijv .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#kxecqbqijv .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#kxecqbqijv .gt_from_md > :first-child {
  margin-top: 0;
}

#kxecqbqijv .gt_from_md > :last-child {
  margin-bottom: 0;
}

#kxecqbqijv .gt_row {
  padding-top: 7px;
  padding-bottom: 7px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#kxecqbqijv .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#kxecqbqijv .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#kxecqbqijv .gt_row_group_first td {
  border-top-width: 2px;
}

#kxecqbqijv .gt_row_group_first th {
  border-top-width: 2px;
}

#kxecqbqijv .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#kxecqbqijv .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#kxecqbqijv .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#kxecqbqijv .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#kxecqbqijv .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#kxecqbqijv .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#kxecqbqijv .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#kxecqbqijv .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#kxecqbqijv .gt_table_body {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #FFFFFF;
}

#kxecqbqijv .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#kxecqbqijv .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#kxecqbqijv .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#kxecqbqijv .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#kxecqbqijv .gt_left {
  text-align: left;
}

#kxecqbqijv .gt_center {
  text-align: center;
}

#kxecqbqijv .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#kxecqbqijv .gt_font_normal {
  font-weight: normal;
}

#kxecqbqijv .gt_font_bold {
  font-weight: bold;
}

#kxecqbqijv .gt_font_italic {
  font-style: italic;
}

#kxecqbqijv .gt_super {
  font-size: 65%;
}

#kxecqbqijv .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#kxecqbqijv .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#kxecqbqijv .gt_indent_1 {
  text-indent: 5px;
}

#kxecqbqijv .gt_indent_2 {
  text-indent: 10px;
}

#kxecqbqijv .gt_indent_3 {
  text-indent: 15px;
}

#kxecqbqijv .gt_indent_4 {
  text-indent: 20px;
}

#kxecqbqijv .gt_indent_5 {
  text-indent: 25px;
}

#kxecqbqijv .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#kxecqbqijv div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="7" class="gt_heading gt_title gt_font_normal" style="font-family: 'Libre Franklin'; font-weight: 800;">Life Expectancies over time</td>
    </tr>
    <tr class="gt_heading">
      <td colspan="7" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style>Data is courtesy of the Gapminder foundation</td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="country"></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="year1957">1957</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="year1967">1967</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="year1977">1977</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="year1987">1987</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="year1997">1997</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="year2007">2007</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" scope="colgroup" id="Africa">Africa</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Africa  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Morocco</td>
<td headers="Africa  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">45.42</td>
<td headers="Africa  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">50.34</td>
<td headers="Africa  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">55.73</td>
<td headers="Africa  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">62.68</td>
<td headers="Africa  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">67.66</td>
<td headers="Africa  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">71.16</td></tr>
    <tr><td headers="Africa  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Sudan</td>
<td headers="Africa  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">39.62</td>
<td headers="Africa  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">42.86</td>
<td headers="Africa  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">47.80</td>
<td headers="Africa  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">51.74</td>
<td headers="Africa  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">55.37</td>
<td headers="Africa  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">58.56</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" scope="colgroup" id="Americas">Americas</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Americas  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Guatemala</td>
<td headers="Americas  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">44.14</td>
<td headers="Americas  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">50.02</td>
<td headers="Americas  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">56.03</td>
<td headers="Americas  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">60.78</td>
<td headers="Americas  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">66.32</td>
<td headers="Americas  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">70.26</td></tr>
    <tr><td headers="Americas  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Trinidad and Tobago</td>
<td headers="Americas  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">61.80</td>
<td headers="Americas  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">65.40</td>
<td headers="Americas  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">68.30</td>
<td headers="Americas  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">69.58</td>
<td headers="Americas  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">69.47</td>
<td headers="Americas  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">69.82</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" scope="colgroup" id="Asia">Asia</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Asia  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Sri Lanka</td>
<td headers="Asia  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">61.46</td>
<td headers="Asia  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">64.27</td>
<td headers="Asia  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">65.95</td>
<td headers="Asia  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">69.01</td>
<td headers="Asia  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">70.46</td>
<td headers="Asia  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">72.40</td></tr>
    <tr><td headers="Asia  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Nepal</td>
<td headers="Asia  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">37.69</td>
<td headers="Asia  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">41.47</td>
<td headers="Asia  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">46.75</td>
<td headers="Asia  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">52.54</td>
<td headers="Asia  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">59.43</td>
<td headers="Asia  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">63.78</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" scope="colgroup" id="Europe">Europe</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Europe  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Montenegro</td>
<td headers="Europe  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">61.45</td>
<td headers="Europe  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">67.18</td>
<td headers="Europe  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">73.07</td>
<td headers="Europe  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">74.86</td>
<td headers="Europe  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">75.44</td>
<td headers="Europe  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">74.54</td></tr>
    <tr><td headers="Europe  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Finland</td>
<td headers="Europe  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">67.49</td>
<td headers="Europe  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">69.83</td>
<td headers="Europe  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">72.52</td>
<td headers="Europe  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">74.83</td>
<td headers="Europe  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">77.13</td>
<td headers="Europe  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">79.31</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" scope="colgroup" id="Oceania">Oceania</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Oceania  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">New Zealand</td>
<td headers="Oceania  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">70.26</td>
<td headers="Oceania  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">71.52</td>
<td headers="Oceania  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">72.22</td>
<td headers="Oceania  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">74.32</td>
<td headers="Oceania  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">77.55</td>
<td headers="Oceania  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">80.20</td></tr>
    <tr><td headers="Oceania  country" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Australia</td>
<td headers="Oceania  year1957" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">70.33</td>
<td headers="Oceania  year1967" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">71.10</td>
<td headers="Oceania  year1977" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">73.49</td>
<td headers="Oceania  year1987" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">76.32</td>
<td headers="Oceania  year1997" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">78.83</td>
<td headers="Oceania  year2007" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">81.23</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


### Color-Coding Values


::: {.cell}

```{.r .cell-code}
# Two colors from the Okabe Ito palette
color_palette <- c("#CC79A7", "#009E73")

selected_countries %>% 
  gt(groupname_col = 'continent') %>% 
  tab_header(
    title = 'Life Expectancies over time',
    subtitle = 'Data is courtesy of the Gapminder foundation'
  ) %>% 
  cols_label(.list = new_colnames) %>% 
  fmt_number(columns = where(is.numeric), decimals = 2) %>% 
  gt_theme_538() %>% 
  gt_color_rows(
    columns = year2007, 
    domain = c(30, 85),
    palette = color_palette
  )
```

::: {.cell-output-display}

```{=html}
<div id="mgxvyhgqxd" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Chivo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Chivo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Chivo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Cairo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#mgxvyhgqxd table {
  font-family: Cairo, system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#mgxvyhgqxd thead, #mgxvyhgqxd tbody, #mgxvyhgqxd tfoot, #mgxvyhgqxd tr, #mgxvyhgqxd td, #mgxvyhgqxd th {
  border-style: none;
}

#mgxvyhgqxd p {
  margin: 0;
  padding: 0;
}

#mgxvyhgqxd .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: 400;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 3px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#mgxvyhgqxd .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#mgxvyhgqxd .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#mgxvyhgqxd .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#mgxvyhgqxd .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#mgxvyhgqxd .gt_bottom_border {
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#mgxvyhgqxd .gt_col_headings {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #000000;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#mgxvyhgqxd .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#mgxvyhgqxd .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#mgxvyhgqxd .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#mgxvyhgqxd .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#mgxvyhgqxd .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #000000;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#mgxvyhgqxd .gt_spanner_row {
  border-bottom-style: hidden;
}

#mgxvyhgqxd .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#mgxvyhgqxd .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #FFFFFF;
  vertical-align: middle;
}

#mgxvyhgqxd .gt_from_md > :first-child {
  margin-top: 0;
}

#mgxvyhgqxd .gt_from_md > :last-child {
  margin-bottom: 0;
}

#mgxvyhgqxd .gt_row {
  padding-top: 3px;
  padding-bottom: 3px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#mgxvyhgqxd .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 0px;
  border-right-color: #FFFFFF;
  padding-left: 5px;
  padding-right: 5px;
}

#mgxvyhgqxd .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#mgxvyhgqxd .gt_row_group_first td {
  border-top-width: 2px;
}

#mgxvyhgqxd .gt_row_group_first th {
  border-top-width: 2px;
}

#mgxvyhgqxd .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#mgxvyhgqxd .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#mgxvyhgqxd .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#mgxvyhgqxd .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#mgxvyhgqxd .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#mgxvyhgqxd .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#mgxvyhgqxd .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#mgxvyhgqxd .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#mgxvyhgqxd .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#mgxvyhgqxd .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#mgxvyhgqxd .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#mgxvyhgqxd .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#mgxvyhgqxd .gt_sourcenote {
  font-size: 12px;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#mgxvyhgqxd .gt_left {
  text-align: left;
}

#mgxvyhgqxd .gt_center {
  text-align: center;
}

#mgxvyhgqxd .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#mgxvyhgqxd .gt_font_normal {
  font-weight: normal;
}

#mgxvyhgqxd .gt_font_bold {
  font-weight: bold;
}

#mgxvyhgqxd .gt_font_italic {
  font-style: italic;
}

#mgxvyhgqxd .gt_super {
  font-size: 65%;
}

#mgxvyhgqxd .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#mgxvyhgqxd .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#mgxvyhgqxd .gt_indent_1 {
  text-indent: 5px;
}

#mgxvyhgqxd .gt_indent_2 {
  text-indent: 10px;
}

#mgxvyhgqxd .gt_indent_3 {
  text-indent: 15px;
}

#mgxvyhgqxd .gt_indent_4 {
  text-indent: 20px;
}

#mgxvyhgqxd .gt_indent_5 {
  text-indent: 25px;
}

#mgxvyhgqxd .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#mgxvyhgqxd div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}

#mgxvyhgqxd tbody tr:last-child {
  border-bottom: 2px solid #ffffff00;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="7" class="gt_heading gt_title gt_font_normal" style="font-family: Chivo; font-weight: 700;">Life Expectancies over time</td>
    </tr>
    <tr class="gt_heading">
      <td colspan="7" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style="font-family: Chivo; font-weight: 300;">Data is courtesy of the Gapminder foundation</td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="country"></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1957">1957</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1967">1967</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1977">1977</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1987">1987</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1997">1997</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year2007">2007</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Africa">Africa</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Africa  country" class="gt_row gt_left">Morocco</td>
<td headers="Africa  year1957" class="gt_row gt_right">45.42</td>
<td headers="Africa  year1967" class="gt_row gt_right">50.34</td>
<td headers="Africa  year1977" class="gt_row gt_right">55.73</td>
<td headers="Africa  year1987" class="gt_row gt_right">62.68</td>
<td headers="Africa  year1997" class="gt_row gt_right">67.66</td>
<td headers="Africa  year2007" class="gt_row gt_right" style="background-color: #5F9880; color: #FFFFFF;">71.16</td></tr>
    <tr><td headers="Africa  country" class="gt_row gt_left">Sudan</td>
<td headers="Africa  year1957" class="gt_row gt_right">39.62</td>
<td headers="Africa  year1967" class="gt_row gt_right">42.86</td>
<td headers="Africa  year1977" class="gt_row gt_right">47.80</td>
<td headers="Africa  year1987" class="gt_row gt_right">51.74</td>
<td headers="Africa  year1997" class="gt_row gt_right">55.37</td>
<td headers="Africa  year2007" class="gt_row gt_right" style="background-color: #86928C; color: #FFFFFF;">58.56</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Americas">Americas</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Americas  country" class="gt_row gt_left">Guatemala</td>
<td headers="Americas  year1957" class="gt_row gt_right">44.14</td>
<td headers="Americas  year1967" class="gt_row gt_right">50.02</td>
<td headers="Americas  year1977" class="gt_row gt_right">56.03</td>
<td headers="Americas  year1987" class="gt_row gt_right">60.78</td>
<td headers="Americas  year1997" class="gt_row gt_right">66.32</td>
<td headers="Americas  year2007" class="gt_row gt_right" style="background-color: #629881; color: #FFFFFF;">70.26</td></tr>
    <tr><td headers="Americas  country" class="gt_row gt_left">Trinidad and Tobago</td>
<td headers="Americas  year1957" class="gt_row gt_right">61.80</td>
<td headers="Americas  year1967" class="gt_row gt_right">65.40</td>
<td headers="Americas  year1977" class="gt_row gt_right">68.30</td>
<td headers="Americas  year1987" class="gt_row gt_right">69.58</td>
<td headers="Americas  year1997" class="gt_row gt_right">69.47</td>
<td headers="Americas  year2007" class="gt_row gt_right" style="background-color: #649881; color: #FFFFFF;">69.82</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Asia">Asia</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Asia  country" class="gt_row gt_left">Sri Lanka</td>
<td headers="Asia  year1957" class="gt_row gt_right">61.46</td>
<td headers="Asia  year1967" class="gt_row gt_right">64.27</td>
<td headers="Asia  year1977" class="gt_row gt_right">65.95</td>
<td headers="Asia  year1987" class="gt_row gt_right">69.01</td>
<td headers="Asia  year1997" class="gt_row gt_right">70.46</td>
<td headers="Asia  year2007" class="gt_row gt_right" style="background-color: #5A997F; color: #FFFFFF;">72.40</td></tr>
    <tr><td headers="Asia  country" class="gt_row gt_left">Nepal</td>
<td headers="Asia  year1957" class="gt_row gt_right">37.69</td>
<td headers="Asia  year1967" class="gt_row gt_right">41.47</td>
<td headers="Asia  year1977" class="gt_row gt_right">46.75</td>
<td headers="Asia  year1987" class="gt_row gt_right">52.54</td>
<td headers="Asia  year1997" class="gt_row gt_right">59.43</td>
<td headers="Asia  year2007" class="gt_row gt_right" style="background-color: #779587; color: #FFFFFF;">63.78</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Europe">Europe</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Europe  country" class="gt_row gt_left">Montenegro</td>
<td headers="Europe  year1957" class="gt_row gt_right">61.45</td>
<td headers="Europe  year1967" class="gt_row gt_right">67.18</td>
<td headers="Europe  year1977" class="gt_row gt_right">73.07</td>
<td headers="Europe  year1987" class="gt_row gt_right">74.86</td>
<td headers="Europe  year1997" class="gt_row gt_right">75.44</td>
<td headers="Europe  year2007" class="gt_row gt_right" style="background-color: #529A7D; color: #FFFFFF;">74.54</td></tr>
    <tr><td headers="Europe  country" class="gt_row gt_left">Finland</td>
<td headers="Europe  year1957" class="gt_row gt_right">67.49</td>
<td headers="Europe  year1967" class="gt_row gt_right">69.83</td>
<td headers="Europe  year1977" class="gt_row gt_right">72.52</td>
<td headers="Europe  year1987" class="gt_row gt_right">74.83</td>
<td headers="Europe  year1997" class="gt_row gt_right">77.13</td>
<td headers="Europe  year2007" class="gt_row gt_right" style="background-color: #3B9C78; color: #FFFFFF;">79.31</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Oceania">Oceania</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Oceania  country" class="gt_row gt_left">New Zealand</td>
<td headers="Oceania  year1957" class="gt_row gt_right">70.26</td>
<td headers="Oceania  year1967" class="gt_row gt_right">71.52</td>
<td headers="Oceania  year1977" class="gt_row gt_right">72.22</td>
<td headers="Oceania  year1987" class="gt_row gt_right">74.32</td>
<td headers="Oceania  year1997" class="gt_row gt_right">77.55</td>
<td headers="Oceania  year2007" class="gt_row gt_right" style="background-color: #369C78; color: #FFFFFF;">80.20</td></tr>
    <tr><td headers="Oceania  country" class="gt_row gt_left">Australia</td>
<td headers="Oceania  year1957" class="gt_row gt_right">70.33</td>
<td headers="Oceania  year1967" class="gt_row gt_right">71.10</td>
<td headers="Oceania  year1977" class="gt_row gt_right">73.49</td>
<td headers="Oceania  year1987" class="gt_row gt_right">76.32</td>
<td headers="Oceania  year1997" class="gt_row gt_right">78.83</td>
<td headers="Oceania  year2007" class="gt_row gt_right" style="background-color: #2F9D77; color: #FFFFFF;">81.23</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


### Multiple Column Coloring


::: {.cell}

```{.r .cell-code}
selected_countries %>% 
  gt(groupname_col = 'continent') %>% 
  tab_header(
    title = 'Life Expectancies over time',
    subtitle = 'Data is courtesy of the Gapminder foundation'
  ) %>% 
  cols_label(.list = new_colnames) %>% 
  fmt_number(columns = where(is.numeric), decimals = 2) %>% 
  gt_theme_538() %>% 
  gt_color_rows(
    columns = c(year1957, year2007), 
    domain = c(30, 85),
    palette = color_palette
  )
```

::: {.cell-output-display}

```{=html}
<div id="xzoolwyixz" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Chivo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Chivo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Chivo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Cairo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#xzoolwyixz table {
  font-family: Cairo, system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#xzoolwyixz thead, #xzoolwyixz tbody, #xzoolwyixz tfoot, #xzoolwyixz tr, #xzoolwyixz td, #xzoolwyixz th {
  border-style: none;
}

#xzoolwyixz p {
  margin: 0;
  padding: 0;
}

#xzoolwyixz .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: 400;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 3px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#xzoolwyixz .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#xzoolwyixz .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#xzoolwyixz .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#xzoolwyixz .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#xzoolwyixz .gt_bottom_border {
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xzoolwyixz .gt_col_headings {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #000000;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#xzoolwyixz .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#xzoolwyixz .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#xzoolwyixz .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#xzoolwyixz .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#xzoolwyixz .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #000000;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#xzoolwyixz .gt_spanner_row {
  border-bottom-style: hidden;
}

#xzoolwyixz .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#xzoolwyixz .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #FFFFFF;
  vertical-align: middle;
}

#xzoolwyixz .gt_from_md > :first-child {
  margin-top: 0;
}

#xzoolwyixz .gt_from_md > :last-child {
  margin-bottom: 0;
}

#xzoolwyixz .gt_row {
  padding-top: 3px;
  padding-bottom: 3px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#xzoolwyixz .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 0px;
  border-right-color: #FFFFFF;
  padding-left: 5px;
  padding-right: 5px;
}

#xzoolwyixz .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#xzoolwyixz .gt_row_group_first td {
  border-top-width: 2px;
}

#xzoolwyixz .gt_row_group_first th {
  border-top-width: 2px;
}

#xzoolwyixz .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#xzoolwyixz .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#xzoolwyixz .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#xzoolwyixz .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xzoolwyixz .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#xzoolwyixz .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#xzoolwyixz .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#xzoolwyixz .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#xzoolwyixz .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#xzoolwyixz .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#xzoolwyixz .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#xzoolwyixz .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#xzoolwyixz .gt_sourcenote {
  font-size: 12px;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#xzoolwyixz .gt_left {
  text-align: left;
}

#xzoolwyixz .gt_center {
  text-align: center;
}

#xzoolwyixz .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#xzoolwyixz .gt_font_normal {
  font-weight: normal;
}

#xzoolwyixz .gt_font_bold {
  font-weight: bold;
}

#xzoolwyixz .gt_font_italic {
  font-style: italic;
}

#xzoolwyixz .gt_super {
  font-size: 65%;
}

#xzoolwyixz .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#xzoolwyixz .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#xzoolwyixz .gt_indent_1 {
  text-indent: 5px;
}

#xzoolwyixz .gt_indent_2 {
  text-indent: 10px;
}

#xzoolwyixz .gt_indent_3 {
  text-indent: 15px;
}

#xzoolwyixz .gt_indent_4 {
  text-indent: 20px;
}

#xzoolwyixz .gt_indent_5 {
  text-indent: 25px;
}

#xzoolwyixz .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#xzoolwyixz div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}

#xzoolwyixz tbody tr:last-child {
  border-bottom: 2px solid #ffffff00;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="7" class="gt_heading gt_title gt_font_normal" style="font-family: Chivo; font-weight: 700;">Life Expectancies over time</td>
    </tr>
    <tr class="gt_heading">
      <td colspan="7" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style="font-family: Chivo; font-weight: 300;">Data is courtesy of the Gapminder foundation</td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="country"></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1957">1957</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1967">1967</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1977">1977</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1987">1987</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year1997">1997</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="year2007">2007</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Africa">Africa</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Africa  country" class="gt_row gt_left">Morocco</td>
<td headers="Africa  year1957" class="gt_row gt_right" style="background-color: #A88898; color: #FFFFFF;">45.42</td>
<td headers="Africa  year1967" class="gt_row gt_right">50.34</td>
<td headers="Africa  year1977" class="gt_row gt_right">55.73</td>
<td headers="Africa  year1987" class="gt_row gt_right">62.68</td>
<td headers="Africa  year1997" class="gt_row gt_right">67.66</td>
<td headers="Africa  year2007" class="gt_row gt_right" style="background-color: #5F9880; color: #FFFFFF;">71.16</td></tr>
    <tr><td headers="Africa  country" class="gt_row gt_left">Sudan</td>
<td headers="Africa  year1957" class="gt_row gt_right" style="background-color: #B6839E; color: #FFFFFF;">39.62</td>
<td headers="Africa  year1967" class="gt_row gt_right">42.86</td>
<td headers="Africa  year1977" class="gt_row gt_right">47.80</td>
<td headers="Africa  year1987" class="gt_row gt_right">51.74</td>
<td headers="Africa  year1997" class="gt_row gt_right">55.37</td>
<td headers="Africa  year2007" class="gt_row gt_right" style="background-color: #86928C; color: #FFFFFF;">58.56</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Americas">Americas</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Americas  country" class="gt_row gt_left">Guatemala</td>
<td headers="Americas  year1957" class="gt_row gt_right" style="background-color: #AB879A; color: #FFFFFF;">44.14</td>
<td headers="Americas  year1967" class="gt_row gt_right">50.02</td>
<td headers="Americas  year1977" class="gt_row gt_right">56.03</td>
<td headers="Americas  year1987" class="gt_row gt_right">60.78</td>
<td headers="Americas  year1997" class="gt_row gt_right">66.32</td>
<td headers="Americas  year2007" class="gt_row gt_right" style="background-color: #629881; color: #FFFFFF;">70.26</td></tr>
    <tr><td headers="Americas  country" class="gt_row gt_left">Trinidad and Tobago</td>
<td headers="Americas  year1957" class="gt_row gt_right" style="background-color: #7D9389; color: #FFFFFF;">61.80</td>
<td headers="Americas  year1967" class="gt_row gt_right">65.40</td>
<td headers="Americas  year1977" class="gt_row gt_right">68.30</td>
<td headers="Americas  year1987" class="gt_row gt_right">69.58</td>
<td headers="Americas  year1997" class="gt_row gt_right">69.47</td>
<td headers="Americas  year2007" class="gt_row gt_right" style="background-color: #649881; color: #FFFFFF;">69.82</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Asia">Asia</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Asia  country" class="gt_row gt_left">Sri Lanka</td>
<td headers="Asia  year1957" class="gt_row gt_right" style="background-color: #7E9389; color: #FFFFFF;">61.46</td>
<td headers="Asia  year1967" class="gt_row gt_right">64.27</td>
<td headers="Asia  year1977" class="gt_row gt_right">65.95</td>
<td headers="Asia  year1987" class="gt_row gt_right">69.01</td>
<td headers="Asia  year1997" class="gt_row gt_right">70.46</td>
<td headers="Asia  year2007" class="gt_row gt_right" style="background-color: #5A997F; color: #FFFFFF;">72.40</td></tr>
    <tr><td headers="Asia  country" class="gt_row gt_left">Nepal</td>
<td headers="Asia  year1957" class="gt_row gt_right" style="background-color: #BA81A0; color: #FFFFFF;">37.69</td>
<td headers="Asia  year1967" class="gt_row gt_right">41.47</td>
<td headers="Asia  year1977" class="gt_row gt_right">46.75</td>
<td headers="Asia  year1987" class="gt_row gt_right">52.54</td>
<td headers="Asia  year1997" class="gt_row gt_right">59.43</td>
<td headers="Asia  year2007" class="gt_row gt_right" style="background-color: #779587; color: #FFFFFF;">63.78</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Europe">Europe</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Europe  country" class="gt_row gt_left">Montenegro</td>
<td headers="Europe  year1957" class="gt_row gt_right" style="background-color: #7E9389; color: #FFFFFF;">61.45</td>
<td headers="Europe  year1967" class="gt_row gt_right">67.18</td>
<td headers="Europe  year1977" class="gt_row gt_right">73.07</td>
<td headers="Europe  year1987" class="gt_row gt_right">74.86</td>
<td headers="Europe  year1997" class="gt_row gt_right">75.44</td>
<td headers="Europe  year2007" class="gt_row gt_right" style="background-color: #529A7D; color: #FFFFFF;">74.54</td></tr>
    <tr><td headers="Europe  country" class="gt_row gt_left">Finland</td>
<td headers="Europe  year1957" class="gt_row gt_right" style="background-color: #6B9784; color: #FFFFFF;">67.49</td>
<td headers="Europe  year1967" class="gt_row gt_right">69.83</td>
<td headers="Europe  year1977" class="gt_row gt_right">72.52</td>
<td headers="Europe  year1987" class="gt_row gt_right">74.83</td>
<td headers="Europe  year1997" class="gt_row gt_right">77.13</td>
<td headers="Europe  year2007" class="gt_row gt_right" style="background-color: #3B9C78; color: #FFFFFF;">79.31</td></tr>
    <tr class="gt_group_heading_row">
      <th colspan="7" class="gt_group_heading" style="border-bottom-width: 1px; border-bottom-style: solid; border-bottom-color: black;" scope="colgroup" id="Oceania">Oceania</th>
    </tr>
    <tr class="gt_row_group_first"><td headers="Oceania  country" class="gt_row gt_left">New Zealand</td>
<td headers="Oceania  year1957" class="gt_row gt_right" style="background-color: #629881; color: #FFFFFF;">70.26</td>
<td headers="Oceania  year1967" class="gt_row gt_right">71.52</td>
<td headers="Oceania  year1977" class="gt_row gt_right">72.22</td>
<td headers="Oceania  year1987" class="gt_row gt_right">74.32</td>
<td headers="Oceania  year1997" class="gt_row gt_right">77.55</td>
<td headers="Oceania  year2007" class="gt_row gt_right" style="background-color: #369C78; color: #FFFFFF;">80.20</td></tr>
    <tr><td headers="Oceania  country" class="gt_row gt_left">Australia</td>
<td headers="Oceania  year1957" class="gt_row gt_right" style="background-color: #629881; color: #FFFFFF;">70.33</td>
<td headers="Oceania  year1967" class="gt_row gt_right">71.10</td>
<td headers="Oceania  year1977" class="gt_row gt_right">73.49</td>
<td headers="Oceania  year1987" class="gt_row gt_right">76.32</td>
<td headers="Oceania  year1997" class="gt_row gt_right">78.83</td>
<td headers="Oceania  year2007" class="gt_row gt_right" style="background-color: #2F9D77; color: #FFFFFF;">81.23</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


## Part 6: Theme Gallery

### Available Themes


::: {.cell}

```{.r .cell-code}
# Try these themes
selected_countries %>% gt(...) %>%
  gt_theme_538()         # FiveThirtyEight style
  gt_theme_nytimes()     # New York Times style
  gt_theme_guardian()    # The Guardian style
  gt_theme_espn()        # ESPN style
  gt_theme_pff()         # Pro Football Focus style
  gt_theme_excel()       # Excel-like
  gt_theme_dark()        # Dark mode
```
:::


### Theme Comparison


::: {.cell}

```{.r .cell-code}
# Create simple table
simple_table <- tibble(
  province = c("Punjab", "Sindh", "KP", "Balochistan"),
  population = c(127.7, 55.7, 40.9, 14.9),
  area_sqkm = c(205345, 140914, 101741, 347190)
)

# FiveThirtyEight theme
simple_table %>%
  gt() %>%
  tab_header(title = "Pakistan Provinces") %>%
  gt_theme_538()
```

::: {.cell-output-display}

```{=html}
<div id="qnpamwcddd" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Chivo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Chivo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Chivo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Cairo:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#qnpamwcddd table {
  font-family: Cairo, system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#qnpamwcddd thead, #qnpamwcddd tbody, #qnpamwcddd tfoot, #qnpamwcddd tr, #qnpamwcddd td, #qnpamwcddd th {
  border-style: none;
}

#qnpamwcddd p {
  margin: 0;
  padding: 0;
}

#qnpamwcddd .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: 400;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 3px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#qnpamwcddd .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#qnpamwcddd .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#qnpamwcddd .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#qnpamwcddd .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#qnpamwcddd .gt_bottom_border {
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#qnpamwcddd .gt_col_headings {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #000000;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#qnpamwcddd .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#qnpamwcddd .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#qnpamwcddd .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#qnpamwcddd .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#qnpamwcddd .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #000000;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#qnpamwcddd .gt_spanner_row {
  border-bottom-style: hidden;
}

#qnpamwcddd .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#qnpamwcddd .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #000000;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #FFFFFF;
  vertical-align: middle;
}

#qnpamwcddd .gt_from_md > :first-child {
  margin-top: 0;
}

#qnpamwcddd .gt_from_md > :last-child {
  margin-bottom: 0;
}

#qnpamwcddd .gt_row {
  padding-top: 3px;
  padding-bottom: 3px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#qnpamwcddd .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 0px;
  border-right-color: #FFFFFF;
  padding-left: 5px;
  padding-right: 5px;
}

#qnpamwcddd .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#qnpamwcddd .gt_row_group_first td {
  border-top-width: 2px;
}

#qnpamwcddd .gt_row_group_first th {
  border-top-width: 2px;
}

#qnpamwcddd .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#qnpamwcddd .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#qnpamwcddd .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#qnpamwcddd .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#qnpamwcddd .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#qnpamwcddd .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#qnpamwcddd .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#qnpamwcddd .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#qnpamwcddd .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#qnpamwcddd .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#qnpamwcddd .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#qnpamwcddd .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#qnpamwcddd .gt_sourcenote {
  font-size: 12px;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#qnpamwcddd .gt_left {
  text-align: left;
}

#qnpamwcddd .gt_center {
  text-align: center;
}

#qnpamwcddd .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#qnpamwcddd .gt_font_normal {
  font-weight: normal;
}

#qnpamwcddd .gt_font_bold {
  font-weight: bold;
}

#qnpamwcddd .gt_font_italic {
  font-style: italic;
}

#qnpamwcddd .gt_super {
  font-size: 65%;
}

#qnpamwcddd .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#qnpamwcddd .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#qnpamwcddd .gt_indent_1 {
  text-indent: 5px;
}

#qnpamwcddd .gt_indent_2 {
  text-indent: 10px;
}

#qnpamwcddd .gt_indent_3 {
  text-indent: 15px;
}

#qnpamwcddd .gt_indent_4 {
  text-indent: 20px;
}

#qnpamwcddd .gt_indent_5 {
  text-indent: 25px;
}

#qnpamwcddd .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#qnpamwcddd div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}

#qnpamwcddd tbody tr:last-child {
  border-bottom: 2px solid #ffffff00;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="3" class="gt_heading gt_title gt_font_normal gt_bottom_border" style="font-family: Chivo; font-weight: 700;">Pakistan Provinces</td>
    </tr>
    
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="province">province</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="population">population</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="border-top-width: 0px; border-top-style: solid; border-top-color: black; font-family: Chivo; font-size: 14px; vertical-align: bottom; font-weight: 200; text-transform: uppercase;" scope="col" id="area_sqkm">area_sqkm</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="province" class="gt_row gt_left">Punjab</td>
<td headers="population" class="gt_row gt_right">127.7</td>
<td headers="area_sqkm" class="gt_row gt_right">205345</td></tr>
    <tr><td headers="province" class="gt_row gt_left">Sindh</td>
<td headers="population" class="gt_row gt_right">55.7</td>
<td headers="area_sqkm" class="gt_row gt_right">140914</td></tr>
    <tr><td headers="province" class="gt_row gt_left">KP</td>
<td headers="population" class="gt_row gt_right">40.9</td>
<td headers="area_sqkm" class="gt_row gt_right">101741</td></tr>
    <tr><td headers="province" class="gt_row gt_left">Balochistan</td>
<td headers="population" class="gt_row gt_right">14.9</td>
<td headers="area_sqkm" class="gt_row gt_right">347190</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


## Part 7: Formatting Numbers

### Number Formatting


::: {.cell}

```{.r .cell-code}
simple_table %>%
  gt() %>%
  fmt_number(
    columns = c(population, area_sqkm),
    decimals = 1,
    use_seps = TRUE
  ) %>%
  tab_header(title = "Formatted Numbers")
```

::: {.cell-output-display}

```{=html}
<div id="wepukfahsb" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>#wepukfahsb table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#wepukfahsb thead, #wepukfahsb tbody, #wepukfahsb tfoot, #wepukfahsb tr, #wepukfahsb td, #wepukfahsb th {
  border-style: none;
}

#wepukfahsb p {
  margin: 0;
  padding: 0;
}

#wepukfahsb .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#wepukfahsb .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#wepukfahsb .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#wepukfahsb .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#wepukfahsb .gt_heading {
  background-color: #FFFFFF;
  text-align: center;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#wepukfahsb .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#wepukfahsb .gt_col_headings {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#wepukfahsb .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#wepukfahsb .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#wepukfahsb .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#wepukfahsb .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#wepukfahsb .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#wepukfahsb .gt_spanner_row {
  border-bottom-style: hidden;
}

#wepukfahsb .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#wepukfahsb .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#wepukfahsb .gt_from_md > :first-child {
  margin-top: 0;
}

#wepukfahsb .gt_from_md > :last-child {
  margin-bottom: 0;
}

#wepukfahsb .gt_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#wepukfahsb .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#wepukfahsb .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#wepukfahsb .gt_row_group_first td {
  border-top-width: 2px;
}

#wepukfahsb .gt_row_group_first th {
  border-top-width: 2px;
}

#wepukfahsb .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#wepukfahsb .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#wepukfahsb .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#wepukfahsb .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#wepukfahsb .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#wepukfahsb .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#wepukfahsb .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#wepukfahsb .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#wepukfahsb .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#wepukfahsb .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#wepukfahsb .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#wepukfahsb .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#wepukfahsb .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#wepukfahsb .gt_left {
  text-align: left;
}

#wepukfahsb .gt_center {
  text-align: center;
}

#wepukfahsb .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#wepukfahsb .gt_font_normal {
  font-weight: normal;
}

#wepukfahsb .gt_font_bold {
  font-weight: bold;
}

#wepukfahsb .gt_font_italic {
  font-style: italic;
}

#wepukfahsb .gt_super {
  font-size: 65%;
}

#wepukfahsb .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#wepukfahsb .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#wepukfahsb .gt_indent_1 {
  text-indent: 5px;
}

#wepukfahsb .gt_indent_2 {
  text-indent: 10px;
}

#wepukfahsb .gt_indent_3 {
  text-indent: 15px;
}

#wepukfahsb .gt_indent_4 {
  text-indent: 20px;
}

#wepukfahsb .gt_indent_5 {
  text-indent: 25px;
}

#wepukfahsb .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#wepukfahsb div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="3" class="gt_heading gt_title gt_font_normal gt_bottom_border" style>Formatted Numbers</td>
    </tr>
    
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" scope="col" id="province">province</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="population">population</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="area_sqkm">area_sqkm</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="province" class="gt_row gt_left">Punjab</td>
<td headers="population" class="gt_row gt_right">127.7</td>
<td headers="area_sqkm" class="gt_row gt_right">205,345.0</td></tr>
    <tr><td headers="province" class="gt_row gt_left">Sindh</td>
<td headers="population" class="gt_row gt_right">55.7</td>
<td headers="area_sqkm" class="gt_row gt_right">140,914.0</td></tr>
    <tr><td headers="province" class="gt_row gt_left">KP</td>
<td headers="population" class="gt_row gt_right">40.9</td>
<td headers="area_sqkm" class="gt_row gt_right">101,741.0</td></tr>
    <tr><td headers="province" class="gt_row gt_left">Balochistan</td>
<td headers="population" class="gt_row gt_right">14.9</td>
<td headers="area_sqkm" class="gt_row gt_right">347,190.0</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


### Currency Formatting


::: {.cell}

```{.r .cell-code}
# Pakistan GDP data
gdp_data <- tibble(
  year = 2019:2023,
  gdp_billion_usd = c(278.2, 263.7, 346.8, 374.7, 341.5)
)

gdp_data %>%
  gt() %>%
  fmt_currency(
    columns = gdp_billion_usd,
    currency = "USD",
    decimals = 1
  ) %>%
  tab_header(
    title = "Pakistan GDP (Current USD)",
    subtitle = "2019-2023"
  ) %>%
  gt_theme_guardian()
```

::: {.cell-output-display}

```{=html}
<div id="vfqynrtgxf" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Noto+Sans:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#vfqynrtgxf table {
  font-family: 'Noto Sans', system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#vfqynrtgxf thead, #vfqynrtgxf tbody, #vfqynrtgxf tfoot, #vfqynrtgxf tr, #vfqynrtgxf td, #vfqynrtgxf th {
  border-style: none;
}

#vfqynrtgxf p {
  margin: 0;
  padding: 0;
}

#vfqynrtgxf .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #F6F6F6;
  width: auto;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #40C5FF;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 3px;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#vfqynrtgxf .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#vfqynrtgxf .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #F6F6F6;
  border-bottom-width: 0;
}

#vfqynrtgxf .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #F6F6F6;
  border-top-width: 0;
}

#vfqynrtgxf .gt_heading {
  background-color: #F6F6F6;
  text-align: left;
  border-bottom-color: #F6F6F6;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#vfqynrtgxf .gt_bottom_border {
  border-bottom-style: solid;
  border-bottom-width: 0px;
  border-bottom-color: #D3D3D3;
}

#vfqynrtgxf .gt_col_headings {
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #ECECEC;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #ECECEC;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#vfqynrtgxf .gt_col_heading {
  color: #333333;
  background-color: #F6F6F6;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#vfqynrtgxf .gt_column_spanner_outer {
  color: #333333;
  background-color: #F6F6F6;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#vfqynrtgxf .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#vfqynrtgxf .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#vfqynrtgxf .gt_column_spanner {
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #ECECEC;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#vfqynrtgxf .gt_spanner_row {
  border-bottom-style: hidden;
}

#vfqynrtgxf .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #F6F6F6;
  font-size: 100%;
  font-weight: bold;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #BEBEBE;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #BEBEBE;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#vfqynrtgxf .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #F6F6F6;
  font-size: 100%;
  font-weight: bold;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #BEBEBE;
  border-bottom-style: solid;
  border-bottom-width: 1px;
  border-bottom-color: #BEBEBE;
  vertical-align: middle;
}

#vfqynrtgxf .gt_from_md > :first-child {
  margin-top: 0;
}

#vfqynrtgxf .gt_from_md > :last-child {
  margin-bottom: 0;
}

#vfqynrtgxf .gt_row {
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: white;
  border-top-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#vfqynrtgxf .gt_stub {
  color: #333333;
  background-color: #F6F6F6;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#vfqynrtgxf .gt_stub_row_group {
  color: #333333;
  background-color: #F6F6F6;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#vfqynrtgxf .gt_row_group_first td {
  border-top-width: 1px;
}

#vfqynrtgxf .gt_row_group_first th {
  border-top-width: 1px;
}

#vfqynrtgxf .gt_summary_row {
  color: #333333;
  background-color: #F6F6F6;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#vfqynrtgxf .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#vfqynrtgxf .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#vfqynrtgxf .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#vfqynrtgxf .gt_grand_summary_row {
  color: #333333;
  background-color: #F6F6F6;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#vfqynrtgxf .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#vfqynrtgxf .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#vfqynrtgxf .gt_striped {
  background-color: #ECECEC;
}

#vfqynrtgxf .gt_table_body {
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 3px;
  border-bottom-color: #FFFFFF;
}

#vfqynrtgxf .gt_footnotes {
  color: #333333;
  background-color: #F6F6F6;
  border-bottom-style: none;
  border-bottom-width: 0px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#vfqynrtgxf .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#vfqynrtgxf .gt_sourcenotes {
  color: #333333;
  background-color: #F6F6F6;
  border-bottom-style: none;
  border-bottom-width: 0px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#vfqynrtgxf .gt_sourcenote {
  font-size: 12px;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#vfqynrtgxf .gt_left {
  text-align: left;
}

#vfqynrtgxf .gt_center {
  text-align: center;
}

#vfqynrtgxf .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#vfqynrtgxf .gt_font_normal {
  font-weight: normal;
}

#vfqynrtgxf .gt_font_bold {
  font-weight: bold;
}

#vfqynrtgxf .gt_font_italic {
  font-style: italic;
}

#vfqynrtgxf .gt_super {
  font-size: 65%;
}

#vfqynrtgxf .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#vfqynrtgxf .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#vfqynrtgxf .gt_indent_1 {
  text-indent: 5px;
}

#vfqynrtgxf .gt_indent_2 {
  text-indent: 10px;
}

#vfqynrtgxf .gt_indent_3 {
  text-indent: 15px;
}

#vfqynrtgxf .gt_indent_4 {
  text-indent: 20px;
}

#vfqynrtgxf .gt_indent_5 {
  text-indent: 25px;
}

#vfqynrtgxf .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#vfqynrtgxf div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="2" class="gt_heading gt_title gt_font_normal" style="color: #005689; font-size: 22px; font-weight: 700;">Pakistan GDP (Current USD)</td>
    </tr>
    <tr class="gt_heading">
      <td colspan="2" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style="color: #005689; font-size: 16px; font-weight: 700;">2019-2023</td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="year">year</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" scope="col" id="gdp_billion_usd">gdp_billion_usd</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="year" class="gt_row gt_right" style="border-top-width: 0px; border-top-style: solid; border-top-color: white;">2019</td>
<td headers="gdp_billion_usd" class="gt_row gt_right" style="border-top-width: 0px; border-top-style: solid; border-top-color: white;">$278.2</td></tr>
    <tr><td headers="year" class="gt_row gt_right gt_striped">2020</td>
<td headers="gdp_billion_usd" class="gt_row gt_right gt_striped">$263.7</td></tr>
    <tr><td headers="year" class="gt_row gt_right">2021</td>
<td headers="gdp_billion_usd" class="gt_row gt_right">$346.8</td></tr>
    <tr><td headers="year" class="gt_row gt_right gt_striped">2022</td>
<td headers="gdp_billion_usd" class="gt_row gt_right gt_striped">$374.7</td></tr>
    <tr><td headers="year" class="gt_row gt_right">2023</td>
<td headers="gdp_billion_usd" class="gt_row gt_right">$341.5</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


### Percentage Formatting


::: {.cell}

```{.r .cell-code}
# Literacy rates by province
literacy_data <- tibble(
  province = c("Punjab", "Sindh", "KP", "Balochistan"),
  literacy_rate = c(0.63, 0.57, 0.53, 0.44)
)

literacy_data %>%
  gt() %>%
  fmt_percent(
    columns = literacy_rate,
    decimals = 1
  ) %>%
  tab_header(title = "Provincial Literacy Rates") %>%
  gt_theme_nytimes()
```

::: {.cell-output-display}

```{=html}
<div id="aqpmjisaew" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Libre+Franklin:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#aqpmjisaew table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#aqpmjisaew thead, #aqpmjisaew tbody, #aqpmjisaew tfoot, #aqpmjisaew tr, #aqpmjisaew td, #aqpmjisaew th {
  border-style: none;
}

#aqpmjisaew p {
  margin: 0;
  padding: 0;
}

#aqpmjisaew .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#aqpmjisaew .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#aqpmjisaew .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#aqpmjisaew .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#aqpmjisaew .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#aqpmjisaew .gt_bottom_border {
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#aqpmjisaew .gt_col_headings {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#aqpmjisaew .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#aqpmjisaew .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#aqpmjisaew .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#aqpmjisaew .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#aqpmjisaew .gt_column_spanner {
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#aqpmjisaew .gt_spanner_row {
  border-bottom-style: hidden;
}

#aqpmjisaew .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#aqpmjisaew .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#aqpmjisaew .gt_from_md > :first-child {
  margin-top: 0;
}

#aqpmjisaew .gt_from_md > :last-child {
  margin-bottom: 0;
}

#aqpmjisaew .gt_row {
  padding-top: 7px;
  padding-bottom: 7px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#aqpmjisaew .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#aqpmjisaew .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#aqpmjisaew .gt_row_group_first td {
  border-top-width: 2px;
}

#aqpmjisaew .gt_row_group_first th {
  border-top-width: 2px;
}

#aqpmjisaew .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#aqpmjisaew .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#aqpmjisaew .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#aqpmjisaew .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#aqpmjisaew .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#aqpmjisaew .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#aqpmjisaew .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#aqpmjisaew .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#aqpmjisaew .gt_table_body {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #FFFFFF;
}

#aqpmjisaew .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#aqpmjisaew .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#aqpmjisaew .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#aqpmjisaew .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#aqpmjisaew .gt_left {
  text-align: left;
}

#aqpmjisaew .gt_center {
  text-align: center;
}

#aqpmjisaew .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#aqpmjisaew .gt_font_normal {
  font-weight: normal;
}

#aqpmjisaew .gt_font_bold {
  font-weight: bold;
}

#aqpmjisaew .gt_font_italic {
  font-style: italic;
}

#aqpmjisaew .gt_super {
  font-size: 65%;
}

#aqpmjisaew .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#aqpmjisaew .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#aqpmjisaew .gt_indent_1 {
  text-indent: 5px;
}

#aqpmjisaew .gt_indent_2 {
  text-indent: 10px;
}

#aqpmjisaew .gt_indent_3 {
  text-indent: 15px;
}

#aqpmjisaew .gt_indent_4 {
  text-indent: 20px;
}

#aqpmjisaew .gt_indent_5 {
  text-indent: 25px;
}

#aqpmjisaew .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#aqpmjisaew div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="2" class="gt_heading gt_title gt_font_normal gt_bottom_border" style="font-family: 'Libre Franklin'; font-weight: 800;">Provincial Literacy Rates</td>
    </tr>
    
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="province">province</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="literacy_rate">literacy_rate</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="province" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Punjab</td>
<td headers="literacy_rate" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">63.0%</td></tr>
    <tr><td headers="province" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Sindh</td>
<td headers="literacy_rate" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">57.0%</td></tr>
    <tr><td headers="province" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">KP</td>
<td headers="literacy_rate" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">53.0%</td></tr>
    <tr><td headers="province" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Balochistan</td>
<td headers="literacy_rate" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400;">44.0%</td></tr>
  </tbody>
  
</table>
</div>
```

:::
:::


## Part 8: Pakistani Context Examples

### Example 1: Education Infrastructure (Alif Ailaan)


::: {.cell}

```{.r .cell-code}
# Using Alif Ailaan data
alif_ailaan <- read_csv("data/Alifailan.csv")

# Top 10 districts by infrastructure score
alif_ailaan %>%
  slice_max(`infrastructure score`, n = 10) %>%
  select(
    District, 
    Province, 
    `infrastructure score`,
    Electricity,
    `Drinking water`
  ) %>%
  gt() %>%
  tab_header(
    title = "Top 10 Districts: Education Infrastructure",
    subtitle = "Alif Ailaan District Rankings 2016"
  ) %>%
  fmt_number(columns = where(is.numeric), decimals = 1) %>%
  gt_theme_guardian() %>%
  tab_source_note("Source: Alif Ailaan")
```
:::


### Example 2: Health Indicators Comparison


::: {.cell}

```{.r .cell-code}
# Simulated PDHS provincial data
pdhs_provincial <- tibble(
  Province = c("Punjab", "Sindh", "KP", "Balochistan"),
  `Modern FP (%)` = c(35.4, 26.4, 23.6, 18.3),
  `ANC 4+ (%)` = c(68.2, 55.3, 48.7, 35.8),
  `Institutional Delivery (%)` = c(82.4, 71.5, 65.2, 48.3),
  `Full Immunization (%)` = c(76.8, 63.4, 58.9, 42.5)
)

pdhs_provincial %>%
  gt() %>%
  tab_header(
    title = "Maternal and Child Health Indicators by Province",
    subtitle = "Pakistan DHS 2017-18"
  ) %>%
  fmt_number(columns = where(is.numeric), decimals = 1) %>%
  gt_theme_nytimes() %>%
  gt_color_rows(
    columns = where(is.numeric),
    domain = c(0, 100),
    palette = c("#d73027", "#fee08b", "#1a9850")
  ) %>%
  tab_source_note("Source: PDHS 2017-18")
```

::: {.cell-output-display}

```{=html}
<div id="cwwfbjrohs" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Libre+Franklin:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#cwwfbjrohs table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#cwwfbjrohs thead, #cwwfbjrohs tbody, #cwwfbjrohs tfoot, #cwwfbjrohs tr, #cwwfbjrohs td, #cwwfbjrohs th {
  border-style: none;
}

#cwwfbjrohs p {
  margin: 0;
  padding: 0;
}

#cwwfbjrohs .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#cwwfbjrohs .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#cwwfbjrohs .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#cwwfbjrohs .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#cwwfbjrohs .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#cwwfbjrohs .gt_bottom_border {
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#cwwfbjrohs .gt_col_headings {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#cwwfbjrohs .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#cwwfbjrohs .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#cwwfbjrohs .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#cwwfbjrohs .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#cwwfbjrohs .gt_column_spanner {
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#cwwfbjrohs .gt_spanner_row {
  border-bottom-style: hidden;
}

#cwwfbjrohs .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#cwwfbjrohs .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#cwwfbjrohs .gt_from_md > :first-child {
  margin-top: 0;
}

#cwwfbjrohs .gt_from_md > :last-child {
  margin-bottom: 0;
}

#cwwfbjrohs .gt_row {
  padding-top: 7px;
  padding-bottom: 7px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#cwwfbjrohs .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#cwwfbjrohs .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#cwwfbjrohs .gt_row_group_first td {
  border-top-width: 2px;
}

#cwwfbjrohs .gt_row_group_first th {
  border-top-width: 2px;
}

#cwwfbjrohs .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#cwwfbjrohs .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#cwwfbjrohs .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#cwwfbjrohs .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#cwwfbjrohs .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#cwwfbjrohs .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#cwwfbjrohs .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#cwwfbjrohs .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#cwwfbjrohs .gt_table_body {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #FFFFFF;
}

#cwwfbjrohs .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#cwwfbjrohs .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#cwwfbjrohs .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#cwwfbjrohs .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#cwwfbjrohs .gt_left {
  text-align: left;
}

#cwwfbjrohs .gt_center {
  text-align: center;
}

#cwwfbjrohs .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#cwwfbjrohs .gt_font_normal {
  font-weight: normal;
}

#cwwfbjrohs .gt_font_bold {
  font-weight: bold;
}

#cwwfbjrohs .gt_font_italic {
  font-style: italic;
}

#cwwfbjrohs .gt_super {
  font-size: 65%;
}

#cwwfbjrohs .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#cwwfbjrohs .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#cwwfbjrohs .gt_indent_1 {
  text-indent: 5px;
}

#cwwfbjrohs .gt_indent_2 {
  text-indent: 10px;
}

#cwwfbjrohs .gt_indent_3 {
  text-indent: 15px;
}

#cwwfbjrohs .gt_indent_4 {
  text-indent: 20px;
}

#cwwfbjrohs .gt_indent_5 {
  text-indent: 25px;
}

#cwwfbjrohs .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#cwwfbjrohs div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_heading">
      <td colspan="5" class="gt_heading gt_title gt_font_normal" style="font-family: 'Libre Franklin'; font-weight: 800;">Maternal and Child Health Indicators by Province</td>
    </tr>
    <tr class="gt_heading">
      <td colspan="5" class="gt_heading gt_subtitle gt_font_normal gt_bottom_border" style>Pakistan DHS 2017-18</td>
    </tr>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="Province">Province</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="Modern-FP-(%)">Modern FP (%)</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="ANC-4+-(%)">ANC 4+ (%)</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="Institutional-Delivery-(%)">Institutional Delivery (%)</th>
      <th class="gt_col_heading gt_columns_bottom_border gt_right" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="Full-Immunization-(%)">Full Immunization (%)</th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="Province" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Punjab</td>
<td headers="Modern FP (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #F7B26C;">35.4</td>
<td headers="ANC 4+ (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #B7C775;">68.2</td>
<td headers="Institutional Delivery (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #7DB264;">82.4</td>
<td headers="Full Immunization (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #95BB6B;">76.8</td></tr>
    <tr><td headers="Province" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Sindh</td>
<td headers="Modern FP (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #F19559;">26.4</td>
<td headers="ANC 4+ (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #E9D984;">55.3</td>
<td headers="Institutional Delivery (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #AAC271;">71.5</td>
<td headers="Full Immunization (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #CACE7B;">63.4</td></tr>
    <tr><td headers="Province" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">KP</td>
<td headers="Modern FP (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #EF8C54;">23.6</td>
<td headers="ANC 4+ (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #FEDC88;">48.7</td>
<td headers="Institutional Delivery (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #C3CB78;">65.2</td>
<td headers="Full Immunization (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #DBD480;">58.9</td></tr>
    <tr><td headers="Province" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">Balochistan</td>
<td headers="Modern FP (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #FFFFFF; background-color: #EA7A49;">18.3</td>
<td headers="ANC 4+ (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #F8B36D;">35.8</td>
<td headers="Institutional Delivery (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #FDDB87;">48.3</td>
<td headers="Full Immunization (%)" class="gt_row gt_right" style="font-family: 'Source Sans Pro'; font-weight: 400; color: #000000; background-color: #FBC87B;">42.5</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_sourcenotes">
      <td class="gt_sourcenote" colspan="5">Source: PDHS 2017-18</td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


## Part 9: Exporting Tables

### Save as Image


::: {.cell}

```{.r .cell-code}
# Create table
my_table <- simple_table %>%
  gt() %>%
  gt_theme_nytimes()

# Save as PNG
gtsave(my_table, "pakistan_provinces.png")

# Save as PDF
gtsave(my_table, "pakistan_provinces.pdf")
```
:::


### Export to Word


::: {.cell}

```{.r .cell-code}
# In R Markdown or Quarto
# Just render to Word format
# Tables automatically included!

# Or use flextable for direct Word export
library(flextable)
simple_table %>%
  flextable() %>%
  save_as_docx(path = "table.docx")
```
:::


## Common Patterns

### Pattern 1: Summary Statistics Table


::: {.cell}

```{.r .cell-code}
data %>%
  select(relevant_vars) %>%
  tbl_summary(by = grouping_var) %>%
  add_p() %>%
  add_overall() %>%
  as_gt() %>%
  gt_theme_nytimes()
```
:::


### Pattern 2: Cross-Tab with Test


::: {.cell}

```{.r .cell-code}
data %>%
  tbl_cross(
    row = var1,
    col = var2,
    percent = "cell"
  ) %>%
  add_p() %>%
  as_gt() %>%
  tab_header(title = "Your Title")
```
:::


### Pattern 3: Custom gt Table


::: {.cell}

```{.r .cell-code}
data %>%
  gt() %>%
  tab_header(title = "Title", subtitle = "Subtitle") %>%
  fmt_number(columns = numeric_cols, decimals = 1) %>%
  gt_theme_guardian() %>%
  tab_source_note("Source: Your Source")
```
:::


## Practice Exercises

### Exercise 11.1: Summary Table

Using the `mtcars` dataset, create a summary table comparing cars by number of cylinders (4, 6, 8). Include:
- Mean MPG
- Mean horsepower  
- Mean weight
- Statistical tests

<details>
<summary>Click for Solution</summary>


::: {.cell}

```{.r .cell-code}
mtcars %>%
  select(cyl, mpg, hp, wt) %>%
  mutate(cyl = factor(cyl)) %>%
  tbl_summary(
    by = cyl,
    statistic = all_continuous() ~ "{mean} ({sd})"
  ) %>%
  add_p() %>%
  as_gt() %>%
  gt_theme_nytimes()
```

::: {.cell-output-display}

```{=html}
<div id="taeessidjj" style="padding-left:0px;padding-right:0px;padding-top:10px;padding-bottom:10px;overflow-x:auto;overflow-y:auto;width:auto;height:auto;">
<style>@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Libre+Franklin:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Source+Sans+Pro:ital,wght@0,100;0,200;0,300;0,400;0,500;0,600;0,700;0,800;0,900;1,100;1,200;1,300;1,400;1,500;1,600;1,700;1,800;1,900&display=swap");
#taeessidjj table {
  font-family: system-ui, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif, 'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

#taeessidjj thead, #taeessidjj tbody, #taeessidjj tfoot, #taeessidjj tr, #taeessidjj td, #taeessidjj th {
  border-style: none;
}

#taeessidjj p {
  margin: 0;
  padding: 0;
}

#taeessidjj .gt_table {
  display: table;
  border-collapse: collapse;
  line-height: normal;
  margin-left: auto;
  margin-right: auto;
  color: #333333;
  font-size: 16px;
  font-weight: normal;
  font-style: normal;
  background-color: #FFFFFF;
  width: auto;
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #A8A8A8;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #A8A8A8;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
}

#taeessidjj .gt_caption {
  padding-top: 4px;
  padding-bottom: 4px;
}

#taeessidjj .gt_title {
  color: #333333;
  font-size: 125%;
  font-weight: initial;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-color: #FFFFFF;
  border-bottom-width: 0;
}

#taeessidjj .gt_subtitle {
  color: #333333;
  font-size: 85%;
  font-weight: initial;
  padding-top: 3px;
  padding-bottom: 5px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-color: #FFFFFF;
  border-top-width: 0;
}

#taeessidjj .gt_heading {
  background-color: #FFFFFF;
  text-align: left;
  border-bottom-color: #FFFFFF;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#taeessidjj .gt_bottom_border {
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#taeessidjj .gt_col_headings {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
}

#taeessidjj .gt_col_heading {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 6px;
  padding-left: 5px;
  padding-right: 5px;
  overflow-x: hidden;
}

#taeessidjj .gt_column_spanner_outer {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 12px;
  font-weight: normal;
  text-transform: inherit;
  padding-top: 0;
  padding-bottom: 0;
  padding-left: 4px;
  padding-right: 4px;
}

#taeessidjj .gt_column_spanner_outer:first-child {
  padding-left: 0;
}

#taeessidjj .gt_column_spanner_outer:last-child {
  padding-right: 0;
}

#taeessidjj .gt_column_spanner {
  border-bottom-style: none;
  border-bottom-width: 1px;
  border-bottom-color: #334422;
  vertical-align: bottom;
  padding-top: 5px;
  padding-bottom: 5px;
  overflow-x: hidden;
  display: inline-block;
  width: 100%;
}

#taeessidjj .gt_spanner_row {
  border-bottom-style: hidden;
}

#taeessidjj .gt_group_heading {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  text-align: left;
}

#taeessidjj .gt_empty_group_heading {
  padding: 0.5px;
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  border-top-style: solid;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  vertical-align: middle;
}

#taeessidjj .gt_from_md > :first-child {
  margin-top: 0;
}

#taeessidjj .gt_from_md > :last-child {
  margin-bottom: 0;
}

#taeessidjj .gt_row {
  padding-top: 7px;
  padding-bottom: 7px;
  padding-left: 5px;
  padding-right: 5px;
  margin: 10px;
  border-top-style: solid;
  border-top-width: 1px;
  border-top-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 1px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 1px;
  border-right-color: #D3D3D3;
  vertical-align: middle;
  overflow-x: hidden;
}

#taeessidjj .gt_stub {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
}

#taeessidjj .gt_stub_row_group {
  color: #333333;
  background-color: #FFFFFF;
  font-size: 100%;
  font-weight: initial;
  text-transform: inherit;
  border-right-style: solid;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
  padding-left: 5px;
  padding-right: 5px;
  vertical-align: top;
}

#taeessidjj .gt_row_group_first td {
  border-top-width: 2px;
}

#taeessidjj .gt_row_group_first th {
  border-top-width: 2px;
}

#taeessidjj .gt_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#taeessidjj .gt_first_summary_row {
  border-top-style: solid;
  border-top-color: #D3D3D3;
}

#taeessidjj .gt_first_summary_row.thick {
  border-top-width: 2px;
}

#taeessidjj .gt_last_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
}

#taeessidjj .gt_grand_summary_row {
  color: #333333;
  background-color: #FFFFFF;
  text-transform: inherit;
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
}

#taeessidjj .gt_first_grand_summary_row {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-top-style: double;
  border-top-width: 6px;
  border-top-color: #D3D3D3;
}

#taeessidjj .gt_last_grand_summary_row_top {
  padding-top: 8px;
  padding-bottom: 8px;
  padding-left: 5px;
  padding-right: 5px;
  border-bottom-style: double;
  border-bottom-width: 6px;
  border-bottom-color: #D3D3D3;
}

#taeessidjj .gt_striped {
  background-color: rgba(128, 128, 128, 0.05);
}

#taeessidjj .gt_table_body {
  border-top-style: none;
  border-top-width: 2px;
  border-top-color: #D3D3D3;
  border-bottom-style: solid;
  border-bottom-width: 2px;
  border-bottom-color: #FFFFFF;
}

#taeessidjj .gt_footnotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#taeessidjj .gt_footnote {
  margin: 0px;
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#taeessidjj .gt_sourcenotes {
  color: #333333;
  background-color: #FFFFFF;
  border-bottom-style: none;
  border-bottom-width: 2px;
  border-bottom-color: #D3D3D3;
  border-left-style: none;
  border-left-width: 2px;
  border-left-color: #D3D3D3;
  border-right-style: none;
  border-right-width: 2px;
  border-right-color: #D3D3D3;
}

#taeessidjj .gt_sourcenote {
  font-size: 90%;
  padding-top: 4px;
  padding-bottom: 4px;
  padding-left: 5px;
  padding-right: 5px;
}

#taeessidjj .gt_left {
  text-align: left;
}

#taeessidjj .gt_center {
  text-align: center;
}

#taeessidjj .gt_right {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

#taeessidjj .gt_font_normal {
  font-weight: normal;
}

#taeessidjj .gt_font_bold {
  font-weight: bold;
}

#taeessidjj .gt_font_italic {
  font-style: italic;
}

#taeessidjj .gt_super {
  font-size: 65%;
}

#taeessidjj .gt_footnote_marks {
  font-size: 75%;
  vertical-align: 0.4em;
  position: initial;
}

#taeessidjj .gt_asterisk {
  font-size: 100%;
  vertical-align: 0;
}

#taeessidjj .gt_indent_1 {
  text-indent: 5px;
}

#taeessidjj .gt_indent_2 {
  text-indent: 10px;
}

#taeessidjj .gt_indent_3 {
  text-indent: 15px;
}

#taeessidjj .gt_indent_4 {
  text-indent: 20px;
}

#taeessidjj .gt_indent_5 {
  text-indent: 25px;
}

#taeessidjj .katex-display {
  display: inline-flex !important;
  margin-bottom: 0.75em !important;
}

#taeessidjj div.Reactable > div.rt-table > div.rt-thead > div.rt-tr.rt-tr-group-header > div.rt-th-group:after {
  height: 0px !important;
}
</style>
<table class="gt_table" data-quarto-disable-processing="false" data-quarto-bootstrap="false">
  <thead>
    <tr class="gt_col_headings">
      <th class="gt_col_heading gt_columns_bottom_border gt_left" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="label"><span data-qmd-base64="KipDaGFyYWN0ZXJpc3RpYyoq"><span class='gt_from_md'><strong>Characteristic</strong></span></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="stat_1"><span data-qmd-base64="Kio0KiogIApOID0gMTE="><span class='gt_from_md'><strong>4</strong><br />
N = 11</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="stat_2"><span data-qmd-base64="Kio2KiogIApOID0gNw=="><span class='gt_from_md'><strong>6</strong><br />
N = 7</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="stat_3"><span data-qmd-base64="Kio4KiogIApOID0gMTQ="><span class='gt_from_md'><strong>8</strong><br />
N = 14</span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span></th>
      <th class="gt_col_heading gt_columns_bottom_border gt_center" rowspan="1" colspan="1" style="color: #A9A9A9; font-family: 'Source Sans Pro'; text-transform: uppercase;" scope="col" id="p.value"><span data-qmd-base64="KipwLXZhbHVlKio="><span class='gt_from_md'><strong>p-value</strong></span></span><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>2</sup></span></th>
    </tr>
  </thead>
  <tbody class="gt_table_body">
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">mpg</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">26.7 (4.5)</td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">19.7 (1.5)</td>
<td headers="stat_3" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">15.1 (2.6)</td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">hp</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">83 (21)</td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">122 (24)</td>
<td headers="stat_3" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">209 (51)</td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><0.001</td></tr>
    <tr><td headers="label" class="gt_row gt_left" style="font-family: 'Source Sans Pro'; font-weight: 400;">wt</td>
<td headers="stat_1" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">2.29 (0.57)</td>
<td headers="stat_2" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">3.12 (0.36)</td>
<td headers="stat_3" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;">4.00 (0.76)</td>
<td headers="p.value" class="gt_row gt_center" style="font-family: 'Source Sans Pro'; font-weight: 400;"><0.001</td></tr>
  </tbody>
  <tfoot>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="5"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>1</sup></span> <span data-qmd-base64="TWVhbiAoU0Qp"><span class='gt_from_md'>Mean (SD)</span></span></td>
    </tr>
    <tr class="gt_footnotes">
      <td class="gt_footnote" colspan="5"><span class="gt_footnote_marks" style="white-space:nowrap;font-style:italic;font-weight:normal;line-height:0;"><sup>2</sup></span> <span data-qmd-base64="S3J1c2thbC1XYWxsaXMgcmFuayBzdW0gdGVzdA=="><span class='gt_from_md'>Kruskal-Wallis rank sum test</span></span></td>
    </tr>
  </tfoot>
</table>
</div>
```

:::
:::


</details>

### Exercise 11.2: Pakistani Provinces Table

Create a table showing:
- Province names
- Population (millions)
- Area (sq km)
- Population density

Apply professional theme and formatting.

### Exercise 11.3: Cross-Tabulation

Create a cross-tabulation exploring the relationship between education level and employment status. Add statistical test.

## Chapter Summary

::: {.callout-note}
## Key Takeaways

**gtsummary:**
- Quick summary statistics with `tbl_summary()`
- Cross-tabulations with `tbl_cross()`
- Automatic statistical tests with `add_p()`
- Easy grouping and customization

**gt:**
- Complete control over table appearance
- Multiple professional themes
- Number formatting (currency, percent, etc.)
- Color coding for emphasis
- Headers, footers, and source notes

**Best Practices:**
- Use themes for consistency
- Format numbers appropriately
- Add clear titles and sources
- Color-code for quick insights
- Export in multiple formats
:::

## Quick Reference

### Essential Functions

```r
# gtsummary
tbl_summary(by = var)
tbl_cross(row = var1, col = var2)
add_p()
add_overall()

# gt
gt(data)
tab_header(title = "...", subtitle = "...")
fmt_number(columns = vars, decimals = 2)
fmt_percent(columns = vars)
fmt_currency(columns = vars)
gt_theme_nytimes()
gt_color_rows(columns = vars, palette = colors)
tab_source_note("Source: ...")
```

## Further Resources

- [gt Package Website](https://gt.rstudio.com/)
- [gtsummary Documentation](https://www.danieldsjoberg.com/gtsummary/)
- [gtExtras Gallery](https://jthomasmock.github.io/gtExtras/)
- [R for Data Science - Tables](https://r4ds.had.co.nz/)

---

**Next Chapter**: [Maps and Spatial Data](#sec-maps-spatial-data)

**Previous Chapter**: [Advanced Visualization](#sec-advanced-visualization)

