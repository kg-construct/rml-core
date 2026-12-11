## RMLTC0012g-JSON

**Title**: "Blank node subject map shared by two triples maps"

**Description**: "Tests that a blank node subject map without expression that two triples maps share gives each triples map its own blank nodes"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Input**
```
{"students": [{"Name": "Venus"}]}

```

**Input 1**
```
{"sports": [{"Name": "Tennis"}]}

```

**Mapping**
```
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<#BlankSubject> rml:termType rml:BlankNode .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "student.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$.students[*]"
    ];
  rml:subjectMap <#BlankSubject>;
  rml:predicateObjectMap [
      rml:predicate ex:name;
      rml:objectMap [ rml:reference "$.Name" ]
    ] .

<TriplesMap2> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "sport.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$.sports[*]"
    ];
  rml:subjectMap <#BlankSubject>;
  rml:predicateObjectMap [
      rml:predicate ex:name;
      rml:objectMap [ rml:reference "$.Name" ]
    ] .

```

**Output**
```
_:student <http://example.com/name> "Venus" .
_:sport <http://example.com/name> "Tennis" .

```

