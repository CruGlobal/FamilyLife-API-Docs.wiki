## Authorization
The access token is valid for 12 hours and must be supplied with every request through an Authorization header.  
`Authorization: Bearer {access_token}`

## Get Access Token (The Key SSO)

### Request
`POST https://aop-api.familylife.com/cas/token/`