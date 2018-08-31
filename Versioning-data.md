Bereikbaar op: **/api/versioning**. De client is verplicht om een datetime mee te sturen in de `Accept-Datetime` header van de request. Daarna zal de server willekeurig bepalen of het om temporele of atemporele versionering gaat. Beide hebben 50% kans.

Indien het gaat om _temporele_ versionering, dan wordt een `Memento-Datetime` header meegestuurd in de response, samen met een `Link` header, die volgende waarde bevat: `<baseURI/api/temporalVersioning>; rel=timegate`.

Volgende data worden teruggegeven bij _temporele_ versionering:
```
{
        "@context": {
            "label": {"@id": "http://www.w3.org/2000/01/rdf-schema#label", "@container": "@language"},
            "generatedAt": {
                "@id": "http://www.w3.org/ns/prov#generatedAtTime",
                "@type": "http://www.w3.org/2001/XMLSchema#date"
            }
        },
        "@id": "_:graph",
        "generatedAt": "2018-08-30",
        "@graph" : [
            {
                "label" : {
                    "nl-be": ["België", "Frankrijk", "Nederland"]
                }
            },
            {
                "label" : {
                    "en-us": ["Belgium", "France", "Netherlands"]
                }
            },
            {
                "label" : {
                    "fr-CA": ["Belgique", "France", "Pays-bas"]
                }
            }
        ]
}
```
Indien het gaat om _atemporele_ versionering wordt enkel een `Link` header meegestuurd in de response, met volgende waarde: `<baseURI/api/atemporalVersioning>; rel=alternate`.

Volgende data worden teruggegeven bij _atemporele_ versionering (JSON):
```
{
        'Oudere versie' : 'Dit is een oudere versie van /api/temporalVersioning'
}
```
 