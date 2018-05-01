**The user sessions get pre-generated when a user account is created.**
## Fields
Field | Type | Description
---- |:----:| -----------
id | Integer | AOP user session Id (**Important** - Id/sessionId and sessionNumber are not the same thing)
userId | Integer | AOP user Id
sessionNumber | Integer | AOP session number 
completedSegments | Integer | Number of segments saved by a user in a session

## Get User Sessions
### Request
`GET /accounts/{userId}/sessions/`
#### Query Parameters
Name | Type | Description
---- |:----:| -----------
sessionNumber | Integer | Filter user sessions using AOP session number 
pageSize | Integer | Pagination page size (default is 10)
page | Integer | Pagination page number

### Response
```json
Status: 200 OK
{
    "data": [
        {
            "id": 191,
            "userId": 7,
            "sessionNumber": 1,
            "completedSegments": 0
        },
        {
            "id": 192,
            "userId": 7,
            "sessionNumber": 2,
            "completedSegments": 2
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
```
GET /accounts/{userId}/session/{userSessionId}

GET /accounts/{userId}/session/s-{sessionNumber}
```

### Response
```json
Status: 200 OK
{
    "id": 191,
    "userId": 7,
    "sessionNumber": 1,
    "completedSegments": 0
}
```