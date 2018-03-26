## Authorization
The access token is valid for 12 hours and must be supplied with every request through an Authorization header.  
`Authorization: Bearer {access_token}`

## Get Access Token (The Key SSO)

### Request
`POST /cas/token/`

#### Request Body
```json
{
    "casServiceTicket": "ST-1iSys33sa70bur101"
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

#### Error Response
```json
{
    "message": "{error message}"
}
```
