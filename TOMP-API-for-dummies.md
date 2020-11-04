# Introduction
Welcome to the TOMP API WIKI pages. This page contains the information for implementing the TOMP API. The [[Blueprint|Introduction]] describes in free format the idea how the TOMP API was set up.  
  
The latest released version is Dragonfly - 1.0.0. The OpenApi (former: swagger) file can be found [[here|https://app.swaggerhub.com/apis/TOMP-API-WG/transport-operator_maas_provider_api/]]
* [[Roadmap]]
* [[Semantic versioning|Semantic versioning in the TOMP API]]
* [[Changes per version|Changes]]
* [[Contribution]]
* [[Participants|A6 Adoption and Implementation of the TOMP API]] ([[short descriptions per organisation|Participants]])

# Workflow
The actual workflow of the TOMP API is simple. The scenario for a __planned trip__: gather information about the known TOs, create best routes, propose them to the end user, book and go! Payment as dessert.  

If the end user __doesn't want to plan__ ("pick up and go"), the actual activity diagram stays the same, the only thing that changes is that the planning doesn't need to look for availability, but can directly request a asset with booking-intent, providing the asset it wants to use.  

![Default planned trip](https://github.com/TOMP-WG/website/blob/master/wiki/images/planned%20trip.png) 

[Operator information](https://github.com/TOMP-WG/TOMP-API/wiki/TOMP-API-for-dummies#operator-information) 
> Information about the operator. Where does it operate, what are its opening hours. Most of these endpoints contain static data, except for the available-assets. [[more...|Operator information]]  

[Planning phase](https://github.com/TOMP-WG/TOMP-API/wiki/TOMP-API-for-dummies#planning---to-scenarios) 
> The planning phase actually consists out of 1 endpoint, but has 2 modi: one for the routing (returns options, without registrating anything) and one for getting offers (creates offers that can be booked, with a generated id for the complete life cycle). Completely controlled by one query parameter: bookingIntent. [[more...|Planning phase]]  

[Booking phase](https://github.com/TOMP-WG/TOMP-API/wiki/TOMP-API-for-dummies#booking---to-scenarios)
> The booking is a transactional process. One of the offers of the planning phase is booked (using the generated id). After all the TOs have responded positively to the bookings, each TO has to be confirmed by a commit. [[more...|Booking phase]]  

[[Trip execution phase - start]]  
> Starting a booked 'leg' is dependant of the type of transport ('modality'). A taxi company will send start information indirectly to the end user, while opening a bike will be initiated by the end user.   

[[Trip execution phase - on route]]  
> While using the asset, there are all kinds of events possible. E.g. the end user can pause the asset.  

[[Trip execution phase - end]]  
> The leg ends, the asset has to be returned, closed etc.  

[[Payment]]  
> To get an overview of the payments, this module offers an endpoint, but also to report the non-fare based payments (like fines).  

# Modules

## Planning - TO scenarios
* [[Asset based]] : without long term reservation, book and open asset to use
* [[Planning based]]: long term reservation, assign physical asset later on
* [[Requiring specific data]] (like addresses, licenses, phone numbers) for booking
* [[Cope with Bluetooth|Planning Bluetooth]]
## Booking - TO scenarios
* [[Cope with ‘Postponed commit’]]
* [[Providing access data]]
* [[Cope with Bluetooth|Booking Bluetooth]]
## Trip execution - TO scenarios
* [[How to open assets]]
* [[How to assign assets to a leg]]
* [[How to send information to end user]]
* [[How to send information to asset controller (e.g. taxi driver)]]
* [[ETA / progress]]
* [[TO controlled legs]]
## Payment

# Asset types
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