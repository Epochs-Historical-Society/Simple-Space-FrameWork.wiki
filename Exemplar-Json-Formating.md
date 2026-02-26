Below are exemplars for each celestial object in a replication of the sol system, the systems location is the universe origin.

### Exemplar Celestial Body
```json
{
    "type": "ssfw:body",
    "parameters": {
        "atmosphere": {
            "ssfw:oxygen": 0.29,
            "ssfw:nitrogen": 0.7909,
            "ssfw:argon": 0.0193
        },
        "mantle": {
            "minecraft:iron": 1.01,
            "minecraft:copper": 1.05,
            "minecraft:lava": 1.8,
            "minecraft:stone": 1.12
        },
        "dimension": "minecraft:overworld",
        "diameter": 1000001,
        "moons": [
            "luna"
        ],
        "rings": [
            ""
        ],
        "name": "earth"
    }
}   
```
### Exemplar Moon
```json
{
    "type": "ssfw:moon",
    "parameters": {
        "atmosphere": {
            ""
        },
        "mantle": {
            ""
        },
        "dimension": "ssfw:moon",
        "diameter": 100,
        "name": "luna"
    }
}
```
### Exemplar Belt
```json
{
    "type": "ssfw:belt",
    "parameters": {
        "diameter": 10000000,
        "thickness": 1000,
        "composition": {
            "ssfw:ice": 0.95,
            "minecraft:iron": 0.05
        },
        "name": "kuiper"
    }
}
```
### Exemplar Star
```json
{
    "type": "ssfw:star",
    "parameters": {
        "luminosity": 100000,
        "temprature": 10000000,
        "composition": {
            "ssfw:hydrogen": 0.95,
            "ssfw:helium": 0.05
        }
        "name": "sol"
    }
}
```
### Exemplar System
```json
{
    "type": "sfm:system",
    "parameters": {
        "hierarchy" : [
            {
                "anchor": "sol",
                "children": [
                    "mercury",
                    "venus",
                    {
                        "anchor": "earth",
                        "children": [
                            "luna"
                        ]
                    },
                    {
                        "anchor": "mars",
                        "children": [
                            "phebos",
                            "deimos"
                        ]
                    }
                ]
            },
            {
                "anchor": "second little gay star",
                "children": [
                    "mercury",
                    "venus",
                    {
                        "anchor": "earth",
                        "children": [
                            "luna"
                        ]
                    },
                    {
                        "anchor": "mars",
                        "children": [
                            "phebos",
                            "deimos"
                        ]
                    }
                ]
            }
        ],
        "belts": [
            "kuiper"
        ],
        "name": "solarSystem"
    }
}
```