# Searching for Offers using the TOMP-API

Welcome to the guide on how to search for offers using the TOMP-API. This guide is tailored for developers and integrators looking to utilize the API to retrieve offers based on specific travel specifications, patterns, and preferences. The TOMP-API can be a powerful tool for integrating transport options into your Mobility as a Service (MaaS) platform.

## Overview

The TOMP-API provides an endpoint to search for offers based on various travel criteria, including travel specifications, trip patterns, locations, assets, products, and user preferences. This functionality is central to facilitating communication between Transport Operators (TO) and MaaS Providers (MP) to deliver a seamless user experience.

The primary endpoint for this operation is:

```
POST /processes/search-offers/execute
```

## Endpoint Details

- **Path**: `/processes/search-offers/execute`
- **Method**: POST
- **Operation ID**: `searchOffers`
- **Security**: BearerAuth, OAuth, OAuthPKI

### Description

This endpoint returns offers that match the specified travel criteria supplied in the request body. The responses are configured to provide a list of viable travel options with associated details and pricing. Each result must have an expiry date included in the header.

### Security

To access the offers search functionality, authentication is required. You can authenticate using:

- **Bearer Authentication**: Providing a JWT token obtained from the platform.
- **OAuth**: Obtaining tokens via username/password.
- **OAuthPKI**: OAuth 2.0 flow with PKI and mutual TLS for client authentication.

### Request Parameters

- **Headers**:
  - `Accept-Language` (required): Specifies the language preference for user-facing content. Must be a BCP 47 language tag.
  - `Authorization` (required): A JWT token for authentication.

- **Query Parameters**:
  - `limit` (optional): Limits the number of items presented in the response (default = 100, min = 1, max = 10000).
  - `offset` (optional): The starting index of the returned collection (default = 0).
  - `bbox` (optional): Bounding box for geospatial queries.

### Request Body

The request body must contain travel specifications, either as a `travelSpecification` or a `tripPattern`. The supported schema is as follows:

```json
{
  "inputs": {
    "type": "searchOffer",
    "specification": {
      // Travel specifications or trip pattern
    },
    "requirements": {
      // Traveller-specific requirements
    },
    "travellers": [
      // Array of traveller details
    ],
    "places": [
      // Optional custom places
    ],
    "customFields": {
      // Any additional custom properties
    }
  }
}
```

### Successful Response

- **Status Code**: 200
- **Content-Type**: `application/geo+json`
- **Schema**: A list of offers, wrapped in a GeoJSON feature collection.
- **Headers**:
  - `Version`: API version used.
  - `Content-Language`: Language of the content.
  - `Expires`: Expiry date of the offer(s).

### Error Handling

- **Default Error Response**:
  - **Status Code**: An appropriate HTTP error status.
  - **Content-Type**: `application/json`
  - **Schema**: Provides details of the error encountered.
  - **Headers**:
    - `Version`: API version used.
    - `Content-Language`: Language of the error message.

## Example Request

```http
POST /processes/search-offers/execute HTTP/1.1
Host: example.to.eu
Authorization: Bearer your_jwt_token_here
Accept-Language: en-US
Content-Type: application/json

{
  "inputs": {
    "type": "searchOffer",
    "specification": {
      "type": "travelSpecification",
      "from": "gps:52.379189,4.899431",
      "to": "gps:51.924419,4.477733",
      "startTime": "2023-10-15T09:00:00Z"
    },
    "requirements": {
      // Specify requirements here
    }
  }
}
```

## Example Response

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "type": "offer",
        "summary": {
          "id": "offer123",
          "specification": {
            // Travel specification details
          },
          "price": {
            "amount": 25.50,
            "currencyCode": "EUR"
          },
          "products": [
            // Product references
          ]
        }
      },
      "geometry": {
        // GeoJSON geometry for offer
      }
    }
  ],
  "properties": {
    "id": "OfferCollection123",
    "type": "OfferCollection"
  }
}
```

## Conclusion

The TOMP-API offers a robust solution for searching transport offers, simplifying the integration between Transport Operators and MaaS providers. By engaging with this API, you can potentially offer users more tailored and efficient journey planning options as part of your mobility service.

For further information or to participate in developing the TOMP-API, consider becoming a member of the House Of TOMP, and help establish a uniform language between transport operators and resellers/MaaS providers for a more sustainable world.