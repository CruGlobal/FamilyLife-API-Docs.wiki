## Fields
Field | Type | Description
---- |:----:| -----------
id | integer | AOP user session Id
userId | integer | AOP API user Id
sessionNumber | integer | AOP session number 

## Get User Sessions
### Request
`GET /accounts/{userId}/sessions/`
#### Query Parameters
Name | Type | Description
---- |:----:| -----------
sessionNumber | integer | Filter user sessions using AOP session number

### Response
```json
Status: 200 OK
{
    "data": [
        {
            "id": 191,
            "userId": 7,
            "sessionNumber": 1
        },
        {
            "id": 192,
            "userId": 7,
            "sessionNumber": 2
        }
    ],
    "pagination": {
        "currentPage": 1,
        "pageSize": 2,
        "totalPages": 4,
        "totalCount": 8
    }
}
```

## Get User Session
### Request
`GET /accounts/{userId}/session/{userSessionId}`

### Response
```json
Status: 200 OK
{
    "id": 191,
    "userId": 7,
    "sessionNumber": 1
}
```