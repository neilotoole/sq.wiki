`sq` is a swiss army knife for data. `sq` makes a multitude of data sources (databases, Excel, CSV, XML etc.) available as relational data and provides a uniform mechanism for performing the common operations on those data sources: queries, joins, inspection, migration.

In essence, `sq` treats every source as if it were a SQL database. It provides a small [jq](https://stedolan.github.io/jq/)-like syntax for doing a lot of what you need to do, with the ability to fall back to actual SQL for trickier work.

Read the [tutorial](Tutorial).

## Concepts

- `sq` is the command-line utility itself.
- `SLQ` is the formal name of `sq`'s language, similar to `jq` syntax.
- `source` is a specific data source such as a database instance, or Excel or CSV file etc.. A `source` has a:
  - `type`: such as `postgres`, `sqlserver`, `csv`, or `xlsx`; effectively `type` means the _source driver type_.
  - `location`: the location of the _source_, such as `postgres://sakila:****@localhost/sakila?sslmode=disable` or `/Users/neilotoole/sq/xl_demo.xlsx`.
  - `handle`: which is how `sq` refers to that particular _source_, e.g. `@sakila_pg` or `@xl_demo`.
- `active source` is the _source_ upon which `sq` acts if no other source is specified.
- `scratchdb` means the _scratch_ or temporary database that `sq` uses under-the-hood activity such as converting a non-SQL source like XLSX to relational format.
- `joindb` is similar to `scratchdb`, but is used for cross-source joins.
- `monotable` means that the _source_ type is really only a single table, such as CSV: that single table is named `data`.
