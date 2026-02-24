Full list of courses can be gathered using the following routes. 
For each course, all categories and category_items are shown. By each category_item, there is an url which can be used to deeplink to that specific exam/exercise. Check (url) for more info on deeplinking.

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
        }, 
        "categories": [
            {
                "id": "01KG4H07YP19Q9JZZH2AM1EN3B",
                "name": "Examens",
                "category_items": [
                    {
                        "id": "01KG4H0XTDS69CPV1FFAAH6CEH",
                        "title": "Examen 1",
                        "url": "examentheorie.nl/categorie/01KG4H07YP19Q9JZZH2AM1EN3B/item/01KG4H0XTDS69CPV1FFAAH6CEH"
                    },
                    {
                        "id": "01KG4H1190NB6AMZKPG7VSTTD5",
                        "title": "Examen 2",
                        "url": "examentheorie.nl/categorie/01KG4H07YP19Q9JZZH2AM1EN3B/item/01KG4H1190NB6AMZKPG7VSTTD5"
                    },
                    {
                        "id": "01KG4H14D33R8T82RZWE3G27SE",
                        "title": "Examen 3",
                        "url": "examentheorie.nl/categorie/01KG4H07YP19Q9JZZH2AM1EN3B/item/01KG4H14D33R8T82RZWE3G27SE"
                    }
                ]
            }
        ]
    }
]
```


