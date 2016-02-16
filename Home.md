Welcome to the building-restful-services wiki!

# Active Questions:

* What is the right/best way for creating node types (e.g. https://schema.org/Order)? From a documentation perspective, it would seem that the best way to go about this is just using regular HTML, but is this sufficient? When would I need to build out the vocabulary as a graph using RDFS or OWL?
* More generally, what is the purpose of the node type? It's not used for validation - so is it primarily for documentation?
* What is the right strategy for embedding one node inside of another? Is it ok to use the same `@id` value for the embedded node that I would use for the full resource?
* What is the best way for creating vocabularies for applications? One problem when trying to reuse existing types in other vocabularies is that they don't completely line up. In that case, is it best to create a vocabulary specific to the task at hand and then use owl or rdfs to equivocate terms later?
* Is it correct that a node type cannot be specified in the context? For example, the following does not appear to expand the node type for sioc:User. However, when I move @type into the content, the `<http://www.w3.org/1999/02/22-rdf-syntax-ns#type>` relationship is expanded.

```
{
  "@context": {
    ...
    "assigned-to": {
      "@id": "b:hasAssignee",
      "@container": "@set",
      "@type": "sioc:User"
    }
  },
  "@id": "/bugs/456",
  "title": "bug 456",
  "description": "this is another example of a bug",
  "assigned-to": [
    {"@id": "/users/jessica.json"}
  ]
  ...
}
```

* There would seem to be some nice advantages to starting from a domain-specific vocabulary (unless the mapping to an existing one is obvious) and then mapping later. Or perhaps it's just as easy to change the context later. Need to get more clarity here.
* When I run `curl https://schema.org -i -H "accept:application/ld+json"`, the returned context is just a bunch of aliases, compact IRI prefixes, and value type definitions. I see no definitions (in RDF) for any of the actual types showcased on the Web site. What am I missing here?
  * perhaps related, if a remote context is used, is the IRI of the context used as the IRI of `@vocab`?

> Yes, a remote context is the default value for `@vocab` used for term and type expansion - it is also expanded by the JSON-LD parser, at least in the playground.