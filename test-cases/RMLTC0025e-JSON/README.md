## RMLTC0025e-JSON

**Title**: "One array reference in object and graph map"

**Description**: "Tests that one multi-valued reference in the object map and the graph map puts every object in every graph"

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
  rml:subjectMap [ rml:constant ex:s ];
  rml:predicateObjectMap [
      rml:predicate ex:p;
      rml:objectMap [ rml:reference "$.a[*]" ];
      rml:graphMap [ rml:template "http://example.com/g/{$.a[*]}" ]
    ] .

```

**Output**
```
<http://example.com/s> <http://example.com/p> "x" <http://example.com/g/x> .
<http://example.com/s> <http://example.com/p> "y" <http://example.com/g/x> .
<http://example.com/s> <http://example.com/p> "x" <http://example.com/g/y> .
<http://example.com/s> <http://example.com/p> "y" <http://example.com/g/y> .

```

