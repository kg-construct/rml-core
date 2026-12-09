## RMLTC0033b-JSON

**Title**: "Self-join with a shared and a missing key"

**Description**: "Tests a join over effectively equal logical sources whose parent subject reads only the join key"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
[{"id": 1, "k": "a"}, {"id": 2, "k": "a"}, {"id": 3}]

```

**Mapping**
```
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<TriplesMapS> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "data.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/s/{$.id}" ];
  rml:predicateObjectMap [
      rml:predicate ex:in;
      rml:objectMap [ a rml:RefObjectMap; rml:parentTriplesMap <TriplesMapK>;
          rml:joinCondition [ rml:child "$.k"; rml:parent "$.k" ] ]
    ] .

<TriplesMapK> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "data.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/k/{$.k}" ] .

```

**Output**
```
<http://example.com/s/1> <http://example.com/in> <http://example.com/k/a> .
<http://example.com/s/2> <http://example.com/in> <http://example.com/k/a> .

```

