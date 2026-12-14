## RMLTC0034d-JSON

**Title**: "Blank node parent subject without expression"

**Description**: "Tests that the object of a join is the same blank node as the subject of the parent triples map"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
[{"cid": 9, "pid": 1}]

```

**Input 1**
```
[{"pid": 1, "name": "a"}]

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
      rml:predicate ex:ref;
      rml:objectMap [ a rml:RefObjectMap; rml:parentTriplesMap <TriplesMapP>;
          rml:joinCondition [ rml:child "$.pid"; rml:parent "$.pid" ] ]
    ] .

<TriplesMapP> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "sport.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:termType rml:BlankNode ];
  rml:predicateObjectMap [
      rml:predicate ex:name;
      rml:objectMap [ rml:reference "$.name" ]
    ] .

```

**Output**
```
_:b <http://example.com/name> "a" .
<http://example.com/c/9> <http://example.com/ref> _:b .

```

