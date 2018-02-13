# PoniarySave.json Specification
This is for the **current** version. For a list of changes and history, see [PoniarySave.json — Version History](https://github.com/ChristianSilvermoon/Poniary/wiki/PoniarySave.json-%E2%80%94-Version-History)

## Example
```json
{
    "MetaInf": {
        "version": "18.2.2",
        "app": "Poniary OC Manager",
        "author": "Someone",
        "lock": false
    },
    "TableOfContents": [
        {
            "name": "Test Pony B",
            "subtitle": "Just for testing",
            "creator": "Someone",
            "bkg": "#003f8c",
            "dob": "January 1st, 1985",
            "birth_place": "Canterlot, Equestria",
            "race": "Unicorn",
            "gender": "Female",
            "orientation": "Bisexual",
            "occupation": "Janitor",
            "special_talent": "Dancing",
            "cutie_mark": "Mop and a Disco Ball",
            "universe": "Poniverse A",
            "img": [
                [
                    "Face",
                    "data:image/png;base64..."
                ],
                [
                    "Cutie Mark",
                    "data:image/png;base64..."
                ]
            ],
            "colors": [
                [
                    "#000000",
                    "Coat"
                ],
                [
                    "#FFFFFF",
                    "Mane & Tail"
                ]
            ],
            "customFields": [
                ["Favorite Dance", "Triangle Dance" ]
            ],
            "family": [
                [
                    "Mother",
                    "Test Pony A"
                ]
            ],
            "bio": "Test Pony B is an example pony being used to demonstrate the proper layout of PoniarySave.json",
            "abilities": [
                [
                    "Magic",
                    "Special Ability",
                    "Teaching",
                    "Has the power to demonstrate this file to you."
                ]
            ]
        }
    ]
}
```