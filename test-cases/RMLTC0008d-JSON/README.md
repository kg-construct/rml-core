## RMLTC0008d-JSON

**Title**: "Referencing object map without join condition over another logical source"

**Description**: "Tests that a referencing object map without join condition over a logical source that is not effectively equal to its parent's is an error"

**Default Base IRI**: http://example.com/

**Error expected?** Yes

**Input**
```
[{"cid": 9}]

```

**Input 1**
```
[{"pid": 1}, {"pid": 2}]

```

**Mapping**
```
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<TriplesMapC> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "student.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/c/{$.cid}" ];
  rml:predicateObjectMap [
      rml:predicate ex:any;
      rml:objectMap [ a rml:RefObjectMap; rml:parentTriplesMap <TriplesMapP> ]
    ] .

<TriplesMapP> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "sport.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/p/{$.pid}" ] .

```

