You first stop should be `sq CMD --help`, e.g. `sq src --help`.

## add

`sq add`: Add a data source.

```
Add data source specified by LOCATION and optionally identified by @HANDLE.
The format of LOCATION varies, but is generally a DB connection string, a
file path, or a URL.

  DRIVER://USER:PASS@HOST:PORT/DBNAME
  /path/to/local/file.ext
  https://sq.io/data/test1.xlsx

If flag --handle is omitted, sq will generate a handle based
on LOCATION and the source driver type.

If flag --driver is omitted, sq will attempt to determine the
type from LOCATION via file suffix, content type, etc.. If the result
is ambiguous, specify the driver type via flag --driver.

Flag --opts sets source-specific options. Generally opts are relevant
to document source types (such as a CSV file). The most common
use is to specify that the document has a header row:

  $ sq add actor.csv --opts=header=true

Available source driver types can be listed via "sq driver ls".

At a minimum, the following drivers are bundled:

  sqlite3    SQLite                               
  postgres   PostgreSQL                           
  sqlserver  Microsoft SQL Server                 
  mysql      MySQL                                
  csv        Comma-Separated Values               
  tsv        Tab-Separated Values                 
  json       JSON                                 
  jsona      JSON Array: LF-delimited JSON arrays 
  jsonl      JSON Lines: LF-delimited JSON objects
  xlsx       Microsoft Excel XLSX

Usage:
  sq add [--driver=TYPE] [--handle=@HANDLE] LOCATION [flags]

Examples:
  # add a Postgres source; will have generated handle @sakila_pg
  $ sq add 'postgres://user:pass@localhost/sakila?sslmode=disable'
  
  # same as above, but explicitly setting flags
  $ sq add --handle=@sakila_pg --driver=postgres 'postgres://user:pass@localhost/sakila?sslmode=disable'

  # same as above, but with short flags
  $ sq add -h @sakila_pg --d postgres 'postgres://user:pass@localhost/sakila?sslmode=disable'

  # add a SQL Server source; will have generated handle @sakila_mssql or similar
  $ sq add 'sqlserver://user:pass@localhost?database=sakila' 
  
  # add a sqlite db
  $ sq add ./testdata/sqlite1.db

  # add an Excel spreadsheet, with options
  $ sq add ./testdata/test1.xlsx --opts=header=true
  
  # add a CSV source, with options
  $ sq add ./testdata/person.csv --opts=header=true

  # add a CSV source from a server (will be downloaded)
  $ sq add https://sq.io/testdata/actor.csv


Flags:
  -d, --driver string   Explicitly specify the data source driver to use
      --opts string     Driver-dependent data source options
  -h, --handle string   Handle for the source
      --help            help for add

Global Flags:
  -M, --monochrome   Don't colorize output
  -v, --verbose      Print verbose output, if applicable

```

## src

`sq src`: Get or set active data source.


```
Get or set active data source. If no argument provided, get the active data
source. Otherwise, set @HANDLE as the active data source.

Usage:
  sq src [@HANDLE] [flags]

Examples:
  # get active data source
   $ sq src

   # set @my1 as active data source
   $ sq src @my1

Flags:
      --help   help for src

Global Flags:
  -M, --monochrome   Don't colorize output
  -v, --verbose      Print verbose output, if applicable
```