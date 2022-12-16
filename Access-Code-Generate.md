Access codes can be generated using the following routes. 

When the url with `test` is used, the generated codes **_will not be_** persisted to our database. Following that rule, if the url with `v1` is used, the generated codes _**will be**_ persisted to our database. 

Below are the keys with example values used in the url:
| Key | Value |
| :--- |:---|
| amount | 5 |
| course | B |
| locale | nl |
| start (optional) | 2022121418 |
| end (optional) | 2022122018 |

When _**amount**_ is not specified, the default value of _**1**_ is used. If there is no course found with given parameters _**course**_ and _**locale**_ an exception will be thrown. 

Start & End are optional parameters, but do come in pairs. When Start and End are specified, all access codes will get a timeframe from start till end.
Format is yyyymmddhh, so 2022121418 (2022, december, 14th, 18h).
If start & end are not send along, access codes will be generated but will not have access yet because there is no time frame yet. To add a time frame to an access code, check [Access Code Time Frame](https://github.com/lensmedia/examentheorie.nl-public/wiki/Access-Code-Time-Frame).

Example:

`examentheorie.nl/api/test/access-code/generate?amount=5&course=b&locale=nl`

`examentheorie.nl/api/v1/access-code/generate?amount=5&course=b&locale=nl`

Return example:
```json
[
    {
        "id": "01GMDKM82DQ5HV3AABV5XAHYCK",
        "created_at": "2022-12-16T13:57:52+00:00",
        "code": "1BtPUTi7GSnH72UQgRoAqY",
        "time_frames": [
            {
                "started_at": "2022-12-14T18:00:00+00:00",
                "ended_at": "2022-12-20T18:00:00+00:00"
            }
        ]
    },
    {
        "id": "01GMDKM82EAHBWMFF4WP033XR9",
        "created_at": "2022-12-16T13:57:52+00:00",
        "code": "1BtPUTi7R9hp5mTYMZAziL",
        "time_frames": [
            {
                "started_at": "2022-12-14T18:00:00+00:00",
                "ended_at": "2022-12-20T18:00:00+00:00"
            }
        ]
    },
    {
        "id": "01GMDKM82EAHBWMFF4WP033XRB",
        "created_at": "2022-12-16T13:57:52+00:00",
        "code": "1BtPUTi7R9hp5mTYMZAziN",
        "time_frames": [
            {
                "started_at": "2022-12-14T18:00:00+00:00",
                "ended_at": "2022-12-20T18:00:00+00:00"
            }
        ]
    },
    {
        "id": "01GMDKM82EAHBWMFF4WP033XRD",
        "created_at": "2022-12-16T13:57:52+00:00",
        "code": "1BtPUTi7R9hp5mTYMZAziQ",
        "time_frames": [
            {
                "started_at": "2022-12-14T18:00:00+00:00",
                "ended_at": "2022-12-20T18:00:00+00:00"
            }
        ]
    },
    {
        "id": "01GMDKM82EAHBWMFF4WP033XRF",
        "created_at": "2022-12-16T13:57:52+00:00",
        "code": "1BtPUTi7R9hp5mTYMZAziS",
        "time_frames": [
            {
                "started_at": "2022-12-14T18:00:00+00:00",
                "ended_at": "2022-12-20T18:00:00+00:00"
            }
        ]
    }
]
```


