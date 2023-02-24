In this page, we will describe use cases and how they **MUST** be implemented, to avoid creating new dialects.

The order of the use cases is the amount of (known) implementations, per module. Each use case is labeled with the associated modes of travel (aka modality).  

**process identifiers**  
Explain

# Terminology  
(extra page)
- asset
- TO
- MP
- external parties

# Technical
|ID| As a | I would like to | In order to |
|--|------|-----------------|-------------|
|TE1|TO|Describe my implementation|facilitate external parties to use my implementation|


# Planning & Booking  
|ID| As a | I would like to | In order to |
|--|------|-----------------|-------------|
|[PB1](#pb1)|TO|enable external parties to book a specific asset|provide the asset|
|[PB2](#pb2)|TO|give multiple trip offers for a single 'leg'|serve the traveler|
|[PB3](#pb3)|TO|facilitate 2-phase booking|let the user (or reseller/MP) combine other legs into a chained trip|
|[PB4](#pb4)|TO|allow cancelling a booking|release a claimed asset (and optionally refund something)|
|[PB5](#pb5)|TO|provide a digital ticket, together with the committed booking|provide proof (for inspection or entrance/exit) of travel rights|
|[PB6](#pb6)|MP|be able to communicate that the traveler is less abled|request a smooth ride, with assistance if needed|
|[PB7](#pb7)|MP|indicate that the traveler brings along personal item(s), like a bike|facilitate that the items are transported as well|
|[PB8](#pb8)|MP|get a price indication for a personalized leg|inform the customer how much it will take to get there|
|[PB9](#pb9)|TO|react on a booking, although I'm not completely convinced <br>I can guarantee it (the so called `postponed commit scenario`)|get some time to arrange everything needed to deliver the service|
|[PB10](#pb10)|TO|confirm that the booking is confirmed|make the customer happy (related to PB9)|
|[PB11](#pb11)|TO|confirm that the booking is NOT confirmed|give the MP/reseller time to arrange something else (related to PB9)|

## PB1
### Description
The end-user has found a specific asset on the street (like a free parking spot, a bike, or shared car) or a route planner has returned all needed information to book an asset (like a tram line, bus, or train seat). This information is enough to book the asset directly.

**Implementation**
| Type | object | remarks |
|---|---|---|
|Endpoint| `POST /bookings/one-stop`||
|Process identifier| AUTO_COMMIT ||

# Trip execution

# Payment

# Support

# Operator Information  

|ID| As a | I would like to | In order to |
|--|------|-----------------|-------------|
|O1|TO|publish my system information|be reachable to the public|

## O1
### Description
bla did bla  
### Implementation
**endpoints**  
**process identifiers**

