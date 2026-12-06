## Partitioning Clustering

> [!IMPORTANT] Definition
> A Cluster is a collection of data objects that are:
> - ==Similar== to one another within the same cluster
> - ==Dissimilar== to objects across other clusters

> [!NOTE] Other names
>  - Unsupervised learning
>  - Learning without a teacher
>  - Numerical taxonomy
>  - Typology
>  - Partition

> [!NOTE] Uses
> - Standalone tool to get insight into data distribution
> - Preprocessing step for other algorithms

## Clustering process

1. Feature selection
2. Proximity measure
3. Clustering criterion
4. Clustering algorithms
5. Validation of the results
6. Interpretation of results

> [!IMPORTANT]
> Standardize data before clustering (most of the time)
> - Sometimes unequal weights for an attribute is required

### Difficulties with clustering

- Subjectivity
- Different choices of features, distance measures, and algorithms give different results
- Application-dependent

## Dissimilarity

- Similarity can be used as distance measure
    - Minowski distance
    - Euclidian distance
    - Manhattan distance
- For binary data, can use:
    - Simple matching coefficient (symmetric)
    - Jaccard coefficient (assymetric)
- For ordinal data either:
    - Treat as continuous
    - If labeled, i.e. (F, E, D, C, B, A), turn into numerical like (1, 2, 3, 4, 5, 6) and then treat as continuous
- Mixture data - use weighted formula to combine effects of different distance measures
### K-Means

1. Choose number of clusters $k$
2. Randomly choose $k$ points as centroids
3. Assign remaining points to cluster with closest centroid
4. Calculate new center for each cluster
5. Repeat 3-5 until clusters no change in centers

#### Weakness

- Need to specify number of clusters in advance
- Sensitive to noise points and outliers
    - Can use k-Meanoids, uses the most centrally located object in cluster instead of mean value of objects in cluster
- Not suitable for non-circular clusters

### DB-Scan

- Two parameters:
    - Eps: Maximum radius of the neighborhood
    - MinPts (min samples): Minimum number of points in an Eps-neighborhood of that point
- *Directly density-reachable*: A point $p$ is directly density-reachable from a point $q$ w.r.t. *Eps, MinPts* if:
    - $p$ belongs to $N_{Eps}(q)$
    - Core point condition: $|N_{Eps}(q)| \leq MinPts$

![[Pasted image 20261205174442.png|400]]
> [!NOTE] Density-reachable
> ![[Pasted image 20261205174543.png|300]]
> Chain of points $q$ to $p$ that are each directly density-reachable

> [!NOTE] Density-connected
> ![[Pasted image 20261205174731.png|300]]
> $p$ is density-connected to $q$ if there is a point $o$ such that both $p$ and $q$ are density-reachable from $o$

#### Algorithm

1. Select arbitrary point $p$
2. Retrieve all points density-reachable from $p$
    - If $p$ is a core point, a cluster is formed
    - If $p$ is a border point, no points are density-reachable from $p$ and DBSCAN visits the next point in the database
3. Repeat process until all points have been processed

#### Pros

- Resistant to noise
- Can identify noisy data objects
- Can identify clusters of various shapes and sizes (with optimal Eps and MinPts)

#### Cons

- No automatic way for determining best Eps and MinPts
- Uses global constants for Eps and MinPts
- Centre-based density measure problematic for high-dimensionality datasets
## Hierarchical Clustering

- Use distance measure as clustering criteria
- Does not require number of clusters as input, but needs a stopping criteria

> [!NOTE] Distance measures
> - Single link: Smallest distance between points
> - Complete link: Largest distance between points
> - Average link: Average distance between points
> - Centroid: Distance between centroids

- Single-linkage sensitive to noise and outliers
    - Can find irregular shaped clusters
- Complete-linkage less susceptible to noise and outliers
    - Tends to break large clusters
    - Prefers spherical clusters
### Top-Down (Divisive)

- Split clusters

### Bottom-Up (Agglomerative)

- Uses single-link method and dissimilarity matrix
- Merges nodes with least dissimilarity
- Generally faster than divisive

### Visualization with Dendrogram

![[Pasted image 20261205173903.png]]
- A clustering of data is obtained by cutting the dendrogram at the desired level
    - Each connected component forms a cluters
- Minimize WCSS (Within Cluster Sum of Squares)
