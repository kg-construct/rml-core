## RMLTC0034b-JSON

**Title**: "Parent record without a value for its subject graph map"

**Description**: "Tests that a parent record without a value for its subject graph map still joins"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
[{"cid": 9, "pid": 2}]

```

**Input 1**
```
[{"pid": 1, "g": "x"}, {"pid": 2}]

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
      rml:predicate ex:byId;
      rml:objectMap [ a rml:RefObjectMap; rml:parentTriplesMap <TriplesMapP>;
          rml:joinCondition [ rml:child "$.pid"; rml:parent "$.pid" ] ]
    ] .

<TriplesMapP> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "sport.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/p/{$.pid}";
      rml:graphMap [ rml:template "http://example.com/g/{$.g}" ] ] .

```

**Output**
```
<http://example.com/c/9> <http://example.com/byId> <http://example.com/p/2> .

```

