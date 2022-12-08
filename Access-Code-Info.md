Access code info can be gathered using the following routes. 

Right now there is no difference between the 2 routes, but in a later stage the `test` route will use some dummy data and route `v1` uses live data. 
Currently both routes use live data.

CURRENT ACCESS CODE: `1Bt8Wi8NLCRgHchxVR9dgN`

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
    "id": "01GKP2S99ABEZDSJGZT3ZZH3SY",
    "created_at": "2022-12-07T10:40:59+00:00",
    "course": {
        "title": "Theoriecursus Personenauto",
        "label": "B",
        "locale": {
            "locale": "nl",
            "label": "Nederlands"
        }
    },
    "code": "1Bt6BAi1CybNpYtzSMbBuX",
    "access_ends_at": "2023-01-08T13:23:50+00:00"
}
```


