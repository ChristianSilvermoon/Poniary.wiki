# History of Specification for the **PoniarySave.json** file

## Version List

Version | Name | Description |
| --- | --- | --- |
| TBA | Ponies & Palaces | Save version for the Ponies & Palaces Update |
| [18.4.27](https://github.com/ChristianSilvermoon/Poniary/wiki/PoniarySave.json-%E2%80%94-Version-History#18427---ponies--palaces-wip) | Ponies & Palaces WIP | Save version for the WIP Ponies & Palaces Update |
| [18.2.2](https://github.com/ChristianSilvermoon/Poniary/wiki/PoniarySave.json-%E2%80%94-Version-History#1822---version-1) | Original | The first save format used after initial development was completed |

## TBA - Ponies & Palaces
More info will be present later once the version is finalized.

## 18.4.27 - Ponies & Palaces WIP
The save format for the work in progress version of the Ponies & Palaces Update

Only adds one change, a "Pretty" Sub-property to "MetaInf" (`MetaInf.pretty`).
This property is a true/false value that determines whether JSON files should be pretty printed when saved.

```json
{
    "MetaInf": {
        "pretty": false
    }
}
```

## 18.2.2 - Original
The final save format after initial testing and development was finished

This version looked like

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