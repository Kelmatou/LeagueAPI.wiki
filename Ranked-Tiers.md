# Ranked Tiers

Ranked Tiers represent the major division of a player in ranked games. It goes from Iron to Challenger and can be divided in sub divisions. You'll get tier informations from methods like [Ranked Leagues](https://github.com/Kelmatou/LeagueAPI/wiki/Ranked---Leagues) or [Spectator Live Game](https://github.com/Kelmatou/LeagueAPI/wiki/Spectator---Live-Game).

## Methods

* GetEmblem(for: [RankedTier](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/RankedTier.swift))

## Get Emblem

### Parameters

* RankedTier: Represents the League Ranked Tier to get the image from.

This method is synchrone, and will return the UIImage corresponding to the RankedTier parameter. Return value will be nil only if RankedTier is Unknown.

### Usage example

```swift
guard let rankedTier = RankedTier(.Diamond) else { return }
if let rankedTierImage = league.lolAPI.getEmblem(for: rankedTier) {
    print("Success!")
}
else {
    print("Failure: Perhaps Unknown was provided, otherwise it is a LeagueAPI bug, please create an issue")
}
```