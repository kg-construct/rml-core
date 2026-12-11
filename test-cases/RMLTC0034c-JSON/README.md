## RMLTC0034c-JSON

**Title**: "Multi-valued join key that also feeds the subject"

**Description**: "Tests that a multi-valued child key matches when any of its values does and stays independent of the subject map that reads the same reference"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
[{"refs": ["1", "2"]}]

```

**Input 1**
```
[{"pid": "1"}, {"pid": "2"}]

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
  rml:subjectMap [ rml:template "http://example.com/c/{$.refs[*]}" ];
  rml:predicateObjectMap [
      rml:predicate ex:ref;
      rml:objectMap [ a rml:RefObjectMap; rml:parentTriplesMap <TriplesMapP>;
          rml:joinCondition [ rml:child "$.refs[*]"; rml:parent "$.pid" ] ]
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
<http://example.com/c/1> <http://example.com/ref> <http://example.com/p/1> .
<http://example.com/c/1> <http://example.com/ref> <http://example.com/p/2> .
<http://example.com/c/2> <http://example.com/ref> <http://example.com/p/1> .
<http://example.com/c/2> <http://example.com/ref> <http://example.com/p/2> .

```

