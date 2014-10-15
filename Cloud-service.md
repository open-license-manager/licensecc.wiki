# Cloud Service

## Domain

**Software Provider**
* PK ProviderId
* Email (UNIQUE)

**Product**
* PK ProductId
* FK Provider

**License**
* PK LicenceId (AUTO)
* FK Product
* Start Date
* End Date
* Host Id (NULL)

**Software User**
* PK UserId
* Email (NULL)