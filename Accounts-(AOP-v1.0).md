## Fields
Field | Type | Description
---- |:----:| -----------
id| Int64 | AOP API user Id
firstName | String | Required field
lastName | String | Required field
emailAddress | String | Required field and must be valid email address
postalCode | String | Required field and must be valid postal code format for US and CA
country | String | Required field and must be valid country iso alpha-2 code
preferredLanguage | String  | The Key SSO system guid/Id
isDigitalExperienceUser | Boolean |
isGroupParticipant | Boolean |
isGroupLeader| Boolean |
leaderAccessCode | String |
maritalStatus | String |
anniversaryDate | DateTime |
knowsJesusPersonally | Boolean |
hasChildren | Boolean |
numberOfChildren | Int32 |
isSingleParent | Boolean |
hasStepChildren | Boolean |
churchInvolvement | String |
hasInvitedSomebody | Boolean |
ssoGuid | Guid | The Key SSO system guid/Id
createdAt | DateTime | Record creation date (UTC)
updatedAt | DateTime | Record last update date (UTC)

## Get Account
### Request
`GET /accounts/{userId}`

### Response
```json
Status: 200 OK
{
    "id": 7,
    "firstName": "Bob",
    "lastName": "Smith",
    "emailAddress": "smith@familylife.com",
    "gender": "Male",
    "postalCode": "72116",
    "country": "US",
    "preferredLanguage": "English",
    "isDigitalExperienceUser": true,
    "isGroupParticipant": false,
    "isGroupLeader": false,
    "leaderAccessCode": null,
    "maritalStatus": "Married",
    "anniversaryDate": "1990-02-20T00:00:00",
    "knowsJesusPersonally": true,
    "hasChildren": true,
    "numberOfChildren": 2,
    "isSingleParent": false,
    "hasStepChildren": false,
    "churchInvolvement": "Lay Leader",
    "hasInvitedSomebody": false,
    "ssoGuid": "08ab7cb3-b1d0-44b2-94c8-f29936b6bc9d",
    "lastLoginAt": "2018-04-07T02:07:35.249785",
    "createdAt": "2018-04-04T14:40:25.747521",
    "updatedAt": "2018-04-07T04:51:27.8377875Z"
}
```

## Update Account
### Request
`PUT /accounts/{userId}`

#### Request Body
```json
{
    "firstName": "Bob",
    "lastName": "Smith",
    "emailAddress": "smith@familylife.com",
    "postalCode": "72116",
    "country": "US",
    "preferredLanguage": "English"
}
```

### Response
```json
Status: 200 OK
{
    "id": 7,
    "firstName": "Bob",
    ...
}
```