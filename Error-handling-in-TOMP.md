# **Warning: this page is a work in progress and is not yet ready to be adapted!**

Linked issue on GitHub: https://github.com/TOMP-WG/TOMP-API/issues/163

# Introduction
The TOMP API uses a lot of endpoints that have to be used in a specific order. In order to facilitate the unhappy flows of calling those endpoints, error codes have been specified. At any moment in time and at any endpoint, errors can be returned. From both the transport operator to the maas provider and vice versa.

Error codes are forever active as per TOMP version 1.0 and are not version specific. Error codes and their meaning will always stay the same. However, the summary and description in the error code table may change to better explain what the error means.

# Format
Error codes will be returned within the body of an API response, along with the regular HTTP error code. The syntax of the error object can be found in [the latest Swagger file](https://app.swaggerhub.com/apis/TOMP-API-WG/transport-operator_maas_provider_api). The errorCode-field is required, the other fields are not. For instance, the title can be deducted from the error code table below using the errorCode, but may be included to make an error more human readable when working with the API.

```json
{ "errorCode": 3003,
  "title": "Availability expired.",
```

Additional fields may be returned, as long as the errorCode-field is provided. For instance, a transport operator may want to fill the detail field to include some more context regarding the error or return a unique identifier (in the instance field). This identifier may be used by developers of both parties to track down errors and look for the identifier in their logging. An example:

```json
{ "errorCode": 3003,
  "type": "Expired",
  "title": "Availability expired.",
  "detail": "The Nissan Leaf you want to confirm has been freed up. Please make a new booking.",
  "instance": "889bf030-8963-11ea-b110-63982e64cb91" }
```
# Error code table

## Module number table

| # | Module |
| - | ------ |
| 1 | Operator information |
| 2 | Planning |
| 3 | Booking |
| 4 | Trip execution |
| 5 | Support |
| 6 | Payment |
| 7 | General |

| Error code | HTTP status code | Type | Example detail | Description |
| ---------- | ---------------- | ---- | ------ | ------------|
| x001 | 400 | Missing | Field: {}, Reason: {} | Long description of this error |
| x002 | 400 | Invalid| Field: {}, Reason: {} | Long description of this error |
| x004 | 400 | Illegal operation | Operation {} is illegal in current status. | Long description of this error |
| x005 | 400 | Technical issue | Internal technical problem, contact support. | Long description of this error |
| x006 - x199 | 400 | Placeholder for technical errors |  |  |
| x201 | 400 | Maximum bookings per period reached | Your contract allows you to book {} assets per month. | When you can only book a limited amount of assets per time period and you want to make another. |
| x202 | 400 | Expired | Availability of booking {} expired. | When the pending timer is finished and a new booking must be made in order to book this asset. |
| x200 - x499 | 400 | Placeholder for functional errors |  |


# Error code table old

| Error code | HTTP status code | Type | Detail | Description |
| ---------- | --------------- | ----- | ------------- | ------------|
| 3001 | 400 | Booking | Availability expired | When the pending timer is finished and a new booking must be made in order to book this asset.|
| 3002 | 400 | Booking | Maximum bookings per period reached. | When you van only book a limited amount of assets per time period and you want to make another. |
| 3003 | 400 | Booking | Booking has started | It is no longer possible to edit the details of this booking since the asset is already in use. |
| 3004 | 400 | Booking | Booking not found | The specified booking cannot be found. |
| 9001 | 500 | General | No access to endpoint | Using the authentication provided, this endpoint cannot be used. |
| 9002 | 500 | General | Request limit | You've reached the maximum amount of requests per time period. |
| 9003 | 500 | General | Error in request | There is an error in your request. |
| 9004 | 500 | General | Unspecified TOMP-version | The version of the API you're trying to use is not supported. |
| 9005 | 500 | General | Headers missing | Required headers are missing in the request. |
| 9999 | 500 | General | General error | There was a general error in processing your request. |
