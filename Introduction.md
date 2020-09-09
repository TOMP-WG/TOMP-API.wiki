With Mobility as a Service (MaaS) travelers can plan, book, execute their trips using any available transport mode and pay for all of them via integrated apps. For MaaS to be successful, transport operators are required to share their transport services and availability of their assets in a digital form. To facilitate MaaS providers and thus enable the deployment of MaaS services, transport operators are also required to standardize the digital form to facilitate access to their information. The TOMP API (Transport Operator to MaaS Provider - Application Programming Interface) is a standardized and technical interface between MaaS providers and transport operators. 

Fig. 1 below depicts the concept of having a standard-based Application Programming Interface (API) from Transport Operators (TO) to or from MaaS Providers (MP). It allows all participating companies to communicate about planning, booking, execution, support, general information and payments of multimodal, end user specific trips. Using the TOMP API enhances the interoperability between parties in the MaaS ecosystem.

![Fig. 1: The standard-based API for Transport Operators to/from MaaS providers (Source: MaaS program of Dutch Ministry of Infrastructure and Water Management)](https://github.com/TOMP-WG/website/blob/master/wiki/images/Wiki_F1_Standards_based_API.png)
Fig. 1: The standard-based API for Transport Operators to/from MaaS providers
_(Source: MaaS program of Dutch Ministry of Infrastructure and Water Management)_

##Goal of the blueprint
In this Blueprint for an API for TOs and MPs (the TOMP API) we look into the necessary functional requirements for the interoperability between transport operators. The goal of this document is to:
* Define the necessary scope for full interoperability between TOs for the deployment of MaaS services, always keeping the customer journey in mind to determine which API calls are needed between TOs and MPs.
* Define the necessary parameters and values to fulfill this scope.
* Define the available parameters in various already available APIs and propose amendments where applicable.
	
## Who is involved
This document has been written to consolidate the work of the Transport Operators and MaaS Providers - Working Group (TOMP-WG). The TOMP-WG is an initiative started in the Netherlands by the _Ministry of Infrastructure and Water Management_ in 2018. The goal of the group is to provide standardised APIs to facilitate the development of the MaaS ecosystem. Since 2020 the TOMP-WG has been moved to become an open source foundation with an international scope. A list with all collaborators, companies and stakeholders involved in the current design and development of the TOMP API is provided _in the Appendix_. 

## What is in this version
In the release candidate for _Dragonfly_ a few major changes have been made. The internal goal was to review the support module, which was successfully achieved. On the other hand, some first implementations of the TOMP API took place in the last couple of months which allowed to improve the API based on the lessons learned.

These results are specially reflected in a simplified object model in the planning phase (flattened the object structure of the leg) and a new endpoint with self-describing facilities was created. This last one is needed for (inter)national scale up, to be informed of what the addressed TO is capable of. 

There are also quite a few minor changes, they can be found in our [Wiki page](https://github.com/TOMP-WG/TOMP-API/wiki)

The digital version of the API is available for consultation at [Swaggerhub](https://app.swaggerhub.com/apis/TOMP-API-WG/transport-operator_maas_provider_api/0.9.0)

## Blueprint index
[[Process Flows]]<br>
[[API Authentication]]<br>
[[Operational view of the API]]<br>
[[Privacy, Registration and Planning]]<br>
[[Booking]]<br>
[[Trip Execution]]<br>
[[Payment blueprint]]<br>
[[Support]]<br>
[[Reference implementations]]<br>
[[GBFS+ recommendations]]<br>
[[Technical Specifications]]<br>
[[To-do’s and risks]]

## Blueprint appendices
[[A.1 List of terms and definitions]]<br>
[[A.2 Passenger characteristics dictionary]]<br>
[[A.3 APIs available on the transportation ecosystem]]<br>
[[A.4 Overview of the User stories]]<br>
[[A.5 Authors, collaborators and stakeholders involved]]<br>
[[A.6 TOMP API software architects, developers and collaborators]]<br>
[[A.7 Adoption and Implementation of the TOMP API]]

