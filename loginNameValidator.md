Examines if a given loginName can be safely attributed to a new Account. 

### Requests
- [Request Attributes.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Validator-Request-Attributes)
- [Request Schema.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Validator-Request-schema)

### Response Code Table

| Response Code | No conflicts | Conflicts Found | Manual Assignment of a loginName (DS) | findExisting flag *false* | previous loginNames *found* | previous loginNames *not found* |
| :----: | :----: | :----: | :----: | :----: | :----: | :----: |
| 1100 | :heavy_check_mark: |  |  |  | :heavy_check_mark: |  |
| 1110 | :heavy_check_mark: |  |  |  |  | :heavy_check_mark: |
| 1120 | :heavy_check_mark: |  |  | :heavy_check_mark: |  |  |
| 1200 |  | :heavy_check_mark: |  |  | :heavy_check_mark: |  |
| 1210 |  | :heavy_check_mark: |  |  |  | :heavy_check_mark: |
| 1220 |  | :heavy_check_mark: |  | :heavy_check_mark: |  |  |
| 1300 |  |  | :heavy_check_mark: | | | |

### Responses
- [Response Schema.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Validator-response-schema)
- [Successful Calls.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Validator-successful-calls)
