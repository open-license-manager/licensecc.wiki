# Backoffice

## Domain

**Software Provider**
* PK ProviderId
* Email (UNIQUE)
* PrivateKey (UNIQUE)

**Product**
* PK1 ProductId
* PK2 ProviderId

**Software User**
* PK1 UserId
* PK2 ProviderId
* Email (UNIQUE)

**License**
* PK LicenceId (AUTO)
* FK ProductId, UserId
* StartDate
* EndDate (NULL)
* HostId (NULL)


## Use Cases

**Software Provider Sign Up**

**Software Provider Sign In**

**Create New License**

**(Renew License)**

**(Email Expiring Licenses)**