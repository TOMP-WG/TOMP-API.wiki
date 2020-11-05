The booking phase is more complex: in a transactional way the MP has to book all the legs/assets at (different) TOs.
* [[Default booking workflow|Booking phase#Default booking workflow]]
* [[Cope with ‘Postponed commit’]]
* [[Cope with 'Required data']]
* [[Providing access data]]

## Default booking workflow
__Step 1:__ The MP wants to book the selected leg from the planning phase. 
```http
POST https://exampleTO.com/bookings/
{
  "id": "746ac-48792bb-746dac3", <= this is the ID provided in the planning phase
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
  
__Step 2:__ After sending the request to all needed TO's - and they all responded positively, the MP will have to send a POST request with the operation 'COMMIT' in it to change the booking-option into a real booking.

```http
POST https://exampleTO.com/bookings/746ac-48792bb-746dac3/events/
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
If any of the TOs responds negative (state: REJECTED), the other TOs have to be informed that the complete trip is cancelled. This must be done using the same endpoint again, only now with a `CANCEL` operation: 
```http
POST https://exampleTO.com/bookings/746ac-48792bb-746dac3/events/
{
  "operation": "CANCEL"
}
```