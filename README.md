# SkillEcted Product Sales Dashboard

Enterprise technical documentation and repository guide for the **SkillEcted Product Sales Dashboard** (`January 1, 2014 – December 30, 2017`). This repository packages the Power BI Project (`.pbip`), semantic model contract, DAX governance standards, UX remediation backlog, and operational runbook aligned to a **10+ years Principal BI standard**.

## Live Dashboard

* **Power BI Interactive Report:** [View SkillEcted Product Sales Dashboard](https://app.powerbi.com/view?r=eyJrIjoiOTk2ZTQ1ZGMtNjBkYy00MjViLWI0NmMtYmFkYmNlZjdkNTVjIiwidCI6IjRjM2U4NGM3LTc5NTMtNGIwZS1hMTJmLWI4NDRjYWQzNzBjYiJ9)

> **Governance Note:** This link uses **Publish to Web** for public portfolio/demo viewing. For confidential or client-facing production data, distribute via a secure **Power BI Workspace App** with Row-Level Security (RLS).

## 1. Executive Summary & Business Scope

* **Domain:** AdventureWorks-style discrete product sales analytics.

* **Reporting Period:** `2014-01-01` through `2017-12-30`.

* **Target Personas:**

  * **Commercial Leadership:** Macro-KPI pacing, regional revenue mix, and YoY growth.

  * **Category & Product Managers:** SKU mix, pricing discipline, and top-customer concentration.

  * **BI Platform Owners & Data Engineers:** Star-schema health, query folding, RLS, and ALM.

### Baseline Unfiltered KPI Snapshot

| KPI Card | Baseline Value | Reconciled Status / Action | 
| ----- | ----- | ----- | 
| **Order Quantity** | `91K` | Reconciled (`91,438` units) — core volume anchor. | 
| **Sales Amount** | `29.31M` | Reconciled (`$29,314,923.48`) — primary revenue anchor. | 
| **Tax Amount** | `2.34M` | Reconciled (`$2,342,861.12`) — regional tax total. | 
| **Legacy 4th Card (`Sum of...`)** | `29.31M` | **P0 Defect:** Duplicate of `SalesAmount`; replace with `[Net Sales]` or `[Gross Margin %]`. | 

## 2. Report Pages & Visual Inventory

1. **Page 1 — Product Sales Dashboard (Executive Overview)**

   * KPI strip, `Count of Country by Country` map, `Month Wise Sales Report` line chart, `Most Selling Products` (pie → convert to horizontal bar), and `Top 10 Customers` (discrete line → convert to ranked horizontal bar).

2. **Page 2 — Year & Month Sales (MTD Sales Analysis)**

   * Unified **SkillEcted** navigation banner, month-over-month trend canvas, and `YTD` comparisons (replacing implicit `SUM(UnitPrice)`).

3. **Page 3 — Quarterly & YoY Sales (Comparative Analysis)**

   * Year & Quarter comparisons, `LY` variance visuals, and quarterly breakdown (funnel → convert to clustered column). Fix `Dashbord` typo to `Dashboard`.

**Global Slicers:** `Category` (dropdown), `Product Name` (searchable multi-select), `Date` (continuous slider `2014–2017`), and left-rail `Month` buttons.

## 3. Data Model & Star Schema (As-Built)

The active semantic model uses a **star schema** with `Sales3` as the central fact table and single-direction `1:*` relationships from surrounding dimensions.

```
Territories (1) ──────┐
Customer1   (1) ──────┼──▶ (*) Sales3
Product2    (1) ──────┤
Calendar    (1) ──────┤   [Primary Date Table — KEEP]
custom_table(1) ──────┤   [Redundant — DEPRECATE]
DateTable   (1) ──────┘   [Redundant — DEPRECATE]

```

### Schema Cleanup Actions

* **Consolidate Date Tables:** Move `Day Name` from `custom_table` into `Calendar`, mark `Calendar` as the official **Date Table**, and delete `custom_table` and `DateTable`.

* **Standardize Table Names:** Rename `Sales3` → `FactSales`, `Customer1` → `DimCustomer`, `Product2` → `DimProduct`, `Territories` → `DimGeography`.

* **Disable Auto-Sum (`Σ`):** Set **Don't summarize** on `PromotionKey`, `SalesOrderLineNumber`, `DaysToManufacture`, `DateKey`, `MonthNum`, and `FiscalMonthNum`.

* **Remove Fact Redundancy:** Drop `Day Name` from `Sales3` once migrated to `Calendar`.

## 4. Governed DAX Measure Layer

Implicit column summarization in visual wells is prohibited. All metrics are authored as explicit DAX measures:

```
[Total Sales]     = SUM( FactSales[SalesAmount] )
[Order Qty]       = SUM( FactSales[OrderQuantity] )
[Tax Amt]         = SUM( FactSales[TaxAmt] )
[Avg Unit Price]  = AVERAGE( FactSales[UnitPrice] )   // Replaces additive-trap SUM(UnitPrice)
[Net Sales]       = [Total Sales] - [Tax Amt]
[Gross Margin %]  = DIVIDE( [Total Sales] - SUM( FactSales[TotalProductCost] ), [Total Sales], 0 )
[YTD Sales]       = TOTALYTD( [Total Sales], DimDate[Date] )
[LY Sales]        = CALCULATE( [Total Sales], SAMEPERIODLASTYEAR( DimDate[Date] ) )
[YoY Growth %]    = DIVIDE( [Total Sales] - [LY Sales], [LY Sales], 0 )

```

### Critical Fix: `Top 10 Customers` Scale Audit

The legacy visual displayed `1.58bn–1.88bn` despite total dataset sales of `29.31M`. Bind strictly to `[Total Sales]` and rank using:

```
Customer Rank =
RANKX(
    ALLSELECTED( DimCustomer[CustomerName] ),
    [Total Sales],
    ,
    DESC,
    Dense
)

```

## 5. Prioritized Remediation Backlog

| Priority | Issue | Action | 
| ----- | ----- | ----- | 
| **P0** | Duplicate 4th KPI card (`29.31M`) | Replace with `[Net Sales]` or `[Gross Margin %]`. | 
| **P0** | Additive-trap `SUM(UnitPrice)` on Pages 2 & 3 | Replace with `[Avg Unit Price]` or `[Total Sales]`. | 
| **P0** | `Top 10 Customers` scale mismatch (`bn` vs `M`) | Rebind to `[Total Sales]` with `TOPN` / `RANKX`. | 
| **P1** | Suboptimal chart types & label truncation | Convert Pie, Customer Line, and Quarterly Funnel to Bar/Column visuals; fix `Dashbord` typo. | 
| **P2** | Public `Publish to Web` URL | Retire unauthenticated embed link; deploy via secure Power BI App with RLS. | 

## 6. Security, ALM & Deployment

* **Access Control:** Distributed via **Power BI Workspace Apps** with RBAC (`Admin`, `Member`, `Contributor`, `Viewer`).

* **Row-Level Security (RLS):** Territory roles on `DimGeography` (`North America`, `Europe`, `Pacific`) plus dynamic UPN filtering where required.

* **Version Control:** Store report artifacts in Power BI Project (`.pbip`) format committed to Git with `Dev → Test/UAT → Prod` deployment pipelines.

* **Refresh & SLA:** Daily scheduled refresh (`04:00 UTC`), failure alerting enabled, and cold-cache page render target **< 2.5 seconds** (Performance Analyzer verified).

## 7. Pre-Release Checklist

* [ ] Unified **SkillEcted** branding verified across all pages, tooltips, and navigation buttons.

* [ ] `Calendar` consolidated as the single marked Date Table (`custom_table` and `DateTable` removed).

* [ ] `Order Qty` (`91,438`), `Sales Amount` (`$29,314,923.48`), and `Tax Amount` (`$2,342,861.12`) tie out to source SQL.

* [ ] Zero `SUM(UnitPrice)` or auto-summed surrogate keys remain on report canvases.

* [ ] RLS roles tested and unauthenticated `Publish to Web` links disabled.

*Maintained by Mangesh Nilkanth Sambare — Data Science Trainer, SkillEcted.*
