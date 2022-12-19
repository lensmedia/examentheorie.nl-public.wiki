Access code info can be gathered using the following routes. 

Right now there is no difference between the 2 routes, but in a later stage the `test` route will use some dummy data and route `v1` uses live data. 
Currently both routes use live data.

CURRENT ACCESS CODE: `1BtPQgJ714HMT5ZXrSLQ8i`

Below are the keys/values used in the url:
| Key | Value |
| :--- |:---|
| code | string |

If there is no access code found with given parameters _**code**_ an exception will be thrown. 

Example:

`examentheorie.nl/api/test/access-code/info?code=1Bt6BAi1CybNpYtzSMbBuX`

`examentheorie.nl/api/v1/access-code/info?code=1Bt6BAi1CybNpYtzSMbBuX`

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


