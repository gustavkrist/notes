---
id: "Data Warehousing"
aliases: []
tags: []
---

- Constructed by integrating multiple heterogeneous data sources
  - Relational DBs, flat files, transaction records, etc.
- Data cleaning and data integration techniques are applied
  - Ensure consistency in naming conventions, encoding structures, attribute measures, etc. among different data sources
  - When data is moved to the warehouse, it is converted

## Database vs Data Warehouse

- Databases are for data storage, Data Warehouses are for data analytics.
- Databases
  - A structured set of data
    - Structured for efficient operational processes (OLTP)
  - Data from homogeneous sources
  - ETL (Extract, Transform, Load) is relatively easy and typically real-time
  - ER modeling
  - Normalized
- Data Warehouses
  - Data warehouses aim to allow transforming data for analysis
  - Doesn't matter if there are duplicates
  - Data from heterogeneous sources
  - A structured set of data
    - Structured for efficient queries and analysis (OLAP)
  - ETL is complex and typically batch
  - Dimensional modeling (dimensions and fact tables)
  - Denormalized

![[Pasted image 20261110162255.png]]

- Database is many small interconnected tables for storage
- Data Warehouse has one big table, connected to dimensional tables (one of them time)

| Database                                           | Data Warehouse                   |
| ---                                                | ---                              |
| Type of data is relational or object-oriented data | Heterogenous data types          |
| Entity-Relationship schema                         | Star or snowflake schema         |
| Two dimensional data                               | Multi dimensional data           |
| Small(in GB)                                       | Large(in TB)                     |
| Current data                                       | Historical data                  |
| Optimised for transactions                         | Optimised for complex queries    |
| Data access type is mostly updates                 | Data access type is mostly reads |
| Data usage is repetitive and predictable           | Data usage is ad hoc and random  |
| Large number of users                              | Small number of users            |


## OLTP vs OLAP

| | OLTP | OLAP |
| --- | --- | --- |
| users | clerk, IT professional | knowledge worker |
| function | day to day operations | decision support |
| DB design | application-oriented | subject-oriented |
| data | current, up-to-date detailed, flat relational isolated | historical,summarized,multidimensional integrated,consolidated |
| usage | repetitive | ad-hoc |
| access | read/write index/hash on prim. key | lots of scans |
| unit of work | short,simple transaction | complex query |
| records# accessed | tens | millions |
| users# | thousands | hundreds |
| DB size | 100MB-GB | 100GB-TB |
| metric | transaction throughput | query throughput,response |

## Data Warehouse Multi-Tiered Architecture

![[Pasted image 20261110163211.png]]

## Key Types

- Business Key - unique identifier with a business meaning
  - Can contain personally identifiable information, not preferred
- Candidate key - Combination of fields that can uniquely identify a record
- Primary key - One candidate key selected as the table PK
- Alternate key - Rest of the candidate keys
- Composite/compound key - Combination of two or more fields that can uniquely identify a record
- Surrogate key - Kind of candidate key, typically auto-generated with no business meaning
- Foreign key - Refers to PK in another table

## William Inmon Definition

- Defines Data Warehouse as a <u>subject-oriented, integrated, time-variant, and nonvolatile</u> collection of data in support of management's decision-making process
- Subject oriented
  - Organized around major subjects, i.e. customer, product, sales
  - Focusing on the modeling and analysis for decision makers, not for daily operations
  - Provide a simple and concise view around particular subject issues by excluding non-useful data
- Integrated
  - Constructed by integrating multiple heterogeneous data sources
    - Relational DBs, flat files, transaction records, etc.
  - Data cleaning and data integration techniques are applied
    - Ensure consistency in naming conventions, encoding structures, attribute measures, etc. among different data sources
    - When data is moved to the warehouse, it is converted
- Non-volatile
  - Physically separate store of data transformed from the other sources
  - Operational update of data does not occur in the data warehouse environment
    - No transaction processing, recovery, concurrency control required
    - Requires only two operations:
      - Initial loading of data
      - Access of data

### Creation of data warehouse

- Top-down construction
- Subject-by-subject area basis
- Data warehouse can start with data from the online store
- Other subject areas can be added on-demand
- POS data can be added later if deemed necessary
- First data warehouse -> later data marts

![[Pasted image 20261110165000.png]]

## Kimball Definition

- Bottom-up definition of data warehousing
- Constitutes of multiple data marts
  - Data marts are for departments in the organization
- Data warehouse is a conformed dimension of the data marts
- First data marts -> combined way -> data warehouse

![[Pasted image 20261110164946.png]]

## DW Models

- Enterprice Warehouse
  - Collects all information about subjects spanning whole organization
- Data Mart
  - Subset of corporate wide data that is of value to specific group of users
  - Scope confined to specific, selected group, i.e. marketing data mart
- Virtual Warehouse
  - Set of views over operational databases
  - Only some of the possible summary views may be materialized

## ETL (Extraction, Transformation, Loading)

- Data is:
  - Extracted from OLTP database
  - Transformed to match the data warehouse schema
  - Loaded into the data warehouse database
- Requires periodic warehouse update/refresh - monthly/daily/hourly
- Transformation is main step where ETL adds value
  - Changes data and provides guidance whether data can be used for intended purpose
  - Performed in staging area
- Loading physically designed to have minimal set of components
  - Design surrogate keys to replace business keys
  - De-normalized flat fact tables
  - Fact tables should have FK to all related dimensions
  - All attributes in a dimension must take on unique value for each dimension PK

### Metadata

- Data defining warehouse objects. Stores:
  - Description of structure of data warehouse
    - schema, view, dimensions, hierarchies, derived data definition, data mart locations and contents
  - Operational meta-data
    - Data lineage, currency of data (active/archived/purged), monitoring information
  - Algorithms used for summarization
  - Mapping from operational environment to data warehouse
  - Data related to system performance
  - Business data

## Dimensional Modeling

- Local design approach to structure the business dimensions and the metrics that are analysed along these dimensions
- Generates a structure with business dimensions and metrics (facts) (star schema)

### Fact & Dimension Tables

- Dimension tables:
  - Dimensions provide the "who, what, where, when, why, and how" context surrounding a business process event
  - Business entities
  - Contains descriptive attributes (typically textual)
  - `product (product_name, brand, type)` or `time (day, week, month, quarter, year)`
- Fact table:
  - Facts are the measurements/metrics from a business process event
  - Contains **measures** (such as prices) and keys to each of the related dimension tables

![[Pasted image 20261111000023.png]]


| Fact table               | Dimensional table      |
| ---                      | ---                    |
| Quantitative measurement | Descriptive attributes |
| Foreign key              | Surrogate key          |
| More records             | Less records           |
| Less attributes          | More attributes        |
| Grows vertically         | Grows horizontally     |
| Created later            | Created first          |
| Less number of tables    | More number of tables  |
| Longer key               | Shorter key            |


### ER Diagram & DM Diagram

| ER Modelling                        | Dimensional Modelling                   |
| ---                                 | ---                                     |
| Support OLTP                        | Support OLAP                            |
| Normalised                          | Denormalised                            |
| Removes redundancy                  | Allows redundancy                       |
| A view of data from data processing | A view of data from business processing |
| Current data                        | Historical data                         |
| Many operational users              | Small managerial users                  |
| MB to GB                            | GB to TB even PB                        |
| Volatile                            | Non-volatile                            |


#### Snowflake Schema

- Dimension tables can have additional foreign keys to other tables

![[Pasted image 20261111001836.png]]

##### Star vs Snowflake Schema

| Star schema                            | Snowflake schema                       |
| ---                                    | ---                                    |
| Simple                                 | Complex                                |
| Denormalised                           | Normalised                             |
| One join to fetch the data             | Many joins to fetch the data           |
| Faster response time                   | Slower response time                   |
| Redundant data                         | No redundancy                          |
| Top down approach                      | Bottom up approach                     |
| One dimension table for each dimension | More than one table for each dimension |
| Easy to understand                     | Less easy to understand                |


#### Fact Constellation

![[Pasted image 20261111002036.png]]

### Fact Table Techniques

- Numeric measures in fact table fall into:
  - Fully additive (summed across any of the dimensions)
  - Semi-additive (Can be summed across some dims but not all)
  - Non-additive (i.e. ratios)

### Aggregate Fact Table

- Pre-calculated summaries from the most granular fact table in order to efficiently answer queries

### Dimension Table Techniques

- Dimensions are relatively wide but shallow compared to fact tables
- Thus, in fact tables, we need to minimize the number of reads for rows (records) whilst in dimension tables, we need to minimize the number of reads for attributes (columns)
- There are many different types of dimensions for this purpose.

## Data Cube

### Base Cuboid & Apex Cuboid

- n-D base cube is called a base cuboid
- Top most 0-D cuboid, which holds the highest level of summarization, is called the apex cuboid
- Lattice of cuboids forms a data cube

![[Pasted image 20261111232706.png]]

- going up - roll up
- going down - drill down

![[Pasted image 20261111233340.png]]

![[Pasted image 20261111233352.png]]

### OLAP Operations

- Roll-up (drill-up) - Summarize data
  - *climb up hierarchy or reduce dimension*
- Drill-down (roll down) - Reverse of roll-up
  - *from higher level summary to lower level summary, or introducing new dimensions*
- Slice and dice - Project and select
- Pivot (rotate) - Reorient the cube, visualization, 3D to series of 2D planes
- Drill across - Involving (across) more than one fact table
- Drill through - Through the bottom table ot cube to its back-end relational tables (using SQL)

![[Pasted image 20261111233658.png]]

### Data Cube Computation

$$
T = \sum^{n}_{i=1} (L_{i} + 1)
$$

- ^ Number of cuboids in an n-dimensional cube with L levels
- Materialization (pre-computation) of data cube
  - Variants:
    - Full materialization: Materialize ***every*** cuboid
    - No materialization
    - Partial materialization: Materialize some cuboids
  - Select which cuboids to materialize based on:
    - Size
    - Sharing
    - Access frequency
    - Etc.
  - Determine which materialized cuboid(s) should be selected for a given OLAP operation
    - Let the query to be processed be on { brand, province_or_state } with the condition "year = 2004" and there are 4 materialized cuboids available:
      1) {year, item_name, city}
      2) {year, brand, country}
      3) {year, brand, province_or_state}
      4) {item_name, province_or_state} where year = 2004
      Which should be selected to process the query?

## Indexing OLAP: Bitmap Index

- Index on a particular column
- Each value in column has a bit vector (bit-operations are fast)
- Length of bit vector = # of records in base table
- i-th bit is set if the i-th row of the base table has the value for the indexed column
- Not suitable for high cardinality domains

  Base Table                      Index on Region                         Index on type
| Cust | Region  | Type   |     | RecID | Asia | Europe | America |     | RecID | Retail | Dealer |
| ---  | ---     | ---    | --- | ---   | ---  | ---    | ---     | --- | ---   | ---    | ---    |
| C1   | Asia    | Retail |     | 1     | 1    | 0      | 0       |     | 1     | 1      | 0      |
| C2   | Europe  | Dealer |     | 2     | 0    | 1      | 0       |     | 2     | 0      | 1      |
| C3   | Asia    | Dealer |     | 3     | 1    | 0      | 0       |     | 3     | 0      | 1      |
| C4   | America | Retail |     | 4     | 0    | 0      | 1       |     | 4     | 1      | 0      |
| C5   | Europe  | Dealer |     | 5     | 0    | 1      | 0       |     | 5     | 0      | 1      |

- Easy to i.e. sum number of customers in Asia

![[Pasted image 20261111234939.png]]

### Using Bit Vectors

Easy for AND queries

> [!example]
> Query: Get people with age = 20 and name = "fred"
>
> - List for age = 20:      1101100000
> - List for name = "fred": 0100000001
> - Answer is bitwise AND:  0100000000

- Good if domain cardinality is small
- Bit vectors can easily be compressed

## Indexing OLAP: Join Indices

- Join index: JI(R-id, S-id) where R (R-id, ... ) $ \triangleright\triangleleft $ S (S-id,...)
- Traditional indices map values to a list of record ids
  - Materializes relational join in JI file and speeds up relational join
- In data warehouse, join index relates the values of the dimensions of a star schema to rows in the fact table
  - E.g. fact table: *Sales* and two dimensions *city* and *product*
    - A join index on *city* maintains for each distinct city a list of R-IDs of the tuples recording the Sales in the city
  - Join indices can span multiple dimensions

![[Pasted image 20261111235509.png]]
![[Pasted image 20261111235604.png]]

## OLAP Servers

- Relational OLAP (ROLAP)
  - Use relational or extended-relational DBMS to store and manage warehouse data and OLAP middle ware
  - Include optimization of DBMS backend, implementation of aggregation logic, and additional tools and services
  - Greater scalability
- Multidimensional OLAP (MOLAP)
  - Sparse array-based multidimensional storage engine
  - Fast indexing to pre-computed summarized data
  - Based on cuboids
