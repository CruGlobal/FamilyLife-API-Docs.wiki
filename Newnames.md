## Newnames
Submit newname form entries.

### Request
`POST https://forms-api.familylife.com/v1/newnames`
#### Body
```json
{
    "firstName": "First Name",
    "lastName": "Last Name",
    "email": "email@email.com",
    "gender": "Female",
    "address": "5800 Ranch Dr",
    "city": "Little Rock",
    "state": "AR",
    "postalCode": "72223",
    "country": "United States",
    "emailSubscriptions": {
        "blended": true,
        "everHisPrayers": true,
        "everThineHomeBlog": true,
        "global": true,
        "helpAndHope": true,
        "momentsWithYou": true
    },
    "campaigns": [
    	{
            "campaignCode": "18EXAMPLE1",
            "status": "Added",
            "notes": "some strange notes"
        }
    ]
}
```