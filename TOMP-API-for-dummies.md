# Introduction
Welcome to the TOMP API WIKI pages. This page contains the information for implementing the TOMP API. The [[Blueprint|Introduction]] describes in free format the idea how the TOMP API was set up.  
  
The latest released version is Dragonfly - 1.0.0. The OpenApi (former: swagger) file can be found [[here|https://app.swaggerhub.com/apis/TOMP-API-WG/transport-operator_maas_provider_api/]]
* [[Roadmap]]
* [[Semantic versioning|Semantic versioning in the TOMP API]]
* [[Changes per version|Changes]]
* [[Contribution]]
* [[Participants|A6 Adoption and Implementation of the TOMP API]] ([[short descriptions per organisation|Participants]])

# Default process
Base sequence diagram how MP should handle a TO <inline>  
* [[Planning phase]]
* [[Booking phase]]
* [[Trip execution phase - start]]
* [[Trip execution phase - on route]]
* [[Trip execution phase - end]]
* [[Operator information]]
* [[Payment]]

# TO - operator information
* [[Meta Information]]
* [[Regions]]
* [[Stations]]
* [[Pricing information]]
* [[Travel conditions]]
# Specific TO scenarios - planning
* [[Asset based]] : without long term reservation, book and open asset to use
* [[Planning based]]: long term reservation, assign physical asset later on
* [[Requiring specific data]] (like addresses, licenses, phone numbers) for booking
* [[Cope with Bluetooth|Planning Bluetooth]]
# Specific TO scenarios – booking
* [[Cope with ‘Postponed commit’]]
* [[Providing access data]]
* [[Cope with Bluetooth|Booking Bluetooth]]
# Specific TO scenarios – trip execution
* [[How to open assets]]
* [[How to assign assets to a leg]]
* [[How to send information to end user]]
* [[How to send information to asset controller (e.g. taxi driver)]]
* [[ETA / progress]]
* [[TO controlled legs]]
# TO scenario - payment
# Per asset type
* [[Bike]]
* [[Moped]]
* [[(Shared) car]]
* [[Train]]
* [[Metro]]
* [[Bus]]
* [[Parking facility]]
# Points of attention
* [[Specifying locations]]
* [[GDPR]]
* [[Multi-leg results]]
# Eco system relations
* [[Discovery service]]
* [[Clearing house]]
* [[Personal Data Store]]
* [[Authenticator]]