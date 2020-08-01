# Champions

Champions provide information about champion rotation. You obtain ChampionIds, which can then be used to get images and other datas.

## Methods

* ChampionRotation(on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))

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