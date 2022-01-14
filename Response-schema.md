Το παρακάτω JSON schema περιγράφει την δομή του response την οποία το API αναμένεται να επιστρέψει. Επιπλεόν μπορεί να ερμηνευτεί ως validator.
```json
{
  "$schema": "http://json-schema.org/draft-07/schema",
  "type": "object",
  "properties": {
    "error": {
      "type": "string",
      "examples": [
        "No ssn given"
      ]
    },
    "warnings": {
      "type": "object",
      "properties": {
        "institutions": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "warning": {
          "type": "string",
          "examples": [
            "XXXX already appended to a uid record in the DS"
          ]
        }
      }
    },
    "conflicts": {
      "type": "object",
      "properties": {
        "confict": {
          "type": "object",
          "properties": {
            "institution": {
              "type": "string",
              "examples": [
                "teithe"
              ]
            },
            "sisConflicts": {
              "type": "number",
              "examples": [
                1
              ]
            },
            "hrmsConflicts": {
              "type": "number",
              "examples": [
                1
              ]
            },
            "hrms2Conflicts": {
              "type": "number",
              "examples": [
                1
              ]
            },
            "dsConflicts": {
              "type": "number",
              "examples": [
                1
              ]
            },
            "details": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "type": {
                    "type": "string",
                    "examples": [
                      "null-value",
                      "existing-login"
                    ]
                  },
                  "description": {
                    "type": "string",
                    "examples": [
                      "A record exists in 'SIS DB View' with the same loginName, but NULL SSN",
                      " record exists in 'SIS DB View' with the same loginName, but a different date of birth"
                    ]
                  },
                  "conflictingData": {
                    "type": "string",
                    "examples": [
                      "SSN",
                      "birthDate"
                    ]
                  },
                  "conflictingRecordKey": {
                    "type": "string",
                    "examples": [
                      "registrationID=0002-07-003586,systemID=003586"
                    ]
                  },
                  "conflictSource": {
                    "type": "string",
                    "examples": [
                      "sis",
                      "hrms"
                    ]
                  }
                }
              }
            }
          }
        }
      }
    },
    "personPairedWith": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "suggestions": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  }
}
```