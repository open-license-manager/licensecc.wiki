# Cloud Service

## Domain

**Software Provider**
* PK ProviderId
* Email (UNIQUE)
* PrivateKey (UNIQUE)

**Product**
* PK ProductId
* FK ProviderId

**Software User**
* PK UserId
* FK ProviderId
* Email (UNIQUE)

**License**
* PK LicenceId (AUTO)
* FK ProductId
* FK UserId
* StartDate
* EndDate (NULL)
* HostId (NULL)