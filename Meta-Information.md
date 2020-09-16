
# Meta Information

The TOMP API contains a self-describing endpoint (/operator/meta). This endpoint contains information about the endpoints that are implemented and series of ‘process identifiers’, describing how the process flow around these endpoints should be. Alternatives like HATEOAS don’t cover the required functionality. These [Process Identifiers](https://github.com/TOMP-WG/TOMP-API/wiki/ProcessIdentifiers) are described on Github, in the Wiki.

For example, in the planning module, there is the process identifier ‘ASSET_BASED’, telling that the TO provides nearby assets to end users in the near future. It supports the scenario pick-up-and-go. The MP cannot reserve assets from this TO as long they don’t provide ‘PLANNING_BASED’ as well.

But in combination with ‘ASSET_BASED’, the MP must supply a reference to the asset. When the TO requires the identifier ‘QR_SCAN’, the reference to the asset can be gained by the MP using a QR scan.
There are a quite a few process identifiers, making it possible to describe the process of the TO. The list of process identifiers on Github is leading, but new identifiers will be introduced in the future, together with new releases of the swagger file. 