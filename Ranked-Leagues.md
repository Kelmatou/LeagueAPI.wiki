# Ranked / Leagues

Leagues are group of summoners of the same skill level. The following methods can help getting some player statistics such as win rate or ranking level.

## Methods

* ChallengerLeague(for: Queue, on: Region)
* GrandMasterLeague(for: Queue, on: Region)
* MasterLeague(for: Queue, on: Region)
* RankedPositions(for: SummonerId, on: Region)
* RankedPosition(for: SummonerId, in: Queue, on: Region)
* League(by: LeagueId, on: Region)
* PositionalRankQueues(on: Region)
* PositionalQueue(on: Region, queue: Queue, division: RankedDivision, position: GameRole, page: Int = 0)

## ChallengerLeague

### Parameters

* Queue: The ranked queue of desired challenger league. To create a Queue object, you'll be asked for an enum parameter containing *.Unknown*. Do not use this value or nil will be returned by initializer. This value is present only for internal usage and keeping compatibility with future Riot API queue values.
* Region: The region of desired challenger league.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(League?, String?)`. League contains all league related informations and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let queue = Queue(.RankedSolo5V5) else { return }
league.riotAPI.getChallengerLeague(for: queue, on: .EUW) { (league, errorMsg) in
    if let league = league {
        print("Success!")
        }
        else {
            print("Request failed cause: \(errorMsg ?? "No error description")")
        }
}
```

## GrandMasterLeague

### Parameters

* Queue: The ranked queue of desired grand master league. To create a Queue object, you'll be asked for an enum parameter containing *.Unknown*. Do not use this value or nil will be returned by initializer. This value is present only for internal usage and keeping compatibility with future Riot API queue values.
* Region: The region of desired grand master league.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(League?, String?)`. League contains all league related informations and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let queue = Queue(.RankedSolo5V5) else { return }
league.riotAPI.getGrandMasterLeague(for: queue, on: .EUW) { (league, errorMsg) in
    if let league = league {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## MasterLeague

### Parameters

* Queue: The ranked queue of desired master league. To create a Queue object, you'll be asked for an enum parameter containing *.Unknown*. Do not use this value or nil will be returned by initializer. This value is present only for internal usage and keeping compatibility with future Riot API queue values.
* Region: The region of desired master league.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(League?, String?)`. League contains all league related informations and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let queue = Queue(.RankedSolo5V5) else { return }
league.riotAPI.getMasterLeague(for: queue, on: .EUW) { (league, errorMsg) in
    if let league = league {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## RankedPositions

### Parameters

* SummonerId: Represents the unique identifier of a summoner. See [Summoners](https://github.com/Kelmatou/LeagueAPI/wiki/Summoners) to get this identifier.
* Region: The region where the summoner plays.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([RankedPosition]?, String?)`. RankedPosition array contains all summoner's ranked informations for all queues and will be nil only if summoner was not found on this region or has not played ranked games this season. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getRankedPositions(for: SummonerId("xc8IRVLGV1Gb75sbz8JoLdRvIJ_yAKNsSG1RBQVtnGZqZV8"), on: .EUW) { (rankedPositions, errorMsg) in
    if let rankedPositions = rankedPositions {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## RankedPosition

### Parameters

* SummonerId: Represents the unique identifier of a summoner. See [Summoners](https://github.com/Kelmatou/LeagueAPI/wiki/Summoners) to get this identifier.
* Queue: The ranked queue of desired league. To create a Queue object, you'll be asked for an enum parameter containing *.Unknown*. Do not use this value or nil will be returned by initializer. This value is present only for internal usage and keeping compatibility with future Riot API queue values.
* Region: The region where the summoner plays.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(RankedPosition?, String?)`. RankedPosition contains all summoner's ranked informations for the specified queue and will be nil only if summoner was not found on this region or has not played ranked games in the specified queue this season. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let queue = Queue(.RankedSolo5V5) else { return }
league.riotAPI.getRankedPosition(for: SummonerId("xc8IRVLGV1Gb75sbz8JoLdRvIJ_yAKNsSG1RBQVtnGZqZV8"), in: queue, on: .EUW) { (rankedPosition, errorMsg) in
    if let rankedPosition = rankedPosition {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## League

### Parameters

* LeagueId: Represents the unique identifier of a league. To get this identifier, you must request RankedPositions or RankedPosition first.
* Region: The region where league with LeagueId exists.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(League?, String?)`. League contains all league related informations and will be nil only if league does not exists on the specified region. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getLeague(by: LeagueId("e817b750-fc49-11e7-97bd-c81f66dd0e0d"), on: .EUW) { (league, errorMsg) in
    if let league = league {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## PositionalRankQueues

### Parameters

* Region: The region to execute the request against.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([String]?, String?)`. This method will be introduced with patch 9.3 and documentation will be completed then. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getPositionalRankQueues(on: .EUW) { (positions, errorMsg) in
    if let positions = positions {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## PositionalQueue

### Parameters

* Region: The region to execute the request against.
* Queue: The ranked queue desired.
* RankedDivision: The full division desired (Tier + Division). Tier starts from IRON to DIAMOND and division starts from 4 ("IV") to 1 ("I").
* GameRole: The role targeted (TOP, MID...).
* Page: Optional parameter specifying the desired page result starting at 1.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([RankedPosition]?, String?)`. This method will be introduced with patch 9.3 and documentation will be completed then. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let queue = Queue(.RankedSolo5V5) else { return }
guard let tier = RankedTier(.Diamond) else { return }
league.riotAPI.getPositionalQueue(on: .EUW, queue: queue, division: RankedDivision(tier: tier, divisionRoman: "I"), position: .TOP) { (positions, errorMsg) in
    if let positions = positions {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```