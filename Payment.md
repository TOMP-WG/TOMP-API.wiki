[Version 1.2.1]
The scope of the Payment module is limited to the communication between TOs and MPs concerning settlement and clearing, not about ticketing or the actual payment process.
The payment phase is for now pretty simple: the MP should pay frequently the made trips to the TO. This is not in scope of the API. The only thing we provide is an endpoint, listing the journal-lines for each leg (the fare) or other items to pay (fines, etc.). 

## Overview of journal entries
* Request per period, category or state
* Id 
  - journal-id (can be leg id)
  - journal-sequence-id (per leg there can be multiple entries, like fare, fines, damages, etc.)
* Invoice and expiration date
* Amount, currency code, tax
* State [TO_INVOICE, INVOICED, PARTLY_PAID, PAID, TO_DISCUSS, REJECTED]
* Some leg info
  - Travelled distance & distance type (km, mile)
  - Travelled time
  - This way the internal consistency can be guaranteed (you can calculate the final price using these properties and the fare object). In some cases the travelled time or distance can be used to work with budgets.
* Bank account (future usage)


## What’s now in the API?

* Planning
  - For the ‘simple leg’ result there is a ‘pricing’ field, containing a fare object. (explained later)
    - Fare: to describe the fare to pay (e.g., in advance, after the trip)
  - For the ‘composite leg’ result there is also a ‘pricing’ field, containing the fare for the all the legs underneath.
    - Simple leg: from a to b
    - Composite: 1) multiple legs (i.e., with overlays); 2) for brokering purposes
    - It’s also possible to show the separate prices per part, but the pricing of the whole is the one that counts.
  - The fare object can be:
    - An indication of the price you have to pay (fixed, e.g., taxi)
    - An agreed price (fixed, e.g., train)
    - An template how to calculate your price (at least some flex elements, like 0.50EUR per hour, e.g., bike rental or 0.85EUR per kilometre (taxi))
* Booking
  - Doesn’t contain any information about payment. It’s referencing to the planning part with supplied leg-id
* Payment
  - Request the amount to pay (per leg/extra claimed cost) from the other party. For instance, a MP can request the journal list from each separate TO over the last month.
  - Claim extra costs (damage, loss, fines, etc.)

### In depth: the fare object
* Fare consists of multiple ‘fare parts’
* Each fare part has:
  - Type (FIXED, FLEX, MAX)
  - Amount
  - Currency code
  - Tax rate 
* And to support relative costs:
  - Units (default 1)
  - Unit type (e.g., hour, minute, kilometre…) 
  - Example: bike rental, 1.50USD per half an hour {type: flex, amount: 1.50, currency-code: USD, units: 0.5, unit-type: hour}
* And to support scales:
  - Scale from (start of scale, if absent 0)
  - Scale to (end of scale, if absent infinity)
  - Scale type (e.g., kilometre, hour)
  - Example: bike rental, 1.50USD per half hour for the first hour, after this 2.50USD per hour: this are 2 fare parts:
{type: flex, amount: 1.50, currency-code: USD, units: 0.5, unit-type: hour, scale-from: 0, scale-to: 1, scale-type: hour
{type: flex, amount: 2.50, currency-code: USD, units: 1, unit-type: hour, scale-from:1, scale-type: hour}

### Claim extra costs
* You have to provide this:
  - Amount
  - Currency code
  - Tax rate
  - Category: [ ALL, DAMAGE, LOSS, STOLEN, EXTRA_USAGE, REFUND, FINE, OTHER_ASSET_USED, CREDIT, VOUCHER, DEPOSIT, OTHER ]
  - Description (Mandatory in case of ‘OTHER’)
  - Account (bank account, future usage)
* What does this facilitate?
  - Deposits (deposit & refund)
  - All kinds of scenarios resulting from trip execution