Το παρακάτω JSON schema περιγράφει την δομή του request την οποία το ***roleFinder*** αναμένει να παραλάβει. Επιπλεόν μπορεί να ερμηνευτεί ως validator ενός request.

```json
{
    "$schema": "http://json-schema.org/draft-07/schema",
    "type": "object",
    "properties": {
        "loginName": {
            "type" : "string",
            "examples": [ "gunetdemo" ]
        },
        "institution": {
            "type" : "string",
            "examples": [ "uoa" ]
        },
        "onlyActive": {
            "type" : "boolean",
            "examples": false
        }
    }
}
```
