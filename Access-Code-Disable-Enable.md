Access codes can be disabled or enabled using the following routes. 

When the url with `test` is used, nothing is saved. When the url with `v1` is used, enable/disable is saved.

CURRENT ACCESS CODE: `1BtPQgJ714HMT5ZXrSLQ8i`

Below are the keys with example values used in the url:
| Key | Value |
| :--- |:---|
| code | 1BtPQgJ714HMT5ZXrSLQ8i |

Example:

`examentheorie.nl/api/test/access-code/enable?code=1BtPQgJ714HMT5ZXrSLQ8i`
`examentheorie.nl/api/test/access-code/disable?code=1BtPQgJ714HMT5ZXrSLQ8i`

`examentheorie.nl/api/v1/access-code/enable?code=1BtPQgJ714HMT5ZXrSLQ8i`
`examentheorie.nl/api/v1/access-code/disable?code=1BtPQgJ714HMT5ZXrSLQ8i`

Returns access code info

Return example:
```json
{
    "id": "01GMB7V2XDYQTQGX2ZSZ6NX1FE",
    "created_at": "2022-12-15T15:53:24+00:00",
    "course": {
        "title": "Theoriecursus Personenauto",
        "label": "B",
        "locale": {
            "locale": "nl",
            "label": "Nederlands"
        }
    },
    "code": "1BtMjToeScfX9NcwCtmiUV",
    "time_frames": [
        {
            "started_at": "2022-12-16T16:00:00+00:00",
            "ended_at": "2022-12-20T18:00:00+00:00"
        },
        {
            "started_at": "2022-12-16T16:00:00+00:00",
            "ended_at": "2022-12-20T18:00:00+00:00"
        }
    ],
    "disabled": false
}
```
