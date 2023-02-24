# Use cases Planning & Booking

For the complete list of use cases, see [[Use cases]].

## PB1
### Description
The end-user has found a specific asset on the street (like a free parking spot, a bike, or shared car) or a route planner has returned all needed information to book an asset (like a tram line, bus, or train seat). This information is enough to book the asset directly.

**Implementation**
| Type | object | remarks |
|---|---|---|
|Endpoint| `POST /bookings/one-stop`||
|Process identifier| AUTO_COMMIT ||
