Bereikbaar op: **/api/language**. Volgende data worden teruggegeven:
```
{
        "@context": {
            "label": { "@id": "http://www.w3.org/2000/01/rdf-schema#label", "@container": "@language" }
        },
        "@id": "/api/language/1",
        "label" : {
            "nl-be": "België",
            "en-us": "Belgium",
            "fr-CA": "Belgique",
            "de" : "Belgien"
        }

}
```
De talen die door de server ondersteund worden zijn de volgende:
* nl-be
* en-US
* fr-CA
* de




Indien door de client een taal gevraagd wordt die niet ondersteund wordt, dan zal de server een error met statuscode `400` genereren.

Als de client meerdere talen meestuurd, dan worden de talen eerst geordend volgens prioriteit. Daarna wordt gekeken welke taal met een zo hoog mogelijke prioriteit ondersteund wordt door de server. Deze taal wordt in de `Content-Language` header van de response meegestuurd, alsook de data (zie hierboven).
