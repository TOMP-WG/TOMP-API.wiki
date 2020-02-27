# Q&A for MP's:
**Q**: _How do I book several assets of the same asset-type (e.g. 3 bikes for women)?_ <br>
**A**: In the planning phase, you (as TO) will have to return for every asset that you is an option, whenever 'provide-ids'=true. If it's 'false', you can provide asset-types and available-amounts. In the example above you will have to return 3 woman's bikes.<br>
/booking-option
<pre>
{ ...
  "travellers": 3,
  "provide-ids": true, 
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
     { "id": "leg1", ... "type-of-asset": { "name": "woman's bike" }, ... },
     { "id": "leg2", ... "type-of-asset": { "name": "woman's bike" }, ... },
     { "id": "leg3", ... "type-of-asset": { "name": "woman's bike" }, ... }
  ]
  ...
}
</pre>

Now you can book every asset (or asset-type) using the provided id:<br>
/bookings/ { "id": "leg1", .... }<br>
/bookings/ { "id": "leg2", .... }<br>
/bookings/ { "id": "leg3", .... }<br>

Don't forget to commit them whenever all bookings are in state PENDING. Otherwise you can cancel them.

In case of 'provide-ids' = false this could be the result (reporting types & amounts):
<pre>
{
  ...
  "results": [
     { ... "type-of-asset": { "name": "woman's bike" }, "amount-available": 18, ... }
  ]
  ...
}
</pre>
