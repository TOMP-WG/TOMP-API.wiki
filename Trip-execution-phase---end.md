Whenever the leg is ended, the asset can be locked again by using the app. The app has to inform the MSP that the trip is finished (offline scenario). The MSP has to send it to the TO.
```https
PATCH https://exampleTO.com/leg/746ac-48792bb-746dac3
{
  "operation": "FINISH",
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
In case of an online scenario the same message has to be send to the MSP, this one send it to the TO and the TO should lock the bike.
```https
PATCH https://exampleTO.com/leg/746ac-48792bb-746dac3
{
  "operation": "FINISH",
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
