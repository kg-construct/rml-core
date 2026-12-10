## RMLTC0036a-JSON

**Title**: "Empty string as a value"

**Description**: "Tests that a JSON empty string is a value, which gives an empty literal and an IRI from a template, while a JSON null gives no term"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
[
  { "id": "1", "name": "" },
  { "id": "2", "name": null }
]

```

**Mapping**
```
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "data.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/{$.id}" ];
  rml:predicateObjectMap [ rml:predicate ex:name; rml:objectMap [ rml:reference "$.name" ] ];
  rml:predicateObjectMap [ rml:predicate ex:page; rml:objectMap [ rml:template "http://example.com/page/{$.name}" ] ] .

```

**Output**
```
<http://example.com/1> <http://example.com/name> "" .
<http://example.com/1> <http://example.com/page> <http://example.com/page/> .

```

