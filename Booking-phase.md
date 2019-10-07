The booking phase is more complex: in a transactional way we have to book all the legs/assets.<br>
The first step is that the end user will select a route to take. The MSP will have to post a call to the 
​/bookings-options end point to let the TO's know that this he's intending to book this asset for the requested leg.
```http
POST /booking-option
{
  "id": "string", ** this is the ID provided in the planning phase
  "customer": {
    "id": 123456,
    "first-name": "John",
    "last-name": "Doe",
    "phone": "tring"
  }
}
```
After sending the request to all needed TO's - and they all responded positively, the MSP will have to send a PATCH request with the operation 'COMMIT' in it to change the booking-option into a real booking.

```http
PATCH /booking-options
{
  "operation": "COMMIT"
}
```

![Process flow booking](https://user-images.githubusercontent.com/51329434/64847221-d3a1e700-d60e-11e9-8de3-aa516388b1b9.jpg)

This sequence diagram supports the process flow above: 

![Booking Sequence diagram](https://user-images.githubusercontent.com/23665014/63949201-4f7e2a00-ca7a-11e9-9032-f87022c42eb8.png)

The sequence diagram consists of several parts, that can be optionally or even recursive. It is used to validate if we've foreseen in most of the scenarios. 

The next state transition diagram is also used for this:

![STD Booking](https://user-images.githubusercontent.com/10400054/65247421-a9f62d80-daf0-11e9-966d-9a78add67a65.png)