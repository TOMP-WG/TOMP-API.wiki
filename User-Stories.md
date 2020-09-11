To facilitate the definition of parameters and values that are required for full interoperability in MaaS, user stories have been defined from three different perspectives: the User, Transport Operator (TO) and MaaS Provider (MP).
By using these three perspectives, the chances are increased that all necessary functionalities for MaaS are taken into account. These functionalities can then be related to the necessary interface specifications between the TO and MP. This document does not set up any requirements for the human-machine-interface (HMI) between Users and MPs.

The table below presents an overview that summarises the user stories used as a basis for the functionalities included in the TOMP-API. For details about the users stories see Appendix [[A.4 Overview of the User stories]].

|Nr.|User Story|Category|Existing API description used in this document|Required for MaaS|
| --- | --- | --- | --- | --- |
|1.1|As a USER, I want to depart from STARTLOCATION and arrive at DESTINATION, To define from where to where I need mobility services for my trip|PLANNING|GBFS MaaS-API|Yes|
|1.2|As a USER, I want to know the PRICING of my trip, To determine how expensive my trip will be	|PRICING	|GBFS	|Yes|
|1.3|As a USER, I want to receive a single INVOICE for my entire trip, To simplify my cost overview	|PRICING	|No	|Yes|
|1.4|As a USER, I want to give a RATING and see other ratings of a transport operator, To leave my feedback or determine if I want to use a certain transport operator	|TRIP EXECUTION	|No|	No|
|1.5|As a USER, I want to be able to REPORT an issue, In case the asset I want to use has a problem/damage/issue	|TRIP EXECUTION	|No|	Yes|
|1.6|As a USER, I want to be able to select an asset based on COMPETENCES of the vehicle, To fit with the criteria for my trip	|PLANNING	|GBFS+|	Yes|		
|2.1|	As a MAAS PROVIDER, I want to know which travel means are available around STARTLOCATION which allow to reach DESTINATION, To give travel advice to the USER	|PLANNING	|GBFS MaaS-API|	Yes|
|2.2|As a MAAS PROVIDER, I want to know if the trip starts at STARTLOCATION and ends at DESTINATION |	PLANNING|GBFS MaaS-API|Yes|
|2.3|	As a MAAS PROVIDER, I want to know the ACCEPTABLE DISTANCE for the USER from LOCATION X to STARTLOCATION , To define the travel options to the USER|PLANNING|GBFS+?|No|
|2.4|	As a MAAS PROVIDER, I want to know the CONDITIONS of a transport operator, To define the travel options to the USER|PLANNING|GBFS MaaS-API|Yes|
|2.5|	As a MAAS PROVIDER, I want to be able to place a BOOKING with a TRANSPORT OPERATOR , To book an asset beforehand|BOOKING|MaaS-API|Conditional|
|2.6|As a MAAS PROVIDER, I want the USER to be able to OPEN/CLOSE/PAUSE the asset through my interface, To make the use of the asset as easy as possible|TRIP EXECUTION|GBFS+?|Conditional|
2.7|As a MAAS PROVIDER, I want to give my USER on-the-fly USAGE INFORMATION about the asset usage and the booking from the TRANSPORT OPERATOR, To avoid having to keep and update all the information myself	|TRIP EXECUTION|	No	|Optional|
|2.8|	As a MAAS PROVIDER, I want to patch my USER through to the HELPDESK of the TRANSPORT OPERATOR in case of issues, To deliver the best support possible|	TRIP EXECUTION|	No|	Yes|
|2.9|	As a MAAS PROVIDER, I want to be able to CANCEL/MODIFY a transaction or booking , To inform the TRANSPORT OPERATOR about any changes|	BOOKING	|MaaS-API|	Yes|
|2.10|	I want to know if my USER can share a journey or booking with a USER from another MAAS PROVIDER	|PLANNING|	No|	No|				
|3.1|As a TRANSPORT OPERATOR , I want to know from when to when (TIME T1 to TIME T2) the USER|PLANNING|GBFS MaaS-API|Conditional|
|3.2|As a TRANSPORT OPERATOR , I want to know the DESTINATION of the USER, To determine if my assets are suitable or available|PLANNING	|GBFS MaaS-API|Conditional|
|3.3|As a TRANSPORT OPERATOR , I want to know if the USER has the right USER COMPETENCE, To determine if the USER is allowed to use my assets|	PLANNING|No|Yes|
|3.4|As a TRANSPORT OPERATOR , I want to know if the USER complies with my USER CONDITIONS before|PLANNING|No|Yes|
|3.5|As a TRANSPORT OPERATOR , I want to give a RATING and see other ratings of a USER, To leave my feedback about and determine if USER can use my asset|TRIP EXECUTION|No|Optional|
|3.6|As a TRANSPORT OPERATOR , I want to be able to receive USER AUTHENTICATION, To determine if and how USER may use my asset|PLANNING|	MaaS-API|Yes|
|3.7|As a TRANSPORT OPERATOR , I want to be able to CONTACT the USER, In case of problems, emergencies or other issues|TRIP EXECUTION|No|Conditional|
|3.8|As a TRANSPORT OPERATOR, I want to be able to CANCEL/MODIFY a transaction or booking , To inform the MAAS PROVIDER about any changes	|PLANNING|MaaS-API|Yes|
