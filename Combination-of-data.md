Bereikbaar op: **/api/all**. Dit endpoint bevat data voor de _MetadataHandler_, _PaginationHandler_, _LanguageHandler_ en _VersioningHandler_. Volgende data worden teruggegeven:
```
{
        "@context": [
            "http://www.w3.org/ns/hydra/context.jsonld",
            "https://raw.githubusercontent.com/SEMICeu/DCAT-AP/master/releases/1.1/dcat-ap_1.1.jsonld",
            {
                "hydra": "http://www.w3.org/ns/hydra/core#",
                "dc": "http://purl.org/dc/terms/",
                "dcat": "https://www.w3.org/ns/dcat#",
                "label": { "@id": "http://www.w3.org/2000/01/rdf-schema#label", "@container": "@language" }
            }
        ],
        "@id": "/api/all",
        "@type": ["EntryPoint", "Distribution"],
        "dc:issued": "2016-01-10",
        "dc:modified": "2018-07-24",
        "label": {
            "nl-be": "Gent",
            "en-us": "Ghent",
            "fr-CA" : "Gand"
        },
        "operation": [
            {
                "@type": "Operation",
                "method": "PUT"
            },
            {
                "@type": "Operation",
                "method": "POST",
                "expects": "schema:Event"
            }
        ]
}
```

De API documentatie link wordt via de `Link` header meegestuurd, net als de verschillende link voor paginering. De link header bevat ook de URL voor de versionering, zie [Wiki Versionering data](https://github.com/Informatievlaanderen/generic-hypermedia-api-client-testserver/wiki/Versioning-data).