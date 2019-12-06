[Proposal Version 1.1.1]
The payment phase is for now pretty simple: the MSP should pay frequently the made trips to the TO. This is not in scope of the API. The only thing we provide is an endpoint, listing the journal-lines for each leg (the fare) or other items to pay (fines, etc). 

## Journal-line
The journal line has a few attributes, where the state and expiration-date are the most important. For now the states are pretty straight forward: OPEN, PAYED and DISCUSS. The only allowed transitions are from OPEN to PAYED and DISCUSS and from DISCUSS to OPEN and PAYED.

### Detail
The detail contains all information why and what to pay. The first possibilities are fare (see [[Fare construction]]) and extra-costs. In the extra-costs you can give an amount, reason (DAMAGE, LOSS, EXTRA_USAGE, REFUND, FINE, OTHER_ASSET_USED, OTHER) and description.