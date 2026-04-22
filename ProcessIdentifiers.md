[home](https://github.com/TOMP-WG/TOMP-API/wiki/) > [[Operator information]] > [[Meta Information]] > [[Process Identifiers|ProcessIdentifiers]]  
These identifiers describe the possible process flows per module (some span multiple modules) or provide more detailed information needed for TO and MP to interoperate. Each identifier is briefly described here. More detailed descriptions may be added later, optionally including a sequence diagram. (In progress)

# Operator Information

The availability endpoint has parameters that may be conditionally required. The following process identifiers are used to indicate these requirements.

## AVAILABILITY_REGION_MANDATORY

The `regionId` parameter is required when calling the availability endpoint.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#availability_region_mandatory" ]
```

## AVAILABILITY_STATION_MANDATORY

The `stationId` parameter is required when calling the availability endpoint.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#availability_station_mandatory" ]
```

## AVAILABILITY_ASSET_TYPE_MANDATORY

The `assetTypeId` parameter is required when calling the availability endpoint.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#availability_asset_type_mandatory" ]
```

## AVAILABILITY_ON_SPOT

The `lon`, `lat`, and `radius` parameters are required when calling the availability endpoint.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#availability_on_spot" ]
```

When multiple of these labels are combined, only ONE of them has to be satisfied. For example, if `AVAILABILITY_REGION_MANDATORY` and `AVAILABILITY_ON_SPOT` are both applicable, this does not mean that both `regionId` and `lon`, `lat`, and `radius` must be provided. Complying with one of these requirements is sufficient, although all of them may be supplied.

# Planning

The process identifiers below do not describe process flows as such. Instead, they describe the required usage of the `/planning/inquiries` and `/planning/offers` endpoints.

## PLANNING_BASED

Planning is created to travel from A to B. The `from` field is mandatory and the `to` field is optional. Either `departureTime` or `arrivalTime` must be present. If `arrivalTime` is specified, `to` should also be specified.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#planning_based" ]
```

## ASSET_BASED

Planning is based on one or more assets (`I want to use this bike`). The planning request's `useAssets` array contains an asset id from the Operator Information module.

This should be accompanied by one or more of the following identifiers.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#asset_based" ]
```

## BLUETOOTH_SCAN

Planning is based on a series of assets found through a Bluetooth scan. The information obtained during the scan is provided in the `useAssets` array. The TO must use this information to filter the possible results. This may also refer to a beacon scan.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#bluetooth_scan" ]
```

## QR_SCAN

Same as `BLUETOOTH_SCAN`, except the input is a scanned QR code.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#qr_scan" ]
```

## NFC_SCAN

Same as `BLUETOOTH_SCAN`, but using NFC.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#nfc_scan" ]
```

## BARCODE_SCAN

Same as `BLUETOOTH_SCAN`, but using a barcode.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#barcode_scan" ]
```

## MANUAL_ENTRY

If the other options are not applicable, a manual code can be requested by the app.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#manual_entry" ]
```

## OTHER_ID

This can be used in specific situations. MP and TO should contact each other to determine whether and how this specific implementation can be arranged.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#other_id" ]
```

## EXACT_ID

This must be used in the `book-from-map` scenario. An exact identifier found in the `/available-assets/` endpoint is used.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#exact_id" ]
```

## SPECIFIC_LOCATION_BASED

Planning is created in a similar way to asset-based planning, but with additional location information, for example a station id from the Operator Information module.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#specific_location_based" ]
```

## ATOMIC_PLANNING_AND_BOOKING

The final planning (`booking-intent=true`) and booking should be completed without user intervention. This is typically used to allow a user to select an asset and book it directly, for example in a Pick and Go scenario.

This process identifier became obsolete when `POST /bookings/one-stop` (v1.3) was introduced.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#atomic_planning_and_booking" ]
```

## USE_ESTIMATED_DISTANCE

Use `estimatedDistance` to create an offer instead of using the `from` and `to` fields. This TO requires `from` and `estimatedDistance`. [version 1.3]

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#use_estimated_distance" ]
```

## MANDATORY_TRAVELER_AGE

At least one traveler must be included in the request, and that traveler must include an age.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_traveler_age" ]
```

## MANDATORY_RADIUS

The `radius` field is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_radius" ]
```

## MANDATORY_FROM_STATION_ID

A `from` station id is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_from_station_id" ]
```

## MANDATORY_TO_STATION_ID

A `to` station id is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_to_station_id" ]
```

## MANDATORY_FROM_STOP_REFERENCE

A `from` stop reference is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_from_stop_reference" ]
```

## MANDATORY_TO_STOP_REFERENCE

A `to` stop reference is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_to_stop_reference" ]
```

## MANDATORY_DEPARTURE_TIME

The `departureTime` field is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_departure_time" ]
```

## MANDATORY_ARRIVAL_TIME

The `arrivalTime` field is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_arrival_time" ]
```

## MANDATORY_NR_OF_TRAVELERS

The number of travelers is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_nr_of_travelers" ]
```

## MANDATORY_FROM_ADDRESS

A `from` address is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_from_address" ]
```

## MANDATORY_TO_ADDRESS

A `to` address is mandatory.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#mandatory_to_address" ]
```

# Booking

The booking process itself can be described using the following process identifiers.

## POSTPONED_COMMIT

The booking is created without full commitment. Immediately after creation, the booking status is `CONDITIONAL_CONFIRMED`. The TO must either confirm it using `POST /bookings/{id}/events - COMMIT` or deny it using `POST /bookings/{id}/events - DENY`.

This is applicable when the TO must first arrange the resources required to fulfil the trip. [version 2.0]

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#postponed_commit" ]
```

## ONE_STOP

A booking can be made directly, without first requesting offers. This requires external information (from GBFS, GTFS, NeTEx, and so on). Identifiers found in those sources can be used in the booking process. [version 1.4]

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#one_stop" ]
```

## NORMAL

The default booking process is supported: request offers, book one of them, and finally commit it. [version 1.4]

If none of the booking process identifiers below are present, `NORMAL` should be assumed.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#normal" ]
```

These booking identifiers can be combined with other booking process identifiers (see also [[Access Methods]]).

## ACCESS_CODE_QR

A QR code is provided in `token` for use during execution.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_qr" ]
```

## ACCESS_CODE_PDF

A PDF is provided in `token` for use during execution.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_pdf" ]
```

## ACCESS_CODE_TOKEN

A token is provided in `token` for use during execution.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_token" ]
```

## ACCESS_CODE_DEEPLINK

A deep link is provided in `token` for use during execution.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_deeplink" ]
```

## ACCESS_CODE_AZTEC

An Aztec code is provided in `token` for use during execution.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_aztec" ]
```

## ACCESS_CODE_AXA_EKEY_OTP

An EKey token is provided in `token` for use during execution.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_axa_ekey_otp" ]
```

## ACCESS_CODE_PHYSICAL_KEY

A description of where to collect the physical key is provided in `token` for use during execution.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_physical_key" ]
```

## ACCESS_CODE_BARCODE

A barcode is provided in `token` for use during execution.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_barcode" ]
```

## ACCESS_CODE_HTML

An HTML page is provided in `token` for use during execution.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_html" ]
```

## ACCESS_TICKETSTOCK

A ticket is created in the ticket stock by the TO.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_ticketstock" ]
```

## ACCESS_CODE_BY_TO

The access code is created by the TO. This is the default and does not need to be added explicitly.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_by_to" ]
```

## ACCESS_CODE_BY_MP

The access code is created by the MP. This is not yet supported.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_by_mp" ]
```

## ACCESS_CODE_IN_BOOKING

The QR code, PDF, and similar access data can be found in the booking result.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_in_booking" ]
```

## ACCESS_CODE_IN_COMMIT_EVENT

The QR code, PDF, and similar access data can be found in the commit result.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_in_commit_event" ]
```

## ACCESS_CODE_IN_PREPARE_EVENT

The QR code, PDF, and similar access data can be found in the result of trip execution - prepare.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_in_prepare_event" ]
```

## ACCESS_CODE_IN_ASSIGN_ASSET_EVENT

The QR code, PDF, and similar access data can be found in the result. Assigning an asset directly delivers the access information, for example for opening lockers.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_in_assign_asset_event" ]
```

## ACCESS_CODE_IN_GET_LEG

The access code can be found in the result of `GET /legs/{id}`.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_in_get_leg" ]
```

## ACCESS_CODE_IN_GET_BOOKING

The access code can be found in the result of `GET /bookings/{id}`.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#access_code_in_get_booking" ]
```

## ALLOW_EXTEND_BOOKING_EXPIRY_TIME

This TO allows the booking expiry time to be extended. The booking response header contains an expiry time, which is required. When this expiry time is approaching, the MP may request a new expiry time. If this is done too often, the TO may decide not to grant the request. [version 1.5]

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#allow_extend_booking_expiry_time" ]
```

## PICK_UP_THE_BILL

This TO handles all functionality except the payment part. When booking, a valid license plate of a parked car must be included in the `useAssets` field. It is also possible to provide a payment method using `customer->cards`. The returned booking is usually `FINISHED`. [proposed in v1.5]

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#pick_up_the_bill" ]
```

## ATOMIC_BOOKING_SET_IN_USE

Booking, commit, and `/legs/events/` set-in-use are completed in one step. This identifier cannot be combined with the `POSTPONED_COMMIT` scenario. The returned booking is `STARTED`.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#atomic_booking_set_in_use" ]
```

## AUTO_COMMIT

The booking results in a committed booking, and no `/bookings/{id}/events - COMMIT` message is expected. This implies that, when cancelling a chain of legs, this leg must be cancelled using `CANCEL`.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#auto_commit" ]
```

## ATOMIC_BOOKING_UNLOCKING

**Deprecated.** Booking, commit, and unlock (from the Trip Execution module) are completed in one step. This identifier cannot be combined with the `POSTPONED_COMMIT` scenario. The returned booking is `STARTED`.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#atomic_booking_unlocking" ]
```

# Trip Execution

Trip execution is the most complex part.

## LOCK_UNLOCK_REMOTELY

The asset is locked or unlocked remotely.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_remotely" ]
```

## LOCK_UNLOCK_APP

The asset must be opened using the app. For now, the deep link solution must be used.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_app" ]
```

## LOCK_UNLOCK_BLUETOOTH

Bluetooth is used to lock or unlock the asset.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_bluetooth" ]
```

## LOCK_UNLOCK_DEEPLINK

A deep link is used to lock or unlock the asset.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_deeplink" ]
```

## LOCK_UNLOCK_WIFI

Wi-Fi is used to lock or unlock the asset.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_wifi" ]
```

## LOCK_UNLOCK_NFC

NFC is used to lock or unlock the asset.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_nfc" ]
```

## LOCK_UNLOCK_RFID

RFID is used to lock or unlock the asset. This cannot be supported directly by the app unless a button such as `It's open` / `It's closed` is used.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_rfid" ]
```

## LOCK_UNLOCK_SHOW_ACCESS_CODE

An access code is shown in order to lock or unlock the asset.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_show_access_code" ]
```

## LOCK_UNLOCK_OWN_SDK

The operator's own SDK is used to lock or unlock the asset.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_own_sdk" ]
```

## LOCK_UNLOCK_OTHER

Another mechanism is used to lock or unlock the asset.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#lock_unlock_other" ]
```

## USE_PREPARE_TO_INDICATE_START

The TO, for example a taxi provider, sends a prepare event to the MP to indicate that it has started moving towards the pickup address.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#use_prepare_to_indicate_start" ]
```

## ETA_NOTIFICATION

The TO sends ETA notifications to the MP. Whenever `Arrived` is sent as an ETA message, the asset is at the pickup location. This ETA refers to the period before the trip starts, for example when a taxi is coming to the user and sends information about the expected arrival time at the pickup location. To send ETAs during the trip, use `PROGRESS_NOTIFICATION`.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#eta_notification" ]
```

## PROGRESS_NOTIFICATION

The TO sends trip progress updates using `POST /bookings/{id}/progress`.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#progress_notification" ]
```

## GENERAL_NOTIFICATION

The TO can send additional information, for example to the end user, using `POST /bookings/{id}/progress`.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#general_notification" ]
```

## TO_CONTROLLED

The TO, for example a taxi provider, sends the `SET_IN_USE` and `FINISH` events to the MP.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#to_controlled" ]
```

## OFF_BOARDING_REQUIRED

The TO requires off-boarding evidence in the `FINISH` event. **DEPRECATED.** Use the offBoarding steps [[process steps]].

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#off_boarding_required" ]
```

## SUPPLIES_CALL_SERVICE

When a telephone number is supplied at booking time, this number is called automatically a few minutes before the asset arrives at the `to` location.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#supplies_call_service" ]
```

## AUTO_UNLOCK

After the booking process has ended, either by `/bookings/{id}/events - COMMIT` or by `AUTO_COMMIT`, the asset is unlocked directly by the TO. **DEPRECATED.** Use the `ATOMIC_BOOKING_SET_IN_USE` process identifier.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#auto_unlock" ]
```

In some cases, location information is required in leg events. The following process identifiers are used for that purpose.

## LEG_EVENT_LOCATION_REQUIRED_SET_IN_USE

The location must be supplied when starting the leg.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#leg_event_location_required_set_in_use" ]
```

## LEG_EVENT_LOCATION_REQUIRED_PAUSE

The location must be supplied when pausing the leg.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#leg_event_location_required_pause" ]
```

## LEG_EVENT_LOCATION_REQUIRED_OPEN_TRUNK

The location must be supplied when opening the trunk (/helmet box).

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#leg_event_location_required_open_trunk" ]
```

## LEG_EVENT_LOCATION_REQUIRED_FINISH

The location must be supplied when ending the leg.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#leg_event_location_required_finish" ]
```

## LEG_EVENT_LOCATION_REQUIRED_TIME_EXTEND

The location must be supplied when extending the leg in time, where supported by the asset.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#leg_event_location_required_time_extend" ]
```

## LEG_EVENT_LOCATION_REQUIRED_ASSIGN_ASSET

The location must be supplied when assigning an asset.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#leg_event_location_required_assign_asset" ]
```

## LEG_EVENT_LOCATION_IS_USER_LOCATION

The user's location must be supplied in `asset.overriddenproperties.place`. Please note that this is a GDPR-related issue. Do not apply this without additional security measures. [version 2.0]

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#leg_event_location_is_user_location" ]
```

_There is no generic `LEG_EVENT_LOCATION_REQUIRED` process identifier. You must be explicit about what you are requesting. Sharing this information requires a valid need to share it under GDPR._

# Support

Support is straightforward and does not require any process identifiers yet.

# Payment

Deposit and refund issues must be communicated in the conditions, because they may depend on which MP booked the leg. The following identifiers are defined.

## CORRECTION_BY_EXTRA_COSTS

The estimated costs in the booking can be committed directly. The difference between the actual costs, calculated after trip execution, and the estimated costs is communicated to the MP using `POST /payments/{id}/claim-extra-costs`.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#correction_by_extra_costs" ]
```

## DEPOSIT

The TO requires a deposit before the trip can be executed. The process for obtaining this deposit is handled externally and is outside TOMP. [version 2.0]

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#deposit" ]
```

## PAY_WHEN_FINISHED

The TO requires direct payment after the trip is finished. [version 2.0]

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#pay_when_finished" ]
```

## UPFRONT_PAYMENT

The TO requires payment before the trip starts. [version 2.0]

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#upfront_payment" ]
```

# General

At the moment, the General section contains only one process identifier, but it is important because it affects all endpoints.

## TO_OPERATOR_REQUIRED

In ALL requests, the `addressed-to` header field is mandatory if this header field is used. This applies when the TO is `behind walls`, for example in a platform or broker/routing structure.

```json
"conformsTo": [ "https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers#to_operator_required" ]
```