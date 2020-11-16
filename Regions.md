[home](https://github.com/TOMP-WG/TOMP-API/wiki/) > [[Operator information]] > [[Regions]] 

The region endpoint returns a list of regions. Each region is described by an id (self generated or descriptive), a name and a polygon. __The polygon MUST be closed__. This means the last and the first point in the polygon must be the same.

| field | required | description |
| ----- | -------- | ----------- | 
| regionId | * | Unique identifier for this region. |
| name | * | Public name for this region, matches Content-Language (see [[Information]]) |
| serviceArea | * | geojsonPolygon: geojson representation of a polygon. First and last point must be equal. See also https://geojson.org/geojson-spec.html#polygon and example https://geojson.org/geojson-spec.html#id4 |