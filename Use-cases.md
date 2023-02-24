In this page, we will describe use cases and how they **MUST** be implemented, to avoid creating new dialects.

We will address each module, and in each module, we will enlist the known use cases. Each use case will have a detailed explanation of what to implement.

# Modules
* [Technical](#Technical)
* [Planning & Booking](#Planning--Booking)
* [Trip execution](#trip-execution)
* [Payment](#payment)
* [Support](#support)
* [Operator Information](#operator-information)

# Technical
|ID| As a | I would like to | In order to |
|--|------|-----------------|-------------|
|TE1|TO|Describe my implementation|facilitate external parties to use my implementation|

# Planning & Booking  
|ID| As a | I would like to | In order to |
|--|------|-----------------|-------------|
|[PB1](https://github.com/TOMP-WG/TOMP-API/wiki/Use-cases-PB#pb1)|TO|enable external parties to book a specific asset|provide the asset|
|[PB2](#pb2)|TO|give multiple trip offers for a single 'leg'|serve the traveler|
|[PB3](#pb3)|TO|facilitate 2-phase booking|let the user (or reseller/MP) combine other legs into a chained trip|
|[PB4](#pb4)|TO|allow cancelling a booking|release a claimed asset (and optionally refund something)|
|[PB5](#pb5)|TO|provide a digital ticket, together with the committed booking|provide proof (for inspection or entrance/exit) of travel rights|
|[PB6](#pb6)|MP|be able to communicate that the traveler is less abled|request a smooth ride, with assistance if needed|
|[PB7](#pb7)|MP|indicate that the traveler brings along personal item(s), like a bike|facilitate that the items are transported as well|
|[PB8](#pb8)|MP|get a price indication for a personalized leg|inform the customer how much it will take to get there|
|[PB9](#pb9)|TO|react on a booking, although I'm not completely convinced  I can guarantee it (the so called `postponed commit scenario`)|get some time to arrange everything needed to deliver the service|
|[PB10](#pb10)|TO|confirm that the booking is confirmed|make the customer happy (related to PB9)|
|[PB11](#pb11)|TO|confirm that the booking is NOT confirmed|give the MP/reseller time to arrange something else (related to PB9)|
|[PB12](#pb12)|TO|inform that you can book my assets in the future|use my services in the right way|
|[PB13](#pb13)|TO|inform that you can find my assets on a map for direct usage (free-floating)|use my services in the right way|
|[PB14](#pb14)|TO|inform that you can find my assets in specific locations (stations, hubs)|use my services in the right way|
|[PB15](#pb15)|TO|instruct that you have to supply an estimated distance you want to travel|serve assets with enough fuel, battery power|
|[PB16](#pb16)|TO|inform you how you can discover the asset's identifying name/id|use it directly in the booking process|
|[PB17](#pb17)|TO|get information about the previous leg|pick you up at the right location OR to give discounts|
|[PB18](#pb18)|TO|request neglectable time between the offer I serve and the booking request (no user interaction in between)|integrate with my existing back end|
|[PB19](#pb19)|TO|request the age or other personal aspects|give legal ground to the booking|
|[PB20](#pb20)|TO|request specific location information  (like station or stop references, exact street address, ..)|avoid problems at the pick up or drop off locations|
|[PB21](#pb21)|TO|request an arrival time, the departure time is less relevant|get the traveler on time on the destination|
|[PB22](#pb22)|TO|request a first departure time|be able to create schedules|
|[PB23](#pb23)|TO|request a time window where the complete trip has to be completed in|be able to create schedules|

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

