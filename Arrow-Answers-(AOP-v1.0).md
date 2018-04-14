## Fields
Field | Type | Description
---- |:----:| -----------
id | Integer | Answer record Id
arrowId | Integer | Child arrow Id
questionCode | String | Arrow project segment questions - `A.0.0`<br/> *Refer to AOP Requirements document for numbering*
isUsedForDigitalArrow | Boolean | Flag to specify whether the answer is used to construct child digital arrow 
dataType | String | Values are: `String`, `Boolean`, `Number`, `Array` or `Object`
answer | Dymanic | Dynamic field that stores question answer as String, Boolean, Number, JSON Array or JSON Object
updatedAt | DateTime | Record last update date (UTC)

## Get Arrow Answers
### Request
`GET /accounts/{userId}/arrows/{arrowId}/answers`
#### Query Parameters
Name | Type | Description
---- |:----:| -----------
digitalArrowOnly | Boolean |  Return digital arrow answers only
pageSize | Integer | Pagination page size (default is 10)
page | Integer | Pagination page number

### Response
```json
Status: 200 OK
{
}
```

## Get Arrow Answer
### Request
`GET /accounts/{userId}/arrows/{arrowId}/answers/{answerId}`

### Response
```json
Status: 200 OK
{
}
```