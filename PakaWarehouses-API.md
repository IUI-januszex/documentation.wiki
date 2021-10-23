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
`{
    "idGlobalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string
}`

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

## PUT /api/GlobalWarehouse/{id}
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
`{	
	"count":int,
	'message': 'LocalWarehouse have been removed'
}`

## DELETE /api/GlobalWarehouse/{id}
### Args
Request param: id \
### Response
`{
	'message': 'globalWarehouse have been removed'
}`


# WAREHOUSES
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
	"idGlobalWarehouse":int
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
	"idGlobalWarehouse":int
}`

## POST /api/LocalWarehouse
### Args
Request body:
`{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
	"idGlobalWarehouse":int
}`
### Response
`{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
	"idGlobalWarehouse":int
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
	"idGlobalWarehouse":int
}`
### Response
`{
    "idLocalWarehouse":int,
    "city":string,
    "street":string,
    "number":string,
    "postalCode":string,
	"idGlobalWarehouse":int
}`

## DELETE /api/LocalWarehouse
### Args
no args
### Response
`{	
	"count":int,
	'message': 'LocalWarehouse have been removed'
}`

## DELETE /api/LocalWarehouse/{id}
### Args
Request param: id \
### Response
`{
	'message': 'localWarehouse have been removed'
}`
