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

****Part 1: From a USER perspective ****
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

