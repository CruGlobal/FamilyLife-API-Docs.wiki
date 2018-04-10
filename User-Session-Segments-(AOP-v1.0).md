## Fields
Field | Type | Description
---- |:----:| -----------
id | Integer | User session segment Id
sessionId | Integer | AOP user session Id
segmentNumber | Integer | Required field
segmentType | Integer | Required field and valid values are: `Take Aim` and `Arrow Project`
generalAnswers | Array | Array with general answers, should be set for Take Aim segment type
&nbsp;&nbsp;&nbsp;&nbsp; *id* | Integer | Answer record id
&nbsp;&nbsp;&nbsp;&nbsp; *questionCode* | String | Required value, valid question code format:<br/> General take aim segment questions - `S.0.0.0`<br/> Arrow project segment questions - `A.0.0`<br/> *Refer to AOP Requirements document for actual numbering*
&nbsp;&nbsp;&nbsp;&nbsp; *dataType* | String | Valid values are: `String`, `Boolean`, `Number`, `Array` and `Object`
&nbsp;&nbsp;&nbsp;&nbsp; *answer* | Dymanic | Dynamic field that will accept valid String, Boolean, Number, JSON Array or JSON Object
childSpecificAnswers | Array | Array with child specific answers, can be set for Arrow Project segment type
&nbsp;&nbsp;&nbsp;&nbsp; *id* | Integer | Answer record id
&nbsp;&nbsp;&nbsp;&nbsp; *arrowId*| Integer | Valid child arrow Id value
&nbsp;&nbsp;&nbsp;&nbsp; *questionCode* | String | Required value, valid question code format:<br/> Arrow project segment questions - `A.0.0`<br/> *Refer to AOP Requirements document for actual numbering*
&nbsp;&nbsp;&nbsp;&nbsp; *isUsedForDigitalArrow* | Boolean | Flag to specify whether the answer is used for contract child digital arrow 
&nbsp;&nbsp;&nbsp;&nbsp; *dataType* | String | Valid values are: `String`, `Boolean`, `Number`, `Array` or `Object`
&nbsp;&nbsp;&nbsp;&nbsp; *answer* | Dymanic | Dynamic field that will accept valid String, Boolean, Number, JSON Array and JSON Object
updatedAt | DateTime | Record last update date (UTC)

## Get User Session Segments
### Request
`GET /accounts/{userId}/sessions/{userSessionId}/segments/`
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
}
```

## Get User Session Segment
### Request
`GET /accounts/{userId}/sessions/{userSessionId}/segments/{userSessionSegmentId}`

### Response
```json
Status: 200 OK
{
}
```

## Create User Session Segment
### Request
`POST /accounts/{userId}/sessions/{userSessionId}/segments/`

#### Request Body
```json
{
}
```

### Response
```json
Status: 200 OK
{
}
```

## Update User Session Segment
### Request
`PUT /accounts/{userId}/sessions/{userSessionId}/segments/{userSessionSegmentId}`

#### Request Body
```json
{
}
```

### Response
```json
Status: 200 OK
{
}
```