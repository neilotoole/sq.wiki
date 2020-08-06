`sq` is a swiss army knife for data.

This wiki is the documentation source for the preview releases of `sq`.

> **Caution:** `sq` is still in pre-release. Amongst other issues, expect poor performance with large datasets. Expect to [file bugs](#issues).

Read the [overview](Overview) and [tutorial](Tutorial).

## Installation
`sq` can be installed via package managers for various platforms.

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
scoop bucket add sq https://github.com/neilotoole/sq-preview
scoop install sq
```

To upgrade:

```sh
scoop upgrade sq
```


### deb

The `deb` package is not currently published to a repository, so we'll need to directly reference the packages as published in [releases](https://github.com/neilotoole/sq-preview/releases).

Download the `.deb` file (replace `v0.5.24` below with the appropriate version) and then install.

```shell script
$ curl -fsSLO https://github.com/neilotoole/sq-preview/releases/download/v0.5.24/sq-0.5.24-linux-amd64.deb
$ sudo apt install -y ./sq-0.5.24-linux-amd64.deb
$ rm ./sq-0.5.24-linux-amd64.deb
```

### rpm

As per `deb`, the `rpm` is not published to a repository, so directly reference the package as published in [releases](https://github.com/neilotoole/sq-preview/releases).


Via `yum`:

```shell script
$ yum localinstall -y https://github.com/neilotoole/sq-preview/releases/download/v0.5.24/sq-0.5.24-linux-amd64.rpm
```

Via `rpm`:

```shell script
$ sudo rpm -i https://github.com/neilotoole/sq-preview/releases/download/v0.5.24/sq-0.5.24-linux-amd64.rpm
```

### tarball
Download the appropriate `.tar.gz` or `.zip` file from GitHub [releases](https://github.com/neilotoole/sq-preview/releases), and extract the binary from the archive.



## Version

You can check the `sq` version like this:

```sh
$ sq --version
sq 0.5.4                #dc8ddba0       2020-03-04T04:07:21Z
```

## Getting Started
After `sq` is installed, `sq help` and see the examples. And read the [overview](Overview) and [tutorial](Tutorial).

<a id="issues"></a>
## Issues

File any bug reports or other issues [here](https://github.com/neilotoole/sq-preview/issues).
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
