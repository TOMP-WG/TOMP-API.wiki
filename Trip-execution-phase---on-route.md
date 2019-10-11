After the asset is in use, the end user can travel. In some scenario's is is requested that the end user can pause and resume the trip.
This can also be done by using the same end point for starting the leg:
```https
POST https://exampleTO.com/leg/746ac-48792bb-746dac3/events
{
  "operation": "PAUSE",
  "asset": {
    "asset-id": "bike1",
    "place": {
      "coordinates": {
        "lng": 6.169639,
        "lat": 52.253279
      }
    }
  }
}
```
Resuming can be done by using again the 'SET_IN_USE' operation:
```https
POST https://exampleTO.com/leg/746ac-48792bb-746dac3/events/
{
  "operation": "SET_IN_USE",
  "asset": {
    "asset-id": "bike1",
    "place": {
      "coordinates": {
        "lng": 6.169639,
        "lat": 52.253279
      }
    }
  }
}
```
