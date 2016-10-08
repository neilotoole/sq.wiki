Welcome to the `sq` wiki.

`sq` - simple queryer for structured data - is a command line tool that provides simple, uniform access to structured data across many common data sources. For command line help, execute `sq help`. For full usage, see the [online manual](http://neilotoole.io/sq).


## Dev stuff

Decent testing command

```
sq '@excel1.user_sheet, @pq1.tbladdress | join(.A==.uid) | .uid, .C, .city, .country'
```