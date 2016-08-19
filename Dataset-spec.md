##### Context
During a discussion of the Stream `.match()` method being asynchronous, the question came up about what to do with synchronous querying use cases (such as filter/matching using an in-memory store). @bergos suggested that this is what Datasets were intended for, and that we should create a Wiki page to document a potential spec and gauge community interest.

See also:
* [rdf-ext's SimpleDataset](https://github.com/rdf-ext/rdf-dataset-simple),
* which is itself based on on the [v0.3.x Graph API](https://github.com/rdf-ext/documentation/wiki/API-0.3.x#graphoptional-arraygraph-other)

## Dataset API

### Properties

- `number .length` Number of quads in the dataset. (Similar to `Array.length`) 

### Methods

- `Dataset add(Quad quad)` adds a given quad to the dataset, returns itself.