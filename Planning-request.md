# Description
The planning request contains all information to create a planning.

| field | required | description | 
| --- | --- | --- | 
| from | * | The starting location. See [[Place]], this contains at least a lon/lat combination (WGS84), but can contain also additional (required) information |
| radius | | Maximum distance in **meters **a user wants to travel to reach the travel option |
| to | | The end location. See [[Place]]. Is optional in case of the scenario 'I want to use this asset'. In most (planned) cases it should contain the end location |
| departureTime	| | The intended departure time. If left out and no arrivalTime is set, the current time should be assumed. [ISO 8601](https://xml2rfc.tools.ietf.org/public/rfc/html/rfc3339.html#rfc.section.5.6) |
| arrivalTime | | The intended arrival time, at the to place if set otherwise the time the user intends to stop using the asset. |
| nrOfTravelers | * | minimum: 1 The number of people that intend to travel, including the customer. |
| travelers | | Specification per [[Traveler]]. |
| useAssets | | A list of assetIds, referring to /operator/available-assets. Used in case of map-oriented planning/booking | 
| userGroups | | A list of user groups, that might be used to expose extra assets for members-only |
| useAssetTypes	| | comparable with `useAssets`, but now referring to assetTypes from /operator/available-assets |

