# Matters examples

### Get a matter by Id
Contains Matter meta data.

`GET /v2/matter/{matterId}`

### Get a matter by number
`GET /v2/matter/matternumber/{number}`

### Get all status updates and notes for a matter.
`GET /v2/matter/{matterId}/activity`


# Contracts examples

### Get a contract by Id

Contains contact meta data, linked matter and associated documents.

`GET /v2/contracts2/{contractId}`

### Get all linked contracts for a matter
`GET /v2/contracts2/contractsbymatter/{matterId}`


# Documents examples
### DMS Providers

Get the locations DMS providers contract to retrieve the DMS provider Id. This is required for all interaction with the documents API.

`GET /v2/location/dmsproviders`

`DmsProviderId : DmsProviderType == "XakiaDms"`

### Get document and folder metadata for on a Matter

`GET /v2/dms/{dmsProviderId}/matter/{matterId}/documents`

### Get the document blob

`GET /v2/dms/{dmsProviderId}/matter/{matterId}/document/{documentId}`


### Get a contract document blob

`GET /v2/dms/{dmsProviderId}/contract2/{contractId}/document/{documentId}`


See Swagger definition for all operations.
