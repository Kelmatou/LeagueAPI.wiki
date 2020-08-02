# Runnetera Ranked

Runnetera ranked endpoint. There is currently only one method, that return the leaderboard for a specific region.

## Methods

* getRunneteraLeaderboard(on: [WorldRegion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/WorldRegion.swift))

## GetRunneteraLeaderboard

### Parameters

* WorldRegion: The world region (America, Asia, Europe) to get the leaderboard from.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([RunneteraPlayer]?, String?)`. [RunneteraPlayer](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RunneteraPlayer.swift) contains the player name, and its rank in the leaderboard. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getRunneteraLeaderboard(on: .America) { (players, errorMsg) in
    if let players = players {
        print("Success!")
    } else {
       print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```
