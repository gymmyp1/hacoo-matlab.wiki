Because I've tried several different table structures.

dev: hash table is a cell array nbuckets long. index and value pairs are stored in rows within each bucket. Indexes and values are contained in their own cell arrays. Indexes are stored explicitly.

(***working branch***) dev-2: similar to dev: table is a vector of cell arrays, store indexes and values as idx1,idx2...idxn val in matrix

struct ver: branched from dev-2, but restructuring the htensor class to be a struct, similar to Tensor Toolbox.

morton-version: hash table is a cell array nbuckets long. indexes and values are stored in a matrix inside a bucket cell as [morton encoding value].

parallel_arrays: hash table stores individual index parts in a cell array, one for each mode. Problem is table could grow extremely large if chain grows too long. Ran into requesting 4 GB for a nbuckets x 64 matrix.

morton matrix: hash table stores indexes in one large matrix, [morton encoding value]. Problem is table could grow extremely large.
