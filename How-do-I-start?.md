That's actually a good question. The API is not the smallest one and consists actually out of 2 API's: one that has to be implemented as TO and one for the MP. Every endpoint is marked with TO, MP or both.<br>

# Transport operator API
The TO has to implement quite a few 'endpoints' to play along. The most essential ones can be found in the planning, booking and trip execution modules.<br>
## Planning
### Minimal
In the planning module we have the endpoint /planning-options/. You cannot do without this one. The planning-options request contains at least: one of the start and endpoint and corresponding time. As a TO you have to deliver all the options you can create. The options can be in 2 formats: or you deliver physical assets (e.g. specific cars) or an asset-type (e.g. men's bike) and an available amount.<br>Remember that the fare isn't a final one.
One important thing is that these planning options can be created, returned and forgotten, but when the property 'provide-ids' with value 'true' is send, you have to provide an id per option and store the option. In this case the fare should be accurate.<br>

### Extra
You can extend this, you can add more users, with ages, licenses, cards or other requirements like disabilities in the request and of course you can add conditions you demand of the MP or end user (like requesting deposits, return of the asset to certain area's). In case of multiple legs (like a train ride with overlay), you can use the composit-leg instead of the simple-leg.

TODO: booking
TODO: trip execution