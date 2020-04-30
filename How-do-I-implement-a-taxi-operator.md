**Q**: How to implement a Taxi operator?<br>
_A_: There are several specific items in the TOMP API for taxi operators. I'll list them per module:
<br>Planning module
* the ability to take abilities in scope. Please have a close look at the abilities that are in the planning request. Please make sure you can actually can transport people with the requested abilities
* add in the response the condition 'REQUIRE-BOOKING-DATA' with at least ["FROM-ADDRESS", "TO-ADDRESS"] in order to get physical addresses beside lon/lat combinations (eg. { "type": "conditionRequireBookingData", "requiredFields": ["FROM-ADDRESS", "TO-ADDRESS"] })
* the fare object should reflect how your price is calculated. The property 'estimated' should contain 'true'

<br>Booking module
* the postponed-commit scenario. Whenever you're not able to directly commit a planned trip (for instance if you must plan the trip), you should respond with a booking object with the status 'PENDING'. 
After the 'COMMIT' request from the MP, you can respond with a 'CONDITIONAL_CONFIRMED'. Whenever you've planned a taxi with a driver, you can send a /bookings/{id}/event with a 'COMMIT' to the MP. If you're not able to plan the trip, send a 'DENY'.

<br>Trip execution
* You can send an event to the MP when the taxi starts riding to the pick up address, using the /legs/{id}/event with "event": "PREPARE". This can be used to communicate to the end user. 
* for the time being ETA's can be send using the /bookings/{id}/notifications can be used. { "type": "OTHER", "comment": "We'll arrive at 12:23 PM" }
* When the actual ride is starting for the passenger(s), the leg has to start /legs/{id}/event {"event": "SET_IN_USE", "time": 3423423423, "asset": { ... , "place": { "coordinate": { "lng": ..., "lat": ... } } } }
* Whenever the leg ends, send again a simular message:  /legs/{id}/event {"event": "FINISH", "time": 3423423423, "asset": { ... , "place": { "coordinate": { "lng": ..., "lat": ... } } } }
* Based on the start and end event the actual price can be calculated. It must be in the /payment/journal-entry, with a fixed price.
