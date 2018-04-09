## Fields
Field | Type | Description
---- |:----:| -----------
id | Int64 | AOP user session Id
userId | Int64 | AOP API user Id
sessionNumber | Int32 | AOP session number 

## Get User Sessions
### Request
`GET /accounts/{userId}/sessions/`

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