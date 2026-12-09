## RMLTC0012f-JSON

**Title**: "Blank node subject in two named graphs"

**Description**: "Tests that a blank node subject assigned to two named graphs gives a distinct blank node in each graph"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
[{"id": "b"}]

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
  rml:subjectMap [ rml:template "{$.id}"; rml:termType rml:BlankNode; rml:graph ex:G1, ex:G2 ];
  rml:predicateObjectMap [
      rml:predicate ex:p;
      rml:objectMap [ rml:constant "v" ]
    ] .

```

**Output**
```
_:b1 <http://example.com/p> "v" <http://example.com/G1> .
_:b2 <http://example.com/p> "v" <http://example.com/G2> .

```

