# TFT Galaxies

The following endpoints provide all details about galaxies in Team Fight Tactics. It also includes icons for each one of them.

## Methods

* Galaxy(byId: [TFTGalaxyId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TFTGalaxyId.swift)) -> [TFTGalaxy](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTGalaxy.swift)?
* Galaxy(byName: String) -> [TFTGalaxy](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTGalaxy.swift)?
* AllGalaxies() -> [[TFTGalaxy](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTGalaxy.swift)]

## Galaxy (by [TFTGalaxyId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TFTGalaxyId.swift))

### Parameters

* TFTGalaxyId: The unique identifier for a TFT Galaxy.

The function will run synchronously and returns a [TFTGalaxy](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTGalaxy.swift) if found, nil otherwise. You can then access the icon of this galaxy with the property `icon`

### Usage example

```swift
let galaxy = league.tftAPI.getGalaxy(byId: TFTGalaxyId("TFT3_GameVariation_FreeRerolls"))
if let galaxy = galaxy {
    print("Success!")
} else {
    print("Galaxy not found")
}
```

## Galaxy (by Name)

### Parameters

* ByName: The name of a galaxy.

The function will run synchronously and returns a [TFTGalaxy](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTGalaxy.swift) if found, nil otherwise. You can then access the icon of this galaxy with the property `icon`

### Usage example

```swift
let galaxy = league.tftAPI.getGalaxy(byName: "Superdense Galaxy")
if let galaxy = galaxy {
    print("Success!")
} else {
    print("Galaxy not found")
}
```

## AllGalaxies

### Parameters

The function will run synchronously and returns all galaxies of TFT in a [TFTGalaxy](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/TFTLocalModels/TFTGalaxy.swift) Array.

### Usage example

```swift
let galaxies = league.tftAPI.getAllGalaxies()
```
