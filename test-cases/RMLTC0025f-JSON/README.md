## RMLTC0025f-JSON

**Title**: "One array reference twice in a template"

**Description**: "Tests that a multi-valued reference repeated in one template takes every combination of its values"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
[{"a": ["1", "2"]}]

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
  rml:subjectMap [ rml:constant ex:s ];
  rml:predicateObjectMap [
      rml:predicate ex:p;
      rml:objectMap [ rml:template "{$.a[*]}-{$.a[*]}"; rml:termType rml:Literal ]
    ] .

```

**Output**
```
<http://example.com/s> <http://example.com/p> "1-1" .
<http://example.com/s> <http://example.com/p> "1-2" .
<http://example.com/s> <http://example.com/p> "2-1" .
<http://example.com/s> <http://example.com/p> "2-2" .

```

