# Database Management Systems (DBMS) - Complete Topics

## 1. Introduction to DBMS

### 1.1 Database Fundamentals
- **What is a Database?**
  - Data vs information
  - Database characteristics
  - Database applications
- **Database Management System**
  - DBMS definition
  - DBMS vs file system
  - Advantages of DBMS
  - DBMS components

### 1.2 Database System Architecture
- **Three-Schema Architecture**
  - External schema
  - Conceptual schema
  - Internal schema
- **Data Independence**
  - Logical data independence
  - Physical data independence

## 2. Data Models

### 2.1 Conceptual Data Models
- **Entity-Relationship (ER) Model**
  - Entities and attributes
  - Relationships
  - ER diagrams
  - Enhanced ER model
- **Object-Oriented Data Model**
- **Semantic Data Model**

### 2.2 Logical Data Models
- **Hierarchical Model**
  - Tree structure
  - Advantages and disadvantages
- **Network Model**
  - Graph structure
  - CODASYL model
- **Relational Model**
  - Relations and tuples
  - Relational algebra
  - Relational calculus

### 2.3 Physical Data Models
- **Storage structures**
- **Access methods**
- **Indexing techniques**

## 3. Relational Database Design

### 3.1 Relational Model Concepts
- **Relations, Tuples, and Attributes**
- **Domain and Schema**
- **Keys**
  - Super key
  - Candidate key
  - Primary key
  - Foreign key
  - Composite key
- **Integrity Constraints**
  - Entity integrity
  - Referential integrity
  - Domain integrity

### 3.2 Relational Algebra
- **Basic Operations**
  - Selection (σ)
  - Projection (π)
  - Union (∪)
  - Set difference (-)
  - Cartesian product (×)
  - Rename (ρ)
- **Additional Operations**
  - Intersection (∩)
  - Join operations
  - Division (÷)

### 3.3 Relational Calculus
- **Tuple Relational Calculus**
- **Domain Relational Calculus**
- **Equivalence with Relational Algebra**

## 4. Database Normalization

### 4.1 Functional Dependencies
- **Definition and Properties**
- **Armstrong's Axioms**
- **Closure of Functional Dependencies**
- **Minimal Cover**

### 4.2 Normal Forms
- **First Normal Form (1NF)**
  - Atomic values
  - Elimination of repeating groups
- **Second Normal Form (2NF)**
  - Full functional dependency
  - Elimination of partial dependencies
- **Third Normal Form (3NF)**
  - Transitive dependency elimination
- **Boyce-Codd Normal Form (BCNF)**
  - Stronger version of 3NF
- **Fourth Normal Form (4NF)**
  - Multi-valued dependencies
- **Fifth Normal Form (5NF)**
  - Join dependencies

### 4.3 Denormalization
- **When to denormalize**
- **Trade-offs**
- **Performance considerations**

## 5. SQL (Structured Query Language)

### 5.1 SQL Basics
- **SQL Components**
  - DDL (Data Definition Language)
  - DML (Data Manipulation Language)
  - DCL (Data Control Language)
  - TCL (Transaction Control Language)
- **Data Types**
  - Numeric types
  - String types
  - Date and time types
  - Boolean type

### 5.2 DDL Commands
- **CREATE Statements**
  - CREATE DATABASE
  - CREATE TABLE
  - CREATE INDEX
  - CREATE VIEW
- **ALTER Statements**
  - ALTER TABLE
  - ALTER INDEX
- **DROP Statements**
  - DROP TABLE
  - DROP INDEX
  - DROP VIEW

### 5.3 DML Commands
- **SELECT Statement**
  - Basic SELECT
  - WHERE clause
  - ORDER BY clause
  - GROUP BY clause
  - HAVING clause
- **INSERT Statement**
  - Single row insert
  - Multiple row insert
  - INSERT with SELECT
- **UPDATE Statement**
  - Single table update
  - Multi-table update
- **DELETE Statement**
  - DELETE with WHERE
  - TRUNCATE vs DELETE

### 5.4 Advanced SQL
- **Joins**
  - Inner join
  - Left outer join
  - Right outer join
  - Full outer join
  - Cross join
  - Self join
- **Subqueries**
  - Scalar subqueries
  - Row subqueries
  - Table subqueries
  - Correlated subqueries
- **Set Operations**
  - UNION
  - INTERSECT
  - EXCEPT/MINUS
- **Window Functions**
  - ROW_NUMBER()
  - RANK()
  - DENSE_RANK()
  - LAG() and LEAD()
- **Common Table Expressions (CTE)**
- **Stored Procedures and Functions**
- **Triggers**

## 6. Transaction Management

### 6.1 Transaction Concepts
- **ACID Properties**
  - Atomicity
  - Consistency
  - Isolation
  - Durability
- **Transaction States**
  - Active
  - Partially committed
  - Committed
  - Failed
  - Aborted

### 6.2 Concurrency Control
- **Problems with Concurrent Execution**
  - Lost update problem
  - Dirty read problem
  - Unrepeatable read problem
  - Phantom read problem
- **Locking Mechanisms**
  - Shared locks
  - Exclusive locks
  - Two-phase locking protocol
  - Deadlock handling
- **Timestamp-based Protocols**
- **Optimistic Concurrency Control**

### 6.3 Recovery Systems
- **Failure Types**
  - Transaction failure
  - System crash
  - Disk failure
- **Recovery Techniques**
  - Log-based recovery
  - Shadow paging
  - Checkpointing
  - ARIES recovery algorithm

## 7. Database Security

### 7.1 Security Issues
- **Threats to Database Security**
- **Security Requirements**
- **Security Policies**

### 7.2 Access Control
- **Discretionary Access Control (DAC)**
- **Mandatory Access Control (MAC)**
- **Role-Based Access Control (RBAC)**
- **SQL Security Features**
  - GRANT and REVOKE
  - Views for security
  - Stored procedures for security

### 7.3 Database Auditing
- **Audit trails**
- **Compliance requirements**
- **Monitoring tools**

## 8. Database Performance and Optimization

### 8.1 Query Optimization
- **Query Processing Steps**
  - Parsing and translation
  - Optimization
  - Evaluation
- **Cost-based Optimization**
- **Rule-based Optimization**
- **Query Execution Plans**

### 8.2 Indexing
- **Types of Indexes**
  - Primary index
  - Secondary index
  - Clustered index
  - Non-clustered index
- **Index Structures**
  - B-tree
  - B+ tree
  - Hash indexes
  - Bitmap indexes
- **Index Selection**
  - When to create indexes
  - Index maintenance overhead

### 8.3 Database Tuning
- **Performance Monitoring**
- **Database Statistics**
- **Query Tuning Techniques**
- **Physical Database Design**

## 9. Advanced Database Concepts

### 9.1 Distributed Databases
- **Distributed Database Architecture**
- **Data Distribution Strategies**
  - Fragmentation
  - Replication
  - Allocation
- **Distributed Query Processing**
- **Distributed Transaction Management**
- **CAP Theorem**

### 9.2 NoSQL Databases
- **Types of NoSQL Databases**
  - Document databases
  - Key-value stores
  - Column-family databases
  - Graph databases
- **NoSQL vs SQL**
- **BASE Properties**
- **Popular NoSQL Systems**
  - MongoDB
  - Cassandra
  - Redis
  - Neo4j

### 9.3 Big Data and Data Warehousing
- **Data Warehouse Concepts**
  - OLTP vs OLAP
  - Star schema
  - Snowflake schema
  - Fact and dimension tables
- **ETL Processes**
- **Data Mining**
- **Big Data Technologies**
  - Hadoop ecosystem
  - Spark
  - MapReduce

## 10. Emerging Trends
- **Cloud Databases**
- **In-Memory Databases**
- **Blockchain and Databases**
- **AI/ML Integration with Databases**
- **Graph Databases**
- **Time-Series Databases**

## 11. Interview-Specific Topics
- **Database vs Data Warehouse**
- **Clustered vs Non-clustered Index**
- **Database Connection Pooling**
- **Sharding vs Partitioning**
- **Database Replication strategies**
- **SQL Injection prevention**
- **Database backup strategies**
- **Isolation levels in detail**
- **Stored Procedures vs Functions**
- **Database design best practices**
- **Performance tuning techniques**
- **Data modeling interview questions**