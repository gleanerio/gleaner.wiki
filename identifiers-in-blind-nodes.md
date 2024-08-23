Talk about addressing identifiers in blind nodes. 

* Random id’s means release files differ, even if the data is identical
  * Maybe:  https://www.w3.org/TR/rdf11-concepts/#section-skolemization   (genid)
    * http://example.com/.well-known/genid/SHA
* At the JSON-LD level (aka before rdf), Can/should we add some @id   for standard Schema.org types based on properties (aka name, url for org/person/place, etc) to minimize blind nodes?
* This would make linking easier, since a org in one JSON-LD would match the org in another.
* Use Entity resolution
* Run as a step in a workflow, produce data to a new path (aka enhanced)
