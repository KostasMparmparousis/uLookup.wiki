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

    "warning": {
      "type": "object",
      "properties": {
        "uids": {
          "type": "array",
          "items": {
            "type": "string"
          }
        },
        "message": {
          "type": "string",
          "examples": [
            "Uids above already appended to a uid record in the DS"
          ]
        }
      }
    },

    "conflicts": {
      "type": "object",
      "properties": {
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
        }
      }
    },

    "detailedConflicts": {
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
          },
            "requestValue": {
            "type": "string",
            "examples": [
              "12312312312"
            ]
          },
            "conflictingValue": {
            "type": "string",
            "examples": [
              "12312312313"
            ]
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
}
```