## Get Access Token
Client credentials (client_id and client_secret) can be requested from FamilyLife App Dev team.  
The access token is valid for 7 days and must be supplied with every request through an Authorization header `Authorization: Bearer agsTGGshdh47474532ghdfhdfh`.

### Request
`POST https://forms-api.familylife.com/oauth2/token/`
#### Request Body
```
grant_type=client_credentials&client_id=exampleclientid&client_secret=exampleclientsecret
```

### Response
```json
Status: 200 OK
{
    "access_token": "newgeneratedtokenvalue",
    "token_type": "bearer",
    "expires_in": 604799
}
```

