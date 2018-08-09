## Fields
Field | Type | Description
---- |:----:| -----------
id | Integer | Child arrow Id
userId | String | AOP user Id
childName| String | Required field
birthMonth | Integer |
birthYear | Integer |
arrowCompletedAt | Boolean | Digital arrow completion date (UTC)
createdAt | DateTime | Record creation date (UTC)
updatedAt | DateTime | Record last update date (UTC)

## Get Arrows
### Request
`GET /accounts/{userId}/arrows/`
#### Query Parameters
Name | Type | Description
---- |:----:| -----------
pageSize | Integer | Pagination page size (default is 10)
page | Integer | Pagination page number

### Response
```json
Status: 200 OK
{
    "data": [
        {
            "id": 1,
            "userId": 1,
            "childName": "Jonny",
            "birthMonth": null,
            "birthYear": null,
            "arrowCompletedAt": null,
            "createdAt": "2018-03-30T12:31:13",
            "updatedAt": "2018-04-09T04:32:45"
        }
    ],
    "pagination": {
        "currentPage": 1,
        "pageSize": 10,
        "totalPages": 1,
        "totalCount": 1
    }
}
```

## Get Arrow
### Request
`GET /accounts/{userId}/arrows/{arrowId}`
### Response
```json
Status: 200 OK
{
    "id": 1,
    "userId": 1,
    "childName": "Jonny",
    "birthMonth": null,
    "birthYear": null,
    "arrowCompletedAt": null,
    "createdAt": "2018-03-30T12:31:13",
    "updatedAt": "2018-04-09T04:32:45"
}
```

## Create Arrow
### Request
`POST /accounts/{userId}/arrows/`

#### Request Body
```json
{
    "childName": "My son",
    "birthMonth": 12,
    "birthYear": 2014
}
```

### Response
```json
Status: 200 OK
{
    "id": 11,
    "userId": 1,
    "childName": "My son",
    "birthMonth": 12,
    "birthYear": 2014,
    "arrowCompletedAt": null,
    "createdAt": "2018-03-30T12:31:13",
    "updatedAt": "2018-04-09T04:32:45"
}
```

## Create Arrows BATCH
### Request
`POST /accounts/{userId}/arrows/batch/`

#### Request Body
```json
[
	{
    		"userId": {userId},
    		"childName": "My son",
    		"birthMonth": 12,
    		"birthYear": 2014
	},
	{
    		"userId": {userId},
    		"childName": "My daughter",
    		"birthMonth": 8,
    		"birthYear": 2009,
	}
]

```

### Response
```json
Status: 200 OK
{
    "batchOperationResult": 
	{
		"message": "Successfully upserted 2 child arrows."
	}
}
```

## Update Arrow
### Request
`PUT /accounts/{userId}/arrows/{arrowId}`

#### Request Body
```json
{
    "childName": "My son",
    "arrowCompletedAt": "2018-04-09T12:32:00"
}
```

### Response
```json
Status: 200 OK
{
    "id": 11,
    "userId": 1,
    "childName": "My son",
    "birthMonth": 12,
    "birthYear": 2014,
    "arrowCompletedAt": "2018-04-09T12:32:00",
    "createdAt": "2018-03-30T12:31:13",
    "updatedAt": "2018-04-09T12:32:00"
}
```

## Delete Arrow
### Request
`DELETE /accounts/{userId}/arrows/{arrowId}`

### Response
```json
Status: 200 OK
```