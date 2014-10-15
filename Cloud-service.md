# Cloud Service

## Domain

**Software Provider**
* PK ProviderId
* Email (UNIQUE)

**Product**
* PK ProductId
* FK ProviderId

**Software User**
* PK UserId
* FK ProviderId
* Email (NULL)

**License**
* PK LicenceId (AUTO)
* FK ProductId
* FK UserId
* Start Date
* End Date
* Host Id (NULL)