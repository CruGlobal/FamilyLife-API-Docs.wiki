## Fields
Field | Type | Description
---- |:----:| -----------
id | Integer | User campaign Id
userId | String | AOP user Id
campaignCode | String | Campaign code value
createdAt | DateTime | Record creation date (UTC)

## Get User Campaign
### Request
`GET /accounts/{userId}/campaigns/{userCampaignId}`
### Response
```json
Status: 200 OK
{
    "id": 1,
    "userId": 99,
    "campaignCode": "99WPOAOPGN",
    "createdAt": "2018-07-10T13:59:38.14661"
}
```

## Create User Campaign
### Request
`POST /accounts/{userId}/campaigns/`

#### Request Body
```json
{
    "campaignCode": "99WPOAOPGN"
}
```

### Response
```json
Status: 201 OK
{
    "id": 1,
    "userId": 99,
    "campaignCode": "99WPOAOPGN",
    "createdAt": "2018-07-10T13:59:38.14661"
}
```

