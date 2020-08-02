# Ranked / Leagues - EXP

Riot Games is introducing a new API method to get ranked entries. The only difference with the original Ranked/Leagues QueueEntries is that this new one can return entries for Challenger, Grand Master and Master leagues. **This is Experimental: in November they will decide whether to keep it or not.** However if you already want to include it in your app, LeagueAPI supports this route from version 2.2.0.

## Methods

* QueueEntries(on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift), queue: [Queue](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Queue.swift), division: [RankedDivision](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RankedDivision.swift), page: Int = 1)

## QueueEntries

### Parameters

* Region: The region to execute the request against.
* Queue: The ranked queue desired.
* RankedDivision: The full division desired (Tier + Division). Division starts from 4 ("IV") to 1 ("I"). The value must be set to 1 (or "I") if league is either Challenger, Grand Master or Master.
* Page: Optional parameter specifying the desired page result starting at 1.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `([RankedEntry]?, String?)`. The result of this request contain players information in the specified division/queue. See [RankedEntry](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RankedEntry.swift). The String parameter contains the first error description encountered if existing.

### Usage example

```swift
guard let queue = Queue(.RankedSolo5V5) else { return }
guard let tier = RankedTier(.Challenger) else { return }
league.lolAPI.getQueueEntriesExp(on: .EUW, queue: queue, division: RankedDivision(tier: tier, divisionRoman: "I")) { (entries, errorMsg) in
    if let entries = entries {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```