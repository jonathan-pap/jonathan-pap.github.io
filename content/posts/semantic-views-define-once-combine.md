# Fabric semantic views: define a measure once, next to the data (December 2026)

*As of 22 December 2026. Semantic views are in preview and change fast. The change log at the end lists every update to this page.*

A semantic view is a set of text files in a Fabric lakehouse that describe your tables, the relationships between them and your DAX measures. You click Publish, and Fabric builds a read-only Direct Lake semantic model from those files. Reports and data agents connect to that model like any other.

The files stay the master copy. Microsoft Learn puts it plainly: *"The view's YAML definition remains the source of truth."*

## The short version

- **What it is:** YAML files next to your data, plus a generated, read-only Direct Lake model. It's part of Fabric IQ and in preview.
- **What it's built from:** tables in a lakehouse, and nothing else for now. No warehouse directly, no SQL query as a source, no columns you add yourself.
- **What it isn't:** a replacement for semantic models. Learn: *"Semantic views complement Power BI semantic models; they aren't a new version or a replacement."*
- **How you use it:** not directly (in this preview). Publishing creates a read-only Power BI semantic model, and reports, composite models and data agents connect to that.
- **The part to watch:** combining views. Put shortcuts to two views inside a third, add one relationship and one measure, and you get one model with everything and no copied data. That's the reuse problem composite models were meant to solve.
- **The catch:** no Git integration or deployment pipelines, the model can't be edited in Power BI Desktop, and if two people publish at once the last one wins.

## How it works, in Power BI terms

Think of a semantic view as the model view and the measure definitions of a PBIX, written as text and stored in the lakehouse instead of in the model.

1. In the lakehouse, select **New semantic view**. Fabric creates a folder under `Context/Semantic Views/` with a starter YAML file.
2. In the YAML, list your **datasets** (each one points at a lakehouse table), your **relationships** and your **metrics** (DAX measures).
3. Right-click the folder and select **Publish**. Fabric checks the files, writes the compiled model definition (TMDL) to a read-only `SystemContext` folder, and creates or updates a semantic model with the folder's name.

A small view looks like this. The syntax follows Learn's YAML reference, and the names are our own example. The `version` line is the draft format version Learn lists today, and it will change:

```yaml
version: 0.2.0.dev0
name: sales
datasets:
  - name: Sales
    source: dbo.fact_sales
  - name: Customer
    source: dbo.dim_customer
relationships:
  - name: SalesToCustomer
    from: Sales
    to: Customer
    from_columns:
      - CustomerKey
    to_columns:
      - CustomerKey
metrics:
  - name: Sales Amount
    expression:
      dialects:
        - dialect: DAX
          expression: "SUM('Sales'[SalesAmount])"
```

`from` is the many side, and `to` is the one side. Every metric with a DAX expression becomes a measure in one table called `Metrics` in the generated model, which matches the habit of keeping all measures in one measure table.

A semantic view, in Learn's words, *"contains definitions, not data."* The data stays in the Delta tables. The generated model reads them with Direct Lake on OneLake.

## How you use it in practice

In this preview, you don't connect to the view itself: the view is only the YAML files. Publishing creates a Power BI semantic model (read-only, with a few limits), and that's what everything else uses. Learn: *"It has the same name as the view folder."* In the workspace it *"appears as a child of its lakehouse"*.

![Lakehouse tables feed a semantic view (YAML). Publish creates a read-only Direct Lake semantic model with the view folder's name, and that model is what a Power BI report, your own composite model or a Fabric data agent connects to](./assets/img/posts/semantic-views-define-once-combine/01-how-you-use-it.jpg)

**Three ways to use the generated model** (all from Learn's "Consume semantic views" page):

1. **Build a report on it.** In Power BI Desktop, open the OneLake catalog and choose **Connect**, or create a report from it in the Fabric portal. Learn: *"use Connect to build a live-connected report from the generated semantic model."* The tables, relationships and measures from the YAML are there, and you build visuals as usual.
2. **Extend it with your own model.** Learn: *"Create a separate composite model on a Power BI semantic model when you need to add local measures or combine the view with other data."* This is the usual composite model with DirectQuery to a semantic model. Your extra measures and tables live in your model, and the view's measures come from the generated one. Learn adds that the XMLA block *"doesn't prevent the composite-model consumption"*.
3. **Give it to a data agent.** Learn: *"you add it to a data agent the same way you add any other semantic model."*

**What you can't do with it:**

- **Edit it.** In Desktop, Learn says *"Edit (remote modeling) isn't supported because the generated model is read-only."* Tabular Editor can't open it either, because XMLA is blocked. To change a measure, change the YAML and publish again.
- **Pull its measures into an existing Import model.** Learn describes no way to do that. The view's measures reach other models only through the generated model, so your Import model would have to become a composite model on top of it.
- **Get the measures for free in your own Direct Lake model.** Your own model can use the same lakehouse tables, but Learn describes no way to add the view's measures to it. They only reach models Fabric generates when a view is published: this one, or another view that shortcuts it.

**What it could look like in a team** (our example, built from the steps above):

![Our team example: a central data team keeps the sales view in its lakehouse; report builders connect to the sales model and one team adds a measure in a composite model. A region shortcuts the view into its own lakehouse, supplies its own tables and publishes its own sales model](./assets/img/posts/semantic-views-define-once-combine/03-in-a-team.jpg)

1. A central data team owns a lakehouse with the sales tables and a `sales` view. Sales Amount, Margin and the other measures are written once in YAML.
2. They publish, and a `sales` semantic model appears under the lakehouse.
3. Report builders connect to `sales` and build reports. Access works differently from a normal shared model: it goes through the lakehouse. Learn: *"Lakehouse Read permission grants Read and Build permissions on the generated model"*, and people also need access to the tables: *"Querying the model also requires access to the underlying tables through a OneLake security role, or ReadAll permission when OneLake security isn't enabled."*
4. A team that needs one extra measure builds a small composite model on `sales` and adds it there, without touching the view. The usual composite model rules apply: Learn's composite models page says building one *"requires Build permissions on the semantic models used as sources"*, and the tenant setting *"Allow DirectQuery connection to Power BI semantic models"* must be on.
5. A second region shortcuts the view folder into its own lakehouse, supplies its own sales tables with the same table and column names (and the same schema setup), and publishes. That's Learn's own example: *"regional teams can use one centrally maintained revenue definition against their own sales tables."* The region gets its own `sales` model with the same definitions.
6. When the Margin definition changes, the central team edits the YAML and publishes. The region has to publish again too, because publishing one view doesn't update the others. And if the new definition uses a column the region doesn't have, the region's publish fails: Learn says to *"Ensure the consuming lakehouses still have the tables and columns the updated definitions reference."*

So for a report builder, it feels like a shared semantic model they can't edit, with access managed on the lakehouse. The real change is for whoever maintains the model: they work in YAML next to the data, not in Power BI Desktop or Tabular Editor.

## What a view can be built from

In this preview, only lakehouse tables. Learn's overview says where a view can live: *"In this preview, you can create semantic views only in lakehouses."* The YAML reference says what it reads: each dataset *"Maps dataset names to lakehouse tables"*.

| Source | Works? | Notes |
|---|---|---|
| Tables in the same lakehouse | Yes | Named with their schema, such as `dbo.sales` |
| Table shortcuts (to another lakehouse, for example) | Yes | Learn's Direct Lake overview: *"Shortcuts in a lakehouse can be used as data sources for semantic model tables"*. Chris Webb's combining example relies on them |
| A SQL query | No | Learn: *"Queries aren't supported as a source."* |
| A SQL view on the SQL analytics endpoint | No | Per the Direct Lake overview, Direct Lake on OneLake can't use a non-materialized SQL view |
| A materialized lake view | Probably | It creates a Delta table, and Learn suggests it as the alternative to SQL views. The semantic views pages don't mention it, and we haven't tested it |
| Your own columns or calculated columns | No | Columns and data types always come from the table; `fields` in the YAML are skipped |
| Tables in another lakehouse, directly | No | Bring them in as table shortcuts first |
| Warehouse tables | Probably, as a table shortcut | The semantic views pages don't mention warehouses, and we haven't tested it |

So anything Power Query would normally reshape has to be done before the data lands in the lakehouse: in a notebook or a pipeline (or a materialized lake view, untested as a source, see above). The semantic view only adds names, relationships and measures on top.

## What the preview doesn't do yet

| Limit | What it means for you |
|---|---|
| DAX only | You can write the same metric in SQL or other dialects, and the format accepts it. Only the DAX reaches the model; the rest is dropped with a warning |
| Single-column relationships, all active | No inactive relationships, so no USERELATIONSHIP pattern |
| No Git integration or deployment pipelines | Learn: *"Semantic views and their generated semantic models don't support CI/CD, including Git integration and deployment pipelines."* |
| Read-only model | In Desktop you can connect and build a report, but not edit the model. To change it, edit the YAML and publish again |
| No XMLA | Learn: *"XMLA endpoint access, including read-only access, is blocked."* |
| Publishing is live | Learn: *"Connected reports and agents use the updated model; publishing doesn't create a separate test model."* |
| Last publish wins | Learn: *"If two people publish the same view at the same time, the last write wins."* |
| Private links | You can't publish in a workspace with workspace-level private links |

Warnings deserve attention. If the YAML contains something the format allows but Fabric doesn't publish (SQL metrics, keys, `fields`, AI context), publishing still succeeds and skips it with a warning. Malformed YAML, invalid definitions and exceeded limits still fail. Learn: *"A warning doesn't mean the omitted functionality is available in the generated model."* And a successful publish proves less than it seems: *"Publishing validates the definition but not your business logic"*. Learn's advice is to query your key measures in DAX query view and compare them with numbers you know are right.

On XMLA, one dated note. When Tabular Editor tried it in November, DAX queries over the XMLA endpoint worked, but reading the model's metadata didn't. Learn's current wording, quoted above, is stricter, so treat XMLA as unavailable.

Cost is simple, at least in this preview: semantic views don't add a new meter. The YAML files count as OneLake storage, and queries use the normal Direct Lake meters.

## Combining views: the part to watch

Reusing one model's measures in another has been a long-standing problem in Power BI. Composite models were the answer. Chris Webb writes that they *"had their uses"*, but *"they never solved the problem properly"*, mostly because the single physical model underneath became a bottleneck.

His worked example shows what semantic views change:

1. A **Sales** lakehouse with a view for Employee, Product and Sales tables and a `SalesAmount` measure.
2. A **Targets** lakehouse with a view for one Targets table and a `SalesTarget` measure.
3. A third lakehouse with shortcuts to all those tables, and a new view folder that holds shortcuts to the two views above. Its own YAML adds only one relationship (Targets to Employee) and one measure that divides `SalesAmount` by `SalesTarget`.

![Chris Webb's example: a Sales view and a Targets view, each in its own lakehouse, are shortcut into a combined view that adds one relationship and one measure. Publishing gives one Direct Lake model with every table and all three measures, without copying data](./assets/img/posts/semantic-views-define-once-combine/02-combining.jpg)

Publishing the third view creates one Direct Lake model with every table, both original measures and the new one, without copying any data or rewriting any DAX. In his words it's *"pretty cool"*, with a caution: *"It’s still very early days for semantic views of course"*.

Tabular Editor's write-up (Eugene Meidinger and Ruben Van de Voorde) adds why this is better than a composite model: the combined model has ordinary relationships between its tables, not the limited relationships a composite model creates between models.

The rules from Learn, in short:

- The files of all the combined views merge into one definition, which becomes one model. Learn: *"the source views' generated models aren't combined."* They stay as they were.
- Every table must exist in the lakehouse that publishes the combined view, usually as a shortcut.
- Duplicate names fail. Learn also says: *"Avoid circular shortcut references, such as a sales view that includes finance while finance includes sales."*
- Changing a shared view doesn't update the others. Learn: *"Publishing the source view doesn't automatically republish models in other lakehouses."* Each consuming view has to be republished.

The same shortcut trick works for a single view too. A central team keeps one revenue definition, and each regional lakehouse shortcuts the folder in, supplies its own tables and publishes its own model.

## Semantic view or semantic model?

Learn's guidance, in short:

- **Use a semantic view** when you want business logic defined next to the data, separate from the model that runs the queries, and reused across lakehouses.
- **Build a semantic model directly** when you need what views don't support yet: other data sources, other storage modes (Import, DirectQuery), or the editors and tools you already use.

You don't have to choose all or nothing. Learn lists a separate composite model on top of the generated model as a supported way to add local measures or other data.

Tabular Editor's view is similar: *"Semantic views should not be seen as a replacement for semantic models"*, and *"For now, semantic models remain the more mature place for your business logic"*. Their sharpest point is about drift. Shortcuts make sharing data easy, but the meaning doesn't travel with it, so *"the semantic layer becomes the new integration bottleneck."* Semantic views help when a definition is reused instead of copied. But they're also one more place to define a measure, next to semantic models, Fabric IQ ontologies and data agent instructions. Their advice: decide which place owns each definition, and let the others reuse it.

One note for anyone used to the medallion rule that measures don't live in the Gold tables: that still holds. The measure still runs in a semantic model. What moves is where it's written down.

## What we haven't tested

We haven't built a semantic view ourselves for this article, so everything above comes from Microsoft Learn and the two expert posts. Two things in particular are untested: materialized lake views as a source, and warehouse tables brought in through a shortcut.

## Who sells what

Tabular Editor sells Tabular Editor, a semantic model editor, and their post ends with a product link. Chris Webb works at Microsoft; his blog is his own view. Microsoft Learn is Microsoft's own documentation of its own product.

## Sources

**Microsoft Learn** (read 22 December 2026)
- [Semantic views (preview)](https://learn.microsoft.com/en-us/fabric/fundamentals/semantic-views-overview), with the considerations and limitations
- [Semantic view YAML syntax reference](https://learn.microsoft.com/en-us/fabric/fundamentals/semantic-views-yaml-reference)
- [Create a semantic view](https://learn.microsoft.com/en-us/fabric/fundamentals/semantic-views-create)
- [Publish a semantic view](https://learn.microsoft.com/en-us/fabric/fundamentals/semantic-views-publish)
- [Consume semantic views](https://learn.microsoft.com/en-us/fabric/fundamentals/semantic-views-consume), with reuse and combining
- [Direct Lake overview](https://learn.microsoft.com/en-us/fabric/fundamentals/direct-lake-overview), for SQL views and materialized lake views
- [Use composite models in Power BI](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-composite-models), for composite models on a semantic model

**Chris Webb's BI Blog**
- [Combining Fabric Semantic Views](https://blog.crossjoin.co.uk/2026/11/22/combining-fabric-semantic-views/), 22 November 2026

**Tabular Editor blog**
- [Understanding Fabric Semantic Views](https://tabulareditor.com/blog/understanding-fabric-semantic-views), Eugene Meidinger and Ruben Van de Voorde, 24 November 2026

## Change log

- 22 December 2026: first version, independently fact-checked the same day. Same day: added "How you use it in practice" (the owner asked how reports and models connect to a view) and three diagrams.
