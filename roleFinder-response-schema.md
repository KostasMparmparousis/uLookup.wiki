Το παρακάτω JSON schema περιγράφει την δομή του response την οποία το ***roleFinder*** αναμένεται να επιστρέψει. Επιπλεόν μπορεί να ερμηνευτεί ως validator.
```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "type": "object",
  "properties": {
    "Response code": {
      "type": "integer",
      "examples": [
        "100"
      ]
    },
    "message": {
      "type": "string",
      "examples": [
        "No Conflicts Found"
      ]
    },
    "Roles": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  }
}
```