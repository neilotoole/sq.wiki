`sq` is a swiss army knife for data.

`sq` makes a multitude of data sources (databases, Excel, CSV, XML etc.) available as relational data and provides a uniform mechanism for performing the common operations on those data sources: queries, joins, inspection, migration.

In essence, `sq` treats every source as if it were a SQL database. It provides a small [jq](https://stedolan.github.io/jq/)-like syntax for doing a lot of what you need to do, with the ability to fall back to actual SQL for trickier work.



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


Next, read the [tutorial](Tutorial).

## Install
`sq` can be installed from source, or via package managers for various platforms.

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

### brew
Requires [brew](http://brew.sh).

```sh
brew tap neilotoole/sq && brew install sq
```

Or to upgrade:

```sh
brew upgrade sq
```

### scoop
Requires [scoop](http://scoop.sh).

```sh
scoop bucket add sq https://github.com/neilotoole/sq
scoop install sq
```

To upgrade:

```sh
scoop upgrade sq
```


### deb

The `deb` package is not currently published to a repository, so we'll need to directly reference the packages as published in [releases](https://github.com/neilotoole/sq/releases).

Download the `.deb` file (replace `v0.14.5` below with the appropriate version) and then install.

```shell script
$ curl -fsSLO https://github.com/neilotoole/sq/releases/download/v0.14.5/sq-0.14.5-linux-amd64.deb
$ sudo apt install -y ./sq-0.14.5-linux-amd64.deb
$ rm ./sq-0.14.5-linux-amd64.deb
```

### rpm

As per `deb`, the `rpm` is not published to a repository, so directly reference the package as published in [releases](https://github.com/neilotoole/sq/releases).


Via `yum`:

```shell script
$ yum localinstall -y https://github.com/neilotoole/sq/releases/download/v0.14.5/sq-0.14.5-linux-amd64.rpm
```

Via `rpm`:

```shell script
$ sudo rpm -i https://github.com/neilotoole/sq/releases/download/v0.14.5/sq-0.14.5-linux-amd64.rpm
```

### tarball
Download the appropriate `.tar.gz` or `.zip` file from GitHub [releases](https://github.com/neilotoole/sq/releases), and extract the binary from the archive.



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
