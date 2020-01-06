The planning phase is quite simple with respect to the API: the Transport Operators (TO's or TSP's) can be asked what assets they have available. This can be done using request arguments like: from location, to location, timestamp to start, timestamp to end, the amount of travellers and their (dis)abilities.

The TO should return the available assets or asset types (in case you're not reserving specific assets).
Some examples:
- you (TO) have 3 bikes. There is a request for 8 persons in the area you're serving. You can or deliver 3 results (if they are all available) or deliver none. That's up to you.
- you (TO) have an awfull lot of cars. There is a request for 5 persons to travel. You can deside to deliver per available car, even if they don't have the capacity to transport 5 persons. You let the MSP (MaaS Service Provider) create the best possible solution for the customer. The only thing you've got to take into account, is the (dis)ability list.
(TODO: provide more examples)

## Calls ##
### Routing ###
The MSP (MaaS Service Provider) can (optional!) call this endpoint on the TO's side to ask for the available assets during the routing phase:
```http
POST https://exampleTO.com​/planning-options
{
  "from": {"lng": 6.169639,"lat": 52.253279},
  "radius": 100,
  "to": {"lng": 6.169639,"lat": 52.253279},
  "start-time": 1546336800,
  "end-time": 1546336800,
  "travellers": 1,
  "provide-ids": false,
  "users": [ ... ]
}
```
In version 1.1.1 an extension has been made: information about the specific travellers. An extra property is added: users.
```
"users": [
    {
      "age": 22,
      "licenses": [
        {
          "card-type": "DRIVING LICENSE",
          "country": "NL",
          "asset-type": "B"
        }
      ],
      "cards": [
        {
          "card-type": "NS",
          "country": "NL",
          "asset-type": "TRAIN"
        }
      ],
      "requirements": []
    }
```
This information can be used to a) give more accurate prices (age), b) return only the assets that are appropiate for the travellers (license-check or (discount) cards). The requirements are per user now, not per request.

This call can be made to all known TO's. They should respond very quickly on this request. <br>
This is an example response. It says that there is one bike available for the requested leg:
```http
{
  "conditions": [ ... ],
  "results": [
    {
      "leg": {
        "start-time": 1546336800,
        "end-time": 1546336800,
        "from": {
          "lng": 6.169639,
          "lat": 52.253279
        },
        "to": {
          "lng": 6.169639,
          "lat": 52.253279
        }
      },
      "type-of-asset": {
        "type-id": "bike",
        "name": "bike",
        "travel-abroad": true,
        "asset-class": "bike",
        "brand": "MyBike",
        "cabrio": false,
        "gears": 3,
        "gearbox": "MANUAL",
        "infant-seat": false,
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
            "currency-code": "EUR",
            "tax-rate": 21,
            "type": "FLEX",
            "unit-type": "HOUR",
            "units": 1
          }
        ]
      },
      "conditions": [
        "DEPOSIT-CONDITION"
      ]
    }
  ]
}
```
If the TO is offering specific assets, the physical asset should be returned. Or if the start-time (or end-time) is in the near future, in that case it would also be wise to give physical assets directly. 
In case for a 'upfront planning' the result normally will be containing 'asset types'. The physical asset can be attached (if needed/wanted) later on in the process.
<br>
#### Changes 1.1.1<br>
In the response 'conditions' are added. These are conditions the TO is requesting. These conditions can be 'return-area', 'postponed-commit' or 'deposit' for now. In the results there can be references to these conditions (so they don't need to be repeated).<br>
In the results the pricing is changed. Instead of a global price in the operator module, the exact price can be put in here: the fare construction [[Fare construction]].


### Just before giving options to the end user ###
After the MSP has constructed a route, possibly containing multiple legs, the MSP must call the TO's once again to provide id's per option. These ID's can be used to communicate between MSP and TO:
```http
POST https://exampleTO.com​/planning-options
{
  "from": {"lng": 6.169639,"lat": 52.253279},
  "radius": 100,
  "to": {"lng": 6.169639,"lat": 52.253279},
  "start-time": 1546336800,
  "end-time": 1546336800,
  "travellers": 1,
  **"provide-ids": true,**
  "users": [ ... ]
}
```
The result will contain id's now:
```http
{
  "results": [
    {
      **"id": "746ac-48792bb-746dac3",** 
      "leg": {
        "start-time": 1546336800,
        "end-time": 1546336800,
        "from": {
          "lng": 6.169639,
          "lat": 52.253279
        },
        "to": {
          "lng": 6.169639,
          "lat": 52.253279
        }
      },
      "type-of-asset": {
        "type-id": "bike",
        "name": "bike",
        "travel-abroad": true,
        "asset-class": "bike",
        "brand": "MyBike",
        "cabrio": false,
        "gears": 3,
        "gearbox": "MANUAL",
        "infant-seat": false,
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
            "currency-code": "EUR",
            "tax-rate": 21,
            "type": "FLEX",
            "unit-type": "HOUR",
            "units": 1
          }
        ]
      }
    }
  ]
}
```
The MSP can now give the routes to the end user. The end user can simply select a route and the MSP can book the legs ni the route for the end user, but that's in the next phase.