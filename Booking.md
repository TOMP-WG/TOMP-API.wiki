
# Booking

Booking is the phase where the User will commit to a certain travel option offered by the MaaS Provider (MP). This can be a result of the Planning phase, or in case Users know exactly which ticket or booking they want, the result of a new booking request directly. Table 2 presents the functions between MPs and TOs within this process, which relate to the user stories presented earlier in §4 and to available API calls from similar API specifications.

Table 2. Functions between the MaaS Provider and Transport Operator within the booking process
|Category|Function|User Story<br>See [Appendix A.4](https://github.com/TOMP-WG/TOMP-API/wiki/A.4-Overview-of-the-User-stories)|Reference|
|---|---|---|---|
|Booking|Make booking request > Process booking|1.6; 2.5; 3.1; 3.2|Booking > [POST/bookings/](https://app.swaggerhub.com/apis/TOMP-API-WG/transport-operator_maas_provider_api/0.9.0#/booking/post_bookings_) |
|Booking|Provide User Authentication > Request User Authentication|3.3; 3.4; 3.6|Components/securityschemes [from MaaS Alliance API]|
|Booking|Cancel / Modify Booking |1.5; 2.9; 3.8|Booking > [PUT /bookings/{ID}](https://app.swaggerhub.com/apis/TOMP-API-WG/transport-operator_maas_provider_api/0.9.0#/booking/put_bookings__id_)|

In addition, Table 3 describes the transition states that take place during the Booking process. All these states are helpful to understand the steps and actions within the process of making a reservation. The Booking states are also indicated in the operational flow presented in Fig. 6.

Table 3. Transition states of the Booking process
|Phase|[State](https://app.swaggerhub.com/apis/TOMP-API-WG/transport-operator_maas_provider_api/0.9.0#/bookingState)||
|---|---|---|
|Planning|Availability check|In the planning phase, a MP can check the real-time **availability of assets** from a TO. In this way, a MP can offer their Users an overview of which assets and options are currently available following the User's request (for a specific mode, a specific location or other User conditions). A time-to-live can optionally be added to the response to show the User how long the information will be valid for. Just before presenting the results to the user add `provideIds = true` to get booking ids.|
|Booking|Pending|Once the User has narrowed down their selection, the MP can send a booking request to the TO for a specific asset (or asset type) selection, using the id provided in the previous step. This creates a booking with the state **PENDING** and temporarily 'freezes' an asset while the User is finalizing the selection (i.e., while the User is having to choose multiple options for multiple legs of a journey). A time-to-live in the availability confirmation response is mandatory.|
|	|Released|If a User decides to go for other options than the one(s) narrowed down, the PENDING state can be cancelled by the MP. The Booking State is changed to **RELEASED**. This frees up the asset for other Users.|
|	|Expired|	If the expiry time for the PENDING state is reached (as defined in the time-to-live in the availability confirmation), because the User has not (yet) made a selection, the booking state changes to **EXPIRED** and the corresponding asset(s) are no longer 'frozen' for the specific request and the asset is released for other Users.|
|	|Confirmed|	If a User confirms the selection of a given option, the asset (or asset type) is requested from the MP to the TO and the Booking State changes to either CONFIRMED (in case the “authentication” and payment conditions are met) or to REJECTED (in case the “authentication” and/or “payment” conditions haven’t been met).|
|	|Rejected|The conditions for a booking have not been met and the TO rejects the booking that has allready been committed. Only valid when bookings were returned in a conditional_confirmed state, see scheme below.	|
|Trip Execution|Started|Once the confirmed asset is in use, the Booking State is changed to **STARTED**.|
|	|Finished|Once the asset is returned, the leg is considered completed and the booking state is changed to **FINISHED**.|
|Additional States|Cancelled|	If the asset confirmation is cancelled by the MP (which could also happen upon request from the User), the Booking State changes to **CANCELLED**, and the corresponding terms and conditions for cancellations between TOs and MPs apply. If the asset confirmation is cancelled by the TO (in case of a broken-down vehicle, late return etc.), the booking state changes to **CANCELLED**, and the corresponding terms and conditions for cancellations between TOs and MPs apply.|
|	|Conditional_Confirmed|Optional booking state for parties acting as a _“broker”_ between TOs and MPs. This state supports a postponed commitment by the broker (which would act as a TO) and originated by its sub-TOs. The **CONDITIONAL-CONFIRMED** state can be set by the TO to inform that a reservation it’s not yet completely confirmed. Whenever the subcontractor confirms, the booking state will change to CONFIRMED. The **CONDITIONAL_CONFIRMED** state is also limited by a time-to-postponed-commitment, if the time has expired, the booking state will become EXPIRED.|

# Booking operations

![STD Booking](https://github.com/TOMP-WG/website/blob/master/wiki/images/bookingphase-states.png?raw=true)

The first step in making a booking is for the MP to post a call to the _​/bookings-options_ end point to let the TO's know that this he's intending to book this asset for the requested leg.

If the TO requested extra data (using the conditionRequireBookingData), this data should also be included in the posted fields, like the customer data in the example below.

```http
POST https://exampleTO.com/bookings/
{
  "id": "746ac-48792bb-746dac3", ** this is the ID provided in the planning phase **
  "customer": {
    "id": 123456,
    "firstName": "John",
    "lastName": "Doe",
    "phone": "tring"
  }
}
```
The example result below is a booking object in the state PENDING:
```
{
  "id": "746ac-48792bb-746dac3",
  "customer": {
    "id": 123456,
    "firstName": "John",
    "lastName": "Doe",
    "phone": "string"
  },
  "state": "PENDING", ** this is a new booking in state pending **
  "terms": "some text",
  "token": {
    "validityDuration": {
      "from": 1546336800,
      "to": 1546336800,
      "meta": []
    }
  },
  "webhook": "https://myMSP.com/booking/746ac-48792bb-746dac3/events",
  "meta": []
}
```
The optional webhook is intended for communicating state changes like expires or cancels to the MP. If there is no webhook property, the TO should call the end points in the API to communicate with the MP.

After sending the request to all required TO's - and they all responded with a confirmation, the MP will have to send a POST request with the operation 'COMMIT' in it to change the booking-option into a real booking.

```http
POST https://exampleTO.com/booking/{id}/events/
{
  "operation": "COMMIT"
}
```
The result will be a booking object, in state COMFIRMED. The webhook in the booking object can be used to communicate from TO to MP about the asset or booked leg.

```
{
  "id": "746ac-48792bb-746dac3",
  "customer": {
    "id": 123456,
    "firstName": "John",
    "lastName": "Doe",
    "phone": "string"
  },
  "state": "CONFIRMED", ** this is a confirmed booking **
  "terms": "some text",
  "token": {
    "validityDuration": {
      "from": 1546336800,
      "to": 1546336800,
      "meta": []
    }
  },
  "webhook": "https://myMSP.com/booking/746ac-48792bb-746dac3/events",
  "meta": []
}
```

In case of an expired or cancelled booking option, the TO can send a POST booking-option to the MP (as described in the API) or -in case a webhook is provided- call the webhook for these operations. The MP can also call the TO to cancel the booking-option.

In case of assets that will be opened offline, the 'token' should provide the information to open the asset.  

So, the route is booked, the user can be informed everything is OK. The trip can be made. Look at the next section: trip execution.

In case the user is changing her/his mind, the booking can be cancelled by sending a cancel-event to https://exampleTO.com/bookings/{id}/events/. 

## Postponed commit
During the planning phase the TO can send a '[conditionPostponedCommit](https://app.swaggerhub.com/apis/TOMP-API-WG/transport-operator_maas_provider_api/0.9.0#/conditionPostponedCommit)'. The MP should keep this in mind as the process flow of these legs is quite different. The returned booked leg is in state 'CONDITIONAL_CONFIRMED' and will later on be committed or cancelled, using the /booking/{id}/events endpoint, when the conditions for the leg have either been met or are rejected.

![With postponed commit](https://github.com/TOMP-WG/website/blob/master/wiki/images/bookingphase-postponed.png)


### Booking module overview 
For reference only
![Operational view of booking module](https://github.com/TOMP-WG/website/blob/master/wiki/images/Wiki%20_F6_Booking_module.jpg)
_Fig. 6: Operational view of the Booking module_

<< [[ Planning ]]  -  [[ Trip Execution ]] >>
