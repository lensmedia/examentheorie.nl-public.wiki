Access codes can be generated using the following routes. 

When the url with `test` is used, the generated codes **_will not be_** persisted to our database. Following that rule, if the url with `v1` is used, the generated codes _**will be**_ persisted to our database. 

Below are the keys/values used in the url:
| Key | Value |
| :--- |:---|
| amount | integer |
| course | integer |
| locale | string |

When _**amount**_ is not specified, the default value of _**1**_ is used. If there is no course found with given parameters _**course**_ and _**locale**_ an exception will be thrown. 

Example:

`examentheorie.nl/api/test/access-code/generate?amount=5&course=b&locale=nl`

`examentheorie.nl/api/v1/access-code/generate?amount=5&course=b&locale=nl`

Return example:
```json
[
    {
        "id": "01GKS6CC0B8JTZHWH60VH2FY37",
        "created_at": "2022-12-08T15:41:34+00:00",
        "code": "1Bt8Tu1vVJMPPEGsWVgaDL"
    },
    {
        "id": "01GKS6CC0B8JTZHWH60VH2FY38",
        "created_at": "2022-12-08T15:41:34+00:00",
        "code": "1Bt8Tu1vVJMPPEGsWVgaDM"
    },
    {
        "id": "01GKS6CC0B8JTZHWH60VH2FY39",
        "created_at": "2022-12-08T15:41:34+00:00",
        "code": "1Bt8Tu1vVJMPPEGsWVgaDN"
    },
    {
        "id": "01GKS6CC0B8JTZHWH60VH2FY3A",
        "created_at": "2022-12-08T15:41:34+00:00",
        "code": "1Bt8Tu1vVJMPPEGsWVgaDP"
    },
    {
        "id": "01GKS6CC0B8JTZHWH60VH2FY3B",
        "created_at": "2022-12-08T15:41:34+00:00",
        "code": "1Bt8Tu1vVJMPPEGsWVgaDQ"
    }
]
```


