This wiki serves as structure documentation for [proposal to use term NamedNode instead of IRI](https://github.com/rdfjs/representation-task-force/issues/50)

excerpts from original chat: 
> timbl
Like you can say in turtle
```
<#pi>  =  math:Pi,  3.14159 .
```
That will smush to a node which has two URIs, and th value a decimal number.

&mdash; https://gitter.im/rdfjs/public?at=56d61e05b01413547d894cff

> timbl
```
In pi = 3.141
x = pi + 1
what is the name of x? what is the value of x?
x ’s name is ‘x’
x’s value is 4.141
```
that’s how i think of these things

&mdash; https://gitter.im/rdfjs/public?at=56d6264806ba9a282a285667

> Niklas:
* what does this API represent? The "bottom level" representation, as in: The graph composed of nodes connected with edges, *represented* by triples of id:s (IRIs or node IDs or Literals)?
* if the node is the vertex (https://en.wikipedia.org/wiki/Vertex_(graph_theory)) it cannot be the edge (predicate)? (That would also be in favour of renaming BlankNode to BlankNodeID I guess)
* also consider https://www.w3.org/TR/json-ld/#data-model
* considering differences between:
 * Triple(subject=IRI, predicate=IRI, object=BNodeID)
 * Edge(from=Node(label=subjectIRI), label=predicateIRI, to=Node(label=BNodeID))
 * Resource(id=IRI)r.getObjects(predicate=IRI) == [Resource(id=BNodeID)]
&mdash; https://etherpad.wikimedia.org/p/rdfjs

## See also

https://www.w3.org/TR/2012/REC-owl2-primer-20121211/#Entity_Declarations
```ttl
 :John    rdf:type owl:NamedIndividual .
 :Person  rdf:type owl:Class .
 :hasWife rdf:type owl:ObjectProperty .
 :hasAge  rdf:type owl:DatatypeProperty .
```
https://www.w3.org/TR/2012/REC-owl2-syntax-20121211/#Named_Individuals


https://lists.w3.org/Archives/Public/public-data-shapes-wg/2014Dec/0274.html
```ttl
ex:two rdf:type xsd:Integer .
ex:two ex:prime xsd:true .
```

https://www.w3.org/TR/rdf-schema/#ch_value
```ttl
<http://www.example.com/2002/04/products#item10245>
    <http://www.example.org/terms/weight> [
       rdf:value 2.4 ;
       <http://www.example.org/terms/units> <http://www.example.org/units/kilograms>
       ] .
```

#### other programming languages

* https://github.com/RDFLib/rdflib/blob/master/examples/smushing.py