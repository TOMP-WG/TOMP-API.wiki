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
  ...  
}
```
The result must be a booking in PENDING state, unless it is rejected by the TO for some reason.
```
{
  "id": "746ac-48792bb-746dac3",
  "state": "PENDING", 
  ...
}
```
  
After sending the request to all needed TO's - and they all responded positively, the MP will have to send a POST request with the operation 'COMMIT' in it to change the booking-option into a real booking.

```http
POST https://exampleTO.com/bookings/{id}/events/
{
  "operation": "COMMIT"
}
```
The result will be a booking object, in state COMFIRMED. The leg is now committed (guaranteed) by the TO.   
```
{
  "id": "746ac-48792bb-746dac3",
  "state": "CONFIRMED",
  ...
}
```

In case of an expired or cancelled booking option, the TO can send a POST booking to the MP (as described in the API). The MP can also call the TO to cancel the booking. In both cases it probably will have financial consequences.