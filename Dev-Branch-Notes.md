Because I've tried several different table structures.

dev: hash table is a cell array nbuckets long. indexes are stored explicitly.

morton-version: hash table is a cell array nbuckets long. indexes and values are stored in a matrix inside a bucket cell as [morton encoding value].

parallel_arrays: hash table stores individual index parts in a cell array, one for each mode. Problem is table could grow extremely large if chain grows too long. Ran into requesting 4 GB for a nbuckets x 64 matrix.

morton matrix: hash table stores indexes in one large matrix, [morton encoding value]. Problem is table could grow extremely large.
