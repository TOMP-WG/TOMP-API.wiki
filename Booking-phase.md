[home](https://github.com/TOMP-WG/TOMP-API/wiki/) > [[Booking phase]] 

The booking phase is more complex: in a transactional way the MP has to book all the legs/assets at (different) TOs.

## Default workflow
> First, the default workflow for booking is described. This is generic for every booking. Book the offer from the [[Planning phase]], for each leg in the trip, and after that, commit all the legs. [[more...|Booking phase#Default booking workflow]]  

## No immediate confirmation
> The generic flow will be changed a little to cope with TOs that cannot directly guarantee the leg ("Postponed commit scenario"). Instead of ending a booking in a `CONFIRMED` state, the state be `CONDITIONAL_CONFIRMED`. The MP has to wait for a `COMMIT` or a `DENY` from the TO side. [[more...|Cope with ‘Postponed commit’]]  
See also [[Postponed commit in planning phase|Postponed commit]].  

## Personal data for validation
> The TO can request personal information for validation or to check it's terms and conditions. This can be done by returning a specific condition in the planning phase, this information has to be delivered in the booking. [[more...|Cope with 'Required data']]  
See also [[Require data in planning phase|Requiring specific data]].  

## Provide tickets or access data
> Some TOs provide tickets or access data directly in the booking process. Others might postpone this until the trip starts. But for these who want to provide it immediately, [[this|Providing access data]] information is needed.  

<img align="right" src="https://github.com/TOMP-WG/website/blob/master/wiki/images/default-booking-process.png">

## Default booking workflow
__Step 1:__ The MP wants to book the selected leg from the planning phase. 
```http
POST https://exampleTO.com/bookings/
{
  "id": "746ac-48792bb-746dac3", <= this is the ID provided in the planning phase
  ...  
}
```
The result must be a booking in `PENDING` state, unless it is rejected by the TO for some reason.
```
{
  "id": "746ac-48792bb-746dac3",
  "state": "PENDING", 
  ...
}
```
  
__Step 2:__ After sending the request to all needed TO's - and they all responded positively, the MP will have to send a POST request with the operation `COMMIT` in it to change the booking-option into a real booking.

```http
POST https://exampleTO.com/bookings/746ac-48792bb-746dac3/events/
{
  "operation": "COMMIT"
}
```
The result will be a booking object, in state `COMFIRMED`. The leg is now committed (guaranteed) by the TO.   
```
{
  "id": "746ac-48792bb-746dac3",
  "state": "CONFIRMED",
  ...
}
```
If any of the TOs responds negative (state: `REJECTED`), the other TOs have to be informed that the complete trip is cancelled. This must be done using the same endpoint again, only now with a `CANCEL` operation: 
```http
POST https://exampleTO.com/bookings/746ac-48792bb-746dac3/events/
{
  "operation": "CANCEL"
}
```
## Objects
The main objects in this phase are the [[BookingRequest]], the [[Booking object]] and the [[BookingOperation]].