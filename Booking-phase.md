The booking phase is more complex: in a transactional way the MP has to book all the legs/assets at (different) TOs.
* [[Default booking workflow|Booking phase#Default booking workflow]]
* [[Cope with ‘Postponed commit’]]
* [[Cope with 'Required data']]
* [[Providing access data]]

## Default booking workflow
If the TO requires personal data (using the conditionRequireBookingData), it must be supplied. The result should also contain the requested fields.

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
  ...
}
```
  
After sending the request to all needed TO's - and they all responded positively, the MP will have to send a POST request with the operation 'COMMIT' in it to change the booking-option into a real booking.

```http
POST https://exampleTO.com/booking/{id}/events/
{
  "operation": "COMMIT"
}
```
The result will be a booking object, in state COMFIRMED.  
```
{
  "id": "746ac-48792bb-746dac3",
  ...
  "state": "CONFIRMED", ** this is a confirmed booking **
  ...
}
```

In case of an expired or cancelled booking option, the TO can send a POST booking-option to the MP (as described in the API) or -in case a webhook is provided- call the webhook for these operations. The MP can also call the TO to cancel the booking-option.

In case of assets that will be opened offline, the 'token' should provide the information to open the asset.  

So, the route is booked, the user can be informed everything is OK. The trip can be made. Look at the next section: trip execution.

In case the user is changing her/his mind, the booking can be cancelled by sending a cancel-event to https://exampleTO.com/bookings/{id}/events/. 

## Diagrams ##

![TOMP API_booking_process_flow_2020_03_01](https://user-images.githubusercontent.com/51329434/78649394-ae800900-78bd-11ea-80d3-b67fa8731cb4.jpg)


![STD Booking](https://user-images.githubusercontent.com/10400054/65247421-a9f62d80-daf0-11e9-966d-9a78add67a65.png)

### POSTPONED COMMIT
During the planning phase the TO can send a 'conditionPostponedCommit'. The MP should keep this in mind, the process flow of these legs is quite different. The returned booked leg is in state 'CONDITIONAL_CONFIRMED' and will later on be committed or denied, using the /booking/{id}/events endpoint.

![With postponed commit](https://user-images.githubusercontent.com/10400054/71815358-7deec000-307f-11ea-9cfd-2dbd4fa4d8c8.png)
