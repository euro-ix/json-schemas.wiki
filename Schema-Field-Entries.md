## Schema Field Entries

`version` - this is the numeric version of the schema definition from the github tag. This should be set to one of the following values:

* `0.3`
* `0.4`
* `0.5`

`timestamp` - this is the timestamp that the data was exported from the IXP.  This must be specified in [ISO8601](https://en.wikipedia.org/wiki/ISO_8601) combined date+time format using the UTC time zone.  E.g. `2015-07-16T10:08:09Z` which refers to July 16, 2015 at 8 minutes past 10 in the morning.  The year must be specified in YYYY format.  Implementers must not use US-style MM-DD-(YY)YY or European style DD-MM-(YY)YY format.  The time should be specified in 24h format, and not contain am/pm signifiers.

`ixp_list` - an array of IXP infrastructures which are operated by the IXP.

`ixp_list.[].ixp_id` - a numeric IXP identifier.  Where possible, this index number should be consistent across exports.  However as the index is primarily intended to be used as an internal index within the schema, it is not required to be consistent across exports.

`ixp_list.[].shortname` - this is the short operating name of the IXP, in contrast to the full legal name of the entity.  For example, `INEX` rather than `Internet Neutral Exchange Association Limited`.

`ixp_list.[].name` - this is the full legal name of the IXP.  For example, `Internet Neutral Exchange Association Limited` rather than `INEX`.

`ixp_list.[].url` - the full IXP web site URL.  This URL should contain the protocol, e.g. `http://www.inex.ie/` or `https://www.inex.ie/`, not just `www.inex.ie`.

`ixp_list.[].stats_api` - the URL of the Euro-IX statistics export schema as presented by the IXP.  This schema has not yet been defined, so as of version 0.5 of the member list schema, this entry should be omitted from the output or else left blank.