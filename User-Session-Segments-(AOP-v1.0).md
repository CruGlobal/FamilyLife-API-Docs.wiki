## Fields
Field | Type | Description
---- |:----:| -----------
id | Integer | User session segment Id
sessionId | Integer | AOP user session Id
segmentNumber | Integer | Required field
segmentType | Integer | Required field and valid values are: `Take Aim` and `Arrow Project`
generalAnswers | Array | Array with general answers, should be set for Take Aim segment type
&nbsp;&nbsp;&nbsp;&nbsp; *id* | Integer | Answer record Id
&nbsp;&nbsp;&nbsp;&nbsp; *questionCode* | String | Required value, valid question code format:<br/> General take aim segment questions - `S.0.0.0`<br/> Arrow project segment questions - `A.0.0.0`<br/> *Refer to AOP Requirements document for actual numbering*
&nbsp;&nbsp;&nbsp;&nbsp; *dataType* | String | Valid values are: `String`, `Boolean`, `Number`, `Array` and `Object`
&nbsp;&nbsp;&nbsp;&nbsp; *answer* | Dymanic | Dynamic field that will accept valid String, Boolean, Number, JSON Array or JSON Object
childSpecificAnswers | Array | Array with child specific answers, can be set for Arrow Project segment type
&nbsp;&nbsp;&nbsp;&nbsp; *id* | Integer | Answer record Id
&nbsp;&nbsp;&nbsp;&nbsp; *arrowId*| Integer | Valid child arrow Id value
&nbsp;&nbsp;&nbsp;&nbsp; *questionCode* | String | Required value, valid question code format:<br/> Arrow project segment questions - `A.0.0.0`<br/> *Refer to AOP Requirements document for actual numbering*
&nbsp;&nbsp;&nbsp;&nbsp; *isUsedForDigitalArrow* | Boolean | Flag to specify whether the answer is used to construct child digital arrow 
&nbsp;&nbsp;&nbsp;&nbsp; *dataType* | String | Valid values are: `String`, `Boolean`, `Number`, `Array` or `Object`
&nbsp;&nbsp;&nbsp;&nbsp; *answer* | Dymanic | Dynamic field that will accept valid String, Boolean, Number, JSON Array and JSON Object
updatedAt | DateTime | Record last update date (UTC)

## Get User Session Segments
### Request
```
GET /accounts/{userId}/sessions/{userSessionId}/segments/

GET /accounts/{userId}/sessions/s-{sessionNumber}/segments/
```
#### Query Parameters
Name | Type | Description
---- |:----:| -----------
segmentNumber | Integer | Filter user session segments using segment number 
pageSize | Integer | Pagination page size (default is 10)
page | Integer | Pagination page number

### Response
```json
Status: 200 OK
{
    "data": [
        {
            "id": 201,
            "sessionId": 101,
            "segmentNumber": 1,
            "segmentType": "Take Aim",
            "generalAnswers": [],
            "childSpecificAnswers": [],
            "updatedAt": "2018-03-29T18:28:35.017017"
        },
        {
            "id": 202,
            "sessionId": 101,
            "segmentNumber": 2,
            "segmentType": "Arrow Project",
            "generalAnswers": [],
            "childSpecificAnswers": [],
            "updatedAt": "2018-03-30T13:56:38.424746"
        }
    ],
    "pagination": {
        "currentPage": 1,
        "pageSize": 10,
        "totalPages": 1,
        "totalCount": 2
    }
}
```

## Get User Session Segment
### Request
```
GET /accounts/{userId}/sessions/{userSessionId}/segments/{userSessionSegmentId}

GET /accounts/{userId}/sessions/s-{sessionNumber}/segments/s-{sessionNumber}-{segmentNumber}
```

### Response
```json
Status: 200 OK
{
    "id": 201,
    "sessionId": 101,
    "segmentNumber": 1,
    "segmentType": "Take Aim",
    "generalAnswers": [
        {
            "id": 301,
            "questionCode": "S.1.1.1",
            "dataType": "String",
            "answer": "Married"
        },
        {
            "id": 302,
            "questionCode": "S.1.1.2",
            "dataType": "Boolean",
            "answer": true
        },
        {
            "id": 303,
            "questionCode": "S.1.1.3",
            "dataType": "Number",
            "answer": 8
        }
    ],
    "childSpecificAnswers": [],
    "updatedAt": "2018-04-04T15:46:56.153712"
}
```

## Create User Session Segment
### Request
```
POST /accounts/{userId}/sessions/{userSessionId}/segments/

POST /accounts/{userId}/sessions/s-{sessionNumber}/segments/
```

#### Request Body
```json
{
    "segmentNumber": 4,
    "segmentType": "Arrow Project",
    "generalAnswers": [
        {
            "questionCode": "S.1.4.1",
            "answer": true
        },
        {
            "questionCode": "S.1.4.2",
            "answer": false
        },
        {
            "questionCode": "S.1.4.3",
            "answer": [
                "My parents",
                "Books",
                "Friends"
            ]
        }
    ],
    "childSpecificAnswers": [
        {
            "arrowId": 51,
            "questionCode": "A.1.4.4",
            "isUsedForDigitalArrow": false,
            "answer": "some text"
        },
        {
            "arrowId": 51,
            "questionCode": "A.1.4.5",
            "isUsedForDigitalArrow": false,
            "answer": "some text"
        }
    ]
}
```

### Response
```json
Status: 200 OK
{
    "id": 203,
    "sessionId": 101,
    "segmentNumber": 4,
    "segmentType": "Arrow Project",
    "generalAnswers": [
        {
            "id": 501,
            "questionCode": "S.1.4.1",
            "dataType": "Boolean",
            "answer": true
        },
        {
            "id": 502,
            "questionCode": "S.1.4.2",
            "dataType": "Boolean",
            "answer": false
        },
        {
            "id": 503,
            "questionCode": "S.1.4.3",
            "dataType": "Array",
            "answer": [
                "My parents",
                "Books",
                "Friends"
            ]
        }
    ],
    "childSpecificAnswers": [
        {
            "id": 601,
            "arrowId": 51,
            "questionCode": "A.1.4.4",
            "isUsedForDigitalArrow": false,
            "dataType": "String",
            "answer": "some text"
        },
        {
            "id": 602,
            "arrowId": 51,
            "questionCode": "A.1.4.5",
            "isUsedForDigitalArrow": false,
            "dataType": "String",
            "answer": "some text"
        }
    ],
    "updatedAt": "2018-04-04T15:46:56.153712"
}
```

## Update User Session Segment
### Request
```
PUT /accounts/{userId}/sessions/{userSessionId}/segments/{userSessionSegmentId}

PUT /accounts/{userId}/sessions/s-{sessionNumber}/segments/s-{sessionNumber}-{segmentNumber}
```
##### **Important** - this will completely replace user session segment resource, including all answers associated with this segment

#### Request Body
```json
{
    "segmentNumber": 4,
    "segmentType": "Arrow Project",
    "generalAnswers": [
        {
            "id": 501,
            "questionCode": "S.1.4.1",
            "answer": false
        },
        {
            "id": 502,
            "questionCode": "S.1.4.2",
            "answer": true
        },
        {
            "id": 503,
            "questionCode": "S.1.4.3",
            "answer": [
                "Google"
            ]
        }
    ],
    "childSpecificAnswers": [
        {
            "id": 601,
            "arrowId": 51,
            "questionCode": "A.1.4.4",
            "isUsedForDigitalArrow": false,
            "answer": "updated text"
        },
        {
            "arrowId": 51,
            "id": 602,
            "questionCode": "A.1.4.5",
            "isUsedForDigitalArrow": false,
            "answer": "updated text"
        }
    ]
}
```

### Response
```json
Status: 200 OK
{
    "id": 203,
    "sessionId": 101,
    "segmentNumber": 4,
    "segmentType": "Arrow Project",
    "generalAnswers": [
        {
            "id": 501,
            "questionCode": "A.1.4.1",
            "dataType": "Boolean",
            "answer": false
        },
        {
            "id": 502,
            "questionCode": "A.1.4.2",
            "dataType": "Boolean",
            "answer": true
        },
        {
            "id": 503,
            "questionCode": "A.1.4.3",
            "dataType": "Array",
            "answer": [
                "Google"
            ]
        }
    ],
    "childSpecificAnswers": [
        {
            "id": 601,
            "arrowId": 51,
            "questionCode": "A.1.4.4",
            "isUsedForDigitalArrow": false,
            "dataType": "String",
            "answer": "updated text"
        },
        {
            "id": 602,
            "arrowId": 51,
            "questionCode": "A.1.4.5",
            "isUsedForDigitalArrow": false,
            "dataType": "String",
            "answer": "updated text"
        }
    ],
    "updatedAt": "2018-04-05T15:46:56.153712"
}
```