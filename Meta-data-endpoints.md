When interacting with Xakia's API's, entities use Id properties for referencing other entities. In the Xakia application these are mapped at run time. Integrators using the Xakia public API will need to perform this action themselves.

## Get Metadata
Metadata API's are defined in the Open API definition, [Admin definition](https://xapi-au.xakiatech.com/apibrowser/index.html).

### Location Settings
The location settings API will return all data for a location
`GET /v2/locationsettings`

In the event more fine grained data retrieval is required, the following entities may be sufficient:
- Categories - `GET /v2/categories`
- Sub-Categories - `GET /v2/category/{categoryId}/subcategories`
- Divisions - `GET /v2/divisions`
- Sub-Divisions - `GET /v2/division/{divisionId}/subdivisions`
- Parties - `GET /v2/parties`

