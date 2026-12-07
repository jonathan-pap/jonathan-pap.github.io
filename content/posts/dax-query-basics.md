# DAX query basics: how a query is put together, one step at a time

A DAX query needs only one word: `EVALUATE`. Everything else is optional.

Measures and calculated columns are DAX *formulas*. A DAX *query* is different: it asks the model for a table and gets a table back. Every data visual on a report page sends one when it draws, and so does every component in a [Fabric app](https://goldlayerdata.com/post.html?slug=dax-queries-for-fabric-apps).

This lesson builds one query a step at a time, and each step adds one thing. I ran every query below on the Contoso model, and the results shown are the real ones.

## Before you start

**The model.** The queries use the Contoso model from our [examples repo](https://github.com/goldlayerdata/gold-layer-examples) (`examples/default`). Its tables have lowercase names: `sales`, `product`, `date`. It has no measures yet, so add these two to the `sales` table with **New measure**:

```dax
Revenue = SUMX ( sales, sales[Quantity] * sales[NetPrice] )
```

```dax
Orders = DISTINCTCOUNT ( sales[OrderKey] )
```

On your own model, swap in your own table, column and measure names. They're all listed in the **Data** pane.

**Where to type.** In Power BI Desktop, select the **DAX query view** icon on the left. Type a query and select **Run**. The result appears in the grid underneath.

You don't have to start from a blank page. In DAX query view, right-click a measure in the **Data** pane and choose **Quick queries** > **Evaluate**, and Power BI writes and runs a starter query for you.

In the Power BI service, the same editor opens from a semantic model's menu with **Write DAX queries**. You need write permission on the model there, and queries aren't saved when you close it.

**About the numbers.** The result grid shows raw numbers like `150632573.6073`. The model's number formats don't apply there. In this lesson I've rounded them so they're easier to read. Your totals may differ from mine: the example data stops at a cut-off date, and mine stops at 9 November 2026.

## Step 1: return a whole table

```dax
EVALUATE product
```

This returns the whole product table: 2,517 rows and 14 columns.

`EVALUATE` must be followed by a **table**. The name of a table is the simplest table there is.

Notice that the rows don't come back in a useful order. The first row is product 1707, not product 1. Until you add a sort (step 7), rows come back in whatever order the model hands them over.

## Step 2: one number as a table

A measure gives back one value, not a table. So this fails:

```dax
EVALUATE [Revenue]
```

> Query (1, 1) The expression specified in the query is not a valid table expression.

Put the measure in **curly braces** and it becomes a table with one row and one column:

```dax
EVALUATE { [Revenue] }
```

| Value |
| --- |
| 150,632,574 |

The column is called `Value` because you didn't give it a name. That comes next.

## Step 3: name the columns

`ROW` builds one row from pairs: a name in double quotes, then a value.

```dax
EVALUATE
ROW ( "Revenue", [Revenue], "Orders", [Orders] )
```

| Revenue | Orders |
| --- | --- |
| 150,632,574 | 57,744 |

This is the shape a card visual needs: one row, one value per column.

## Step 4: group like a visual

A table visual with Category and Revenue in it groups the rows by category and works out Revenue for each one. In a query, `SUMMARIZECOLUMNS` does that.

```dax
EVALUATE
SUMMARIZECOLUMNS (
    product[CategoryName],
    "Revenue", [Revenue],
    "Orders", [Orders]
)
```

| CategoryName | Revenue | Orders |
| --- | --- | --- |
| Audio | 4,196,986 | 11,289 |
| TV and Video | 13,253,692 | 8,589 |
| Computers | 69,403,438 | 24,533 |
| Cameras and camcorders | 15,986,316 | 9,928 |
| Cell phones | 22,474,278 | 20,899 |
| Music, Movies and Audio Books | 6,890,236 | 17,557 |
| Games and Toys | 1,230,817 | 13,370 |
| Home Appliances | 17,196,810 | 10,502 |

Inside the brackets, the order matters:

1. **First, the columns to group by.** Write each one with its table name in front: `product[CategoryName]`.
2. **Then a name and a value for each result column.** The name goes in double quotes, then a comma, then the measure: `"Revenue", [Revenue]`.

There's one more slot, for filters, between those two. That's step 6.

## Step 5: the punctuation

You've now seen most of DAX's punctuation. Here it is in one place.

| You write | For | Example |
| --- | --- | --- |
| `name` or `'name'` | a table | `product`, `'date'` |
| `table[Column]` | a column | `product[CategoryName]` |
| `[Measure]` | a measure | `[Revenue]` |
| `"text"` | text, and the names of result columns | `"Revenue"` |
| `//` or `--` | a comment to the end of the line | `-- my note` |
| `/* ... */` | a comment over several lines | |

**Single quotes around a table name** are needed when the name has a space or a special character (a made-up example: `'Sales Order'`), or when it's also a DAX keyword. That's why `date` is always written `'date'` in this lesson, because DATE is also a function. `date[Year]` without the quotes fails:

> Query (1, 33) The syntax for '[Year]' is incorrect.

Quotes never hurt, so if in doubt, quote.

**Square brackets** hold column and measure names. Put the table name in front of a column: `product[CategoryName]`. A measure works with its name alone, `[Revenue]`, because no two measures in a model can share a name.

**Double quotes** are for text. Never use them around a table name.

**Case and spacing don't matter.** `evaluate summarizecolumns ( PRODUCT[categoryname], ...` returns exactly the same result as the tidy version. Line breaks and indents are only there for people. **Format** (Shift+Alt+F) tidies a query for you.

## Step 6: filter it

To show only 2025, put a filter between the group-by columns and the measures:

```dax
EVALUATE
SUMMARIZECOLUMNS (
    product[CategoryName],
    TREATAS ( { 2025 }, 'date'[Year] ),
    "Revenue", [Revenue]
)
```

Read it as: **keep only the rows where Year is one of these values.** The values are `{ 2025 }`, the curly braces from step 2: a little table with one value in it. `TREATAS` applies those values to `'date'[Year]`. The result is the same as picking 2025 in a slicer. To keep two years, list both: `{ 2024, 2025 }`.

## Step 7: sort the result

`ORDER BY` goes after the table expression and sorts the result. `DESC` puts the largest first. Without it you get `ASC`, smallest first.

```dax
EVALUATE
SUMMARIZECOLUMNS (
    product[CategoryName],
    "Revenue", [Revenue]
)
ORDER BY [Revenue] DESC
```

| CategoryName | Revenue |
| --- | --- |
| Computers | 69,403,438 |
| Cell phones | 22,474,278 |
| Home Appliances | 17,196,810 |
| ... | |
| Games and Toys | 1,230,817 |

To sort on more than one thing, separate them with commas: `ORDER BY [Revenue] DESC, product[CategoryName]`.

## Step 8: the month trap

In the model, Month is set to **sort by** MonthNumber, which is why visuals show January to December. A query ignores that setting. Group 2025 by Month, sort by Month, and the months come out A to Z:

> April, August, December, February, January, July, ...

The fix is to bring the sort column into the query and sort on it:

```dax
EVALUATE
SUMMARIZECOLUMNS (
    'date'[Month],
    'date'[MonthNumber],
    TREATAS ( { 2025 }, 'date'[Year] ),
    "Revenue", [Revenue]
)
ORDER BY 'date'[MonthNumber]
```

That gives January to December. `'date'[MonthNumber]` has to be one of the group-by columns. Sort on it without grouping by it, and the query fails:

> Query (7, 10) A single value for column 'MonthNumber' in table 'date' cannot be determined. ...

In plain words, the query has no MonthNumber column, so the sort can't find one value per row.

## Step 9: name things once, at the top

When a query grows, `DEFINE` keeps it readable. It goes at the very top, before the first `EVALUATE`, and holds the pieces you want to reuse:

- `VAR` gives a value a name. The name is up to you. Many people start it with `_` so it's easy to spot.
- `MEASURE` creates a measure that exists only while this query runs.

```dax
DEFINE
    VAR _year = 2025    -- change the year in one place
    MEASURE sales[Avg Line] =
        DIVIDE ( [Revenue], COUNTROWS ( sales ) )

EVALUATE
SUMMARIZECOLUMNS (
    product[CategoryName],
    TREATAS ( { _year }, 'date'[Year] ),
    "Revenue", [Revenue],
    "Avg line", [Avg Line]
)
ORDER BY [Revenue] DESC
```

`Avg Line` is revenue per sales line: Revenue divided by the number of rows in `sales`.

| CategoryName | Revenue | Avg line |
| --- | --- | --- |
| Computers | 24,731,898 | 2,287 |
| Cell phones | 7,530,650 | 901 |
| ... | | |

The rules of `DEFINE`:

- **Once per query, at the top.** A second `DEFINE`, or one after an `EVALUATE`, fails with `The syntax for 'DEFINE' is incorrect.`
- **Not empty.** A `DEFINE` with nothing under it fails, and the error confusingly blames the next word: `The syntax for 'EVALUATE' is incorrect.`
- **A measure needs a table name** in front of it, `MEASURE sales[Avg Line]`, and that table must exist in the model.
- **Your version wins in this query.** If you define a measure with the same name as a model measure, this query uses yours wherever the query names it directly. Model measures that use it keep the model's version (step 13). The model itself doesn't change.

## Step 10: more than one result

One query can hold several `EVALUATE` statements. They all share the one `DEFINE`, and each one can have its own `ORDER BY`.

```dax
DEFINE
    VAR _year = 2025

EVALUATE
{ _year }

EVALUATE
SUMMARIZECOLUMNS (
    product[CategoryName],
    TREATAS ( { _year }, 'date'[Year] ),
    "Revenue", [Revenue]
)
ORDER BY [Revenue] DESC
```

In DAX query view, the **Result** dropdown above the grid switches between them.

## Step 11: list the model's measures

A query can also read the model itself. `INFO.VIEW.MEASURES()` returns one row per measure, with its table, name and formula. On the example model with the two measures you added, that's two rows:

```dax
EVALUATE
SELECTCOLUMNS (
    INFO.VIEW.MEASURES (),
    "Table", [Table],
    "Measure", [Name],
    "Formula", [Expression]
)
ORDER BY [Table], [Measure]
```

| Table | Measure | Formula |
| --- | --- | --- |
| sales | Orders | `DISTINCTCOUNT ( sales[OrderKey] )` |
| sales | Revenue | `SUMX ( sales, sales[Quantity] * sales[NetPrice] )` |

`SELECTCOLUMNS` keeps only the columns you name, and gives them new names. The formulas only show if you have write permission on the model, and not on a live connection.

To get the same thing ready to edit, right-click in the **Data** pane and choose **Quick queries** > **Define all measures in the model**.

## Step 12: test a new measure next to the old one

Give the new version a new name, and put both in the same result. Here's revenue at list price next to the real revenue, plus the discount between them:

```dax
DEFINE
    MEASURE sales[Revenue (list price)] =
        SUMX ( sales, sales[Quantity] * sales[UnitPrice] )
    MEASURE sales[Discount %] =
        1 - DIVIDE ( [Revenue], [Revenue (list price)] )

EVALUATE
SUMMARIZECOLUMNS (
    product[CategoryName],
    "Revenue", [Revenue],
    "Revenue (list price)", [Revenue (list price)],
    "Discount %", [Discount %]
)
ORDER BY [Revenue] DESC
```

| CategoryName | Revenue | Revenue (list price) | Discount % |
| --- | --- | --- | --- |
| Computers | 69,403,438 | 73,711,894 | 5.8% |
| Cell phones | 22,474,278 | 23,885,176 | 5.9% |
| Home Appliances | 17,196,810 | 18,279,153 | 5.9% |
| ... | | | |

This replaces the old routine of building a table visual, switching to the measure, editing it and switching back. You see every category at once, and nothing in the model has changed yet.

## Step 13: change a model measure safely

To change a measure that's already in the model, define it in the query under its **own** name. The query then uses your version (step 9).

There's a catch. In my test, I redefined only `Revenue`, and `Revenue` went from 150,632,574 to 160,066,666. But the model's `Margin`, which is `[Revenue] - [Cost]`, stayed at 84,143,712. The model's own measures kept using the model's `Revenue`. Only when I defined `Margin` in the query too did it change, to 93,577,804.

So bring in the whole chain. Right-click the measure whose result you want to check (here `Margin`) and choose **Quick queries** > **Define with references and evaluate**. Power BI writes a `DEFINE` with that measure **and** the measures it uses. Edit any of them and the change flows through to it.

That only covers the measure you started from. Other model measures that use `Revenue`, like a `Margin %`, still use the model's version until you add them too.

When the result is right, save it. DAX query view shows a link above each defined measure: **Update model: Add new measure** for a new one, or **Update model: Overwrite measure** when your formula differs from the model's. **Update model with changes** saves them all at once. If you put `///` comment lines just above a `MEASURE`, **Update model with changes** saves them as the measure's description.

## Errors everyone hits

Most errors start with `Query (line, column)`: where the engine gave up. The real mistake is often a little earlier, as in error 4 below.

**1. A comma after the last item.**

```dax
SUMMARIZECOLUMNS (
    product[CategoryName],
    "Revenue", [Revenue],     -- comma after the last item
)
```

> Argument '4' in SUMMARIZECOLUMNS function is required.

The comma promises one more item. Remove it.

**2. A measure without a name.**

```dax
SUMMARIZECOLUMNS ( product[CategoryName], [Revenue] )
```

> The SUMMARIZECOLUMNS function only accepts fully qualified column reference as group by columns.

Without a name in quotes in front of it, `[Revenue]` sits where the engine expects a group-by column. Write `"Revenue", [Revenue]`.

**3. Measures before columns.**

```dax
SUMMARIZECOLUMNS ( "Revenue", [Revenue], product[CategoryName] )
```

> Function SUMMARIZECOLUMNS expects a column name as argument number 3.

Group-by columns come first, then the measures.

**4. Forgetting `EVALUATE`.** A query that starts straight with `SUMMARIZECOLUMNS (` gives:

> Query (2, 12) The syntax for '[CategoryName]' is incorrect.

The message points at the first column on line 2, but the missing word belongs on line 1.

**5. A filter written as a condition.** `'date'[Year] = 2025` looks like a filter, but in the filter slot of `SUMMARIZECOLUMNS` it fails:

> A single value for column 'Year' in table 'date' cannot be determined. ...

A condition needs one Year to compare with 2025, and the model has many years. The filter slot takes a table of values, like `TREATAS ( { 2025 }, 'date'[Year] )` from step 6.

**6. Curly quotes from a web page or a chat.** Text pasted from a document can bring in "smart" quotes, `‘product’` instead of `'product'`:

> Invalid token, Line 1, Offset 10, ‘.

Retype the quotes in the editor.

## The less common keywords

You'll use the parts above every day. A few more exist:

- **`START AT`** comes after `ORDER BY` and skips the rows before a value. `ORDER BY product[CategoryName] START AT "Computers"` returns 5 rows, from Computers to TV and Video. It's rarely used, and it isn't a good way to page through rows in an app. [The Fabric app guide](https://goldlayerdata.com/post.html?slug=dax-queries-for-fabric-apps) shows why.
- **`TABLE` and `COLUMN`** in `DEFINE` are accepted, but Microsoft says they're meant for internal use only and can cause errors when the query runs. Skip them.
- **`FUNCTION`** in `DEFINE` creates a [user-defined function](https://learn.microsoft.com/dax/best-practices/dax-user-defined-functions) for the query. `FUNCTION AddTax = ( amount : NUMERIC ) => amount * 1.2`, then `EVALUATE { AddTax ( 100 ) }`, returns 120. It needs a model at compatibility level 1702 or higher.
- **Date literals.** `dt"2026-11-01"` is a date, so you don't need `DATE ( 2026, 11, 1 )`.

## The whole outline on one card

```dax
// comments can go anywhere
DEFINE                                  -- optional, once, before the first EVALUATE
    VAR _name = <value or table>
    MEASURE table[Name] = <expression>
    FUNCTION Name = ( param : TYPE ) => <expression>

EVALUATE <table expression>             -- required, one or more
ORDER BY <expression> [ASC | DESC], ... -- optional, per EVALUATE
START AT <value>, ...                   -- optional, only after ORDER BY
```

With this, you can read any query Power BI writes and start writing your own. From here, [DAX queries for Fabric apps](https://goldlayerdata.com/post.html?slug=dax-queries-for-fabric-apps) shows the query behind each kind of visual and what changes in an app.

## Sources

- [DAX queries](https://learn.microsoft.com/dax/dax-queries), Microsoft Learn: the keywords, DEFINE rules, ORDER BY and START AT.
- [DAX syntax](https://learn.microsoft.com/dax/dax-syntax-reference), Microsoft Learn: naming rules, quotes and date literals.
- [Work with DAX query view](https://learn.microsoft.com/power-bi/transform-model/dax-query-view), Microsoft Learn: Run, Format, Quick queries (including Define with references), the Result dropdown, Update model, measure descriptions, and the web editor.
- [SUMMARIZECOLUMNS](https://learn.microsoft.com/dax/summarizecolumns-function-dax), [TREATAS](https://learn.microsoft.com/dax/treatas-function), [ROW](https://learn.microsoft.com/dax/row-function-dax) and [Table constructor](https://learn.microsoft.com/dax/table-constructor), Microsoft Learn.
- [INFO.VIEW.MEASURES](https://learn.microsoft.com/dax/info-view-measures-function-dax), Microsoft Learn: listing measures and their formulas.
- [DAX user-defined functions](https://learn.microsoft.com/dax/best-practices/dax-user-defined-functions), Microsoft Learn: FUNCTION and the compatibility level.
