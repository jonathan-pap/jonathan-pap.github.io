# Import, DirectQuery or Direct Lake? The storage mode debate (December 2026)

*As of 16 December 2026. Storage modes change fast: one of the sources below changed his advice in 2026. The change log at the end lists every update to this page.*

In June 2026 Chris Webb published a post called "Power BI DirectQuery Mode: A Better Choice Than You Might Think". Until then, he wrote, he hadn't thought DirectQuery was a good option for most people. Then one line: *"I have now changed my mind."*

The next day Marco Russo of SQLBI replied in the comments. He agreed, with one caveat: without distinct counts over millions of values, he wouldn't consider DirectQuery for fact tables under 10 billion rows. And he repeated his order: start with Import, consider Direct Lake, and evaluate DirectQuery for near real-time needs or data too big for your capacity.

That exchange is the whole debate in small. This page sets out what each storage mode does, where Microsoft Learn, SQLBI and Chris Webb agree, where they differ, and how the mixed models (composite models) fit in.

## The short version

- **Microsoft Learn:** *"Use import by default."* Move away from Import only when you hit a real limit: data freshness, size, governance, security or architecture.
- **SQLBI:** the same default. Direct Lake is for large fact tables. If your model works well in Import, they see no reason to switch.
- **Chris Webb:** don't replace Import models that work, but any new enterprise-scale project built fully on Fabric *"should at least consider using Direct Lake"*. And for new projects fully on Fabric with fact tables above a couple of billion rows, plus big dimensions or big distinct counts, he now recommends starting with DirectQuery, Dual dimensions and aggregations.

They agree on more than they disagree. Nobody tells you to rebuild a working Import model.

## The three modes in plain words

**Import** copies the data into the model. Power BI compresses it in memory, often about ten times, and answers every visual from that copy. You refresh the copy on a schedule. Every DAX function, every Power Query step, calculated columns and calculated tables all work.

**DirectQuery** keeps no data in the model, only its structure. Every visual sends a query to the source (a SQL database, a Fabric warehouse) and waits for the answer. The numbers are as current as the source at the moment of the query (caches can briefly show older results), but each visual is only as fast as the source.

**Direct Lake** is Fabric only. The data stays in Delta tables in OneLake, the files your lakehouse or warehouse already writes. When a visual needs a column, Power BI loads that column into memory and from then on works much like Import. A "refresh" copies no data: it points the model at the latest version of the tables, which Microsoft calls framing and which usually takes a few seconds.

| | Import | DirectQuery | Direct Lake |
|---|---|---|---|
| Where the data lives | a copy inside the model | in the source | Delta tables in OneLake |
| What a refresh does | reloads the copy | nothing to refresh | framing: points at the latest table version |
| How current the data is | as of the last refresh | as of each query | as of the last framing (automatic by default) |
| Speed | fastest | as fast as the source | close to Import once the columns are in memory |
| Calculated columns and tables | yes | limited | Direct Lake on OneLake only, in preview |
| Licence | any Power BI or Fabric licence | any Power BI or Fabric licence | Fabric capacity |

<details>
<summary>More detail: the limits behind the table</summary>

- **Import refreshes:** 8 scheduled refreshes a day on shared capacity (Pro), 48 on Premium, PPU and Fabric. Refreshes through the XMLA endpoint have no fixed count.
- **Import size:** 1 GB by default. With the large semantic model storage format, the limit becomes the capacity's size. Uploading from Power BI Desktop is still capped at 10 GB.
- **DirectQuery:** any query or step in between that returns more than 1,000,000 rows fails (Premium can raise this). Each query times out after 4 minutes in the service. Power Query steps must fold into one native query. Learn's target is visuals that refresh in under 5 seconds.
- **Direct Lake:** needs a Fabric capacity, and tools that edit it must support compatibility level 1604 or higher. It doesn't work in My workspace or through any gateway, and the model must be in the same region as its data.

</details>

## Direct Lake comes in two flavours

This matters more than most posts admit, because the two behave differently when something goes wrong.

- **Direct Lake on OneLake** reads the Delta tables directly. It can combine tables from several Fabric items, and it can be mixed with Import tables. It never falls back to DirectQuery: if a table breaks a limit, the refresh fails and the model can't be queried until you fix it. Learn recommends this flavour for new models, and models you create in Power BI Desktop use it.
- **Direct Lake on SQL endpoints** goes through the SQL analytics endpoint of one lakehouse or warehouse. It can use SQL views and the endpoint's row-level and object-level security. The price: when it can't load a table (a view, SQL security, a broken limit), it quietly falls back to DirectQuery. One table over a limit switches the whole model to DirectQuery.

In September 2025 Chris Webb described a test of both with a 52-billion-row table. On SQL endpoints the queries still ran, through DirectQuery. On OneLake the model refused to build or refresh.

<details>
<summary>More detail: limits per Fabric SKU (guardrails)</summary>

From Learn's Direct Lake overview. The row limit is per table. Max memory isn't a hard limit: going over it means columns get paged in and out more often.

| SKU | Parquet files per table | Rows per table | Max model size on OneLake | Max memory |
|---|---:|---:|---:|---:|
| F2, F4, F8 | 1,000 | 300 million | 10 GB | 3 GB |
| F16 | 1,000 | 300 million | 20 GB | 5 GB |
| F32 | 1,000 | 300 million | 40 GB | 10 GB |
| F64 / P1 | 5,000 | 1.5 billion | unlimited | 25 GB |
| F128 / P2 | 5,000 | 3 billion | unlimited | 50 GB |
| F256 / P3 | 5,000 | 6 billion | unlimited | 100 GB |
| F512 / P4 | 10,000 | 12 billion | unlimited | 200 GB |
| F1024 and up / P5 | 10,000 | 24 billion | unlimited | 400 GB |

Two Learn pages disagree on scope: the Direct Lake overview says most guardrails are checked per query, while "How Direct Lake works" says one table over any limit stops Direct Lake for the whole model. This page follows the second.

To see which table broke a limit and why, run `EVALUATE TABLETRAITS()` against the model. On SQL endpoints, the model setting DirectLakeBehavior decides what happens: Automatic (fall back), DirectLakeOnly or DirectQueryOnly.

</details>

## Cold and warm: what "fast" means in Direct Lake

Direct Lake is fast once a column is in memory. Getting it there costs time. The first query that touches a column has to load it from the Delta files and convert it to the in-memory format (transcoding).

Chris Webb measured it in August 2025, on a test table of 20 columns of random numbers. One distinct-count query took about 5.3 seconds while its column was loaded into memory, and about 0.8 seconds after that, even with DAX Studio's cache cleared. Columns also leave memory again when nobody uses them for a while.

Two consequences:

- **Test the cold case.** A report that's fast on your second click can still be slow for the first user in the morning. Clearing the cache in DAX Studio doesn't empty Direct Lake memory. Chris Webb's method is a refresh of type `clearValues` followed by a full refresh (from a notebook or a script; the Power BI interface can't do a `clearValues` refresh).
- **Don't expect it to beat Import.** SQLBI's point: once transcoded, Direct Lake uses the same engine as Import, so at best it matches Import and usually it's slower, though the difference can be negligible. Chris Webb agrees that Direct Lake *"may be marginally slower to query than Import"*. How well the Delta files are written (V-Order, file sizes) affects how well the data compresses.

## Where they disagree

| | Microsoft Learn | SQLBI | Chris Webb |
|---|---|---|---|
| Default | Import | Import | Import or Direct Lake |
| When Direct Lake | large lakehouse or warehouse data in Fabric | large fact tables; 2-3% of models (those above 200-400 GB) really need it | any new enterprise-scale project fully on Fabric should at least test it |
| When DirectQuery | data changes too fast, too big, security or data must stay at the source | near real-time (under about 5 minutes) or too big for your capacity | new projects fully on Fabric with fact tables above a couple of billion rows plus big dimensions or distinct counts, with Dual dimensions and aggregations |

**Direct Lake: how many models need it?** Marco Russo's 2024 article, updated in July 2026, says Direct Lake solves problems for 2-3% of models, the ones above 200-400 GB. Below 10-20 GB the choice doesn't matter, and in between "it depends". In July 2026 Chris Webb wrote that this was the one point where he disagrees with Marco. His reasons for Direct Lake are not speed:

- Framing is cheap, so there are no long, costly refreshes.
- No Import refresh limits.
- The same Delta tables serve Power BI, Spark and SQL without copying.

For the cost comparison he points to the whole pipeline: building the gold layer tables (with V-Order) costs capacity too, not just the framing.

**DirectQuery: a comeback above a couple of billion rows.** Chris Webb's June 2026 advice applies to new projects fully on Fabric, with all data in a lakehouse or warehouse, fact tables of more than a couple of billion rows, and dimensions of more than a couple of million rows and/or distinct counts over millions of values. There he recommends starting with:

- DirectQuery fact tables on the warehouse or SQL endpoint,
- Dual mode dimension tables,
- aggregation tables.

Part of his reasoning is how Fabric counts capacity. SQL queries that DirectQuery sends to a Fabric warehouse or SQL endpoint count mostly as background operations, smoothed over 24 hours (some interactive capacity is still used). DAX queries on Import or Direct Lake count as interactive, smoothed over 5 to 64 minutes. He admits you could call that an accounting trick, but notes these rules aren't likely to change soon.

Marco Russo's reply agrees with the post, with one caveat and two more points:

- **His caveat:** large distinct counts are the deciding factor. Without them, he wouldn't consider DirectQuery for fact tables under 10 billion rows. (In his own reply, Chris Webb puts the range where he has seen DirectQuery win at 1 to 10 billion rows.)
- Complex models with many-to-many relationships or bidirectional filters make it "a huge it depends".
- From experience, 70-80% of the DirectQuery models he has seen didn't have a good reason to be DirectQuery.

## The mixes: composite models

A composite model has tables in more than one storage mode. Which mixes you can build, and where, has changed a lot since 2024:

| Mix | Where you can build it | Relationships between the parts |
|---|---|---|
| Import + DirectQuery | Power BI Desktop and the service | limited |
| Import or DirectQuery + a published semantic model (DirectQuery to a semantic model) | Power BI Desktop | limited |
| Direct Lake + Import | web modeling in the service, Direct Lake on OneLake only | regular |
| Direct Lake + DirectQuery | XMLA scripts or tools only | limited |

**Why "limited" matters.** Power BI groups tables by where their data comes from (a source group). Relationships between source groups are always limited:

- They work like an inner join, so rows without a match drop out instead of landing in a blank row. SQLBI shows how the rows of a visual then no longer add up to its total.
- You can't use `RELATED` across them.
- How many distinct key values are safe? SQLBI says roughly 100 to 200. Learn's composite model guidance is more relaxed: ideally 50,000 or less.

**Dual mode** helps here. A Dual table is both imported and available through DirectQuery, so Power BI uses whichever fits the query. Dimensions in Dual mode keep regular relationships to DirectQuery fact tables from the same source, and a slicer on them doesn't have to query the source.

**Aggregations** put a small summary table in front of a big DirectQuery table. Power BI answers from the summary when it can. Learn's rules of thumb:

- The detail table must be in DirectQuery mode.
- The summary should be at least ten times smaller than the detail.
- Direct Lake doesn't support user-defined aggregations.

**Direct Lake + Import** is the newest mix, and the one SQLBI likes:

- All tables run in one engine and form one source group, so the relationships stay regular. In Marco Russo's May 2025 demo, a query across both kinds of table was one storage engine query.
- The split SQLBI suggests is big fact tables in Direct Lake and dimensions in Import. Import dimensions can still use Power Query shaping and calculated columns.
- You add the Import tables in the service, with web modeling. Power BI Desktop can edit such a model live but can't add tables to it.
- You can turn a single Direct Lake table into Import there too (Learn's storage mode page also mentions semantic link labs in a notebook), but that can't be undone.

**Security in any composite model:** data from one source can end up in the queries Power BI sends to another source.

**Chaining** (DirectQuery to a published semantic model) has more side effects that Learn spells out:

- Adding one table from model A lets the composite model query every table in model A that has no row-level security.
- Row-level security only applies inside its own source group.
- A chain can be at most three models long.
- Report viewers generally need Read permission on the composite model and on every model it uses. Build might be needed if the reports are in a Pro workspace.

## Traps worth knowing

- **Direct Lake doesn't check your keys.** Import refuses duplicate or blank keys on the one-side of a relationship. Direct Lake doesn't check them during framing. The framing succeeds, and the first query that uses that relationship fails (SQLBI, 14 December 2026). Validate keys in the pipeline that writes the gold layer.
- **Reports can change without a refresh.** "Keep your Direct Lake data up to date" is on by default and reframes the model automatically when the lake changes. Turn it off and frame at the end of your pipeline if you want reports to change only when a load is complete.
- **Calculated columns in Direct Lake are new and different.** On OneLake they're in preview and evaluated for each user at query time, never stored. On SQL endpoints there are none. Calculated tables are in preview on OneLake only.
- **A guardrail can switch the whole model.** On SQL endpoints, one table over a limit sends every query to DirectQuery. On OneLake it stops the model. Keep an eye on file counts: frequent small writes make many Parquet files, and the lower SKUs allow 1,000 per table.

## How the three sources add up

Read together, the three sources give an order to work through. It's a summary of their advice, not a new rule:

1. **Your model works in Import?** Keep it. All three agree.
2. **A new project with the data already in a Fabric lakehouse or warehouse, and large fact tables?** Test Direct Lake on OneLake, with dimensions in Import if they need shaping. Test cold as well as warm.
3. **You rely on SQL views or SQL security in the warehouse?** Direct Lake on SQL endpoints, and watch for fallback.
4. **Data must be minutes fresh?** Learn points to hybrid tables (an Import table with a live DirectQuery partition for the latest data), Direct Lake with automatic updates, or DirectQuery.
5. **New project fully on Fabric, with fact tables in the billions of rows?** Chris Webb's composite design: DirectQuery facts, Dual dimensions, aggregations. Load test it before go-live.

Learn's last piece of advice fits every row: build a small proof of concept on your own data before you commit.

One more option to watch: Chris Webb wrote in November 2026 about combining Fabric semantic views into one Direct Lake model without copying data, as a cleaner alternative to composite models. In his words, it's "still very early days".

## Sources

**Microsoft Learn** (read 15-16 December 2026)
- [DirectQuery in Power BI](https://learn.microsoft.com/en-us/power-bi/connect-data/desktop-directquery-about), with the quick decision guide
- [Semantic model modes in the Power BI service](https://learn.microsoft.com/en-us/power-bi/connect-data/service-dataset-modes-understand)
- [Direct Lake overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview) (updated 2 September 2026) and [how Direct Lake works](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-how-it-works)
- [Direct Lake in web modeling](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-web-modeling) and [Direct Lake security integration](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-security-integration)
- [Use composite models in Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-composite-models) (updated 1 December 2025) and [composite model guidance](https://learn.microsoft.com/en-us/power-bi/guidance/composite-model-guidance)
- [Storage mode in Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-storage-mode), [aggregations](https://learn.microsoft.com/en-us/power-bi/transform-model/aggregations-advanced), [data refresh](https://learn.microsoft.com/en-us/power-bi/connect-data/refresh-data), [large semantic models](https://learn.microsoft.com/en-us/fabric/enterprise/powerbi/service-premium-large-models)

**SQLBI**
- [Direct Lake vs. Import mode in Power BI](https://www.sqlbi.com/blog/marco/2024/04/06/direct-lake-vs-import-mode-in-power-bi/), Marco Russo, April 2024, updated July 2026
- [Direct Lake vs Import vs Direct Lake+Import (May 2025)](https://www.sqlbi.com/blog/marco/2025/05/13/direct-lake-vs-import-vs-direct-lakeimport-fabric-semantic-models-may-2025/), Marco Russo (a reviewed, AI-assisted recap of a video session)
- [Blank rows and missing keys in Direct Lake](https://www.sqlbi.com/articles/blank-rows-and-missing-keys-in-direct-lake/), Marco Russo and Alberto Ferrari, December 2026
- [Introducing user-aware calculated columns in Power BI](https://www.sqlbi.com/articles/introducing-user-aware-calculated-columns-in-power-bi/), May 2026
- [Understanding blank row and limited relationships](https://www.sqlbi.com/articles/understanding-blank-row-and-limited-relationships/) and [Regular and limited relationships in Power BI](https://www.sqlbi.com/articles/strong-and-weak-relationships-in-power-bi/)
- [Setting the right permissions for users of composite models](https://www.sqlbi.com/blog/marco/2021/06/03/setting-the-right-permissions-for-users-of-composite-models/), 2021

**Chris Webb's BI Blog**
- [Power BI DirectQuery Mode: A Better Choice Than You Might Think](https://blog.crossjoin.co.uk/2026/06/28/power-bi-directquery-mode-a-better-choice-than-you-might-think/), June 2026, with Marco Russo's reply in the comments
- [The Benefits Of Using Direct Lake Mode In Power BI](https://blog.crossjoin.co.uk/2026/07/12/the-benefits-of-using-direct-lake-mode-in-power-bi/), July 2026
- [Performance Testing Power BI Direct Lake Models Revisited](https://blog.crossjoin.co.uk/2025/08/31/performance-testing-power-bi-direct-lake-models-revisited-ensuring-worst-case-performance/), August 2025
- [What Happens When Power BI Direct Lake Semantic Models Hit Guardrails?](https://blog.crossjoin.co.uk/2025/09/07/what-happens-when-power-bi-direct-lake-semantic-models-hit-guardrails/), September 2025
- [Combining Fabric Semantic Views](https://blog.crossjoin.co.uk/2026/11/22/combining-fabric-semantic-views/), November 2026

## Change log

- 16 December 2026: first version, independently fact-checked against every linked source the same day. 18 December 2026: Chris Webb's DirectQuery conditions given in full, and the cold/warm test described more exactly (from the LinkedIn post's fact-check).
