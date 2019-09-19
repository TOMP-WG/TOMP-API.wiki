# Planning phase

The planning phase is quite simple with respect to the API: the Transport Operators (TO's or TSP's) can be asked if what assets they have available. This can be done using request arguments like: from location, to location, timestamp to start, timestamp to end, the amount of travellers and their (dis)abilities.

The TO should return the available assets or asset types (in case you're not reserving specific assets).
Some examples:
- you (TO) have 3 bikes. There is a request for 8 persons in the area you're serving. You can or deliver 3 results (if they are all available) or deliver none. That's up to you.
- you (TO) have an awfull lot of cars. There is a request for 5 persons to travel. You can deside to deliver per available car, even if they don't have the capacity to transport 5 persons. You let the MSP (MaaS Service Provider) create the best possible solution for the customer. The only thing you've got to take into account, is the (dis)ability list.
(TODO: provide more examples)