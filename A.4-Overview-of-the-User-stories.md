Overview of the User stories used as parameters for the MaaS functionalities applicable to the TOMP API

**Definitions within the User Stories**
|Definition|Meaning|
|---|---|
|API|Application Programming Interface, using REST-APIs as architectural style|
|User|Customer wanting to make a journey|
|Maas Provider|Provider of travel advice, information, booking and invoicing|
|Transport Operator|Owner of (any) transport assets. This can be a bike sharing or car sharing platform, public transport operators, taxi companies, ferry operators etc.|
|Required for MaaS|Yes = mandatory<br>Conditional = mandatory for some operators<br>Optional = mandatory for no operators|
|User|Competence = is the user able<br>Conditions = is the user compliant<br>Authentication = confirmation of identity/profile/token|

**Part 1: From a USER perspective**
|Item|description|
|---|---|
|**1.1**||
|Who|As a USER|
|What|I want to depart from STARTLOCATION and arrive at DESTINATION|
|Why|To define from where to where I need mobility services for my trip|
|Required for MaaS|STARTLOCATION=yes<br>DESTINATION=conditional|
|Comments|Some transport operators require the asset to be brought back to a specific station or zone. This requires knowledge about the desired destination or trip (single, return, multi-leg).|
|||
|**1.2**||
|Who|As a USER|
|What|I want to know the PRICING of my trip|
Why|To determine how expensive my trip will be|
|Required for MaaS|PRICING=yes|
|Comments||	
|||
|**1.3**||
|Who|As a USER|
|What|I want to receive a single INVOICE for my entire trip|
|Why|To simplify my cost overview|
|Required for MaaS|INVOICE=yes|
|Comments||
|||
|**1.4**||
|Who|As a USER|
|What|I want to give a RATING and see other ratings of a transport operator|
|Why|To leave my feedback or determine if I want to use a certain transport operator|
|Required for MaaS|RATING=optional|
|Comments||
|||
|**1.5**||
|Who|As a USER|
|What|I want to be able to REPORT an issue|
|Why|In case the asset I want to use has a problem/damage/issue|
|Required for MaaS|REPORT=yes|
|Comments|Maybe this doesn’t have to be available in an API, but needs to be covered by B2B arrangements. A User want the MaaS Provider to solve any issues, as this is their travel interface. A booking should only be made if an asset has no known technical issues, a transport operator should facilitate this.|
|||
|**1.6**||
|Who	|As a USER|
|What	|I want to be able to select an asset based on COMPETENCES of the vehicle|
|Why	|To fit with the criteria for my trip|
|Required for MaaS|COMPETENCES=yes|
|Comments|E.g., selection of number of seats, type of vehicle, range, fuel type etc.<br>-Proposals:<br>-No of passengers<br>-Propulsion (e.g., hydrogen)<br>-Vehicle class<br>-Brand<br>-Type<br>-Bicycle type (men, women, tandem)<br>-Steering wheel on left or right<br>-Colour<br>-State of charge (%)<br>-Exclusive yes/no (in case of ridesharing)<br>-Type of access/key<br>-Towing hook<br>-Airconditioning<br>-Cabrio<br>-Child’s seat<br>-Winter tires<br>-Allowed to travel abroad<br>-Pets allowed<br>-Smoking allowed<br>-Underground parking allowed<br>-Easy accessibility to location (lift, escalator)|
|||
|**1.7**||
|Who|As a USER|
|What|I want to receive SUPPORT during my trip|
|Why|In case I want to be guided along my travel, get additional suggestions or need any kind of support.|
|Required for MaaS|SUPPORT=yes|
|Comments|Added in v0.9|

**Part 2: From a MaaS Provider perspective**
|Item|description|
|---|---|
|**2.1**||
|Who|As a MAAS PROVIDER|
|What|I want to know which travel means are available around STARTLOCATION which allow to reach DESTINATION|
|Why|To give travel advice to the USER|
|Required for MaaS|STARTLOCATION=yes<br>DESTINATION=conditional|
|Comments|The destination is not always relevant, but some assets need to be brought back to their specific station or zone or even if a one way trip is possible, to a specific zone or station at destination location|
|||
|**2.2**||
|Who|As a MAAS PROVIDER|
|What|I want to know if the trip starts at STARTLOCATION and ends at DESTINATION<br>Or will end at the STARTLOCATION|
|Why|To define my travel options to the USER|
|Required for MaaS|STARTLOCATION=yes<br>DESTINATION=conditional|
|Comments|Covered by user story 2.1<br>The destination is not always relevant, but some shared bikes need to be brought back to their specific station or zone or even if a one way trip is possible, to a specific zone or station at destination location|
|||
