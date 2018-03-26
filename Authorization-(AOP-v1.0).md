The access token is valid for 12 hours and must be supplied with every request through an Authorization header.  
`Authorization: Bearer {access token}`

## Get Access Token (The Key SSO)

### Request
`POST /cas/token/`

#### Request Body
```json
{
    "casServiceTicket": "{cas service ticket}"
}
```

### Response
#### Successful Response
```json
Status: 200 OK
{
    "token": "{generated access_token}",
    "expiration": "2018-12-31T00:00:00Z",
    "userId": 999,
    "isNewUser": true,
    "ssoGuid": "08ab7cb3-b1d0-44b2-94c8-f11136b4vc8c"
}
```
#### Successful Response Object
Field | Type | Description
---- |:----:| -----------
token | String | required field
expiration | DateTime | required field
userId | Int64 | required field
isNewUser | Boolean | required field
ssoGuid | Guid | required field

#### Error Response
```json
Status: 400 Bad Request
{
    "message": "{error message}"
}
```
