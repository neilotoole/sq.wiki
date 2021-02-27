`sq` is a swiss army knife for data.

`sq` provides a `jq`-style syntax to query, join, migrate, and export data from a variety of data sources, such as Postgres, SQLite, SQL Server, MySQL, Excel or CSV, with the ability to fallback to actual SQL for trickier work. In essence, `sq` treats every data source as if it were a SQL database. `sq` also provides several handy commands such as `inspect`, `ping`, or `tbl copy`.

Read the [tutorial](Tutorial) and [cookbook](Cookbook).

## Concepts

- `sq` is the command-line utility itself.
- `SLQ` is the formal name of `sq`'s language, similar to `jq` syntax.
- `source` is a specific data source such as a database instance, or Excel or CSV file etc.. A `source` has a:
  - `type`: such as `postgres`, `sqlserver`, `csv`, or `xlsx`; effectively `type` means the _source driver type_.
  - `location`: the location of the _source_, such as `postgres://sakila:****@localhost/sakila` or `/Users/neilotoole/sq/xl_demo.xlsx`.
  - `handle`: which is how `sq` refers to that particular _source_, e.g. `@sakila_pg` or `@xl_demo`. A `handle` must begin with `@`.
- `active source` is the _source_ upon which `sq` acts if no other source is specified.
- `scratchdb` means the _scratch_ or temporary database that `sq` uses for under-the-hood activity such as converting a non-SQL source like XLSX to relational format.
- `joindb` is similar to `scratchdb`, but is used for cross-source joins.
- `monotable` means that the _source_ type is really only a single table, such as CSV: that single table is named `data`.


Next, read the [tutorial](Tutorial).

## Install
`sq` can be installed from source, or via package managers for various platforms.

It is strongly advised to install [shell completion](#shell-completion).

### From source

From the `sq` project dir:

```shell script
$ go install
```

The simple go install does not populate the binary with build info that
is output via the `sq version` command. To do so, use [mage](https://magefile.org/).

```shell script
$ brew install mage
$ mage install
```

### brew (macOS)
Requires [brew](http://brew.sh).

```sh
$ brew install neilotoole/sq/sq
```

Or to upgrade:

```sh
$ brew upgrade sq
```

### scoop (Windows)
Requires [scoop](http://scoop.sh).

```sh
$ scoop bucket add sq https://github.com/neilotoole/sq
$ scoop install sq
```

To upgrade:

```sh
$ scoop upgrade sq
```


### deb

The `deb` package is not currently published to a repository, so we'll need to directly reference the packages as published in [releases](https://github.com/neilotoole/sq/releases).

Thus, download the `.deb` file and then install.

```shell script
$ curl -fsSLO https://github.com/neilotoole/sq/releases/latest/download/sq-linux-amd64.deb && sudo apt install -y ./sq-linux-amd64.deb && rm ./sq-linux-amd64.deb 
```

### rpm

As per `deb`, the `.rpm` is not published to a repository, so directly reference the package as published in [releases](https://github.com/neilotoole/sq/releases/latest).


Via `yum`:

```shell script
$ yum localinstall -y https://github.com/neilotoole/sq/releases/latest/download/sq-linux-amd64.rpm
```

Via `rpm`:

```shell script
$ sudo rpm -i https://github.com/neilotoole/sq/releases/latest/download/sq-linux-amd64.rpm
```

### tarball
Download the appropriate `.tar.gz`  or `.zip` file from GitHub [releases](https://github.com/neilotoole/sq/releases/latest), and extract the binary from the archive.

## Shell completion

Shell completion is available for `bash`, `zsh`, `fish`, and `powershell`.

Execute `sq completion --help` for installation instructions.

## Version

You can check the `sq` version like this:

```sh
$ sq --version
sq 0.14.5    #4faf1608    2020-12-30T19:38:47Z
```

## Getting Started
After `sq` is installed, `sq help` and see the examples. And also see [tutorial](Tutorial).

<a id="issues"></a>
## Issues

File any bug reports or other issues [here](https://github.com/neilotoole/sq/issues).
When filing a bug report, submit a log file. For example, this:

```sh
SQ_LOGFILE=./sq.log sq [some command]
```
will create `sq.log` in the current dir. That `sq.log` file should be submitted with the bug report.


## Config
By default, `sq` stores its config in `~/.config/sq/sq.yml`.

### Logging
By default, `sq` debug logging is disabled. For one-time logging, this will
generate a `sq.log` file in the current dir:

```sh
SQ_LOGFILE=./sq.log sq [some command]
```

To enable logging generally, add this line to your `.bashrc` or `.zshrc` etc..

```sh
export SQ_LOGFILE=~/.config/sq/sq.log
```

For Windows, set the `SQ_LOGFILE` environment variable per the usual mechanism.
