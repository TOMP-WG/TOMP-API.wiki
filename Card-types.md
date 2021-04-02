[home](https://github.com/TOMP-WG/TOMP-API/wiki/) > [[Planning phase]]  > [[Card types]]

| field | required | description | 
| --- | --- | --- | 
| type | * | Card type ID, DISCOUNT, TRAVEL, BANK, CREDIT, PASSPORT, OTHER |
| subType | | For use in case of OTHER. Can be used in bilateral agreements. |
| assetClass | | Applicable for these [[Asset class]]es |
| acceptors || An array with accepting parties (MaaS Id of the accepting TO) |
