# Service Status

Service status list all incidents and updates converning all Riot services.

## Methods

* Status(on: Region)

## Status

### Parameters

* Region: A region to get status.

Since this method is asynchrone, there is not return value. Response will be provided with a handler closure with parameters: `(ServiceStatus?, String?)`. ServiceStatus contains all services status informations and will be nil only if an error occured. The String parameter contains the first error description encountered if existing.

### Usage example

```swift
league.riotAPI.getStatus(on: .EUW) { (status, errorMsg) in
    if let status = status {
        print("Success!")
    }
    else {
        print("Request failed cause: \(errorMsg ?? "No error description")")
    }
}
```
