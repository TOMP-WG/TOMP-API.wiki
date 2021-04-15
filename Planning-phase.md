[home](https://github.com/TOMP-WG/TOMP-API/wiki/) > [[Planning phase]]  

The planning phase is quite simple with respect to the API: the Transport Operators (TOs) can be asked what assets they have available. This can be done using a request with fields like: from location to location, timestamp to start, timestamp to end, the number of travelers, and their (dis)abilities.  

> The planning endpoint has 2 flavors: one for quick searches (booking-intent=false) and one for creating offers (booking-intent=true). The first one is optional, but the TO should take into account that this flavor can be used a lot. Therefore it is not needed to be very accurate; the booking-intent=true should be accurate.

Within the planning phase we distinguish 3 'scenarios': 
* [[Asset based]]: without long term reservation, book and open asset to use (e.g. using Bluetooth)
* [[Planning based]]: long term reservation, assign physical asset later on
* [[Map based]]: using a map to depict all the available assets to book one

There are also a few specific requirements you can possibly have to deal with:
* [[Requiring specific data]] (like addresses, licenses, phone numbers) for booking
* [[Return area]]
* [[Postponed commit]]

To integrate access methods (like deeplink, QR codes, etc.), look at [[this page|Access Methods]].

## Objects
* [[Planning request]]: this request requires the information needed for planning. How the content should be filled, is described here and partially mandatory, dependent on the [[processIdentifiers]].
* [[Planning result]]: the results are bookable objects, each containing a (sequence of) legs. If you're implementing and return max of 1 leg per booking, use the same ID for the booking as for the leg, for convenience reasons.
  
__Old page__  
The TO should return the available asset types and per asset type the physical assets (if applicable).
Some examples:
- you (TO) have 3 bikes. There is a request for 8 persons in the area you're serving. You can or deliver 3 results (if they are all available) or deliver none. That's up to you.
- you (TO) have an awful lot of cars. There is a request for 5 persons to travel. You can decide to deliver per available car, even if they don't have the capacity to transport 5 persons. You let the MP (MaaS Provider) create the best possible solution for the customer. The only thing you've got to take into account is the (dis)ability list.
(TO-DO: provide more examples)

## Calls ##
### Routing ###
The MP (MaaS Provider) can (optional!) call this endpoint on the TO's side to ask for the available assets during the routing phase:
```http
POST https://exampleTO.com​/plannings/?booking-intent=false
{
  "from": { "coordinates": { "lng": 6.169639,"lat": 52.253279} },
  "radius": 100,
  "to": { "coordinates": {"lng": 6.169639,"lat": 52.253279} },
  "startTime": "2020-06-24T07:12:03.000Z",
  "endTime": "2020-06-24T07:20:03.000Z",
  "travellers": 1,
  "users": [ ... ]
}
```
'Users' contains information about the specific travelers:
```
"users": [
    {
      "age": 22,
      "licenses": [
        {
          "cardType": "DRIVING LICENSE",
          "country": "NL",
          "assetType": "B"
        }
      ],
      "cards": [
        {
          "cardType": "NS",
          "country": "NL",
          "assetType": "TRAIN"
        }
      ],
      "requirements": []
    }
```
This information can be used to a) give more accurate prices (based on age), b) return only the assets that are appropriate for the travellers (license-check or (discount) cards). The requirements can be provided per user.

On the other hand, if a TO requires personal information (like driver's license) and it's not provided in the planning call, the TO can put in the result a condition: 'conditionRequireBookingData'. The MP should provide the requested data with the booking, otherwise, the TO can reject the booking.

The 'planning-options' call can be made to all known TOs. They should respond very quickly to this request. <br> Therefore it's advisable to implement this with simple conditions (like operating area, opening times). <br>
This is an example response. It says that there is one bike available for the requested leg:
```http
{
  "conditions": [ ... ],
  "legOptions": [
    {
      "startTime": "2020-06-28T14:55:00+02:00",
      "endTime": "2020-06-28T14:25:00+02:00",
      "from": {
        "coordinates": {
          "lng": 6.169639,
          "lat": 52.253279 }
      },
      "to": {
        "coordinates": {
          "lng": 6.169639,
          "lat": 52.253279 }
      },
      "assetType": {
        "typeId": "bike",
        "name": "bike",
        "travelAbroad": true,
        "assetClass": "bike",
        "brand": "MyBike",
        "cabrio": false,
        "gears": 3,
        "gearbox": "MANUAL",
        "infantSeat": false,
        "persons": 1,
        "propulsion": "MUSCLE",
        "meta": [
          {
            "rating": "4.5"
          }
        ]
      },
      "pricing": {
        "parts": [
          {
            "amount": 9.96,
            "currencyCode": "EUR",
            "taxRate": 21,
            "type": "FLEX",
            "unitType": "HOUR",
            "units": 1
          }
        ]
      },
      "conditions": []
    }
  ]
}
```
If the TO is offering specific assets, the physical asset should be returned. Or if the startTime (or endTime) is in the near future, in that case, it would also be wise to give physical assets directly (if applicable, it's not usual to return scheduled assets like busses or trains). <br>
In the case of 'upfront planning' the result normally will be containing 'asset types'. The physical asset can be attached (if needed/wanted) later on in the process.
<br>
#### Conditions
In the response are 'conditions'. These are conditions the TO is requesting. These conditions can like be 'conditionReturnArea', 'conditionPostponedCommit', 'conditionDeposit', ... <br>
#### Fare
We've chosen to add a [[Fare construction]]. Instead of just supplying an exact or estimated amount of money, we supply the 'calculation rules'. This can be a fixed price, but also scaled prices.

### Just before giving options to the end-user ###
After the MP has constructed a route, possibly containing multiple legs, the MP must call the TOs once again to provide IDs per option. These IDs can be used to communicate between MP and TO:
```http
POST https://exampleTO.com​/plannings/?bookingIntent=true
{
  "from": { "coordinates": { "lng": 6.169639,"lat": 52.253279} },
  "radius": 100,
  "to": { "coordinates": {"lng": 6.169639,"lat": 52.253279} },
  "startTime": "2020-06-24T07:12:03.000Z",
  "endTime": "2020-06-24T07:20:03.000Z",
  "travellers": 1,
  "users": [ ... ]
}
```
The result will contain IDs now:
```http
{
  "legOptions": [
    {
      **"id": "746ac-48792bb-746dac3",** 
      ...
    }
  ]
}
```
The MP can now give the routes to the end-user. The end user can simply select a route and the MP can book the legs in the route for the end-user, just by booking a provided trip using its provided ID, but that's in the next phase.