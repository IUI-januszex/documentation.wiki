# Parcel type
## GET /api/parcel-type
### Args
no args
### Response
`{[
description:string, 
id:integer($int64),
isActive:boolean,
name:string,
price:number
]}`

## GET /api/parcel-type/{id}
### Args
Request param: id
### Response
`{ 
description:string, 
id:integer($int64),
isActive:boolean,
name:string,
price:number
}`

## POST /api/parcel-type
### Args
Request body: \
`{
name:string,
description:string,
price:number
}`
### Response
`{ 
description:string, 
id:integer($int64),
isActive:boolean,
name:string,
price:number
}`

## PUT /api/parcel-type/{id}
### Args
Request param: id \
Request body: \
`{
name:string,
description:string,
price:number
}`
### Response
empty body

## DELETE /api/parcel-type/{id}
### Args
Request param: id
### Response
empty body

## PUT /api/parcel-type/{id}/change-state
Disables or enables given parcel type.
### Args
Request param: id \
Request body: \
`{
isActive:boolean
}`
### Response
empty body

## GET /api/parcel-type/{id}/parcel-count
Returns count of parcels with the given type
### Args
Request param: id
### Response
`{ 
count:integer($int64)
}`