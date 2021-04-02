[home](https://github.com/TOMP-WG/TOMP-API/wiki/) > [[Planning phase]] | [[Booking phase]] | [[Trip execution phase|https://github.com/TOMP-WG/TOMP-API/wiki/#Trip execution phase]] > [[booking object]]

| field | required | description | 
| --- | --- | --- | 
| id | when booking-intent=true | A unique identifier for the TO to know this booking by |
| from | | [[Place]], could be slightly different than requested |
| to | | [[Place]], could be slightly different than requested |
| customer | | [[Customer object]], not filled in the planning phase. Use this part as less as possible (GDPR) |
| state	| | The life-cycle state of the booking (from NEW to FINISHED), enum: [ NEW, PENDING, REJECTED, RELEASED, EXPIRED, CONDITIONAL_CONFIRMED, CONFIRMED, CANCELLED, STARTED, FINISHED ] |
| legs | * | The [[Leg]]s of this booking. Mostly contains 1 leg, but for brokers/aggregators or TOs with transfers between assets (mostly public transit), it might contain multiple legs. For convenience reasons, the first leg should contain the same id as the booking-id. |
| pricing | | The overall pricing of the complete booking. See [[Fare construction]] |
| extraData | | Data for mutually agreed information (peer-2-peer solutions). Please create an issue in github to inform the usage of extra information in this field, providing the ability to standardize this in a future release |

