# Q&A for MP's:
**Q**: _How do I book several assets of the same asset-type (e.g. 3 bikes for women)?_ <br>
**A**: In the planning phase, you (as TO) will have to return for every asset that you is an option, whenever 'provideIds'=true. If it's 'false', you can provide assetTypes and availableAmounts. In the example above you will have to return 3 woman's bikes.<br>
/booking-option
<pre>
{ ...
  "travellers": 3,
  "provideIds": true, 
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
  "results": [
     { "id": "leg1", ... "typeOfAsset": { "name": "woman's bike" }, ... },
     { "id": "leg2", ... "typeOfAsset": { "name": "woman's bike" }, ... },
     { "id": "leg3", ... "typeOfAsset": { "name": "woman's bike" }, ... }
  ]
  ...
}
</pre>

Now you can book every asset (or asset-type) using the provided id:<br>
/bookings/ { "id": "leg1", .... }<br>
/bookings/ { "id": "leg2", .... }<br>
/bookings/ { "id": "leg3", .... }<br>

Don't forget to commit them whenever all bookings are in state PENDING. Otherwise you can cancel them.

In case of 'provideIds' = false this could be the result (reporting types & amounts):
<pre>
{
  ...
  "results": [
     { ... "typeOfAsset": { "name": "woman's bike" }, "amountAvailable": 18, ... }
  ]
  ...
}
</pre>
