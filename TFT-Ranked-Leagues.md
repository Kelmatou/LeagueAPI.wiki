# TFT Ranked / Leagues

TFT Leagues are group of summoners of the same skill level. The following methods can help getting some player statistics such as win rate or ranking level.

## Methods

* TFTChallengerLeague(on: Region)
* TFTGrandMasterLeague(on: Region)
* TFTMasterLeague(on: Region)
* TFTRankedEntries(for: SummonerId, on: Region)
* League(by: TFTLeagueId, on: Region)
* TFTEntries(on: Region, division: RankedDivision, page: Int = 1)

## TFTChallengerLeague

### Parameters

* Region: The region of desired challenger league.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(League?, String?)`. League contains all TFT league related informations and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getTFTChallengerLeague(on: .EUW) { (league, errorMsg) in
    if let league = league {
        print("Success!")
        }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## TFTGrandMasterLeague

### Parameters

* Region: The region of desired grand master league.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(League?, String?)`. League contains all TFT league related informations and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getTFTGrandMasterLeague(on: .EUW) { (league, errorMsg) in
    if let league = league {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## TFTMasterLeague

### Parameters

* Region: The region of desired master league.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(League?, String?)`. League contains all TFT league related informations and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getTFTMasterLeague(on: .EUW) { (league, errorMsg) in
    if let league = league {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## TFTRankedEntries

### Parameters

* SummonerId: Represents the unique identifier of a summoner. See [Summoners](https://github.com/Kelmatou/LeagueAPI/wiki/TFT-Summoners) to get this identifier.
* Region: The region where the summoner plays.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([RankedEntry]?, String?)`. RankedEntry array contains all summoner's ranked informations for TFT and will be nil only if summoner was not found on this region or has not played TFT ranked games this season. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getTFTRankedEntries(for: SummonerId("xc8IRVLGV1Gb75sbz8JoLdRvIJ_yAKNsSG1RBQVtnGZqZV8"), on: .EUW) { (rankedEntries, errorMsg) in
    if let rankedEntries = rankedEntries {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## League

### Parameters

* TFTLeagueId: Represents the unique identifier of a TFT league. To get this identifier, you must request getTFTRankedEntries first.
* Region: The region where TFT league with TFTLeagueId exists.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(League?, String?)`. League contains all TFT league related informations and will be nil only if league does not exists on the specified region. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getLeague(by: TFTLeagueId("e817b750-fc49-11e7-97bd-c81f66dd0e0d"), on: .EUW) { (league, errorMsg) in
    if let league = league {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```

## TFTEntries

### Parameters

* Region: The region to execute the request against.
* RankedDivision: The full division desired (Tier + Division). Tier starts from IRON to DIAMOND and division starts from 4 ("IV") to 1 ("I").
* Page: Optional parameter specifying the desired page result starting at 1.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([RankedEntry]?, String?)`. The result of this request contain players information in the specified division/queue . The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let tier = RankedTier(.Diamond) else { return }
league.riotAPI.getTFTEntries(on: .EUW, division: RankedDivision(tier: tier, divisionRoman: "I")) { (entries, errorMsg) in
    if let entries = entries {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```