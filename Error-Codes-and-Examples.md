# Error Codes

* **X400**: Missing attribute in JSON Request.
* **X401**: Missing connection details for the institution given.
* **X500**: Wrong/Invalid connection details for the given institution's Views and Data Server.

X is a reference to the endpoint called:
* 1: loginNameValidator
* 2: loginNameSuggestor
* 3: RoleFinder

# Error Examples

### Example 1.
*(The attribute "institution" was not provided in the JSON request)*
```json
{
  "Response code" : X400,
  "message": "No institution provided"
}
```

### Example 2.
*(Connection Details for uoa were not found)*
```json
{
  "Response code" : X401,
  "message" : "Could not connect to 'uoa'"
}
```

### Example 3.
*(Connection Details for the SIS were incorrect)*
```json
{
  "Response code" : X500,
  "message" : "Could not connect to the SIS"
}
```