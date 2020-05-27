**Warning: this page is a work in progress and is not yet ready to be adapted!**

Linked issue on GitHub: https://github.com/TOMP-WG/TOMP-API/issues/163

# Introduction

# Error code table

| Error code family | Error code | HTTP error code | Phase | Error summary | Description |
| ----------------- | ---------- | --------------- | ----- | ------------- | ------------|
| 1000 | 2001 | ??? | Operator information | Placeholder for 1000-family | Placeholder for the long description |
| 2000 | 2001 | ??? | Planning | Placeholder for 2000-family | Placeholder for the long description |
| 3000 | 3001 | 400 | Booking | Availability expired | When the pending timer is finished and a new booking must be made in order to book this asset.|
| 3000 | 3002 | 400 | Booking | Maximum bookings per period reached. | When you van only book a limited amount of assets per time period and you want to make another. |
| 3000 | 3003 | 400 | Booking | Booking has started | It is no longer possible to edit the details of this booking since the asset is already in use. |
| 3000 | 3004 | 400 | Booking | Booking not found | The specified booking cannot be found. |
| 3000 | 3005 | 400 | Booking | Example description | Placeholder for the long description |
| 4000 | 0001 | ??? | Trip execution | Placeholder for 4000-family | Placeholder for the long description |
| 5000 | 0001 | ??? | Payment | Placeholder for 5000-family | Placeholder for the long description |
| 6000 | 0001 | ??? | Support | Placeholder for 6000-family | Placeholder for the long description |
| 7000 | 0001 | ??? | Example | Placeholder for 7000-family | Placeholder for the long description |
| 8000 | 0001 | ??? | Example | Placeholder for 8000-family | Placeholder for the long description |
| 9000 | 9001 | 500 | General | No access to endpoint | Using the authentication provided, this endpoint cannot be used. |
| 9000 | 9002 | 500 | General | Request limit | You've reached the maximum amount of requests per time period. |
| 9000 | 9003 | 500 | General | Error in request | There is an error in your request. |
| 9000 | 9004 | 500 | General | Unspecified TOMP-version | The version of the API you're trying to use is not supported. |
| 9000 | 9005 | 500 | General | Headers missing | Required headers are missing in the request. |
| 9000 | 9999 | 500 | General | General error | There was a general error in processing your request. |
