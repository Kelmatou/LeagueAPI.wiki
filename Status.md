# Service Status

Service status list all incidents and updates convering all League of Legends services.

## Methods

* Status(on: [Region](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/RiotEnums/Region.swift))

## Status

### Parameters

* Region: A region to get status.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(ServiceStatus?, String?)`. [ServiceStatus](https://github.com/Kelmatou/LeagueAPI/blob/master/LeagueAPI/LeagueAPI/Models/RiotModels/ServiceStatus.swift) contains all status information and will be nil only if an error occurred. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.lolAPI.getStatus(on: .EUW) { (status, errorMsg) in
    if let status = status {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```
