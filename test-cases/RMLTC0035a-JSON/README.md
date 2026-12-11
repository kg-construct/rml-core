## RMLTC0035a-JSON

**Title**: "Blank node as graph name"

**Description**: "Tests that a graph map with the term type rml:BlankNode generates a blank node as the name of a named graph"

**Default Base IRI**: http://example.com/

**Error expected?** No

**Mapping**
```
@prefix rml: <http://w3id.org/rml/> .
@prefix ex: <http://example.com/> .
@base <http://example.com/base/> .

<TriplesMap1> a rml:TriplesMap;
  rml:logicalSource [ a rml:LogicalSource;
      rml:source [ a rml:RelativePathSource; rml:root rml:MappingDirectory; rml:path "people.json" ];
      rml:referenceFormulation rml:JSONPath;
      rml:iterator "$[*]"
    ];
  rml:subjectMap [ rml:template "http://example.com/person/{$.id}";
      rml:graphMap [ rml:template "graph{$.id}"; rml:termType rml:BlankNode ] ];
  rml:predicateObjectMap [ rml:predicate ex:firstName; rml:objectMap [ rml:reference "$.firstName" ] ];
  rml:predicateObjectMap [ rml:predicate ex:lastName; rml:objectMap [ rml:reference "$.lastName" ] ] .

```

**Output**
```
<http://example.com/person/1> <http://example.com/firstName> "Alice" _:graph1 .
<http://example.com/person/1> <http://example.com/lastName> "Smith" _:graph1 .
<http://example.com/person/2> <http://example.com/firstName> "Bob" _:graph2 .
<http://example.com/person/2> <http://example.com/lastName> "Jones" _:graph2 .

```

