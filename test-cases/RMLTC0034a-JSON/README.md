## RMLTC0034a-JSON

**Title**: "Parent record without the key of one of two joins"

**Description**: "Tests that a parent record without the key of one join still joins in another join"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
[{"cid": 9, "pid": 2, "pa": "u"}]

```

**Input 1**
```
[{"pid": 1, "pa": "u"}, {"pid": 2}]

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
    ], [
      rml:predicate ex:byA;
      rml:objectMap [ a rml:RefObjectMap; rml:parentTriplesMap <TriplesMapP>;
          rml:joinCondition [ rml:child "$.pa"; rml:parent "$.pa" ] ]
    ] .

<TriplesMapP> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "sport.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/p/{$.pid}" ] .

```

**Output**
```
<http://example.com/c/9> <http://example.com/byId> <http://example.com/p/2> .
<http://example.com/c/9> <http://example.com/byA> <http://example.com/p/1> .

```

