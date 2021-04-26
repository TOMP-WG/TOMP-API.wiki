When you generate code from the OpenAPI specification, you can do these steps to make the code more compact and usable:
* remove the 'allOf' operators, containing only 1 referenced object and a description. These are added to add a description. Without these 'allOf' operators, there is no ability to add a description to a referenced object.  
F.x.:
```
            pricing:
              description: The pricing information of the overall booking, in addition to any leg pricing, 
                if not all legs have pricing the booking should have the fare
              allOf:
                - $ref: "#/components/schemas/fare"
```
should become:
```
            pricing:
              - $ref: "#/components/schemas/fare"
```

