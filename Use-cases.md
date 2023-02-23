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

## PB1
### Description
As a TO I would like to enable external parties to book a specific asset in order to provide the asset.  
The end-user has found a specific asset on the street (like a free parking spot, a bike or shared car) or a route planner has returned all needed information to book an asset (like a tram line, bus or train seat). This information is enough to book the asset directly.

| **Implementation** | |
|---|---|
|Endpoint| `POST /bookings/one-stop`|
|Process identifier| AUTO_COMMIT |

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

