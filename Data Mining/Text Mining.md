> [!IMPORTANT] Definition
> Finding **interesting** *(non-trivial, hidden, previously unknown, and potentially useful)* regularities/patterns/trends/associations from large textual data

- Text mining uses:
    - NLP preprocessing
    - Semi-structured/unstructured data
    - Textual data
    - High dimensional data
    - Cosine similarity measure
- Difficulties:
    - High dimensionality
    - Difficult to model/represent
    - Difficult to pre-process
    - Difficult to visualize

## Text mining process

1. Text preprocessing
    - Stemming synonyms
    - Phrase list generation
    - Removal of stop words
    - Tokenization
    - Term weighting
2. Feature generation
3. Feature selection
4. Text mining
5. Visualization/Interpretation

## Preprocessing

- POS tagging: tag every word with appropriate part of speech
- Stop words: Words that carry no information
- Stemming: Transforming word into normalized form
    - Reduces indexing/vocabulary size
- N-gram representation: Sequence of N consecutive words
- WordNet word relations: Nouns, verbs, adjectives, adverbs connected with each other in graph through relations ![[Pasted image 20261205200500.png|300]]
## Document Vector Representation

### Bag-of-Words

- Sparse high-dimensional vector representation
- Each document vector is a frequency count of words in the document
    - Each index corresponds to a word in the vocabulary
    - Words are unordered

### TF-IDF

- Term Frequency ($tf(t, d)$): Number of occurrences of a term $t$ in a document $d$
    - Signifies importance of term $t$ in document $d$
- Inverse Document Frequency ($idf(t, D)$): Log of ratio of number of documents $D$ to those that contain the term $t$
    - Indicates whether term $t$ is **common or rare** across all documents in the corpus
    - Common terms convey less information
    - Term is important if it appears in fewer documents
- $\operatorname{TF-IDF} = tf(t,d) \cdot idf(t,D) = tf(t,d) \cdot \log\left( \frac{N}{df(w,D)} \right)$
    - Relative importance of $t$ in the document
    - Higher TF-IDF is more discriminative

## Document similarity

- Use cosine similarity
    - Map each document into an n-dimensional vector (n: the number of words)
    - Measure the cosine of two vectors
    - Returns 1 for exact same documents, 0 for two totally unrelated documents