Self-description process explanation. -> Bon & Edwin.

Huh? What do you mean, self-describing? 
The TOMP API is already an API, it should specify exactly the interface between TO (Transport Operators) and MP (MaaS Provider)? Ah. Yes. But it the technical swagger file, describing the API, contains the complete superset of all interface methods. Not every method is needed for each TO and/or MP. That’s one reason why the self-describing endpoint /operators/meta is needed.

The other reason is that TOs are quite different. One TO (e.g. like bike operators) want you – as MP – to do a Bluetooth scan to find their assets, other TOs require an instant planning-booking and opening the lock, some provide access codes on PDF, others require deep links. There are a lot of varieties in the spectrum of TOs. We can make the interface really interoperable by using process identifiers (‘care labels’), telling how the TO wants to be treated.

Summarizing, to establish a real interoperable eco system, we need this ability: the self-describing interface. First to specify what the TO has implemented (the subset of methods) and secondly, how the TO wants to be handled.