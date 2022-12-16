Full list of courses can be gathered using the following routes. 

Right now there is no difference between the 2 routes, but in a later stage the `test` route will use some dummy data and route `v1` uses live data. 
Currently both routes use live data.

Example:

`examentheorie.nl/api/test/courses/list`

`examentheorie.nl/api/v1/courses/list`

Return example:
```json
[
    {
        "title": "Theoriecursus Personenauto",
        "label": "B",
        "locale": {
            "locale": "nl",
            "label": "Nederlands"
        }
    }
]
```


