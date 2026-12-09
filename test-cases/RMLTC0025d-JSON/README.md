## RMLTC0025d-JSON

**Title**: "One array reference in subject and object"

**Description**: "Tests that one multi-valued reference in the subject map and the object map gives every combination of subject and object"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
[{"a": ["x", "y"]}]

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
  rml:subjectMap [ rml:template "http://example.com/{$.a[*]}" ];
  rml:predicateObjectMap [
      rml:predicate ex:p;
      rml:objectMap [ rml:reference "$.a[*]" ]
    ] .

```

**Output**
```
<http://example.com/x> <http://example.com/p> "x" .
<http://example.com/x> <http://example.com/p> "y" .
<http://example.com/y> <http://example.com/p> "x" .
<http://example.com/y> <http://example.com/p> "y" .

```

