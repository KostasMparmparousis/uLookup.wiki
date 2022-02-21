Examines if a given loginName can be safely attributed to a new Account. 

### Requests
- [Request Attributes.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Validator-Request-Attributes)
- [Request Schema.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Validator-Request-schema)

### Response Code Table

| Response Code | No conflicts | Conflicts Found |  previous loginNames exist *AND* used | previous loginNames exist *BUT NOT* used | previous loginNames *DO NOT* exist | Manual Assignment of a loginName (DS) | attribute is NULL everywhere |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| 100 | :heavy_check_mark: |  | :heavy_check_mark: |  | |  |  |
| 110 | :heavy_check_mark: |  |  | :heavy_check_mark: |  | |  |
| 120 | :heavy_check_mark: |  |  |  | :heavy_check_mark: |  | |
| 200 |  | :heavy_check_mark: | :heavy_check_mark: |  |  |  | |
| 210 |  | :heavy_check_mark: |  | :heavy_check_mark: |  |  |  |
| 220 |  | :heavy_check_mark: |  |  | :heavy_check_mark: |  |  |
| 300 |  |  |  | |  | :heavy_check_mark: |  |
| 310 |  |  |  |  | |  | :heavy_check_mark: |

### Responses
- [Response Schema.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Validator-response-schema)
- [Successful Calls.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Validator-successful-calls)
