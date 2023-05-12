Access code time used/sessions can be gathered using the following route. 

Below are the keys/values used in the url:
| Key | Value |
| :--- |:---|
| code | string |

If there is no access code found with given parameter _**code**_ an exception will be thrown. 

Example:

`examentheorie.nl/api/v1/access-code/sessions?code=1BxpqRRQjka3tekF3E5RNG`

Return example:
```json
{
    "total": [
        {
            "hours": "8"
        }
    ],
    "sessions": [
        [
            {
                "started_at": "2023-05-01T14:31:59+02:00",
                "ended_at": "2023-05-01T17:40:17+02:00"
            },
            "03:08:18"
        ],
        [
            {
                "started_at": "2023-05-01T18:48:02+02:00",
                "ended_at": "2023-05-01T19:44:48+02:00"
            },
            "00:56:46"
        ],
        [
            {
                "started_at": "2023-05-01T21:01:01+02:00",
                "ended_at": "2023-05-01T22:16:05+02:00"
            },
            "01:15:04"
        ],
        [
            {
                "started_at": "2023-05-02T10:30:41+02:00",
                "ended_at": "2023-05-02T10:30:41+02:00"
            },
            "00:00:00"
        ],
        [
            {
                "started_at": "2023-05-02T10:30:48+02:00",
                "ended_at": "2023-05-02T10:30:48+02:00"
            },
            "00:00:00"
        ],
        [
            {
                "started_at": "2023-05-02T10:30:52+02:00",
                "ended_at": "2023-05-02T10:55:29+02:00"
            },
            "00:24:37"
        ],
        [
            {
                "started_at": "2023-05-03T07:31:22+02:00",
                "ended_at": "2023-05-03T09:02:21+02:00"
            },
            "01:30:59"
        ]
    ]
}
```


