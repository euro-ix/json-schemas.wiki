## Schema Field Entries

`version` - this is the numeric version of the schema definition from the github tag. This should be set to one of the following values:

* `0.3`
* `0.4`
* `0.5`

`timestamp` - this is the timestamp that the data was exported from the IXP.  This must be specified in [ISO8601](https://en.wikipedia.org/wiki/ISO_8601) combined date+time format using the UTC time zone.  E.g. `2015-07-16T10:08:09Z` which refers to July 16, 2015 at 8 minutes past 10 in the morning.  The year must be specified in YYYY format.  Implementers must not use US-style MM-DD-(YY)YY or European style DD-MM-(YY)YY format.  The time should be specified in 24h format, and not contain am/pm signifiers.
