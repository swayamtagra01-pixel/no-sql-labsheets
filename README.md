# no-sql-labsheets
labsheet2
1. RDBMS (MySQL) vs. NoSQL Document Model (MongoDB)
MySQL (Student table):CREATE DATABASE IF NOT EXISTS Lab1DB;
USE Lab1DB;

CREATE TABLE Student (
    Student_ID INT PRIMARY KEY,
    Name VARCHAR(100) NOT NULL,
    Course VARCHAR(50) NOT NULL,
    Semester INT NOT NULL,
    Marks DECIMAL(5,2) NOT NULL
);

INSERT INTO Student (Student_ID, Name, Course, Semester, Marks) VALUES
(101, 'Aarav Sharma', 'BCA', 3, 84.50),
(102, 'Priya Verma', 'B.Tech CSE', 5, 91.00),
(103, 'Rohan Gupta', 'BCA', 3, 78.25),
(104, 'Ananya Singh', 'MCA', 1, 88.00),
(105, 'Kabir Joshi', 'B.Sc IT', 4, 74.75);

SELECT * FROM Student;
MongoDB (Students collection):
use Lab1DB;

db.Students.insertMany([
  { Student_ID: 101, Name: "Aarav Sharma", Course: "BCA", Semester: 3, Marks: 84.50 },
  { Student_ID: 102, Name: "Priya Verma", Course: "B.Tech CSE", Semester: 5, Marks: 91.00 },
  { Student_ID: 103, Name: "Rohan Gupta", Course: "BCA", Semester: 3, Marks: 78.25 },
  { Student_ID: 104, Name: "Ananya Singh", Course: "MCA", Semester: 1, Marks: 88.00 },
  { Student_ID: 105, Name: "Kabir Joshi", Course: "B.Sc IT", Semester: 4, Marks: 74.75 }
]);

db.Students.find().pretty();
2. MongoDB CollegeDB — Students Collection
use CollegeDB;

// Insert at least five student documents
db.Students.insertMany([
  { Student_ID: 1, Name: "Aarav Sharma", Course: "BCA", Semester: 3, Marks: 82 },
  { Student_ID: 2, Name: "Neha Rawat", Course: "BCA", Semester: 3, Marks: 89 },
  { Student_ID: 3, Name: "Vikram Negi", Course: "B.Tech", Semester: 5, Marks: 76 },
  { Student_ID: 4, Name: "Pooja Chauhan", Course: "MCA", Semester: 1, Marks: 91 },
  { Student_ID: 5, Name: "Siddharth Pant", Course: "B.Tech", Semester: 5, Marks: 85 }
]);

// 1. Display all documents
db.Students.find().pretty();

// 2. Find students from a particular course (e.g., "BCA")
db.Students.find({ Course: "BCA" }).pretty();

// 3. Update marks of a student (e.g., Student_ID: 3)
db.Students.updateOne(
  { Student_ID: 3 },
  { $set: { Marks: 81 } }
);

// 4. Delete one student (e.g., Student_ID: 5)
db.Students.deleteOne({ Student_ID: 5 });

// 5. Count the total number of students
db.Students.countDocuments();
3.MongoDB Orders Collection with Embedded Customer & Items Array
use ShopDB;

// 1. Insert at least five orders
db.Orders.insertMany([
  {
    Order_ID: "ORD101",
    Customer: { Customer_ID: "C01", Name: "Riya Malhotra", City: "Roorkee" },
    Products: [
      { Product_ID: "P1", Name: "Mechanical Keyboard", Qty: 1, Price: 3200 },
      { Product_ID: "P2", Name: "Wireless Mouse", Qty: 2, Price: 800 }
    ]
  },
  {
    Order_ID: "ORD102",
    Customer: { Customer_ID: "C02", Name: "Aman Tyagi", City: "Dehradun" },
    Products: [
      { Product_ID: "P3", Name: "USB-C Hub", Qty: 1, Price: 1500 }
    ]
  },
  {
    Order_ID: "ORD103",
    Customer: { Customer_ID: "C01", Name: "Riya Malhotra", City: "Roorkee" },
    Products: [
      { Product_ID: "P4", Name: "Monitor Stand", Qty: 1, Price: 2200 },
      { Product_ID: "P5", Name: "Desk Mat", Qty: 1, Price: 600 }
    ]
  },
  {
    Order_ID: "ORD104",
    Customer: { Customer_ID: "C03", Name: "Karan Mehta", City: "Haridwar" },
    Products: [
      { Product_ID: "P1", Name: "Mechanical Keyboard", Qty: 2, Price: 3200 }
    ]
  },
  {
    Order_ID: "ORD105",
    Customer: { Customer_ID: "C04", Name: "Sneha Kapoor", City: "Noida" },
    Products: [
      { Product_ID: "P6", Name: "Webcam HD", Qty: 1, Price: 2800 },
      { Product_ID: "P2", Name: "Wireless Mouse", Qty: 1, Price: 800 }
    ]
  }
]);

// 2. Display orders of a particular customer (e.g., "Riya Malhotra")
db.Orders.find({ "Customer.Name": "Riya Malhotra" }).pretty();

// 3. Update the quantity of a product (e.g., P2 in ORD101 to Qty: 3)
db.Orders.updateOne(
  { Order_ID: "ORD101", "Products.Product_ID": "P2" },
  { $set: { "Products.$.Qty": 3 } }
);

// 4. Calculate the total order amount using aggregation
db.Orders.aggregate([
  { $unwind: "$Products" },
  {
    $group: {
      _id: "$Order_ID",
      CustomerName: { $first: "$Customer.Name" },
      TotalAmount: { $sum: { $multiply: ["$Products.Qty", "$Products.Price"] } }
    }
  }
]);

// 5. Display orders above a specified amount (e.g., > 4000)
db.Orders.aggregate([
  { $unwind: "$Products" },
  {
    $group: {
      _id: "$Order_ID",
      CustomerName: { $first: "$Customer.Name" },
      TotalAmount: { $sum: { $multiply: ["$Products.Qty", "$Products.Price"] } }
    }
  },
  { $match: { TotalAmount: { $gt: 4000 } } }
]);
4. Key-Value Store (Redis) — Student Information System
# 1 & 2. Store student ID as key and student name as value (at least 5 students)
SET student:1001 "Aarav Sharma"
SET student:1002 "Priya Verma"
SET student:1003 "Rohan Gupta"
SET student:1004 "Ananya Singh"
SET student:1005 "Kabir Joshi"

# 3. Retrieve a student using the key
GET student:1002

# 4. Update a student's value
SET student:1003 "Rohan Kumar Gupta"
GET student:1003

# 5. Delete a student
DEL student:1005

# 6. Display all available keys
KEYS student:*
5. Apache Cassandra — CollegeDB Keyspace & Students Table
CREATE KEYSPACE IF NOT EXISTS CollegeDB
WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 1};

USE CollegeDB;

CREATE TABLE IF NOT EXISTS Students (
    Student_ID int PRIMARY KEY,
    Name text,
    Course text,
    Semester int,
    Marks float
);

-- 1. Insert at least five records
INSERT INTO Students (Student_ID, Name, Course, Semester, Marks) VALUES (1, 'Aarav Sharma', 'BCA', 3, 84.5);
INSERT INTO Students (Student_ID, Name, Course, Semester, Marks) VALUES (2, 'Neha Rawat', 'BCA', 3, 90.0);
INSERT INTO Students (Student_ID, Name, Course, Semester, Marks) VALUES (3, 'Vikram Negi', 'B.Tech', 5, 77.5);
INSERT INTO Students (Student_ID, Name, Course, Semester, Marks) VALUES (4, 'Pooja Chauhan', 'MCA', 1, 88.0);
INSERT INTO Students (Student_ID, Name, Course, Semester, Marks) VALUES (5, 'Siddharth Pant', 'B.Tech', 5, 82.0);

-- 2. Display all records
SELECT * FROM Students;

-- 3. Retrieve students from a particular course (create secondary index if querying non-primary column)
CREATE INDEX IF NOT EXISTS idx_course ON Students (Course);
SELECT * FROM Students WHERE Course = 'BCA';

-- 4. Update the marks of a student
UPDATE Students SET Marks = 86.0 WHERE Student_ID = 3;

-- 5. Delete a student record
DELETE FROM Students WHERE Student_ID = 5;
6. HBase — Students Table with personal and academic Column Families
# Create table with column families personal and academic
create 'Students', 'personal', 'academic'

# 1. Insert at least five student records (row keys: stu1 .. stu5)
put 'Students', 'stu1', 'personal:name', 'Aarav Sharma'
put 'Students', 'stu1', 'academic:course', 'BCA'
put 'Students', 'stu1', 'academic:semester', '3'
put 'Students', 'stu1', 'academic:marks', '84.5'

put 'Students', 'stu2', 'personal:name', 'Neha Rawat'
put 'Students', 'stu2', 'academic:course', 'BCA'
put 'Students', 'stu2', 'academic:semester', '3'
put 'Students', 'stu2', 'academic:marks', '90.0'

put 'Students', 'stu3', 'personal:name', 'Vikram Negi'
put 'Students', 'stu3', 'academic:course', 'B.Tech'
put 'Students', 'stu3', 'academic:semester', '5'
put 'Students', 'stu3', 'academic:marks', '77.5'

put 'Students', 'stu4', 'personal:name', 'Pooja Chauhan'
put 'Students', 'stu4', 'academic:course', 'MCA'
put 'Students', 'stu4', 'academic:semester', '1'
put 'Students', 'stu4', 'academic:marks', '88.0'

put 'Students', 'stu5', 'personal:name', 'Siddharth Pant'
put 'Students', 'stu5', 'academic:course', 'B.Tech'
put 'Students', 'stu5', 'academic:semester', '5'
put 'Students', 'stu5', 'academic:marks', '82.0'

# 2. Retrieve a particular student's details
get 'Students', 'stu2'

# 3. Update student information
put 'Students', 'stu3', 'academic:marks', '81.0'

# 4. Display all records
scan 'Students'

# 5. Delete a student record
deleteall 'Students', 'stu5'
7. Neo4j — Student–Course Graph with Cypher
// 1. Create at least five students and three courses with ENROLLED_IN relationships
CREATE
  (s1:Student {id: "S1", name: "Aarav Sharma"}),
  (s2:Student {id: "S2", name: "Neha Rawat"}),
  (s3:Student {id: "S3", name: "Vikram Negi"}),
  (s4:Student {id: "S4", name: "Pooja Chauhan"}),
  (s5:Student {id: "S5", name: "Siddharth Pant"}),
  (c1:Course {code: "CS101", title: "NoSQL Databases"}),
  (c2:Course {code: "CS102", title: "Python Programming"}),
  (c3:Course {code: "CS103", title: "Data Structures"}),
  (s1)-[:ENROLLED_IN]->(c1),
  (s1)-[:ENROLLED_IN]->(c2),
  (s2)-[:ENROLLED_IN]->(c1),
  (s3)-[:ENROLLED_IN]->(c3),
  (s4)-[:ENROLLED_IN]->(c2),
  (s5)-[:ENROLLED_IN]->(c1);

// 2. Display all students
MATCH (s:Student) RETURN s;

// 3. Find students enrolled in a particular course (e.g., CS101)
MATCH (s:Student)-[:ENROLLED_IN]->(c:Course {code: "CS101"})
RETURN s.id AS Student_ID, s.name AS Name;

// 4. Display all courses taken by a particular student (e.g., S1)
MATCH (s:Student {id: "S1"})-[:ENROLLED_IN]->(c:Course)
RETURN c.code AS Course_Code, c.title AS Title;

// 5. Add and remove a relationship
MATCH (s:Student {id: "S3"}), (c:Course {code: "CS101"})
CREATE (s)-[:ENROLLED_IN]->(c);

MATCH (s:Student {id: "S3"})-[r:ENROLLED_IN]->(c:Course {code: "CS103"})
DELETE r;
8. Comparing MongoDB, Cassandra, and Neo4j
Feature MongoDB Cassandra Neo4j
Data Model Document model (JSON/BSON key-value trees). Wide-column / partition-row model. Labeled property graph (Nodes, Relationships, Properties).
Storage Structure Collections of BSON documents with dynamic fields. Distributed partitions across ring nodes via consistent hashing; SSTables/memtables. Adjacency-list style graph structures optimized for pointer/hop traversal.
Query Method MongoDB Query API / Aggregation Pipeline (MQL). CQL (Cassandra Query Language, SQL-like). Cypher query language (ASCII-art graph pattern matching).
Scalability Horizontal scaling via sharding + replica sets. Linear horizontal write/read scale across peer nodes with tunable consistency. Scales via read replicas/causal clustering and graph partitioning; deep traversals stay fast locally.
Suitable Applications Catalogs, user profiles, content management, flexible JSON APIs. High-volume time-series, IoT ingestion, messaging/event logs. Recommendation engines, fraud detection, social/dependency networks.
9. Single Server Deployment & CRUD (MongoDB)
# 1 & 2. Install/start MongoDB service (Linux / Ubuntu example; on Windows use net start MongoDB or MongoDB Compass/mongosh)
sudo systemctl start mongod
sudo systemctl status mongod

# Connect via mongosh
mongosh

// 3. Create database and collection
use SingleNodeDB;
db.createCollection("items");

// 4. Insert sample records
db.items.insertMany([
  { itemId: 1, title: "Notebook", price: 120 },
  { itemId: 2, title: "Pen Pack", price: 60 },
  { itemId: 3, title: "Highlighter", price: 45 }
]);

// 5. CRUD operations
// Read
db.items.find();
// Update
db.items.updateOne({ itemId: 1 }, { $set: { price: 135 } });
// Delete
db.items.deleteOne({ itemId: 3 });

// 6. Verify operations on single server
db.items.find().pretty();
db.stats();
10. Database Sharding in MongoDB (20+ Records)
// Run on a mongos router connected to config server + shard replica sets
sh.enableSharding("ShardDB");

// 2. Choose an appropriate shard key (e.g., hashed Student_ID for even distribution)
db.createCollection("Students");
sh.shardCollection("ShardDB.Students", { Student_ID: "hashed" });

// 1 & 4. Insert at least 20 records
const docs = [];
for (let i = 1; i <= 25; i++) {
  docs.push({
    Student_ID: i,
    Name: "Student_" + i,
    Course: i % 2 === 0 ? "BCA" : "B.Tech",
    Marks: 60 + (i % 40)
  });
}
db.Students.insertMany(docs);

// 5. Verify distribution across shards
db.Students.getShardDistribution();
6. Benefit of sharding: Splits large datasets and write/read workloads across multiple machines so storage and throughput scale beyond a single server's limits.
11. Master-Slave (Primary-Secondary) Replication
1. Primary & Secondary setup: Start instances sharing a replica set name (rs0), e.g., mongod --replSet rs0 --bind_ip localhost --port 27017 (primary) and --port 27018 (secondary), then initialize with rs.initiate(...) and add the secondary with rs.add("localhost:27018").
2. Write & verify: Insert documents into the primary; set db.getMongo().setReadPref("secondary") on the secondary (or query it) to confirm replication via the oplog.
3. When primary goes down: In an automated replica set with an odd number of voting members (e.g., primary + 2 secondaries, or primary + secondary + arbiter), a new election promotes a secondary to primary automatically. Without enough voting nodes or in a manual master-slave setup, writes halt until a primary is elected or restored.
12Peer-to-Peer Replication (Cassandra)
-- 1. Configure multiple Cassandra nodes in a cluster (via cassandra.yaml seeds & listen_address)
-- 2. Create a keyspace with replication factor >= 2 across nodes
CREATE KEYSPACE IF NOT EXISTS PeerDemoKS
WITH replication = {'class': 'SimpleStrategy', 'replication_factor': 2};

USE PeerDemoKS;

CREATE TABLE IF NOT EXISTS SensorReadings (
    device_id text,
    ts timestamp,
    reading double,
    PRIMARY KEY (device_id, ts)
);

-- 3. Insert sample data
INSERT INTO SensorReadings (device_id, ts, reading) VALUES ('dev-1', toTimestamp(now()), 27.4);
INSERT INTO SensorReadings (device_id, ts, reading) VALUES ('dev-2', toTimestamp(now()), 31.1);

-- 4. Verify availability (with consistency level QUORUM or LOCAL_QUORUM)
CONSISTENCY QUORUM;
SELECT * FROM SensorReadings;
5. Peer-to-Peer vs. Master-Slave: In peer-to-peer (masterless) architectures like Cassandra, all nodes are equal—any node can accept reads and writes and coordinate replication via consistent hashing. In master-slave replication, writes go to a single primary node and replicate downstream to read-heavy secondaries.
13. Combining Sharding + Replication
1. Multiple shards: Partition data across independent shards (e.g., shard1ReplSet, shard2ReplSet) using a shard key.
2. Replication per shard: Make each shard a multi-node replica set (e.g., 1 primary + 2 secondaries per shard).
3. Insert & verify: Insert records through the query router (mongos), check getShardDistribution() for horizontal spread across shards, and inspect replica set status (rs.status()) plus secondary reads to confirm redundancy.
4. Scalability + Fault Tolerance: Sharding provides horizontal scalability (more storage and throughput by adding shards), while per-shard replication provides fault tolerance (if one node in a shard fails, its replicas keep data available).
14. MapReduce on Student Dataset
use SchoolMRDB;

db.Students.drop();
db.Students.insertMany([
  { Student_ID: 1, Name: "Aarav", Course: "BCA", Marks: 80 },
  { Student_ID: 2, Name: "Neha", Course: "BCA", Marks: 90 },
  { Student_ID: 3, Name: "Vikram", Course: "B.Tech", Marks: 70 },
  { Student_ID: 4, Name: "Pooja", Course: "B.Tech", Marks: 80 },
  { Student_ID: 5, Name: "Rohan", Course: "MCA", Marks: 85 }
]);

// Map function: emit course and { count: 1, sumMarks: Marks }
const mapFn = function () {
  emit(this.Course, { count: 1, sumMarks: this.Marks });
};

// Reduce function: aggregate count and sumMarks per course
const reduceFn = function (key, values) {
  const reduced = { count: 0, sumMarks: 0 };
  for (let i = 0; i < values.length; i++) {
    reduced.count += values[i].count;
    reduced.sumMarks += values[i].sumMarks;
  }
  return reduced;
};

// Finalize function: compute average marks
const finalizeFn = function (key, reducedVal) {
  return {
    studentCount: reducedVal.count,
    avgMarks: reducedVal.sumMarks / reducedVal.count
  };
};

// Note: mapReduce is deprecated/removed in newer MongoDB server versions;
// use $group in aggregate() on modern MongoDB while keeping mapReduce for legacy shells.
db.Students.mapReduce(mapFn, reduceFn, {
  out: "CourseStats",
  finalize: finalizeFn
});

db.CourseStats.find().pretty();

// Modern aggregation equivalent (1. Count & 2. Average marks per course)
db.Students.aggregate([
  {
    $group: {
      _id: "$Course",
      studentCount: { $sum: 1 },
      avgMarks: { $avg: "$Marks" }
    }
  }
]);
15.Database Distribution Models
Model Architecture (ASCII) Data Distribution Failure Handling Advantage Limitation Suitable Application
1. Single Server [Client] ---> [Single DB Node + Disk] Entire dataset resides on one machine. Node crash causes downtime until recovery. Simple setup and maintenance. Single point of failure & limited vertical scale. Local dev, small internal tools.
2. Sharding [Router] -> [Shard 1] / [Shard 2] Partitioned across shards via shard key. Losing a shard can make its slice unavailable unless replicated. Scales storage and write throughput horizontally. Added routing/rebalancing complexity. Large analytics/catalog datasets.
3. Master-Slave Replication [Client] -> [Primary] ==> [Secondary 1/2] Full (or replicated) copy pushed from primary to replicas. Replica failure is absorbed; primary failure needs failover. High read throughput and backup redundancy. Primary can bottleneck writes; failover lag risk. Read-heavy apps, reporting replicas.
4. Peer-to-Peer Replication [Node A] <==> [Node B] <==> [Node C] Data distributed across ring/peers via consistent hashing & RF. Any single node outage is handled by remaining peers. No single point of failure; high write availability. Eventual consistency trade-offs & tuning overhead. Global/multi-DC high-availability writes.
5. Sharding + Replication [Router] -> [Shard 1: P/S/S] & [Shard 2: P/S/S] Horizontally sharded, with each shard replicated. Node failure fails over within its shard replica set. Combines horizontal scale with high availability. Highest operational and infrastructure overhead. Large-scale production cloud systems.
labshheet3
