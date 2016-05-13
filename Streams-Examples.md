Parse triples from file triples.nt and forward them to the graph.

    var parser = new N3Parser(fs.createReadStream('triples.nt'))
    var graph = new Graph()

    var stream = parser.match()

    stream.once('end', function () {
      console.log('done')
    })

    graph.import(stream)

Parse triples from file triples.nt and forward only the triples matching the sp pattern to the graph.

    var parser = new N3Parser(fs.createReadStream('triples.nt'))
    var graph = new Graph()

    var stream = parser.match(
      rdf.iri('http://example.org/subject'),
      rdf.iri('http://example.org/predicate'))

    stream.once('end', function () {
      console.log('done')
    })

    graph.import(stream)

Write triples to triples.nt file

    var serializer = new N3Serializer(fs.createWriteStream('triples.nt'))
    var graph = new Graph(/* quads .... */)

    serializer.import(graph.match())
