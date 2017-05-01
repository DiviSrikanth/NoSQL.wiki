**Apache Cassandra is highly scalable, distributed and high-performance NoSQL database. Cassandra is designed to handle a huge amount of data.**

Cassandra handles the huge amount of data with its distributed architecture. Data is placed on multiple nodes with more than one replication factor that provides high availability and no single point of failure.

The reason for this kind of Cassandra’s architecture was that the hardware failure can occur at any time. Any node can be down. In case of failure data stored in another node can be used. Hence, Cassandra is designed with its distributed architecture.

Cassandra stores data on different nodes with a peer to peer distributed fashion architecture.

All the nodes exchange information with each other using Gossip protocol. Gossip is a protocol in Cassandra by which nodes can communicate with each other.

**Features available in Cassandra Database:**
* Massively Scalable Architecture: Cassandra has a masterless design where all nodes are at the same level which provides operational simplicity and easy scale out.
* Masterless Architecture: Data can be written and read on any node.
* Linear Scale Performance: As more nodes are added, the performance of Cassandra increases.
* No Single point of failure: Cassandra replicates data on different nodes that ensures no single point of failure.
* Fault Detection and Recovery: Failed nodes can easily be restored and recovered.
* Flexible and Dynamic Data Model: Supports datatypes with Fast writes and reads.
* Data Protection: Data is protected with commit log design and build in security like backup and restore mechanisms.
* Tunable Data Consistency: Support for strong data consistency across distributed architecture.
* Multi Data Center Replication: Cassandra provides feature to replicate data across multiple data center.
* Data Compression: Cassandra can compress up to 80% data without any overhead.
* Cassandra Query language: Cassandra provides query language that is similar like SQL language. It makes very easy for relational database developers moving from relational database to Cassandra.

**Components in Cassandra**
1. Nodes: The basic component of Cassandra is Node the place where data is stored.
2. Data Center: A collection of nodes are called data center. Many nodes are categorized as a data center.
3. Cluster: The cluster is the collection of many data centers.
4. Commit Log: Every write operation is written to Commit Log. Commit log is used for crash recovery.
5. Mem-table: After data written in Commit log, data is written in Mem-table. Data is written in Mem-table temporarily.
6. SSTable: When Mem-table reaches a certain threshold, data is flushed to an SSTable disk file.

**Data Replication in Cassandra**
Data is replicated to provide backup when storage is down in any of the nodes and assure no single point of failure.
Cassandra places replicated data on different nodes based on two factors: **Replication Strategy** and **Replication Factor**.
The next Replica is determined by Replication Strategy and Total number of Replica on different nodes is determined by Replication Factor. One Replication Factor means there is single copy of the data, while 3 Replication Factor means three copies of data available in three different nodes. For no single point of failure replication factor should be 3.

There are 2 kinds of Replication Strategies: **SimpleStrategy** and **NetworkTopologyStrategy** 
**SimpleStrategy** is used when there is single data center and places the first replica data on the node selected by the partitioner. Then remaining data is placed clock wise direction in the node ring.
**NetworkTopologyStrategy** is used where then are 2 or more data centers. The replicas are stored in each data centers separately in clockwise direction until reaches the first node of another data center.