Responsible for suggesting possible loginNames for a new Account, by:
* Locating previous userNames based on *SSN* & *SSNCountry*.
* Generating new userNames based on *firstName* & *lastName*.

### Requests
- [Request Attributes.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Suggestor-Request-Attributes)
- [Request Schema.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Suggestor-Request-schema)

### Response Code Table
| Response Code | SSN Not given | SSN Not Found | SSN Found | userNameGeneration successful | userNameGeneration failed | 
| :----: | :----: | :----: | :----: | :----: | :----: | 
| 2100 |  |  | :heavy_check_mark: | :heavy_check_mark: |  |
| 2110 |  |  | :heavy_check_mark: |  | :heavy_check_mark: |
| 2200 |  | :heavy_check_mark: |  | :heavy_check_mark: |  |
| 2210 |  | :heavy_check_mark: | |  | :heavy_check_mark: |
| 2300 | :heavy_check_mark: |  | | :heavy_check_mark: |  |
| 2310 | :heavy_check_mark:  |  | |  | :heavy_check_mark: |

### Responses
- [Response Schema.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Suggestor-response-schema)
- [Successful Calls.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Suggestor-successful-calls)
