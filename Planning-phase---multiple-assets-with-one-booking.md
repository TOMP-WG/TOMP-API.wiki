# Q&A for MP's:
**Q**: _How do I book several assets of the same asset-type (e.g. 3 bikes for women)?_ <br>
**A**: In the planning phase, nothing special is required. You request planning options, with 3 persons (woman) in the request. Just before showing the alternatives to the end user the planning request is done with 'provide-ids':true and you'll get a result for a specific type of assets, with an available amount. You should book for each requested asset and now you've only got 1 booking-id. The simple answer is that you have to use the booking-id as often as you need. You POSTin this example three times to /booking/ with the same id.
First time:
{ "id": "womans_bike_AEF348-345FAB", "customer": {  ...  } }
results in a booking: 
{ "id": "womans_bike_AEF348-345FAB",  ... "state": "PENDING", ... }
Book another asset:
{ "id": "womans_bike_AEF348-345FAB", "customer": {  ...  } }
This will return a new booking, with a new ID.
{ "id": "womans_bike_AEF348-4830DE",  ... "state": "PENDING", ... }
etc.
After all bookings are made, you have to call for each booking the /bookings/{id}/events/ COMMIT.