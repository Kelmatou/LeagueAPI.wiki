# LoR Service Status

Service status list all incidents and updates concerning all Legends of Runnetera services.

## Methods

* Status(on: [WorldRegion](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/WorldRegion.swift))

## Status

### Parameters

* WorldRegion: A world region to get status.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(ServiceStatus?, String?)`. [ServiceStatus](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/ServiceStatus.swift) contains all status information and will be nil only if an error occurred. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lorAPI.getStatus(on: .SouthEastAsia) { (status, errorMsg) in
    if let status = status {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```
