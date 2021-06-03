## Schema Field Entries - Switch Entries

`ixp_list.[].switch` - a JSON array of physical switches in production at the IXP.

`ixp_list.[].switch.[].id` - a numeric switch identifier. Where possible, this index number should be consistent across exports. As the index is intended only to be used as an internal index within the schema, it is not required to be consistent across exports and json consumer code should assume that it is not consistent across exports.

`ixp_list.[].switch.[].name` - the DNS name of the switch.

`ixp_list.[].switch.[].colo` - the colocation facility name where the switch is located.x

`ixp_list.[].switch.[].pdb_facility_id` - the PeeringDB facility ID of the colocation centre where the switch is located.

`ixp_list.[].switch.[].city` - the city where the switch colocation centre is located.

`ixp_list.[].switch.[].country` - the 2-character ISO3166 country code where the switch colocation centre is located.
