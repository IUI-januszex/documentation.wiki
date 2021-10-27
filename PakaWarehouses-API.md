**# WAREHOUSES**

# GLOBAL WAREHOUSES
## GET /api/GlobalWarehouse
### Args
no args
### Response
`[{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
    "active":bool
}]`

## GET /api/GlobalWarehouse/{id}
### Args
Request param: id
### Response
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
    "active":bool
}`

## POST /api/GlobalWarehouse
### Args
Request body: \
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
    "active":bool
}`
### Response
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
    "active":bool
}`

## PUT /api/GlobalWarehouse/{id}
### Args
Request param: id \
Request body: \
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
    "active":bool
}`
### Response
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
    "active":bool
}`

## DELETE /api/GlobalWarehouse
### Args
no args
### Response
`{	
	"count":int,
	'message': 'globalWarehouse have been removed'
}`

## DELETE /api/GlobalWarehouse/{id}
### Args
Request param: id 
### Response
`{
	'message': 'globalWarehouse have been removed'
}`

## GET /api/globalWarehouseFilter/field=value
### Args
filed,value
### Response
`[{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
    "active":bool
}]`

# LOCAL WAREHOUSES
## GET /api/LocalWarehouse
### Args
no args
### Response
`[{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
    "idGlobalWarehouse":int,
    "active":bool
}]`

## GET /api/LocalWarehouse/{id}
### Args
Request param: id
### Response
`{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
	"idGlobalWarehouse":int,
    "active":bool
}`

## POST /api/LocalWarehouse
### Args
Request body: \
`{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
	"idGlobalWarehouse":int,
    "active":bool
}`
### Response
`{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
	"idGlobalWarehouse":int,
    "active":bool
}`

## PUT /api/LocalWarehouse/{id}
### Args
Request param: id 
Request body: 
`{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
	"idGlobalWarehouse":int,
    "active":bool
}`
### Response
`{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
	"idGlobalWarehouse":int,
    "active":bool
}`

## DELETE /api/LocalWarehouse
### Args
no args
### Response
`{	
	"count":int,
	'message': 'localWarehouse have been removed'
}`

## DELETE /api/LocalWarehouse/{id}
### Args
Request param: id \
### Response
`{
	'message': 'localWarehouse have been removed'
}`



## GET /api/localWarehouseFilter/field=value
### Args
filed,value
### Response
`[{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
    "active":bool,
    "idGlobalWarehouse":int
}]`

# RANGE POSTALCODE
## GET /api/RangePostalCode
### Args
no args
### Response
`[{
    "idRangePostalCode":string,
    "idLocalWarehouse":int
}]`

## GET /api/RangePostalCode/{id}
### Args
Request param: id
### Response
`{
    "idRangePostalCode":string,
    "idLocalWarehouse":int
}`

## POST /api/RangePostalCode
### Args
Request body:
`{
    "idRangePostalCode":string,
    "idLocalWarehouse":int
}`
### Response
`{
    "idRangePostalCode":string,
    "idLocalWarehouse":int
}`

## PUT /api/RangePostalCode/{id}
### Args
Request param: id 
Request body: 
`{
    "idRangePostalCode":string,
    "idLocalWarehouse":int
}`
### Response
`{
    "idRangePostalCode":string,
    "idLocalWarehouse":int
}`

## DELETE /api/RangePostalCode
### Args
no args
### Response
`{	
	"count":int,
	'message': 'rangePostalCode have been removed'
}`

## DELETE /api/RangePostalCode/{id}
### Args
Request param: id 
### Response
`{
	'message': 'rangePostalCode have been removed'
}`


# TRACK
## GET /api/getWarehouseFromCode
### Args
Request body:
`{
    "postalCode":string
}`
### Response
`{
    "idLocalWarehouse":int
}`


## GET /api/getTrack
### Args
Request body: \
`{
    "postalCodeSource":string,
    "postalCodeDestination":string,	
}`
### Response
`{
	"idLocalWarehouseSource":int,
	"idGlobalWarehouse1":int,
	"idGloablWarehouse2":int,
	"idLocalWarehouseDestination":int
}`