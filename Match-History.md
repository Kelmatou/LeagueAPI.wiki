# Match History

Match history contains methods to get finished games. Those games contain a lot of statistics for each player.

## Methods

* MatchList(by: [AccountId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/AccountId.swift), on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift), beginTime: [Datetime](https://github.com/Kelmatou/LeagueAPI/wiki/Datetime)? = nil, endTime: [Datetime](https://github.com/Kelmatou/LeagueAPI/wiki/Datetime)? = nil, beginIndex: Int? = nil, endIndex: Int? = nil, championId: [ChampionId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/ChampionId.swift)? = nil, queue: [QueueMode](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/QueueMode.swift)? = nil, season: [Season](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Season.swift)? = nil)
* MatchIds(by: [TournamentCode](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TournamentCode.swift), on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))
* Match(by: [GameId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/GameId.swift), and: [TournamentCode](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TournamentCode.swift), on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))
* Match(by: [GameId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/GameId.swift), on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))
* MatchTimeline(by: [GameId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/GameId.swift), on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))

## MatchList

### Parameters

* AccountId: Represents the unique identifier of a summoner's account (not summonerId!). See [Summoners](https://github.com/Kelmatou/LeagueAPI/wiki/Summoners) to get this identifier.
* Region: The region where the summoner plays.
* beginTime: Optional parameter specifying the earliest start time for a match in results. If this value is lower than *endTime*, then it will result in Bad Request from Riot API with no result. If not specified, it will be considered as current time.
* endTime: Optional parameter specifying the latest start time for a match in results. If specified but *beginTime* was not, it will be ignored. If this value is greater than *beginTime*, then it will result in Bad Request from Riot API with no result. If not specified, it will be considered as old enough to contain the first ever played game time.
* beginIndex: Optional parameter specifying the lowest index of the match. Indexing start at 0 which is the index of the latest match. If this value is greater than *endIndex*, then it will result in Bad Request from Riot API with no result. If not specified, it will be considered equal to 0.
* endIndex: Optional parameter specifying the greatest index of the match. If this value is lower than *beginIndex* or is greater than *beginIndex+100*, then it will result in Bad Request from Riot API with no result. If not specified it will be considered as *beginIndex+100*
* ChampionId: Optional parameter filtering results where summoner (designated by accountId) played the champion with corresponding identifier. If not specified, all champions are valid results.
* QueueMode: Optional parameter filtering results by queue mode. If not specified, all queue modes are valid results. To create a QueueMode object, you'll be asked for an enum parameter containing *.Unknown*. Do not use this value or nil will be returned by initializer. This value is present only for internal usage and keeping compatibility with future Riot API queue values.
* Season: Optional parameter filtering results by season. If not specified, all seasons are valid results. To create a Season object, you'll be asked for an enum parameter containing *.Unknown*. Do not use this value or nil will be returned by initializer. This value is present only for internal usage and keeping compatibility with future Riot API queue values.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(MatchList?, String?)`. [MatchList](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/MatchList.swift) contains a list of match identification information. It may be nil if a parameter rule was broken, if a champion with identifier ChampionId was not found or if summoner with AccountId on Region was not found. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let queueMode = QueueMode(.DefinitelyNotDominion) else { return }
guard let season = Season(.Season8) else { return }
league.lolAPI.getMatchList(by: AccountId("DLxCapBHUF7dip1I0o5rDxZqSfwRVUko17Am6pweQalE5Q"), on: .EUW, beginTime: Datetime(), endTime: Datetime().datetimeByAdding(month: 1), beginIndex: 0, endIndex: 100, championId: ChampionId (103), queue: queueMode, season: season) { (matchList, errorMsg) in
    if let matchList = matchList {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## MatchIds

### Parameters

* TournamentCode: A tournament code. See [Tournaments](https://github.com/Kelmatou/LeagueAPI/wiki/Tournaments) to get this code.
* Region: The region where the tournament took place.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([GameId]?, String?)`. [GameId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/GameId.swift) array contains a list of game identifier. It may be nil if TournamentCode was not found on this Region. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getMatchIds(by: TournamentCode("Tournament Code"), on: .EUW) { (gameIds, errorMsg) in
    if let gameIds = gameIds {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## Match (By [GameId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/GameId.swift) & [TournamentCode](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/TournamentCode.swift))

### Parameters

* GameId: Represents the unique identifier of a game. To get this identifier, you must call MatchIds method first.
* TournamentCode: A tournament code. See [Tournaments](https://github.com/Kelmatou/LeagueAPI/wiki/Tournaments) to get this code.
* Region: The region where the game took place.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(Match?, String?)`. [Match](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/Match.swift) contains a lot of statistics on the game. It may be nil if TournamentCode was not found on this Region or if GameId does not exists. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getMatch(by: GameId(43), and: TournamentCode("Tournament Code"), on: .EUW) { (game, errorMsg) in
    if let game = game {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## Match (By [GameId](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Types/GameId.swift))

### Parameters

* GameId: Represents the unique identifier of a game. To get this identifier, you must call MatchList method first.
* Region: The region where the game took place.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(Match?, String?)`. [Match](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/Match.swift) contains a lot of statistics on the game. It may be nil if GameId was not found on this Region. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getMatch(by: GameId(43), on: .EUW) { (game, errorMsg) in
    if let game = game {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## MatchTimeline

### Parameters

* GameId: Represents the unique identifier of a game. To get this identifier, you must call MatchList method first.
* Region: The region where the game took place.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(MatchTimeline?, String?)`. [MatchTimeline](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/MatchParticipantTimeline.swift) contains records of game events with time when it happened. It may be nil if GameId was not found on this Region. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getMatchTimeline(by: GameId(43), on: .EUW) { (gameTimeline, errorMsg) in
    if let gameTimeline = gameTimeline {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```