# Champions

Champions provide information about champion rotation. You obtain ChampionIds, which can then be used to get images and other datas.

## Methods

* ChampionRotation(on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))
* ChampionDetails(byName: String)
* ChampionDetails(by: [ChampionId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/ChampionId.swift))
* AllChampionIds()
* AllChampionNames()
* ChampionNames(for: [ChampionRole](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/ChampionRole.swift))

## ChampionRotation

### Parameters

* Region: A region to execute the request against.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([ChampionRotations]?, String?)`. [ChampionRotations](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/ChampionRotations.swift) contains champion rotation for new players (under a certain level, new players have a special rotation) and champion rotation for all the other players. It will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getChampionRotation(on: .EUW) { (rotations, errorMsg) in
    if let rotations = rotations {
        print("Success")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## ChampionDetails (By Name)

### Parameters

* byName: The name of the champion. Champions are defined by 3 characteristics: *id*, *name* and *championIdName*. *id* is a unique [ChampionId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/ChampionId.swift) which is required in all other champion requests. This request attempts to match *byName* parameter with *name* or *championIdName*. *name* is the name players can see in champion select. *championIdName* can be equal to *name* in many cases but does not contain special characters (Kha'Zix has KhaZix as championIdName)

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(ChampionDetails?, String?)`. [ChampionDetails](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/DataDragonModels/ChampionDetails.swift) contains identification data as well as skins (with images), statistics and lore texts. Result will be nil only if parameter byName didn't match any name or championIdName. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getChampionDetails(byName: "Ahri") { (champion, errorMsg) in
    if let champion = champion {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## ChampionDetails (By [ChampionId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/ChampionId.swift))

### Parameters

* ChampionId: Represents the unique identifier of a champion. See section ChampionDetails(byName) to get this identifier.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(ChampionDetails?, String?)`. [ChampionDetails](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/DataDragonModels/ChampionDetails.swift) contains identification data as well as skins (with images), statistics and lore texts. Result will be nil only if parameter [ChampionId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/ChampionId.swift) didn't match any champion identifier. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getChampionDetails(by: ChampionId(103)) { (champion, errorMsg) in
    if let champion = champion {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## AllChampionIds

### Parameters

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([ChampionId]?, String?)`. [ChampionId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/ChampionId.swift) array contains the unique identifier for all champions and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getAllChampionIds() { (championIds, errorMsg) in
    if let championIds = championIds {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## AllChampionNames

### Parameters

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([String]?, String?)`. String array contains the name of champions and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getAllChampionNames() { (championNames, errorMsg) in
    if let championNames = championNames {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## ChampionNames

### Parameters

* ChampionRole: Champions have 2 roles affected. Roles define their playstyle (Assassin, Fighter, Mage...).

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([String]?, String?)`. String array contains the name of champions who have *byRole* as role and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let championRole = ChampionRole(.Assassin) else { return }
league.lolAPI.getChampionNames(for: championRole) { (championNames, errorMsg) in
    if let championNames = championNames {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```