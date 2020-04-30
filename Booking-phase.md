# General #
The booking phase is more complex: in a transactional way we have to book all the legs/assets.<br>
The first step is that the end user will select a route to take. The MSP will have to post a call to the 
​/bookings-options end point to let the TO's know that this he's intending to book this asset for the requested leg.

If the TO requested extra personal data (using the conditionRequireBookingData), the result should also contain the requested fields.

```http
POST https://exampleTO.com/bookings/
{
  "id": "746ac-48792bb-746dac3", ** this is the ID provided in the planning phase **
  "customer": {
    "id": 123456,
    "firstName": "John",
    "lastName": "Doe",
    "phone": "tring"
  }
}
```
The result can be (=booking object):
```
{
  "id": "746ac-48792bb-746dac3",
  "customer": {
    "id": 123456,
    "firstName": "John",
    "lastName": "Doe",
    "phone": "string"
  },
  "state": "PENDING", ** this is a new booking in state pending **
  "terms": "some text",
  "token": {
    "validityDuration": {
      "from": 1546336800,
      "to": 1546336800,
      "meta": []
    }
  },
  "webhook": "https://myMSP.com/booking/746ac-48792bb-746dac3/events",
  "meta": []
}
```
The webhook is optionally provided to send e.g. expires or cancels to the MSP. If there is no webhook property, the TO should call the end points in this API to communicate with the MSP.

After sending the request to all needed TO's - and they all responded positively, the MSP will have to send a POST request with the operation 'COMMIT' in it to change the booking-option into a real booking.

```http
POST https://exampleTO.com/booking/{id}/events/
{
  "operation": "COMMIT"
}
```
The result will be a booking object, in state COMFIRMED. The webhook in the booking object can be used to communicate from TO to MSP about the asset or booked leg.

```
{
  "id": "746ac-48792bb-746dac3",
  "customer": {
    "id": 123456,
    "firstName": "John",
    "lastName": "Doe",
    "phone": "string"
  },
  "state": "CONFIRMED", ** this is a confirmed booking **
  "terms": "some text",
  "token": {
    "validityDuration": {
      "from": 1546336800,
      "to": 1546336800,
      "meta": []
    }
  },
  "webhook": "https://myMSP.com/booking/746ac-48792bb-746dac3/events",
  "meta": []
}
```

In case of an expired or cancelled booking option, the TO can send a POST booking-option to the MSP (as described in the API) or -in case a webhook is provided- call the webhook for these operations. The MSP can also call the TO to cancel the booking-option.

In case of assets that will be opened offline, the 'token' should provide the information to open the asset.  

So, the route is booked, the user can be informed everything is OK. The trip can be made. Look at the next section: trip execution.

In case the user is changing her/his mind, the booking can be cancelled by sending a cancel-event to https://exampleTO.com/bookings/{id}/events/. 

## Diagrams ##

![TOMP API_booking_process_flow_2020_03_01](https://user-images.githubusercontent.com/51329434/78649394-ae800900-78bd-11ea-80d3-b67fa8731cb4.jpg)


This sequence diagram supports the process flow above: 

![Booking Sequence diagram](https://user-images.githubusercontent.com/23665014/63949201-4f7e2a00-ca7a-11e9-9032-f87022c42eb8.png)

The sequence diagram consists of several parts, that can be optionally or even recursive. It is used to validate if we've foreseen in most of the scenarios. 

The next state transition diagram is also used for this:

![STD Booking](https://user-images.githubusercontent.com/10400054/65247421-a9f62d80-daf0-11e9-966d-9a78add67a65.png)

### POSTPONED COMMIT
During the planning phase the TO can send a 'conditionPostponedCommit'. The MP should keep this in mind, the process flow of these legs is quite different. The returned booked leg is in state 'CONDITIONAL_CONFIRMED' and will later on be committed or denied, using the /booking/{id}/events endpoint.

![With postponed commit](https://user-images.githubusercontent.com/10400054/71815358-7deec000-307f-11ea-9cfd-2dbd4fa4d8c8.png)
