A Time frame can be added to an access code using the following:

When the url with `test` is used, the time frame **_will not be_** persisted to our database, and **_not_** added to the access code. Following that rule, if the url with `v1` is used, the time frame _**will be**_ persisted to our database and **_will be_** added to the access code. 

Below are the keys with example values used in the url:
| Key | Value |
| :--- |:---|
| code | 1BtPQgJ714HMT5ZXrSLQ8i |
| start | 2022121418 |
| end | 2022122018 |

Start & End are required parameters.
Format is yyyymmddhh, so 2022121418 (2022, december, 14th, 18h).
If start & end are not send along, exception will be thrown.

Example:

`examentheorie.nl/api/test/access-code/add-time-frame?start=2022121418&end=2022122018&code=1BtPQgJ714HMT5ZXrSLQ8i`

`examentheorie.nl/api/v1/access-code/add-time-frame?start=2022121418&end=2022122018&code=1BtPQgJ714HMT5ZXrSLQ8i`

When all correct, access code info (including new time frame) is returned

Return example:
```json
{
    "id": "01GMDGSD9DK3C7BM53V6R347N3",
    "created_at": "2022-12-16T13:08:15+00:00",
    "course": {
        "title": "Theoriecursus Personenauto",
        "label": "B",
        "locale": {
            "locale": "nl",
            "label": "Nederlands"
        }
    },
    "code": "1BtPQgJ714HMT5ZXrSLQ8i",
    "time_frames": [
        {
            "started_at": "2022-12-16T13:00:00+00:00",
            "ended_at": "2022-12-20T17:00:00+00:00"
        }
    ],
    "disabled": false
}
```


