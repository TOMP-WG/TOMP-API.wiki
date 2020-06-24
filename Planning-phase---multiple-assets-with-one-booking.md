# Q&A for MP's:
**Q**: _How do I book several assets of the same asset-type (e.g. 3 bikes for women)?_ <br>
**A**: In the planning phase, you (as TO) will have to return for every asset that you is an option, whenever 'booking-intent=true'. If it's 'false', you can provide assetTypes and availableAmounts. In the example above you will have to return 3 woman's bikes.<br>
/plannings/?booking-intent=true
<pre>
{ ...
  "travellers": 3,
  "users": [ { ...user1..., "requirements": {"gender": "female" } }, 
             { ...user2..., "requirements": {"gender": "female" } }, 
             { ...user3..., "requirements": {"gender": "female" } } ]
  ...
}
</pre>
could return:
<pre>
{
  ...
  "legOptions": [
     { "id": "leg1", ... "assetType": { "name": "woman's bike" }, ... },
     { "id": "leg2", ... "assetType": { "name": "woman's bike" }, ... },
     { "id": "leg3", ... "assetType": { "name": "woman's bike" }, ... }
  ]
  ...
}
</pre>

Now you can book every asset (or asset-type) using the provided id:<br>
POST /bookings/ { "id": "leg1", .... }<br>
POST /bookings/ { "id": "leg2", .... }<br>
POST /bookings/ { "id": "leg3", .... }<br>

Don't forget to commit them whenever all bookings are in state PENDING. Otherwise you can cancel them.

In case of 'booking-intent' = false this could be the result (reporting types & amounts):
<pre>
{
  ...
  "legOptions": [
     { ... "assetType": { "name": "woman's bike" }, "amountAvailable": 18, ... }
  ]
  ...
}
</pre>
