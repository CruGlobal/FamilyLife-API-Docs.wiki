## Get Access Token
Client credentials (client_id and client_secret) can be requested from FL App Dev team.  
An access token is valid for 7 days.

### Request
`POST https://forms-api.familylife.com/oauth2/token/`
#### Body
```
grant_type=client_credentials&client_id=024gdg324&client_secret=153640435232364645
```

### Response
```json
{
    "access_token": "agsTGGshdh47474532ghdfhdfh",
    "token_type": "bearer",
    "expires_in": 604799
}
```

