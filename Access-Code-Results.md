Access code results can be gathered using the following routes. 

Right now there is no difference between the 2 routes, but in a later stage the `test` route will use some dummy data and route `v1` uses live data. 
Currently both routes use live data.

CURRENT ACCESS CODE: `1BtPQgJ714HMT5ZXrSLQ8i`

Below are the keys/values used in the url:
| Key | Value |
| :--- |:---|
| code | string |

If there is no access code found with given parameter _**code**_ an exception will be thrown. 

Example:

`examentheorie.nl/api/test/access-code/results?code=1Bt6BAi1CybNpYtzSMbBuX`

`examentheorie.nl/api/v1/access-code/results?code=1Bt6BAi1CybNpYtzSMbBuX`

Return example:
```json
[
    {
        "completed_at": "2022-12-08T13:24:30+00:00",
        "passed": false,
        "item_title": "Examen 1",
        "context": {
            "data": {
                "subscription": "1Bt6BAi1CybNpYtzSMbBuX"
            },
            "passed": false,
            "mapped_score": 65,
            "subject_count": {
                "B0": 25,
                "B1": 3,
                "B2": 3,
                "B3": 9,
                "B4": 5,
                "B5": 4,
                "B6": 6,
                "B7": 5,
                "B8": 5
            },
            "achieved_score": 0,
            "subject_errors": {
                "B0": 25,
                "B1": 3,
                "B2": 3,
                "B3": 9,
                "B4": 5,
                "B5": 4,
                "B6": 6,
                "B7": 5,
                "B8": 5
            }
        }
    },
    {
        "completed_at": "2022-12-08T13:25:06+00:00",
        "passed": false,
        "item_title": "Examen 60",
        "context": {
            "data": {
                "subscription": "1Bt6BAi1CybNpYtzSMbBuX"
            },
            "passed": false,
            "mapped_score": 65,
            "subject_count": {
                "B0": 25,
                "B1": 1,
                "B2": 2,
                "B3": 8,
                "B4": 7,
                "B5": 4,
                "B6": 4,
                "B7": 9,
                "B8": 5
            },
            "achieved_score": 0,
            "subject_errors": {
                "B0": 25,
                "B1": 1,
                "B2": 2,
                "B3": 8,
                "B4": 7,
                "B5": 4,
                "B6": 4,
                "B7": 9,
                "B8": 5
            }
        }
    }
]
```


