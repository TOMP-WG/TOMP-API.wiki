# Q&A for MP's:
**Q**: _How do I book several assets of the same asset-type (e.g. 3 bikes for women)?_ <br>
**A**: In the planning phase, nothing special is required. You request planning options, with 3 persons (woman) in the request. Just before showing the alternatives to the end user the planning request is done with 'provide-ids':true and you'll get a result for a specific type of assets, with an available amount. You should book for each requested asset and now you've only got 1 booking-id. The simple answer is that you have to use the booking-id as often as you need. You POSTin this example three times to /booking/ with the same id.<br><br>
First time: (booking-option)<br>
{ "id": "womans_bike_AEF348-345FAB", "customer": {  ...  } }<br>
results in a booking: <br>
{ "id": "womans_bike_AEF348-345FAB",  ... "state": "PENDING", ... }<br>
<br>
Book the next asset (booking-option):<br>
{ "id": "womans_bike_AEF348-345FAB", "customer": {  ...  } }<br>
This will return a new booking, with a new ID.<br>
{ "id": "womans_bike_AEF348-4830DE",  ... "state": "PENDING", ... }<br>
etc.<br>
After all bookings are made, you have to call for each booking the /bookings/{id}/events/ COMMIT.