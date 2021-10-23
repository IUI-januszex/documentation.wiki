# WAREHOUSES
## GET /api/GlobalWarehouse
### Args
no args
### Response
`[{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string
}]`

## GET /api/GlobalWarehouse/{id}
### Args
Request param: id
### Response
`[{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string
}]`

## POST /api/GlobalWarehouse
### Args
Request body: \
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string
}`
### Response
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string
}`

## PUT /api/parcel-type/{id}
### Args
Request param: id \
Request body: \
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string
}`
### Response
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string
}`

## DELETE /api/GlobalWarehouse
### Args
no args
### Response
{	
	"count":int,
	'message': 'LocalWarehouse have been removed'
}

## DELETE /api/GlobalWarehouse/{id}
### Args
Request param: id \
Request body: \
### Response
`{
	'message': 'globalWarehouse have been removed'
}`
