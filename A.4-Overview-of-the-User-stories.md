**A.4 – Overview of the User stories used as parameters for the MaaS functionalities applicable to the TOMP API**

To facilitate the definition of parameters and values that are required for full interoperability in MaaS, user stories have been defined from three different perspectives: the User, Transport Operator (TO) and MaaS Provider (MP).
By using these three perspectives, the chances are increased that all necessary functionalities for MaaS are taken into account. These functionalities can then be related to the necessary interface specifications between the TO and MP. This document does not set up any requirements for the human-machine-interface (HMI) between Users and MPs.

## _Definitions within the User Stories_

| **Definition** | **Meaning** |
| --- | --- |
| API | Application Programming Interface, using REST-APIs as architectural style |
| User | Customer wanting to make a journey |
| Maas Provider | Provider of travel advice, information, booking and invoicing |
| Transport Operator | Owner of (any) transport assets. This can be a bike sharing or car sharing platform, public transport operators, taxi companies, ferry operators etc. |
| Required for MaaS | Yes = mandatoryConditional = mandatory for some operatorsOptional = mandatory for no operators |
| Existing API description | Shows which API was used as basis for implementing this user story. Which are mentioned in the A.3 – APIs available on the transportation ecosystem |
| User | Competence = is the user ableConditions = is the user compliantAuthentication = confirmation of identity/profile/token |

## _Part 1: From a USER perspective_

| Item | 1.1 |
| --- | --- |
| _Who_ | As a USER |
| _What_ | I want to depart from STARTLOCATION and arrive at DESTINATION |
| _Why_ | To define from where to where I need mobility services for my trip |
| _Required for MaaS_ | STARTLOCATION=yesDESTINATION=conditional |
| _Existing API description_ | GBFSMaaS-API |
| _Comments_ | _Some transport operators require the asset to be brought back to a specific station or zone. This requires knowledge about the desired destination or trip (single, return, multi-leg)._ |

| Item | 1.2 |
| --- | --- |
| _Who_ | As a USER |
| _What_ | I want to know the PRICING of my trip |
| _Why_ | To determine how expensive my trip will be |
| _Required for MaaS_ | PRICING=yes |
| _Existing API description_ | GBFS |
| _Comments_ |
 |

| Item | 1.3 |
| --- | --- |
| _Who_ | As a USER |
| _What_ | I want to receive a single INVOICE for my entire trip |
| _Why_ | To simplify my cost overview |
| _Required for MaaS_ | INVOICE=yes |
| _Existing API description_ |
 |
| _Comments_ |
 |

| Item | 1.4 |
| --- | --- |
| _Who_ | As a USER |
| _What_ | I want to give a RATING and see other ratings of a transport operator |
| _Why_ | To leave my feedback or determine if I want to use a certain transport operator |
| _Required for MaaS_ | RATING=optional |
| _Existing API description_ |
 |
| _Comments_ |
 |

| Item | 1.5 |
| --- | --- |
| _Who_ | As a USER |
| _What_ | I want to be able to REPORT an issue |
| _Why_ | In case the asset I want to use has a problem/damage/issue |
| _Required for MaaS_ | REPORT=yes |
| _Existing API description_ |
 |
| _Comments_ | _Maybe this doesn&#39;t have to be available in an API, but needs to be covered by B2B arrangements. A User want the MaaS Provider to solve any issues, as this is their travel interface. A booking should only be made if an asset has no known technical issues, a transport operator should facilitate this._ |

| Item | 1.6 |
| --- | --- |
| _Who_ | As a USER |
| _What_ | I want to be able to select an asset based on COMPETENCES of the vehicle |
| _Why_ | To fit with the criteria for my trip |
| _Required for MaaS_ | COMPETENCES=yes |
| _Existing API description_ | GBFS+ |
| _Comments_ | _E.g., selection of number of seats, type of vehicle, range, fuel type etc._
- _Proposals:_
  - _No of passengers_
  - _Propulsion (e.g., hydrogen)_
  - _Vehicle class_
  - _Brand_
  - _Type_
  - _Bicycle type (men, women, tandem)_
  - _Steering wheel on left or right_
  - _Colour_
  - _State of charge (%)_
  - _Exclusive yes/no (in case of ridesharing)_
  - _Type of access/key_
  - _Towing hook_
  - _Airconditioning_
  - _Cabrio_
  - _Child&#39;s seat_
  - _Winter tires_
  - _Allowed to travel abroad_
  - _Pets allowed_
  - _Smoking allowed_
  - _Underground parking allowed_
  - _Easy accessibility to location (lift, escalator)_
 |

| Item | 1.7 |
| --- | --- |
| _Who_ | As a USER |
| _What_ | I want to receive SUPPORT during my trip |
| _Why_ | In case I want to be guided along my travel, get additional suggestions or need any kind of support. |
| _Required for MaaS_ | SUPPORT=yes |
| _Existing API description_ |
 |
| _Comments_ | _Added in v0.9_ |

## _Part 2: From a MaaS Provider perspective_

| Item | 2.1 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to know which travel means are available around STARTLOCATION which allow to reach DESTINATION |
| _Why_ | To give travel advice to the USER |
| _Required for MaaS_ | STARTLOCATION=yesDESTINATION=conditional |
| _Existing API description_ | GBFS, MaaS-API |
| _Comments_ | _The destination is not always relevant, but some assets need to be brought back to their specific station or zone or even if a one way trip is possible, to a specific zone or station at destination location_ |

| Item | 2.2 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to know if the trip starts at STARTLOCATION and ends at DESTINATIONOr will end at the STARTLOCATION |
| _Why_ | To define my travel options to the USER |
| _Required for MaaS_ | STARTLOCATION=yesDESTINATION=conditional |
| _Existing API description_ | GBFS, MaaS-API |
| _Comments_ | Covered by user story 2.1_The destination is not always relevant, but some shared bikes need to be brought back to their specific station or zone or even if a one way trip is possible, to a specific zone or station at destination location_ |

| Item | 2.3 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to know the ACCEPTABLE DISTANCE for the USER from LOCATION X to STARTLOCATION |
| _Why_ | To define the travel options to the USER |
| _Required for MaaS_ | ACCEPTABLE DISTANCE=optionalLOCATION X=optional |
| _Existing API description_ | GBFS+ |
| _Comments_ | _A user can have a preference for maximum distance he/she wants to walk to reach a bicycle. Proposed standard value = 500 meters_ |

| Item | 2.4 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to know the CONDITIONS of a transport operator |
| _Why_ | To define the travel options to the USER |
| _Required for MaaS_ | CONDITIONS=yes (but can be periodical) |
| _Existing API description_ | GBFS, MaaS-API |
| _Comments_ | _E.g., business conditions, user conditions for the rental of the asset etc. These can be updated every week or month (t.b.d.), and do not necessarily have to be requested with each query_ |

| Item | 2.5 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to be able to place a BOOKING with a TRANSPORT OPERATOR |
| _Why_ | To book an asset beforehand |
| _Required for MaaS_ | BOOKING=conditional |
| _Existing API description_ | MaaS-API |
| _Comments_ | _This could also be done without a USER requesting a booking. In this case the booking risk lies with the MAAS PROVIDER instead of the TRANSPORT OPERATOR. In this case, the TO&#39;s own clients might not have access to the assets if the MP books everything in advance._ |

| Item | 2.6 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want the USER to be able to OPEN/CLOSE/PAUSE the asset through my interface |
| _Why_ | To make the use of the asset as easy as possible |
| _Required for MaaS_ | OPEN=conditionalCLOSE=conditionalPAUSE=optional |
| _Existing API description_ | GBFS+ |
| _Comments_ | _Requires information on the locking systems of operators. Pausing is an optional function to allow different pricing models when asset is temporarily parked by user_ |

| Item | 2.7 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to give my USER on-the-fly USAGE INFORMATION about the asset usage and the booking from the TRANSPORT OPERATOR |
| _Why_ | To avoid having to keep and update all the information myself |
| _Required for MaaS_ | USAGE INFORMATION=conditional |
| _Existing API description_ |
 |
| _Comments_ | _A transport operator could like to send real-time usage instructions (e.g., &quot;please unlock the bike now using the QR-code&quot;) to the User through the MaaS-provider interface._ |

| Item | 2.8 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to patch my USER through to the HELPDESK of the TRANSPORT OPERATOR in case of issues |
| _Why_ | To deliver the best support possible |
| _Required for MaaS_ | HELPDESK=yes |
| _Existing API description_ |
 |
| _Comments_ | _A Transport Operator can give specific support about the asset in case of issues. A direct link between User and Transport Operator is required, the MaaS Provider can facilitate this link through their service. As a reference, insurance companies offer similar assistance, where a neutral helpdesk can take on the &#39;image&#39; of the insurance provider that manages the specific contract of the User._ |

| Item | 2.9 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to be able to CANCEL/MODIFY a transaction or booking |
| _Why_ | To inform the TRANSPORT OPERATOR about any changes |
| _Required for MaaS_ | CANCEL=yesMODIFY=yes |
| _Existing API description_ | MaaS-API |
| _Comments_ | _MaaS providers need to be able to cancel or modify transactions or bookings on behalf of their users._ |

| Item | 2.10 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to know if my USER can share a journey or booking with a USER from another MAAS PROVIDER |
| _Why_ | To efficiently make use of available transportation through carpooling or ridesharing |
| _Required for MaaS_ | No |
| _Existing API description_ |
 |
| _Comments_ | _This allows higher occupancy of available assets through ridesharing and carpooling_ |

| Item | 2.11 |
| --- | --- |
| _Who_ | As a MAAS PROVIDER |
| _What_ | I want to receive information on public transport USERstops and line information |
| _Why_ | To plan an efficient route for my USER and give the necessary SUPPORT along the journey |
| _Required for MaaS_ | No |
| _Existing API description_ |
 |
| _Comments_ | _For planning purposes, e.g., information on kerbs, ramps, lights, displays, linetype and transport operator_ |

## _Part 3: From a Transport Operator perspective_

| Item | 3.1 |
| --- | --- |
| _Who_ | As a TRANSPORT OPERATOR |
| _What_ | I want to know from when to when (TIME T1 to TIME T2) the USERwants to use my assets |
| _Why_ | To define if this fits my offer of assets |
| _Required for MaaS_ | TIME T1(START TIME/DAY)=conditionalTIME T2(END TIME/DAY)=conditional |
| _Existing API description_ | GBFS, MaaS-API |
| _Comments_ | _This is optional, only required in case of usage restrictions of the Transport Operator or to implement the option to book an asset beforehand (long-term)._ |

| Item | 3.2 |
| --- | --- |
| _Who_ | As a TRANSPORT OPERATOR |
| _What_ | I want to know the DESTINATION of the USER |
| _Why_ | To determine if my assets are suitable or available |
| _Required for MaaS_ | DESTINATION=conditional |
| _Existing API description_ | GBFS, MaaS-API |
| _Comments_ | _The destination is not always relevant, but some shared bikes need to be brought back to their specific station or zone or even if a one way trip is possible, to a specific zone or station at destination location_ |

| Item | 3.3 |
| --- | --- |
| _Who_ | As a TRANSPORT OPERATOR |
| _What_ | I want to know if the USER has the right USER COMPETENCE |
| _Why_ | To determine if the USER is allowed to use my assets |
| _Required for MaaS_ | USER COMPETENCE=yes |
| _Existing API description_ | Not available/necessary in GBFS, use other MaaS-API specs. |
| _Comments_ | _E.g., the user should have a driving license, correct contact details, a membership etc. This could be a liability issue that needs to be covered with insurance providers._ |

| Item | 3.4 |
| --- | --- |
| _Who_ | As a TRANSPORT OPERATOR |
| _What_ | I want to know if the USER complies with my USER CONDITIONS before starting a trip |
| _Why_ | To determine if the USER is allowed to use my assets |
| _Required for MaaS_ | USER CONDITIONS=yes |
| _Existing API description_ |
 |
| _Comments_ | _E.g., user is not on a blacklist, registered member_ |

| Item | 3.5 |
| --- | --- |
| _Who_ | As a TRANSPORT OPERATOR |
| _What_ | I want to give a RATING and see other ratings of a USER |
| _Why_ | To leave my feedback about and determine if USER can use my asset |
| _Required for MaaS_ | RATING=optional |
| _Existing API description_ |
 |
| _Comments_ | _A transport operator might want to rate a user or determine if a user is allowed to use an asset based on their rating_ |

| Item | 3.6 |
| --- | --- |
| _Who_ | As a TRANSPORT OPERATOR |
| _What_ | I want to be able to receive USER AUTHENTICATION |
| _Why_ | To confirm the identity of the USER using my asset |
| _Required for MaaS_ | USER AUTHENTICATION=yes |
| _Existing API description_ | MaaS-API |
| _Comments_ | _Authentication provides the transport operator with a confirmation of a user&#39;s identity, profile or token._ |

| Item | 3.7 |
| --- | --- |
| _Who_ | As a TRANSPORT OPERATOR |
| _What_ | I want to be able to notify the MaaS provider to CONTACT the USER |
| _Why_ | In case of problems, emergencies or other issues |
| _Required for MaaS_ | CONTACT=yes |
| _Existing API description_ |
 |
| _Comments_ | _A transport operator can give specific support about the asset in case of issues. A direct link between user and transport operator is required, the MaaS Provider can facilitate this link through their service (see also item 2.8)._ |

| Item | 3.8 |
| --- | --- |
| _Who_ | As a TRANSPORT OPERATOR |
| _What_ | I want to be able to CANCEL/MODIFY a transaction or booking |
| _Why_ | To inform the MAAS PROVIDER about any changes |
| _Required for MaaS_ | CANCEL=yesMODIFY=yes |
| _Existing API description_ | MaaS-API |
| _Comments_ | _Transport operators need to be able to cancel or modify transactions or bookings in case an asset is unavailable or delayed._ |