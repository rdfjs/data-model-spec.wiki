A list of modules which already implement the RDFJS specification or will implement it in the future:

## done

* [rdf-examples](https://github.com/rdf-ext/rdf-examples/tree/v1): Different examples using modules which implement RDFJS Interfaces
* [rdf-data-model](https://github.com/rdf-ext/rdf-data-model/tree/v1): A basic implementation of the RDFJS Data Model
* [rdf-filter-stream](https://github.com/rdf-ext/rdf-filter-stream/tree/v1): Filters a RDFJS Stream using a filter callback or quad pattern
* [rdf-source](https://github.com/rdf-ext/rdf-source/tree/v1): Abstract RDFJS Source Interface implementation
* [rdf-parser-jsonld](https://github.com/rdf-ext/rdf-parser-jsonld/tree/develop): RDFJS Source Interface wrapper for jsonld.js
* [rdf-serializer-ntriples](https://github.com/rdf-ext/rdf-serializer-ntriples/tree/develop): N-Triples serializer that implements the RDFJS Sink Interface
* [rdf-normalize](https://github.com/rdf-ext/rdf-normalize/tree/v1): RDF graph normalization


## in progress

* [rdf-ext](https://github.com/rdf-ext/rdf-ext/tree/v1): RDF library for NodeJS and the Browsers
 * [tracking issue](https://github.com/rdf-ext/discussions/issues/23)
 * [rdf-serializer-jsonld](https://github.com/rdf-ext/rdf-serializer-jsonld/tree/develop) JSON-LD serializer that implements the RDFJS Sink Interfaces
* [rdflib.js](https://github.com/linkeddata/rdflib.js/) Javascript RDF library (parsers, serializers, web fetcher, in-memory store) for browsers and NodeJS
 * [tracking issue](https://github.com/linkeddata/rdflib.js/issues/137)
* [graphy.js](https://github.com/blake-regalia/graphy.js): Asynchronous, streaming RDF deserializer (currently supports Turtle/TriG/N-Triples/N-Quads)
* [N3.js](https://github.com/RubenVerborgh/N3.js) Rubens lightning fast N3 parser

## planned

* [jsonld.js](https://github.com/digitalbazaar/jsonld.js) The JSON-LD library
* [SimpleRDF](https://github.com/simplerdf/simplerdf) The future simplest RDF library ever
 * We will work on it when more parsers and serializers are available
* [LDTR](https://github.com/niklasl/ldtr) Transcribing various RDF syntaxes directly to JSON-LD

# High Level

# Parsers & Serializers

|           | Parsers | Serializers |
|-----------|----------|-------------|
| Turtle | [N3.js](), [graphy.js](https://github.com/blake-regalia/graphy.js#parsing), [rdflib.js](), [green-turtle](https://github.com/alexmilowski/green-turtle/blob/master/src/TurtleParser.js)| [N3.js](), [rdflib.js]() |
| N-Triples | [N3.js](), [graphy.js](https://github.com/blake-regalia/graphy.js#parsing), [rdflib.js]() | [N3.js](), [rdflib.js](), [rdf-ext](https://github.com/rdf-ext/rdf-serializer-ntriples/tree/develop)|
| Trig | [N3.js](), [graphy.js](https://github.com/blake-regalia/graphy.js#parsing) | [N3.js]() |
| N-Quads | [N3.js](), [graphy.js](https://github.com/blake-regalia/graphy.js#parsing) | [N3.js]()|
| JSON-LD | [jsonld.js](), [green-turtle](https://github.com/alexmilowski/green-turtle/blob/master/src/JSONLDProcessor.js)| [jsonld.js](), [rdf-ext](https://github.com/rdf-ext/rdf-serializer-jsonld)|
| RDFa | [green-turtle](https://github.com/alexmilowski/green-turtle/blob/master/src/RDFaProcessor.js), [rdflib.js](https://github.com/linkeddata/rdflib.js/blob/master/src/rdfaparser.js)| |
| RDF/XML | [rdflib.js](https://github.com/linkeddata/rdflib.js/blob/master/src/rdfxmlparser.js) | [rdflib.js](https://github.com/linkeddata/rdflib.js/blob/master/src/serializer.js) |
| SPARQL | [SPARQL.js](), [rdfstore-js]() | |
| N3 | [N3.js](), [rdflib.js](https://github.com/linkeddata/rdflib.js/blob/master/src/n3parser.js) | [N3.js]() |
| Microdata | [green-turtle](https://github.com/alexmilowski/green-turtle/blob/master/src/Microdata.js)| |