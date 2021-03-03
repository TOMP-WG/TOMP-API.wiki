Each leg does have 2 attributes of the type 'Token': **assetAccessData** and **ticket**.  
The assetAccessData should be filled with data to get access to an asset/open it, the ticket attribute is for inspection. If the ticket attribute is missing and inspection is required, the assetAccessData object should be shown. The ticket attribute is only needed when those 2 are different.  

## TokenType ##
The token type is an enumeration, that is not yet solidified. Possible candidates for this enumeration are: 
* QR_CODE
* AZTEC
* BARCODE
* DEEPLINK
* PDF
* HTML

In case of the deeplink the tokenData field should contain an URI, otherwise it should contain a representation of the access information.

```
ticket	{
  description: The MaaS user's proof of their right to travel on this leg
  validFrom*	string($date-time)
  validUntil*	string($date-time)
  tokenType*	string
  tokenData*	{...}
},
assetAccessData	{
  description: Data to open a specific asset (e.g. QR code, image base64)
  validFrom*	string($date-time)
  validUntil*	string($date-time)
  tokenType*	string
  tokenData*	{...}
}
```