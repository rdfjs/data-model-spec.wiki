##### Context
During a discussion of the Stream `.match()` method being asynchronous, the question came up about what to do with synchronous querying use cases (such as filter/matching using an in-memory store). @bergos suggested that this is what DataSets were intended for, and that we should create a Wiki page to document a potential spec and gauge community interest.

## DataSet

See also:
* [rdf-ext's SimpleDataset](https://github.com/rdf-ext/rdf-ext/blob/v1/lib/simple-dataset.js),
* which is itself based on on the [v0.3.x Graph API](https://github.com/rdf-ext/documentation/wiki/API-0.3.x#graphoptional-arraygraph-other)