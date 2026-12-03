VECTOR SEARCH
We previously covered lexical/text search, where the model uses teh exact query as it is when performing a lookup. In this section, a more intense system is employed where the meaning of words is also considered in a query as opposed to relying on exact matches, a system considered by text search. This happens in two stages:
    a) Offline indexing - The documents are converted to vectors and stored in an index
    b) Online querying - The query is converted to a vector and the document vectors in close similarity are selected

You might be wondering which metric is applied when tranforming either the search or the documents into vector form. An embedding model does the job. It's a neural network trained to capture meaning so that texts similar in meaning land on similar vectors. Distance metrics are then used to measure how close two vectors are. The most common one is cosine similarity.
 

Cosine similarity measures the angle between two vectors:
    - Vectors pointing in the same direction: similarity close to 1 (similar)
    - Vectors at right angles: similarity close to 0 (unrelated)
    - Vectors pointing in opposite directions: similarity close to -1 (opposite meaning)
    - The larger the cosine similarity, the more similar the two texts are in meaning.

word2vec
sentence transformers
The all-MiniLM-L6-v2 model outputs normalized vectors - vectors with unit length. When both vectors are normalized, the dot product equals cosine similarity. That's why the model documentation says it "uses cosine similarity."

Cosine similarity measures the angle between two vectors, ignoring their length:

1.0 = same direction (similar)
0.0 = perpendicular (unrelated)
-1.0 = opposite direction (opposite meaning)
Formally, if theta is the angle between two vectors, cosine similarity is cos(theta):

cos(0) = 1 - vectors point in the same direction
cos(90) = 0 - vectors are perpendicular
cos(180) = -1 - vectors point in opposite directions
Because our vectors are normalized, the dot product gives us cosine similarity directly. This is why we can use v1.dot(dv) to compare texts.

In practice, we rarely get cosine similarity below 0. The embedding model maps text to a region of the vector space where most vectors have positive components. There's no concept of "opposite meaning" that maps to a vector pointing the other way.