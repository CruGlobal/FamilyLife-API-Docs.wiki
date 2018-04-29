The access token is valid for 12 hours and must be supplied with every request through an Authorization header.  
`Authorization: Bearer {access token}`

## Get Access Token (The Key SSO)

### Request
`POST /cas/token/`

#### Request Body
```json
{
    "casServiceTicket": "{cas service/proxy ticket}"
}
```

### Response
#### Successful Response
```json
Status: 200 OK
{
    "token": "{generated access token}",
    "expiration": "2018-12-31T00:00:00Z",
    "userId": 999,
    "isNewUser": true,
    "isProfileComplete": false,
    "ssoGuid": "08ab7cb3-b1d0-44b2-94c8-f11136b4vc8c"
}
```
#### Successful Response Object
Field | Type | Description
---- |:----:| -----------
token | String | AOP API access token value
expiration | DateTime | Access token expiration date and time (UTC)
userId | Integer| AOP API user Id value
isNewUser | Boolean | Indication if the user was imported from the Key SSO or if existing AOP API user. **Important -** when return value is `true`, user account needs to be updated with complete information. Only email, first name and last name are imported from the Key SSO. 
isProfileComplete | Boolean | Value is true when all required field are populated for the user 
ssoGuid | Guid | The Key SSO system guid/Id

#### Error Response
```json
Status: 403 Unauthorized
{
    "message": "{error message}"
}
```
