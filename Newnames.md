## Newnames
The endpoint to process newname form entries. Each request input data will be validated, the request will return **400** status code for one or more validation errors (see **Error Response** below).

### Request
`POST https://forms-api.familylife.com/v1/newnames`
#### Request Body Fields
Field | Type | Description
---- |:----:| -----------
firstName | String | required field
lastName | String | required field
email| String | required field and must be valid email address
emailOptInDate | DateTime | need to set email opt in date `Date.now()` if constituent opted in, otherwise can be null
gender | String | must be `Male` or `Female`, this field is not required
state | String | must be two-letter state code for United States, this field is not required
postalCode | String | required field and must be valid postal code format for United States
country | String | required field and must be valid country name
phoneNumber | String | must be valid phone number, this field is not required
phoneType | String | must be `Mobile`, `Home`, `Work` or `Other`, required field if phoneNumber value is set 
campaigns | Object[] | array of campaigns associated with the form entry, this field is not required 
campaign.campaignCode | String | valid FL campaign code, this field is required on `campaign` object
campaign.status | String | must be `Added`, `Sent` or `Responded`, if value is not provided the default value is `Added`
campaign.notes | String | generic text field to capture any additional data, this field is not required on `campaign` object
emailSubscriptions | Object | object that contains email subscriptions associated with the form entry, this field is not required
#### Request Body
```json
{
    "firstName": "First Name",
    "lastName": "Last Name",
    "email": "coolemail@email.com",
    "emailOptInDate": "2017-12-20T12:00:00",
    "gender": "Female",
    "address": "5800 Ranch Dr",
    "city": "Little Rock",
    "state": "AR",
    "postalCode": "72223",
    "country": "United States",
    "phoneNumber": "501-333-9999",
    "phoneType": "Mobile",
    "anniversaryDate": "2010-01-01",
    "campaigns": [
        {
            "campaignCode": "18WHERE001",
            "status": "Added",
            "notes": "some note"
        }
    ],
    "emailSubscriptions": {
        "blended": true,
        "everHisPrayers": true,
        "everThineHomeBlog": true,
        "global": true,
        "helpAndHope": true,
        "momentsWithYou": true,
        "localMovements": true
    }
}
```

### Response
```json
Status: 201 Created
{
    "id": "a5cd9020-58a9-47d6-8028-32817cbf36ab",
    "constituentId": "009F000008CJKvQAO",
    "firstName": "First Name",
    "lastName": "Last Name",
    "email": "coolemail@email.com",
    "emailOptInDate": "2017-12-20T12:00:00",
    "gender": "Female",
    "address": "5800 Ranch Dr",
    "city": "Little Rock",
    "state": "AR",
    "postalCode": "72223",
    "country": "United States",
    "phoneNumber": "501-333-9999",
    "phoneType": "Mobile",
    "anniversaryDate": "2010-01-01",
    "campaigns": [
        {
            "campaignCode": "18WHERE001",
            "status": "Added",
            "notes": "some note"
        }
    ],
    "emailSubscriptions": {
        "blended": true,
        "everHisPrayers": true,
        "everThineHomeBlog": true,
        "global": true,
        "helpAndHope": true,
        "momentsWithYou": true,
        "localMovements": true
    }
}
```
#### Error Response
```json
Status: 400 Bad Request
{
    "message": "The request contains validation errors.",
    "errors": {
        "firstName": [
            "First name is required"
        ],
        "lastName": [
            "Last name is required"
        ],
        "email": [
            "Email address is required",
            "Invalid email address"
        ],
        "gender": [
            "Invalid gender"
        ],
        "state": [
            "Invalid state for United States"
        ],
        "postalCode": [
            "Postal code is required",
            "Invalid postal code for United States"
        ],
        "country": [
            "Country is required",
            "Invalid country"
        ],
        "phoneNumber": [
            "Invalid phone number"
        ],
        "phoneType": [
            "Invalid phone type"
        ],
        "campaigns[0].campaignCode": [
            "Campaign code is required"
        ],
        "campaigns[0].status": [
            "Invalid campaign status"
        ]
    }
}
```