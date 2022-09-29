Responsible for suggesting possible loginNames for a new Account, by:
* Locating previous userNames based on *SSN* & *SSNCountry*.
* Generating new userNames based on *firstName* & *lastName*.

### Requests
- [Request Attributes.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Proposer-Request-Attributes)
- [Request Schema.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Proposer-Request-schema)

### Response Code Table
| Response Code | SSN Found | SSN Not Found | SSN Not given | userNameGeneration successful | userNameGeneration failed | 
| :----: | :----: | :----: | :----: | :----: | :----: | 
| 100 | :heavy_check_mark: |  | | :heavy_check_mark: |  |
| 110 | :heavy_check_mark: |  | |  | :heavy_check_mark: |
| | | | | | |
| 200 |  | :heavy_check_mark: |  | :heavy_check_mark: |  |
| 210 |  | :heavy_check_mark: | |  | :heavy_check_mark: |
| | | | | | |
| 300 |  | | :heavy_check_mark: | :heavy_check_mark: |  |
| 310 |  | | :heavy_check_mark: |  | :heavy_check_mark: |

### Responses
- [Response Schema.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Proposer-response-schema)
- [Examples.](https://github.com/KostasMparmparousis/LoginName-Validity-Checker/wiki/Proposer-Examples)