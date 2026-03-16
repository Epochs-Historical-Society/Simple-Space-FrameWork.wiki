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
        "distance": 1,
        "diameter": 1000001,
        "name": "earth"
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
        // Luminosity values less than 0's "consume" light and as such indicates that this star is a black hole.
        "luminosity": 100000,
        // The above and below values indicate the position on the hHertzsprung–Russell diagram
        "temperature": 10000000,
        // Note that distance values are only relevant in the case of star orbiting star/ barycentre and not when the star is the lowest anchor in the system (same is applicable for planets/generic bodies)
        "distance": 100,
        "composition": {
            "ssfw:hydrogen": 0.95,
            "ssfw:helium": 0.05
        },
        "name": "sol"
    }
}
```
### Exemplar System
```json
{
    "type": "ssfw:system",
    "parameters": {
        "hierarchy" : [
            {
                "anchor": "sol",
                "children": [
                    "mercury",
                    "venus",
                    "kuiper"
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
        "name": "solarSystem"
    }
}
```

### Exemplar Multi Star System
```json
{
    "type": "ssfw:system",
    "parameters": {
        "hierarchy" : [
            {
                "anchor": "ssfw:barycenter",
                "children": [
                    {
                        "anchor": "ssfw:barycenter",
                        "children": [
                            "AlphaCentauriA",
                            {
                                "anchor": "AlphaCentauriB",
                                "children": [
                                    "B1",
                                    "B2"
                                ]
                            }
                        ]
                    },
                    {
                        "anchor": "ProximaCentauri",
                        "children": [
                            "C1"
                        ]
                    }
                ]
            }
        ],
        "name": "centauriSystem"
    }
}
```

### Error cases

If a celestial object (star, body or belt) is referenced more than once, this causes a duplication error, and is not allowed (due to it creating 2 exit points when leaving a celestial body)

If 3 stars orbit a single barycenter, this is not allowed as it causes a 3-Body-Problem error, and is a chaotic system. Stable Systems Only.