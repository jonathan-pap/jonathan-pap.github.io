# DAX queries for Fabric apps: start with the query behind each Power BI visual

You've been writing DAX queries for years without typing one. Every visual on a report page sends a DAX query to the model when it draws, and Power BI writes it for you.

In a Fabric app there's no visual to do that. Each card, chart and table gets its data from a query that you (or an AI agent) write. So the quickest way in is to look at what Power BI sends, and then write the app's version.

I opened the [visuals example](https://github.com/goldlayerdata/gold-layer-examples/tree/main/examples/visuals) from our examples repo in Power BI Desktop, recorded the queries it sent while drawing 17 pages of visuals, and wrote and ran app versions of the common ones against the same Contoso model. All numbers below come from those runs.

## What Power BI sends for a table

Here's what Desktop sent for a table with categories, Revenue, Margin and Margin %, sorted by Revenue:

```dax
DEFINE
    VAR __DS0Core =
        SUMMARIZECOLUMNS (
            ROLLUPADDISSUBTOTAL ( 'product'[CategoryName], "IsGrandTotalRowTotal" ),
            "Revenue", 'sales'[Revenue],
            "Margin", 'sales'[Margin],
            "Margin__", 'sales'[Margin %]
        )
    VAR __DS0PrimaryWindowed =
        TOPN ( 502, __DS0Core, [IsGrandTotalRowTotal], 0, [Revenue], 0, 'product'[CategoryName], 1 )
EVALUATE
    __DS0PrimaryWindowed
ORDER BY
    [IsGrandTotalRowTotal] DESC, [Revenue] DESC, 'product'[CategoryName]
```

It looks busy, but most list visuals have the same four parts:

- **`SUMMARIZECOLUMNS`** builds the table: one row per category, one column per measure. It's what a visual's field wells turn into.
- **`ROLLUPADDISSUBTOTAL`** adds the total row, with a TRUE/FALSE column that says which row is the total.
- **`TOPN ( 502, … )`** caps the rows. A table visual asks for 502 rows and loads more as you scroll.
- **`ORDER BY`** sorts the result: total first, then Revenue from high to low.

Every visual that returns a list had a cap. Single values (a card, a gauge) didn't need one:

| Visual | What Desktop added |
|---|---|
| Table, matrix | `TOPN ( 502, … )` |
| Line chart | `TOPN ( 1001, … )` |
| Pie, donut, KPI | `TOPN ( 1002, … )` |
| Slicer list | `TOPN ( 101, … )` |
| Column chart | `SAMPLE ( 3502, … )` |
| Scatter chart | `SAMPLECARTESIANPOINTSBYCOVER ( 3500, … )`, a sample of the points |

These are what this version of Desktop sent for these visuals, not a documented contract, and the numbers change with the field wells: a matrix with years across asked for 102 rows × 102 columns, and charts with a legend asked for 201 × 62. The point is the habit: **Power BI limits every list a visual asks for. A Fabric app doesn't, unless you tell it to.** More on that below.

## The app version, one visual at a time

An app's query is shorter, because it doesn't need Power BI's scrolling and sampling. Each one below is one `EVALUATE`, which is what a Fabric app sends (more on that later). Most of them filter to 2025 with `TREATAS ( { 2025 }, 'date'[Year] )`: it applies the value 2025 to the Year column, like a slicer would.

### Card: one number

Desktop sent `EVALUATE ROW ( "Revenue", 'sales'[Revenue] )`. The app needs nothing more. `ROW` returns a one-row table, and a query always returns a table, even for one number.

For a KPI card with a target, put several measures in the same `ROW` and filter it with `CALCULATETABLE`:

```dax
EVALUATE
CALCULATETABLE (
    ROW (
        "Revenue", [Revenue],
        "Revenue PY", [Revenue PY],
        "Revenue Target", [Revenue Target]
    ),
    'date'[Year] = 2025
)
```

One row back: Revenue 49,019,740, Revenue PY 34,958,423, Target 38,454,265.

### Table with a total row

```dax
EVALUATE
SUMMARIZECOLUMNS (
    ROLLUPADDISSUBTOTAL ( 'product'[CategoryName], "Is Total" ),
    TREATAS ( { 2025 }, 'date'[Year] ),
    "Revenue", [Revenue],
    "Margin %", [Margin %]
)
ORDER BY [Is Total] DESC, [Revenue] DESC
```

Nine rows: the total (49,019,740) and eight categories, Computers first at 24,731,898. In the total row the category is empty, so show "Total" there yourself. The `[Is Total]` column tells you which row it is.

### Bar chart: top 5

```dax
EVALUATE
TOPN (
    5,
    SUMMARIZECOLUMNS (
        'product'[SubCategoryName],
        TREATAS ( { 2025 }, 'date'[Year] ),
        "Revenue", [Revenue]
    ),
    [Revenue], DESC
)
ORDER BY [Revenue] DESC
```

Desktops (12,249,259), Projectors & Screens, Laptops, Touch Screen Phones, Smart phones & PDAs.

Two things Microsoft's own pages say about `TOPN` that are easy to miss:

- **It doesn't sort.** "Rows are not sorted in any particular order." `TOPN` picks *which* rows; `ORDER BY` decides the order you get them in. You need both.
- **It can return more than 5.** "When there are ties at the N-th row the function might return more than n rows." If two subcategories share fifth place, you get six bars. Learn's tip is to add a second, unique column to break ties.

### Line chart by month

```dax
EVALUATE
SUMMARIZECOLUMNS (
    'date'[YearMonthNumber],
    'date'[YearMonthShort],
    TREATAS ( { 2025 }, 'date'[Year] ),
    "Revenue", [Revenue]
)
ORDER BY 'date'[YearMonthNumber]
```

Twelve rows, Jan 2025 to Dec 2025.

Look at what Desktop sent for its line chart: it quietly added `'date'[YearMonthNumber]`, the column that month names are sorted by. In the model, "Sort by column" makes Jan come before Feb. In a query it doesn't count: "Sort by column property in semantic models do not apply to DAX query results." Without `YearMonthNumber` in the query and the `ORDER BY`, the order isn't guaranteed. Learn says the same about `SUMMARIZECOLUMNS` itself: "This function does not guarantee any sort order for the results."

### Slicer list

Desktop sent `VALUES ( 'customer'[Continent] )` with a cap of 101. For the app:

```dax
EVALUATE
VALUES ( 'customer'[Continent] )
ORDER BY 'customer'[Continent]
```

Australia, Europe, North America.

`VALUES` can add one more row: an empty one, when some sales rows point to a customer that isn't in the customer table. That's handy in a report ("(Blank)" shows you the gap), and odd in an app list. `DISTINCT` doesn't add it. Pick on purpose.

For a date slicer, Desktop asked for the first and last date. The app can ask for the first and last date *with sales*, which is often what you want:

```dax
EVALUATE
ROW (
    "First sale", CALCULATE ( MIN ( 'date'[Date] ), sales ),
    "Last sale", CALCULATE ( MAX ( 'date'[Date] ), sales )
)
```

In this model the date table runs to 31 December 2026; the last sale is 9 November 2026.

### Pie or donut

Same shape as the bar chart, without the `TOPN`:

```dax
EVALUATE
SUMMARIZECOLUMNS (
    'customer'[Continent],
    TREATAS ( { 2025 }, 'date'[Year] ),
    "Revenue", [Revenue]
)
ORDER BY [Revenue] DESC
```

Desktop's donut also asked for the total (`ROLLUPADDISSUBTOTAL`); the pie didn't. In the app you can add up the rows yourself to get each slice's share, or ask for the total row the same way as in the table above.

### Matrix: categories down, years across

Desktop's matrix query sends two `EVALUATE`s: one for the column headers, one for the body. Bar, line and area charts with a legend do the same. In a Fabric app the guidance is one `EVALUATE` per query, and you don't need more: ask for the long version and turn it sideways in the app:

```dax
EVALUATE
SUMMARIZECOLUMNS (
    'product'[CategoryName],
    'date'[Year],
    "Revenue", [Revenue]
)
ORDER BY 'product'[CategoryName], 'date'[Year]
```

32 rows: 8 categories × 4 years. Each row is one cell of the matrix.

### Gauge

Desktop's gauge query was the cleanest of all, and a good model for an app:

```dax
DEFINE
    VAR __DS0FilterTable = TREATAS ( { 2025 }, 'date'[Year] )
EVALUATE
SUMMARIZECOLUMNS (
    __DS0FilterTable,
    "Revenue_Target", IGNORE ( 'sales'[Revenue Target] ),
    "Revenue", IGNORE ( 'sales'[Revenue] )
)
```

The filter sits in a variable, and every measure is wrapped in `IGNORE`, so the gauge still gets its row even when a value is blank. Why that matters is the next section.

### Scatter chart

```dax
EVALUATE
SUMMARIZECOLUMNS (
    'product'[SubCategoryName],
    TREATAS ( { 2025 }, 'date'[Year] ),
    "Revenue", [Revenue],
    "Margin %", [Margin %]
)
```

Desktop sampled the points (up to 3,500) so the chart stays readable. With a few dozen subcategories, the app can take them all.

## The advanced part

### Blanks: rows that never come back

`SUMMARIZECOLUMNS` leaves out every row where all the measures are blank. Microsoft: "If all expressions evaluate to BLANK/NULL for a row, that row is not included in the table returned."

You see it as soon as a month has no sales. Run the line chart query for 2026 and you get **11 rows, not 12**. December 2026 has no sales yet, so it doesn't come back as zero; it isn't there at all. In a report, the line just stops. In an app, your chart code may draw November next to January of the next year, or put the wrong label on a bar, if it assumes 12 rows.

Two ways to handle it:

- **In the query:** wrap every measure in `IGNORE`, as Desktop's gauge query does. "Rows for which all expressions not using IGNORE return BLANK/NULL will be excluded": when no measure is left in that test, no row is dropped. The 2026 query then returns 12 rows, December with an empty Revenue.
- **In the app:** build the twelve months yourself and fill in the rows that came back.

Don't fix it by making a measure return 0 instead of blank. Microsoft advises against that: measures should "return BLANK when a meaningful value cannot be returned."

Another blank you'll meet: run the KPI measures by year with `SUMMARIZECOLUMNS ( 'date'[Year], … )` and Revenue Target for 2023 is blank, because there's no 2022 to compare with. The 2023 row still comes back, because Revenue has a value.

### Filters from your app's slicers

When a user picks Europe and Australia in the app, the app adds them to the query:

```dax
EVALUATE
SUMMARIZECOLUMNS (
    'customer'[Continent],
    TREATAS ( { 2025 }, 'date'[Year] ),
    TREATAS ( { "Europe", "Australia" }, 'customer'[Continent] ),
    "Revenue", [Revenue]
)
ORDER BY [Revenue] DESC
```

Europe 13,488,226, Australia 2,974,966.

A Fabric app's query has no parameters, so the values go into the query text. Build that text from a list your app controls (the values the slicer query returned), not from whatever a user can type.

### A measure in the query, and a trap

`DEFINE MEASURE` adds a measure that exists only while the query runs. Useful for trying out a calculation in DAX query view. The trap is the name. If the query defines a measure with the same name as one in the model, the query's version wins. Microsoft: it overrides the model measure but is "only used within the query". There's no warning:

```dax
DEFINE
    MEASURE sales[Revenue] = SUM ( sales[NetPrice] )
EVALUATE
SUMMARIZECOLUMNS (
    'product'[CategoryName],
    TREATAS ( { 2025 }, 'date'[Year] ),
    TREATAS ( { "Computers" }, 'product'[CategoryName] ),
    "Revenue", [Revenue]
)
```

Computers 2025: **7,930,483**. With the model's own `[Revenue]`: **24,731,898**. The query's version ignores quantity, and nothing in the result says the number came from a different formula. If an AI writes your queries, this is one line to look for.

Custom functions (`DEFINE FUNCTION`) are now generally available too, since the June 2026 release. They're worth knowing exist; for most app queries, the model's measures are what you want.

### Paging through a long list

`TOPN` and `START AT` look like they should page together. They don't. This query returned **no rows at all**:

```dax
EVALUATE
TOPN ( 5, SUMMARIZECOLUMNS ( 'product'[ProductName], TREATAS ( { 2025 }, 'date'[Year] ), "Revenue", [Revenue] ), 'product'[ProductName], ASC )
ORDER BY 'product'[ProductName]
START AT "M"
```

`TOPN` runs first and keeps the first five product names (all starting with A). Then `START AT "M"` skips to M, and there's nothing left. Microsoft: "TOPN does not choose the specified number of rows to return based on the sort order specified in ORDER BY."

What works: **next page = after the last row you showed.** Filter first, then take five:

```dax
EVALUATE
TOPN (
    5,
    FILTER (
        SUMMARIZECOLUMNS ( 'product'[ProductName], TREATAS ( { 2025 }, 'date'[Year] ), "Revenue", [Revenue] ),
        'product'[ProductName] > "<last name on the previous page>"
    ),
    'product'[ProductName], ASC
)
ORDER BY 'product'[ProductName]
```

From the last "Litware" product, the next page starts at "MGS Age of Empires 2008new M420".

`START AT` on its own isn't a page: it returns everything from that value on ("It defines the value at which the query results begin"). And in a Fabric app the row limit fails the query when there are more rows, rather than cutting it (more below), so it can't be the page size either. Learn also documents `TOPNSKIP` for skipping rows; it has limits on what it can run against, including DirectQuery.

## In the app

The Fabric app side, from the files that ship with Rayfin 2.0 and Microsoft Learn's pages on Fabric apps and the Execute Queries API.

### One query, one table

The call looks like this:

```ts
const result = await client.connectors.salesModel.executeQuery({
  query: 'EVALUATE ROW ( "Revenue", [Revenue] )',
  resultSetRowCountLimit: 1000,
});
```

One `EVALUATE` per query: that's Rayfin's guidance ("Each query must contain exactly one `EVALUATE` statement"), and the connector returns one table. DAX query view happily runs several and shows a dropdown of results.

### What comes back

- **Column names** keep their table: `product[CategoryName]` for a column, `[Revenue]` for a measure or a name you gave in the query.
- **Blanks arrive as `null`.**
- **Dates arrive as text,** like `2026-11-09T00:00:00.000`, with no time zone.
- **Numbers above about 9 quadrillion** (JavaScript's safe-integer limit) fail with an `overflow` error instead of coming back rounded.
- **Errors come back inside the result.** "A resolved promise is not success": check the result's `status` before using its rows.

### Set a row limit

"There is no default. A query with no limit on either the input or the runtime options returns every row."

So set `resultSetRowCountLimit` on every call. Going over it "fails the query with a structured error categorised as `overflow`." That's the behaviour you want for a safety limit: a `TOPN` that cuts a list short returns something that looks complete, while a limit that's hit fails loudly.

On the server side, Microsoft's pages describe it differently per endpoint: the Execute DAX Queries reference gives a default of 1,000,000 rows, its overview says "No fixed row or value limit", and the JSON Execute Queries API caps at "100,000 rows or 1,000,000 values per query" and allows 120 query requests per minute per user. Set your own limit and you don't depend on any of them.

### Who the query runs as

In a deployed app, every query runs as the person using the app: "Semantic models support delegated authentication only." So:

- **Users need Read and Build** on the semantic model.
- **An admin has to turn on** the Semantic Model Execute Queries REST API tenant setting.
- **Row-level security applies to everyone except workspace Admins, Members and Contributors:** "RLS only restricts data access for users with **Viewer** permissions. It doesn't apply to workspace **Admin**, **Member**, or **Contributor** roles." If you test as a workspace member, you see every row, and your users won't.

When you run a query from the command line during development, it runs as you.

### One query per component, or one for many?

Rayfin's templates write one small query per component. Microsoft's best-practice page for the API recommends the opposite for fewer round trips: "Combine multiple `EVALUATE` statements in a single request." In a Fabric app the connector returns one table per query, so one query per component is the practical answer for now.

## Reading a query an AI wrote

When an agent writes these for you, read them like a reviewer:

1. **Is there an `ORDER BY`?** Without one, no order is guaranteed, not even from `TOPN`.
2. **Does a month or category list include its sort column?** Sort by column doesn't apply in a query.
3. **Is there a row limit on the call?** And a `TOPN` only where a top N is what you mean?
4. **Could `TOPN` tie?** Then the chart may get an extra bar.
5. **Will missing rows break the visual?** Months or categories with no data don't come back.
6. **Does a `DEFINE MEASURE` reuse a model measure's name?** Then it replaced it.
7. **Are filter values built from a list the app controls?**
8. **Was it tested as a Viewer?** Otherwise row-level security wasn't part of the test.

Then paste it into DAX query view and run it before it goes into the app. You can also do it the other way round: in Power BI Desktop, Performance analyzer has "Copy query" on every visual that queries the model, so you can see what Power BI sent for any visual on your own report.

If you want to try all of this without a Fabric capacity, the [Fabric app playground](https://goldlayerdata.github.io/fabric-app-playground/) has these queries running against simulated Contoso data. The two articles this one builds on: [Upskilling for 2027: DAX and modeling are not enough anymore](./post.html?slug=dax-and-modeling-are-not-enough) and [Fabric apps: do you know what the AI is writing?](./post.html?slug=fabric-apps-can-you-read-what-the-ai-wrote).

Which visual's query surprised you the most?

## Sources

- [DAX queries](https://learn.microsoft.com/dax/dax-queries)
- [SUMMARIZECOLUMNS](https://learn.microsoft.com/dax/summarizecolumns-function-dax), [IGNORE](https://learn.microsoft.com/dax/ignore-function-dax), [ROLLUPADDISSUBTOTAL](https://learn.microsoft.com/dax/rollupaddissubtotal-function-dax)
- [TOPN](https://learn.microsoft.com/dax/topn-function-dax), [TOPNSKIP](https://learn.microsoft.com/dax/topnskip-function-dax), [VALUES](https://learn.microsoft.com/dax/values-function-dax), [ROW](https://learn.microsoft.com/dax/row-function-dax)
- [DEFINE](https://learn.microsoft.com/dax/define-statement-dax), [DAX user-defined functions](https://learn.microsoft.com/dax/best-practices/dax-user-defined-functions)
- [Avoid converting BLANKs to values](https://learn.microsoft.com/dax/best-practices/dax-avoid-converting-blank)
- [DAX query view](https://learn.microsoft.com/power-bi/transform-model/dax-query-view)
- [Datasets - Execute Queries (REST API)](https://learn.microsoft.com/rest/api/power-bi/datasets/execute-queries)
- [Datasets - Execute DAX Queries (REST API)](https://learn.microsoft.com/rest/api/power-bi/datasets/execute-dax-queries), [Execute DAX queries with Arrow: overview](https://learn.microsoft.com/power-bi/developer/execute-dax-queries-arrow/overview) and [best practices](https://learn.microsoft.com/power-bi/developer/execute-dax-queries-arrow/best-practices)
- [Fabric apps: connectors](https://learn.microsoft.com/fabric/apps/connectors), [Data app template](https://learn.microsoft.com/fabric/apps/data-apps-template)
- [Data point limits and strategies by visual type](https://learn.microsoft.com/power-bi/visuals/power-bi-data-points)
- [Row-level security (RLS) with Power BI](https://learn.microsoft.com/fabric/security/service-admin-row-level-security)
- The semantic model connector and templates that ship with Rayfin 2.0
- Queries recorded from Power BI Desktop on 4 December 2026, on the [visuals example](https://github.com/goldlayerdata/gold-layer-examples/tree/main/examples/visuals) in gold-layer-examples
