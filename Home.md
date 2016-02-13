Welcome to the building-restful-services wiki!

Active Questions:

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