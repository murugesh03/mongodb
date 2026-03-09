# 🍃 MongoDB — The Complete Guide
### From Absolute Beginner to Super Advanced

> A comprehensive reference covering every MongoDB concept with detailed explanations and practical code samples.

---

## 📚 Table of Contents

1. [Introduction to MongoDB](#1-introduction-to-mongodb)
2. [Installation & Setup](#2-installation--setup)
3. [Core Concepts & Terminology](#3-core-concepts--terminology)
4. [CRUD Operations](#4-crud-operations)
5. [Query Operators](#5-query-operators)
6. [Update Operators](#6-update-operators)
7. [Data Types in MongoDB](#7-data-types-in-mongodb)
8. [Indexes](#8-indexes)
9. [Aggregation Framework](#9-aggregation-framework)
10. [Schema Design & Data Modeling](#10-schema-design--data-modeling)
11. [Relationships](#11-relationships)
12. [Transactions](#12-transactions)
13. [Replication](#13-replication)
14. [Sharding](#14-sharding)
15. [Security & Authentication](#15-security--authentication)
16. [Change Streams](#16-change-streams)
17. [GridFS](#17-gridfs)
18. [Text Search](#18-text-search)
19. [Geospatial Queries](#19-geospatial-queries)
20. [Atlas Search (Full-Text)](#20-atlas-search-full-text)
21. [Time Series Collections](#21-time-series-collections)
22. [Transactions & Concurrency Control](#22-transactions--concurrency-control)
23. [Performance Tuning & Optimization](#23-performance-tuning--optimization)
24. [MongoDB with Node.js (Mongoose)](#24-mongodb-with-nodejs-mongoose)
25. [MongoDB Atlas & Cloud Features](#25-mongodb-atlas--cloud-features)
26. [Backup & Restore](#26-backup--restore)
27. [Monitoring & Diagnostics](#27-monitoring--diagnostics)
28. [Advanced Aggregation Patterns](#28-advanced-aggregation-patterns)
29. [Schema Validation](#29-schema-validation)
30. [Capped Collections & TTL Indexes](#30-capped-collections--ttl-indexes)

---

## 1. Introduction to MongoDB

MongoDB is a **document-oriented NoSQL database** designed for scalability, flexibility, and developer productivity. Unlike traditional relational databases that store data in rows and columns, MongoDB stores data as **BSON documents** (Binary JSON), making it naturally suited for modern applications.

### Why MongoDB?

| Feature | MongoDB | Relational DB |
|---|---|---|
| Data Model | Flexible Documents | Fixed Schema Tables |
| Scalability | Horizontal (Sharding) | Vertical |
| Query Language | Rich MQL | SQL |
| Schema | Dynamic | Rigid |
| Joins | `$lookup` (Aggregation) | Native JOINs |
| Transactions | Multi-doc (v4.0+) | Full ACID |

### Key Advantages

- **Flexible schema** — fields can vary per document
- **Horizontal scalability** — built-in sharding
- **Rich query language** — filter, sort, aggregate
- **High availability** — native replication via Replica Sets
- **Developer friendly** — JSON-like documents map directly to application objects

---

## 2. Installation & Setup

### Install MongoDB Community Server (macOS)

```bash
# Using Homebrew
brew tap mongodb/brew
brew install mongodb-community@7.0
brew services start mongodb-community@7.0
```

### Install MongoDB (Ubuntu/Debian)

```bash
# Import public key
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
  sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor

# Add repository
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] \
  https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | \
  sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

# Install
sudo apt-get update
sudo apt-get install -y mongodb-org

# Start service
sudo systemctl start mongod
sudo systemctl enable mongod
```

### Install MongoDB (Windows)

Download the installer from [mongodb.com/try/download](https://www.mongodb.com/try/download/community) and follow the GUI wizard. Add `C:\Program Files\MongoDB\Server\7.0\bin` to PATH.

### Connect via Mongo Shell

```bash
# Start the shell
mongosh

# Connect to a specific host
mongosh "mongodb://localhost:27017"

# Connect with authentication
mongosh "mongodb://admin:password@localhost:27017/mydb"

# Connect to Atlas
mongosh "mongodb+srv://user:password@cluster0.abcde.mongodb.net/mydb"
```

### Basic Shell Commands

```javascript
// Show all databases
show dbs

// Switch/create database
use myDatabase

// Show current database
db

// Show collections
show collections

// Drop current database
db.dropDatabase()
```

---

## 3. Core Concepts & Terminology

### Database → Collection → Document

```
MongoDB             Relational DB
────────────────    ─────────────
Database       ←→   Database
Collection     ←→   Table
Document       ←→   Row
Field          ←→   Column
_id            ←→   Primary Key
$lookup        ←→   JOIN
```

### Documents

A MongoDB document is a **BSON object** (a JSON superset) stored as a collection of key-value pairs.

```javascript
// A typical MongoDB document
{
  "_id": ObjectId("64a1f2c3e4b0c5d6e7f8a9b0"),
  "name": "Alice Johnson",
  "email": "alice@example.com",
  "age": 30,
  "address": {
    "street": "123 Main St",
    "city": "New York",
    "zip": "10001"
  },
  "hobbies": ["reading", "hiking", "coding"],
  "createdAt": ISODate("2024-01-15T10:30:00Z"),
  "isActive": true
}
```

### ObjectId

Every document has an `_id` field (primary key). By default, MongoDB generates an **ObjectId** — a 12-byte unique identifier.

```javascript
// ObjectId structure (12 bytes)
// [4 bytes: timestamp][5 bytes: random][3 bytes: incrementing counter]

const id = ObjectId("64a1f2c3e4b0c5d6e7f8a9b0")

id.getTimestamp()      // ISODate("2023-07-02T...")
id.toString()          // "64a1f2c3e4b0c5d6e7f8a9b0"

// Custom _id
{ "_id": "custom-unique-id-123", "name": "Bob" }
{ "_id": 42, "name": "Charlie" }
```

---

## 4. CRUD Operations

### 4.1 Create (Insert)

```javascript
// Insert a single document
db.users.insertOne({
  name: "Alice",
  email: "alice@example.com",
  age: 28,
  role: "admin"
})
// Returns: { acknowledged: true, insertedId: ObjectId("...") }

// Insert multiple documents
db.users.insertMany([
  { name: "Bob", email: "bob@example.com", age: 34, role: "user" },
  { name: "Charlie", email: "charlie@example.com", age: 22, role: "user" },
  { name: "Diana", email: "diana@example.com", age: 41, role: "moderator" }
])
// Returns: { acknowledged: true, insertedIds: { 0: ObjectId(...), 1: ... } }

// insertMany with ordered: false (continue on error)
db.users.insertMany(
  [{ _id: 1, name: "Eve" }, { _id: 1, name: "Frank" }, { _id: 3, name: "Grace" }],
  { ordered: false }
)
```

### 4.2 Read (Find/Query)

```javascript
// Find all documents
db.users.find()

// Find with filter
db.users.find({ role: "admin" })

// Find one document
db.users.findOne({ email: "alice@example.com" })

// Projection (include fields)
db.users.find({ role: "user" }, { name: 1, email: 1, _id: 0 })
// Only returns name and email, excludes _id

// Projection (exclude fields)
db.users.find({}, { password: 0, __v: 0 })

// Cursor methods
db.users.find()
  .sort({ age: -1 })       // Sort descending by age
  .limit(5)                 // Return max 5 documents
  .skip(10)                 // Skip first 10 documents

// Count documents
db.users.countDocuments({ role: "user" })

// Distinct values
db.users.distinct("role")   // ["admin", "moderator", "user"]

// Pretty print
db.users.find().pretty()
```

### 4.3 Update

```javascript
// Update one document
db.users.updateOne(
  { email: "alice@example.com" },        // filter
  { $set: { age: 29, role: "superadmin" } }  // update
)

// Update many documents
db.users.updateMany(
  { role: "user" },
  { $set: { isVerified: false } }
)

// Replace entire document (keeps _id)
db.users.replaceOne(
  { email: "bob@example.com" },
  { name: "Robert", email: "bob@example.com", age: 35 }
)

// Upsert — update if exists, insert if not
db.users.updateOne(
  { email: "newuser@example.com" },
  { $set: { name: "New User", role: "user" } },
  { upsert: true }
)

// findOneAndUpdate — returns the document (before or after update)
db.users.findOneAndUpdate(
  { email: "alice@example.com" },
  { $inc: { loginCount: 1 } },
  { returnDocument: "after" }  // "before" returns original
)
```

### 4.4 Delete

```javascript
// Delete one document
db.users.deleteOne({ email: "charlie@example.com" })

// Delete many documents
db.users.deleteMany({ isActive: false })

// Delete all documents in a collection
db.users.deleteMany({})

// findOneAndDelete — returns the deleted document
const deletedUser = db.users.findOneAndDelete({ email: "diana@example.com" })

// Drop entire collection
db.users.drop()
```

---

## 5. Query Operators

### 5.1 Comparison Operators

```javascript
// $eq — equal
db.products.find({ price: { $eq: 100 } })
// Shorthand:
db.products.find({ price: 100 })

// $ne — not equal
db.products.find({ status: { $ne: "discontinued" } })

// $gt — greater than
db.products.find({ price: { $gt: 50 } })

// $gte — greater than or equal
db.products.find({ age: { $gte: 18 } })

// $lt — less than
db.products.find({ stock: { $lt: 10 } })

// $lte — less than or equal
db.products.find({ rating: { $lte: 3.0 } })

// $in — matches any value in array
db.products.find({ category: { $in: ["electronics", "gadgets"] } })

// $nin — not in array
db.products.find({ status: { $nin: ["sold", "discontinued"] } })
```

### 5.2 Logical Operators

```javascript
// $and — all conditions must match
db.products.find({
  $and: [
    { price: { $gte: 100 } },
    { price: { $lte: 500 } },
    { inStock: true }
  ]
})
// Implicit AND (shorthand):
db.products.find({ price: { $gte: 100, $lte: 500 }, inStock: true })

// $or — at least one condition matches
db.products.find({
  $or: [
    { category: "electronics" },
    { price: { $lt: 20 } }
  ]
})

// $nor — none of the conditions match
db.products.find({
  $nor: [
    { status: "sold" },
    { stock: 0 }
  ]
})

// $not — negates a condition
db.products.find({
  price: { $not: { $gte: 1000 } }
})

// Combining operators
db.products.find({
  $and: [
    { $or: [{ category: "electronics" }, { category: "appliances" }] },
    { price: { $lt: 300 } },
    { rating: { $gte: 4 } }
  ]
})
```

### 5.3 Element Operators

```javascript
// $exists — field exists (or not)
db.users.find({ phoneNumber: { $exists: true } })
db.users.find({ deletedAt: { $exists: false } })

// $type — field matches a specific BSON type
db.users.find({ age: { $type: "int" } })
db.users.find({ age: { $type: ["int", "double"] } })  // multiple types
db.users.find({ name: { $type: 2 } })  // 2 = string (BSON type number)
```

### 5.4 Array Operators

```javascript
// $all — array contains all specified elements
db.products.find({ tags: { $all: ["waterproof", "durable"] } })

// $size — array has exact length
db.products.find({ images: { $size: 3 } })

// $elemMatch — at least one array element matches all conditions
db.orders.find({
  items: {
    $elemMatch: {
      product: "laptop",
      quantity: { $gte: 2 }
    }
  }
})

// Querying array elements by index
db.students.find({ "scores.0": { $gt: 90 } })  // first score > 90
```

### 5.5 Evaluation Operators

```javascript
// $regex — match with regular expression
db.users.find({ email: { $regex: /@gmail\.com$/, $options: "i" } })
db.products.find({ name: { $regex: "^apple", $options: "i" } })

// $expr — use aggregation expressions in queries
db.orders.find({
  $expr: { $gt: ["$totalAmount", "$budget"] }  // compare two fields
})

// $expr with complex logic
db.sales.find({
  $expr: {
    $gte: [
      { $multiply: ["$quantity", "$unitPrice"] },
      1000
    ]
  }
})

// $jsonSchema — validate against JSON Schema
db.users.find({
  $jsonSchema: {
    required: ["name", "email"],
    properties: {
      age: { bsonType: "int", minimum: 0 }
    }
  }
})

// $where — JavaScript expression (use sparingly — slow)
db.users.find({ $where: "this.firstName === this.lastName" })

// $mod — modulo
db.items.find({ quantity: { $mod: [5, 0] } })  // divisible by 5
```

### 5.6 Bitwise Operators

```javascript
// $bitsAllSet — all bit positions are set
db.data.find({ flags: { $bitsAllSet: [1, 5] } })  // bits 1 and 5 are set

// $bitsAnySet — any bit position is set
db.data.find({ flags: { $bitsAnySet: [1, 5] } })

// $bitsAllClear — all bit positions are clear
db.data.find({ flags: { $bitsAllClear: [0, 3] } })
```

---

## 6. Update Operators

### 6.1 Field Update Operators

```javascript
// $set — set field value
db.users.updateOne({ _id: id }, { $set: { name: "Alice Smith", age: 30 } })

// $unset — remove a field
db.users.updateOne({ _id: id }, { $unset: { temporaryField: "" } })

// $rename — rename a field
db.users.updateMany({}, { $rename: { "fname": "firstName", "lname": "lastName" } })

// $inc — increment (or decrement with negative value)
db.products.updateOne({ _id: id }, { $inc: { stock: -1, views: 1 } })

// $mul — multiply a field
db.products.updateOne({ _id: id }, { $mul: { price: 1.1 } })  // 10% increase

// $min — update only if new value is less than current
db.scores.updateOne({ _id: id }, { $min: { lowestScore: 45 } })

// $max — update only if new value is greater than current
db.scores.updateOne({ _id: id }, { $max: { highestScore: 98 } })

// $currentDate — set field to current date
db.sessions.updateOne(
  { _id: id },
  { $currentDate: { lastModified: true, updatedAt: { $type: "timestamp" } } }
)

// $setOnInsert — only set on upsert insert (not on update)
db.users.updateOne(
  { email: "new@example.com" },
  {
    $set: { name: "New User" },
    $setOnInsert: { createdAt: new Date(), role: "user" }
  },
  { upsert: true }
)
```

### 6.2 Array Update Operators

```javascript
// $push — append to array
db.posts.updateOne({ _id: id }, { $push: { tags: "mongodb" } })

// $push with $each — append multiple elements
db.posts.updateOne(
  { _id: id },
  {
    $push: {
      comments: {
        $each: [
          { user: "Alice", text: "Great post!" },
          { user: "Bob", text: "Very helpful." }
        ]
      }
    }
  }
)

// $push with $each, $sort, $slice — push, sort, trim
db.leaderboard.updateOne(
  { _id: id },
  {
    $push: {
      scores: {
        $each: [{ score: 95, date: new Date() }],
        $sort: { score: -1 },
        $slice: 10    // keep only top 10
      }
    }
  }
)

// $pull — remove elements matching a condition
db.posts.updateOne({ _id: id }, { $pull: { tags: "deprecated" } })
db.orders.updateOne(
  { _id: id },
  { $pull: { items: { quantity: { $lt: 1 } } } }
)

// $pop — remove first (-1) or last (1) element
db.queue.updateOne({ _id: id }, { $pop: { items: -1 } })  // remove first
db.queue.updateOne({ _id: id }, { $pop: { items: 1 } })   // remove last

// $addToSet — add to array only if not present (prevents duplicates)
db.users.updateOne({ _id: id }, { $addToSet: { roles: "editor" } })
db.users.updateOne(
  { _id: id },
  { $addToSet: { roles: { $each: ["editor", "reviewer"] } } }
)

// $ positional operator — update matched array element
db.students.updateOne(
  { "grades.subject": "Math" },
  { $set: { "grades.$.grade": "A+" } }
)

// $[] — update all array elements
db.students.updateMany(
  {},
  { $inc: { "scores.$[]": 5 } }   // add 5 to all scores
)

// $[identifier] — update elements matching arrayFilters
db.students.updateOne(
  { _id: id },
  { $set: { "scores.$[elem].passed": true } },
  { arrayFilters: [{ "elem.score": { $gte: 60 } }] }
)
```

---

## 7. Data Types in MongoDB

MongoDB uses BSON (Binary JSON) which supports more types than JSON:

```javascript
{
  // String
  name: "Alice",

  // Integer (32-bit)
  age: NumberInt(30),

  // Long (64-bit)
  bigNumber: NumberLong("9007199254740993"),

  // Double (default for numbers)
  price: 19.99,

  // Decimal128 (high precision)
  precise: NumberDecimal("123.4567890123456789"),

  // Boolean
  isActive: true,

  // ObjectId
  ref: ObjectId("64a1f2c3e4b0c5d6e7f8a9b0"),

  // Date
  createdAt: ISODate("2024-01-15T10:30:00Z"),
  // or: new Date()

  // Timestamp (internal use, replica sets)
  ts: Timestamp(1, 1),

  // Array
  tags: ["mongodb", "nosql", "database"],

  // Embedded document (object)
  address: { city: "NYC", zip: "10001" },

  // Null
  deletedAt: null,

  // Binary data
  thumbnail: BinData(0, "base64encodeddata=="),

  // Regular expression
  pattern: /^hello/i,

  // JavaScript code (legacy)
  fn: Code("function() { return 1; }"),

  // UUID (stored as Binary subtype 4)
  uuid: UUID("3b241101-e2bb-4255-8caf-4136c566a962"),

  // Min/Max Key (comparison sentinels)
  minKey: MinKey(),
  maxKey: MaxKey()
}
```

---

## 8. Indexes

Indexes are data structures that improve query performance by reducing the number of documents MongoDB must scan.

### 8.1 Index Types

```javascript
// ─── Single Field Index ───────────────────────────────────────────────
db.users.createIndex({ email: 1 })     // ascending
db.users.createIndex({ age: -1 })      // descending

// ─── Compound Index ───────────────────────────────────────────────────
db.orders.createIndex({ userId: 1, createdAt: -1 })
// Supports queries on: userId alone, or userId + createdAt
// Does NOT support createdAt alone (leading field rule)

// ─── Multikey Index (array fields) ────────────────────────────────────
db.posts.createIndex({ tags: 1 })   // auto-multikey when field is array

// ─── Text Index ───────────────────────────────────────────────────────
db.articles.createIndex({ title: "text", body: "text" })
// Only one text index per collection

// ─── Geospatial Indexes ───────────────────────────────────────────────
db.places.createIndex({ location: "2dsphere" })   // GeoJSON
db.legacy.createIndex({ coordinates: "2d" })       // flat coordinates

// ─── Hashed Index ─────────────────────────────────────────────────────
db.users.createIndex({ _id: "hashed" })   // used for hash-based sharding

// ─── Wildcard Index ───────────────────────────────────────────────────
db.products.createIndex({ "attributes.$**": 1 })  // all subfields
db.collection.createIndex({ "$**": 1 })            // all fields

// ─── Partial Index ────────────────────────────────────────────────────
db.orders.createIndex(
  { userId: 1, status: 1 },
  { partialFilterExpression: { status: "pending" } }
)
// Only indexes documents where status = "pending"

// ─── Sparse Index ─────────────────────────────────────────────────────
db.users.createIndex({ phoneNumber: 1 }, { sparse: true })
// Only indexes documents that have the phoneNumber field

// ─── TTL Index (auto-delete) ──────────────────────────────────────────
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })
// Deletes documents 1 hour after createdAt

// ─── Unique Index ─────────────────────────────────────────────────────
db.users.createIndex({ email: 1 }, { unique: true })

// ─── Case-insensitive Index ───────────────────────────────────────────
db.users.createIndex(
  { username: 1 },
  { collation: { locale: "en", strength: 2 } }
)
```

### 8.2 Index Management

```javascript
// List all indexes
db.users.getIndexes()

// Drop specific index
db.users.dropIndex({ email: 1 })
db.users.dropIndex("email_1")     // by name

// Drop all indexes (except _id)
db.users.dropIndexes()

// Rebuild indexes
db.users.reIndex()

// Get index stats
db.users.aggregate([{ $indexStats: {} }])

// Hide an index (test impact without dropping)
db.users.hideIndex("email_1")
db.users.unhideIndex("email_1")

// Create index in background (v4.2+, now default)
db.users.createIndex({ name: 1 }, { background: true })

// Index with custom name
db.users.createIndex({ email: 1 }, { name: "idx_email_unique", unique: true })
```

### 8.3 Explain Plans

```javascript
// Analyze query execution
db.users.find({ email: "alice@example.com" }).explain()
db.users.find({ email: "alice@example.com" }).explain("queryPlanner")
db.users.find({ email: "alice@example.com" }).explain("executionStats")
db.users.find({ email: "alice@example.com" }).explain("allPlansExecution")

// Key fields in explain output:
// winningPlan.stage:
//   "COLLSCAN" → full collection scan (no index used — bad for large collections)
//   "IXSCAN"   → index scan (good)
//   "FETCH"    → fetching full documents after index scan
//   "SORT"     → in-memory sort (no index for sort)
//   "SORT_KEY_GENERATOR" → sort used an index
// executionStats.totalDocsExamined → fewer = better
// executionStats.nReturned         → documents returned
```

---

## 9. Aggregation Framework

The aggregation framework processes documents through a **pipeline** of stages to transform and analyze data.

### 9.1 Core Pipeline Stages

```javascript
db.orders.aggregate([

  // ─── $match — filter documents (like find) ───────────────────────
  { $match: { status: "completed", total: { $gte: 100 } } },

  // ─── $project — reshape/select fields ────────────────────────────
  {
    $project: {
      _id: 0,
      orderId: "$_id",
      customerId: 1,
      total: 1,
      year: { $year: "$createdAt" },
      month: { $month: "$createdAt" },
      // computed field
      discountedTotal: { $multiply: ["$total", 0.9] }
    }
  },

  // ─── $group — group and aggregate ────────────────────────────────
  {
    $group: {
      _id: { year: "$year", month: "$month" },
      totalRevenue: { $sum: "$total" },
      orderCount: { $sum: 1 },
      avgOrderValue: { $avg: "$total" },
      maxOrder: { $max: "$total" },
      minOrder: { $min: "$total" },
      customers: { $addToSet: "$customerId" }
    }
  },

  // ─── $sort — sort results ─────────────────────────────────────────
  { $sort: { "_id.year": -1, "_id.month": -1 } },

  // ─── $limit — limit output ────────────────────────────────────────
  { $limit: 12 },

  // ─── $skip — skip documents ───────────────────────────────────────
  { $skip: 0 }
])
```

### 9.2 $lookup (JOIN)

```javascript
// Simple lookup (left outer join)
db.orders.aggregate([
  {
    $lookup: {
      from: "users",          // collection to join
      localField: "userId",   // field in orders
      foreignField: "_id",    // field in users
      as: "userDetails"       // output array field
    }
  },
  // Flatten single-element array
  { $unwind: "$userDetails" }
])

// Advanced $lookup with pipeline
db.orders.aggregate([
  {
    $lookup: {
      from: "products",
      let: { orderItems: "$items", minQty: 2 },
      pipeline: [
        {
          $match: {
            $expr: {
              $and: [
                { $in: ["$_id", "$$orderItems"] },
                { $gte: ["$stock", "$$minQty"] }
              ]
            }
          }
        },
        { $project: { name: 1, price: 1 } }
      ],
      as: "availableProducts"
    }
  }
])
```

### 9.3 $unwind

```javascript
// Deconstruct array into separate documents
db.posts.aggregate([
  { $unwind: "$tags" },
  { $group: { _id: "$tags", count: { $sum: 1 } } },
  { $sort: { count: -1 } }
])

// $unwind with options
db.posts.aggregate([
  {
    $unwind: {
      path: "$comments",
      includeArrayIndex: "commentIndex",  // adds index field
      preserveNullAndEmpty: true          // keep docs with empty/null array
    }
  }
])
```

### 9.4 Accumulator Operators in $group

```javascript
db.sales.aggregate([
  {
    $group: {
      _id: "$salesRep",
      totalSales: { $sum: "$amount" },
      avgSale: { $avg: "$amount" },
      maxSale: { $max: "$amount" },
      minSale: { $min: "$amount" },
      saleCount: { $sum: 1 },
      allAmounts: { $push: "$amount" },
      uniqueProducts: { $addToSet: "$productId" },
      firstSale: { $first: "$amount" },
      lastSale: { $last: "$amount" },
      stdDev: { $stdDevPop: "$amount" },
      variance: { $stdDevSamp: "$amount" }
    }
  }
])
```

### 9.5 Additional Pipeline Stages

```javascript
// $addFields / $set — add new fields
db.users.aggregate([
  {
    $addFields: {
      fullName: { $concat: ["$firstName", " ", "$lastName"] },
      ageGroup: {
        $switch: {
          branches: [
            { case: { $lt: ["$age", 18] }, then: "minor" },
            { case: { $lt: ["$age", 65] }, then: "adult" }
          ],
          default: "senior"
        }
      }
    }
  }
])

// $replaceRoot / $replaceWith
db.orders.aggregate([
  { $replaceRoot: { newRoot: "$shippingAddress" } }
])

// $count
db.users.aggregate([
  { $match: { isActive: true } },
  { $count: "activeUserCount" }
])

// $facet — multiple sub-pipelines in one pass
db.products.aggregate([
  {
    $facet: {
      byCategory: [
        { $group: { _id: "$category", count: { $sum: 1 } } }
      ],
      priceStats: [
        { $group: { _id: null, avg: { $avg: "$price" }, max: { $max: "$price" } } }
      ],
      topRated: [
        { $sort: { rating: -1 } },
        { $limit: 5 },
        { $project: { name: 1, rating: 1 } }
      ]
    }
  }
])

// $bucket — manually defined value ranges
db.products.aggregate([
  {
    $bucket: {
      groupBy: "$price",
      boundaries: [0, 25, 50, 100, 250, 500, 1000],
      default: "1000+",
      output: {
        count: { $sum: 1 },
        avgRating: { $avg: "$rating" },
        products: { $push: "$name" }
      }
    }
  }
])

// $bucketAuto — automatic equal-sized buckets
db.products.aggregate([
  {
    $bucketAuto: {
      groupBy: "$price",
      buckets: 5,
      output: { count: { $sum: 1 }, avgPrice: { $avg: "$price" } }
    }
  }
])

// $sortByCount — shorthand for group + sort by count
db.orders.aggregate([
  { $unwind: "$tags" },
  { $sortByCount: "$tags" }
])
// Equivalent to:
// { $group: { _id: "$tags", count: { $sum: 1 } } }
// { $sort: { count: -1 } }

// $sample — random sample
db.users.aggregate([{ $sample: { size: 10 } }])

// $out — write results to a collection
db.orders.aggregate([
  { $match: { year: 2024 } },
  { $out: "orders_2024" }       // replaces collection if exists
])

// $merge — merge results into a collection
db.orders.aggregate([
  { $group: { _id: "$customerId", totalSpent: { $sum: "$amount" } } },
  {
    $merge: {
      into: "customer_stats",
      on: "_id",
      whenMatched: "merge",
      whenNotMatched: "insert"
    }
  }
])
```

### 9.6 Aggregation Expressions

```javascript
db.products.aggregate([
  {
    $project: {
      // Arithmetic
      totalValue: { $multiply: ["$price", "$stock"] },
      discounted: { $subtract: ["$price", { $multiply: ["$price", 0.1] }] },
      rounded: { $round: ["$price", 2] },
      absolute: { $abs: { $subtract: ["$price", "$cost"] } },

      // String
      upperName: { $toUpper: "$name" },
      lowerSku: { $toLower: "$sku" },
      trimmed: { $trim: { input: "$name" } },
      slug: {
        $replaceAll: {
          input: { $toLower: "$name" },
          find: " ",
          replacement: "-"
        }
      },
      nameLen: { $strLenCP: "$name" },
      substr: { $substrCP: ["$name", 0, 10] },

      // Conditional
      status: {
        $cond: {
          if: { $gte: ["$stock", 10] },
          then: "in-stock",
          else: "low-stock"
        }
      },
      // Shorthand $cond
      statusShort: { $cond: [{ $gte: ["$stock", 10] }, "in-stock", "low-stock"] },

      // $ifNull — fallback value
      description: { $ifNull: ["$description", "No description available"] },

      // Array expressions
      firstTag: { $arrayElemAt: ["$tags", 0] },
      lastTag: { $arrayElemAt: ["$tags", -1] },
      tagCount: { $size: "$tags" },
      hasTag: { $in: ["featured", "$tags"] },
      slicedTags: { $slice: ["$tags", 3] },
      filteredTags: {
        $filter: {
          input: "$tags",
          as: "tag",
          cond: { $ne: ["$$tag", "deprecated"] }
        }
      },
      mappedPrices: {
        $map: {
          input: "$variants",
          as: "variant",
          in: { $multiply: ["$$variant.price", 1.2] }
        }
      },

      // Date expressions
      year: { $year: "$createdAt" },
      month: { $month: "$createdAt" },
      day: { $dayOfMonth: "$createdAt" },
      hour: { $hour: "$createdAt" },
      dayOfWeek: { $dayOfWeek: "$createdAt" },
      formatted: { $dateToString: { format: "%Y-%m-%d", date: "$createdAt" } },

      // Type conversion
      priceStr: { $toString: "$price" },
      numericStr: { $toDecimal: "$stringPrice" }
    }
  }
])
```

### 9.7 $graphLookup (Graph Traversal)

```javascript
// Traverse hierarchical/graph data
db.employees.aggregate([
  { $match: { name: "CEO" } },
  {
    $graphLookup: {
      from: "employees",
      startWith: "$_id",
      connectFromField: "_id",
      connectToField: "managerId",
      as: "reportingHierarchy",
      maxDepth: 5,            // max traversal depth
      depthField: "level",    // add depth field to results
      restrictSearchWithMatch: { isActive: true }  // filter during traversal
    }
  }
])
```

---

## 10. Schema Design & Data Modeling

### 10.1 Embedding vs. Referencing

**Embedding** — store related data in one document:

```javascript
// EMBEDDED (good for data accessed together)
{
  _id: ObjectId("..."),
  name: "Alice",
  address: {
    street: "123 Main St",
    city: "New York",
    zip: "10001"
  },
  orders: [
    { orderId: "ORD-001", total: 150, date: ISODate("2024-01-10") },
    { orderId: "ORD-002", total: 220, date: ISODate("2024-02-05") }
  ]
}
```

**Referencing** — store a reference (foreign key) to another document:

```javascript
// USER document
{ _id: ObjectId("user1"), name: "Alice", email: "alice@example.com" }

// ORDER document (references user)
{
  _id: ObjectId("order1"),
  userId: ObjectId("user1"),   // reference
  total: 150,
  items: [{ product: "Laptop", qty: 1, price: 999 }]
}
```

### When to Embed vs. Reference

| Embed When | Reference When |
|---|---|
| Data is accessed together | Data is accessed independently |
| 1:1 or 1:few relationships | 1:many or many:many |
| Sub-document rarely changes | Sub-document changes frequently |
| Document size stays under 16MB | Risk of exceeding 16MB |

### 10.2 Common Schema Patterns

**Bucket Pattern** — group time-series data:

```javascript
// Instead of one doc per reading, bucket by hour
{
  sensorId: "sensor-42",
  timestamp: ISODate("2024-01-15T10:00:00Z"),
  readings: [
    { minute: 0, temp: 72.1, humidity: 45 },
    { minute: 1, temp: 72.3, humidity: 44 },
    // ... up to 60 readings
  ],
  count: 60,
  avgTemp: 72.2
}
```

**Computed Pattern** — pre-compute heavy aggregations:

```javascript
// Store computed data alongside raw data
{
  _id: ObjectId("..."),
  productId: "PROD-123",
  // raw data
  reviews: [...],
  // pre-computed
  stats: {
    avgRating: 4.3,
    totalReviews: 1250,
    distribution: { 5: 600, 4: 400, 3: 150, 2: 75, 1: 25 }
  }
}
```

**Outlier Pattern** — handle the rare case of very large arrays:

```javascript
// Main document (fits in memory)
{
  _id: ObjectId("book-1"),
  title: "Popular Book",
  author: "Famous Author",
  reviews: [/* first 20 reviews */],
  hasOverflow: true
}

// Overflow documents
{
  bookId: ObjectId("book-1"),
  reviews: [/* remaining reviews in batches */]
}
```

**Polymorphic Pattern** — different shapes in same collection:

```javascript
// All vehicle types in one collection
{ _id: 1, type: "car",   make: "Toyota", doors: 4, fuelType: "hybrid" }
{ _id: 2, type: "truck", make: "Ford",   payload: "2 tons", axles: 6 }
{ _id: 3, type: "bike",  make: "Trek",   gears: 21, frameSize: "M" }
```

**Attribute Pattern** — flexible key-value attributes:

```javascript
// Instead of hundreds of nullable fields:
{
  _id: ObjectId("..."),
  name: "USB-C Hub",
  attrs: [
    { key: "ports",    value: 7,        unit: "count" },
    { key: "maxWatts", value: 100,      unit: "W" },
    { key: "color",    value: "silver", unit: null }
  ]
}

// Create index: db.products.createIndex({ "attrs.key": 1, "attrs.value": 1 })
```

**Tree Patterns** — representing hierarchical data:

```javascript
// Parent Reference
{ _id: "a", name: "Root",  parent: null }
{ _id: "b", name: "Child", parent: "a" }

// Child Reference
{ _id: "a", name: "Root",  children: ["b", "c"] }

// Array of Ancestors (best for deep trees)
{ _id: "d", name: "Leaf", ancestors: ["a", "b", "c"], parent: "c" }

// Materialized Path
{ _id: "d", name: "Leaf", path: ",a,b,c," }
```

---

## 11. Relationships

### 11.1 One-to-One

```javascript
// Embedded (recommended)
{
  _id: ObjectId("user1"),
  name: "Alice",
  profile: {          // 1:1 embedded
    bio: "Software engineer",
    avatarUrl: "https://...",
    timezone: "America/New_York"
  }
}

// Referenced (if profile is large or infrequently accessed)
// user: { _id: ObjectId("user1"), name: "Alice" }
// profile: { userId: ObjectId("user1"), bio: "...", ... }
```

### 11.2 One-to-Many

```javascript
// Embedded (for "few" — e.g., addresses per user)
{
  _id: ObjectId("user1"),
  name: "Alice",
  addresses: [
    { type: "home", street: "123 Main", city: "NYC" },
    { type: "work", street: "456 Broadway", city: "NYC" }
  ]
}

// Child Reference (for "many" — e.g., orders per user)
// User:  { _id: ObjectId("user1"), name: "Alice" }
// Order: { _id: ObjectId("ord1"), userId: ObjectId("user1"), total: 99 }
// Order: { _id: ObjectId("ord2"), userId: ObjectId("user1"), total: 45 }

// Parent Reference (for tree structures)
// { _id: "cat1", name: "Electronics", parent: null }
// { _id: "cat2", name: "Phones", parent: "cat1" }
```

### 11.3 Many-to-Many

```javascript
// Two-way embedding (small sets)
// Student: { _id: "s1", name: "Alice", courseIds: ["c1", "c2"] }
// Course:  { _id: "c1", name: "Math", studentIds: ["s1", "s3"] }

// Junction collection (large sets, recommended)
// enrollments: { studentId: "s1", courseId: "c1", enrolledAt: Date, grade: "A" }

// Lookup many-to-many
db.students.aggregate([
  { $match: { _id: ObjectId("s1") } },
  {
    $lookup: {
      from: "enrollments",
      localField: "_id",
      foreignField: "studentId",
      as: "enrollments"
    }
  },
  { $unwind: "$enrollments" },
  {
    $lookup: {
      from: "courses",
      localField: "enrollments.courseId",
      foreignField: "_id",
      as: "enrollments.course"
    }
  }
])
```

---

## 12. Transactions

MongoDB supports **multi-document ACID transactions** since version 4.0 (replica sets) and 4.2 (sharded clusters).

```javascript
// ─── Node.js Transaction Example ─────────────────────────────────────
const { MongoClient } = require("mongodb")
const client = new MongoClient("mongodb://localhost:27017")

async function transferFunds(fromId, toId, amount) {
  const session = client.startSession()

  try {
    await session.withTransaction(async () => {
      const accounts = client.db("bank").collection("accounts")

      // Debit
      const from = await accounts.findOne({ _id: fromId }, { session })
      if (from.balance < amount) {
        throw new Error("Insufficient funds")
      }
      await accounts.updateOne(
        { _id: fromId },
        { $inc: { balance: -amount } },
        { session }
      )

      // Credit
      await accounts.updateOne(
        { _id: toId },
        { $inc: { balance: amount } },
        { session }
      )

      // Audit log
      await client.db("bank").collection("transactions").insertOne({
        from: fromId, to: toId, amount, ts: new Date()
      }, { session })

    }, {
      readPreference: "primary",
      readConcern: { level: "majority" },
      writeConcern: { w: "majority" }
    })

    console.log("Transfer successful")
  } catch (error) {
    console.error("Transaction aborted:", error.message)
  } finally {
    await session.endSession()
  }
}

// ─── Manual Transaction Control ───────────────────────────────────────
async function manualTransaction() {
  const session = client.startSession()
  session.startTransaction({
    readConcern: { level: "snapshot" },
    writeConcern: { w: "majority" }
  })

  try {
    // ... operations ...
    await session.commitTransaction()
  } catch (error) {
    await session.abortTransaction()
    throw error
  } finally {
    session.endSession()
  }
}
```

---

## 13. Replication

A **Replica Set** is a group of mongod instances that maintain the same dataset, providing redundancy and high availability.

```
Primary ──► Secondary 1
       └──► Secondary 2
       └──► Arbiter (vote only, no data)
```

### Setup Replica Set

```bash
# Start three mongod instances
mongod --replSet "rs0" --port 27017 --dbpath /data/rs0/db0 --logpath /data/rs0/log0 --fork
mongod --replSet "rs0" --port 27018 --dbpath /data/rs0/db1 --logpath /data/rs0/log1 --fork
mongod --replSet "rs0" --port 27019 --dbpath /data/rs0/db2 --logpath /data/rs0/log2 --fork
```

```javascript
// Connect to one instance and initiate
rs.initiate({
  _id: "rs0",
  members: [
    { _id: 0, host: "localhost:27017", priority: 2 },  // preferred primary
    { _id: 1, host: "localhost:27018", priority: 1 },
    { _id: 2, host: "localhost:27019", priority: 0, hidden: true }  // hidden secondary
  ]
})

// Replica set commands
rs.status()           // current status of all members
rs.conf()             // replica set configuration
rs.isMaster()         // is this node primary?
rs.printReplicationInfo()  // oplog info

// Add/remove members
rs.add("localhost:27020")
rs.remove("localhost:27020")

// Step down primary (triggers election)
rs.stepDown(60)   // step down for 60 seconds
```

### Read Preferences

```javascript
// Control which replica set member handles reads
// readPreference options:
// "primary"            → always read from primary (default)
// "primaryPreferred"   → primary if available, else secondary
// "secondary"          → always secondary
// "secondaryPreferred" → secondary if available, else primary
// "nearest"            → lowest network latency

db.getMongo().setReadPref("secondaryPreferred")

// Per-operation read preference
db.users.find({}).readPref("secondary")

// With tags
db.users.find({}).readPref("secondary", [{ region: "us-east" }])

// Connection string
"mongodb://host1:27017,host2:27018,host3:27019/mydb?replicaSet=rs0&readPreference=secondaryPreferred"
```

### Write Concern

```javascript
// w: number of nodes that must acknowledge the write
// j: write to journal before acknowledging
// wtimeout: timeout in milliseconds

db.users.insertOne(
  { name: "Alice" },
  { writeConcern: { w: "majority", j: true, wtimeout: 5000 } }
)

// w: 0 — fire and forget (fastest, least safe)
// w: 1 — primary acknowledged (default)
// w: "majority" — majority of members acknowledged (safest)
// w: 3 — exactly 3 members acknowledged
```

---

## 14. Sharding

Sharding distributes data across multiple machines to support large datasets and high throughput.

```
┌─────────────────────────────────────────────────────────┐
│                     mongos (router)                      │
└───────────┬────────────────────┬────────────────────────┘
            │                    │
   ┌────────▼──────┐    ┌────────▼──────┐
   │  Shard 1      │    │  Shard 2      │
   │  (Replica Set)│    │  (Replica Set)│
   └───────────────┘    └───────────────┘
            │
   ┌────────▼──────┐
   │  Config Server│
   │  (Replica Set)│
   └───────────────┘
```

### Shard Key Selection

```javascript
// Enable sharding on a database
sh.enableSharding("myDatabase")

// Shard a collection — RANGE-BASED (good for range queries)
sh.shardCollection("myDatabase.orders", { customerId: 1 })

// HASHED sharding (good for even distribution, bad for range queries)
sh.shardCollection("myDatabase.events", { _id: "hashed" })

// COMPOUND shard key
sh.shardCollection("myDatabase.logs", { appId: 1, timestamp: 1 })

// Zone sharding — route data to specific shards
sh.addShardTag("shard0", "US")
sh.addShardTag("shard1", "EU")
sh.addTagRange(
  "myDatabase.users",
  { region: "US", _id: MinKey },
  { region: "US", _id: MaxKey },
  "US"
)
```

### Sharding Best Practices

```javascript
// Check sharding status
sh.status()
db.printShardingStatus()

// Check chunk distribution
db.adminCommand({ listShards: 1 })

// Split a chunk manually
sh.splitAt("myDatabase.orders", { customerId: 500 })

// Move a chunk
sh.moveChunk("myDatabase.orders", { customerId: 500 }, "shard2")

// Balance settings
sh.setBalancerState(true)   // enable balancer
sh.setBalancerState(false)  // disable balancer
sh.isBalancerRunning()
```

---

## 15. Security & Authentication

### 15.1 Enable Authentication

```bash
# mongod.conf
security:
  authorization: enabled
```

```javascript
// Create admin user
use admin
db.createUser({
  user: "admin",
  pwd: "securePassword123",
  roles: [{ role: "userAdminAnyDatabase", db: "admin" }, "readWriteAnyDatabase"]
})

// Create application user
use myDatabase
db.createUser({
  user: "appUser",
  pwd: "appPassword456",
  roles: [{ role: "readWrite", db: "myDatabase" }]
})

// Create read-only user
db.createUser({
  user: "reporter",
  pwd: "readOnlyPass",
  roles: [{ role: "read", db: "myDatabase" }]
})

// User management
db.getUsers()
db.dropUser("reporter")
db.changeUserPassword("appUser", "newPassword789")
db.updateUser("appUser", { roles: [{ role: "readWrite", db: "myDatabase" }] })
```

### 15.2 Built-in Roles

```javascript
// Database-level roles
"read"           // read all non-system collections
"readWrite"      // read + write
"dbAdmin"        // admin operations (indexes, statistics)
"userAdmin"      // manage users and roles
"dbOwner"        // all of the above

// Cluster-level roles
"clusterAdmin"       // manage cluster
"clusterManager"
"clusterMonitor"
"hostManager"

// All-database roles (on admin db)
"readAnyDatabase"
"readWriteAnyDatabase"
"userAdminAnyDatabase"
"dbAdminAnyDatabase"

// Superuser
"root"
```

### 15.3 Custom Roles

```javascript
db.createRole({
  role: "inventoryManager",
  privileges: [
    {
      resource: { db: "myDatabase", collection: "products" },
      actions: ["find", "update", "insert"]
    },
    {
      resource: { db: "myDatabase", collection: "inventory" },
      actions: ["find", "update"]
    }
  ],
  roles: []  // inherit from other roles
})
```

### 15.4 TLS/SSL & Network Security

```bash
# mongod.conf — TLS configuration
net:
  tls:
    mode: requireTLS
    certificateKeyFile: /etc/ssl/mongodb.pem
    CAFile: /etc/ssl/ca.pem

# Connect with TLS
mongosh --tls \
  --tlsCertificateKeyFile /etc/ssl/client.pem \
  --tlsCAFile /etc/ssl/ca.pem \
  "mongodb://localhost:27017"
```

### 15.5 Field-Level Encryption (FLE)

```javascript
// Client-Side Field Level Encryption (CSFLE)
const { MongoClient, ClientEncryption } = require("mongodb")

const keyVaultNamespace = "encryption.__keyVault"
const kmsProviders = {
  local: {
    key: Buffer.alloc(96)  // 96-byte local key (use KMS in production)
  }
}

const client = new MongoClient("mongodb://localhost:27017", {
  autoEncryption: {
    keyVaultNamespace,
    kmsProviders,
    schemaMap: {
      "mydb.patients": {
        bsonType: "object",
        properties: {
          ssn: {
            encrypt: {
              bsonType: "string",
              algorithm: "AEAD_AES_256_CBC_HMAC_SHA_512-Deterministic"
            }
          },
          medicalRecord: {
            encrypt: {
              bsonType: "object",
              algorithm: "AEAD_AES_256_CBC_HMAC_SHA_512-Random"
            }
          }
        }
      }
    }
  }
})
```

---

## 16. Change Streams

Change streams allow applications to access real-time data changes via the MongoDB oplog.

```javascript
// ─── Watch a collection ──────────────────────────────────────────────
const collection = db.collection("orders")

const changeStream = collection.watch([], {
  fullDocument: "updateLookup"  // include full document on updates
})

changeStream.on("change", (change) => {
  console.log("Operation:", change.operationType)

  switch (change.operationType) {
    case "insert":
      console.log("New document:", change.fullDocument)
      break
    case "update":
      console.log("Updated fields:", change.updateDescription.updatedFields)
      console.log("Full document:", change.fullDocument)
      break
    case "delete":
      console.log("Deleted _id:", change.documentKey._id)
      break
    case "replace":
      console.log("New document:", change.fullDocument)
      break
  }
})

// ─── Watch with filter pipeline ──────────────────────────────────────
const pipeline = [
  { $match: { "operationType": { $in: ["insert", "update"] } } },
  { $match: { "fullDocument.status": "pending" } }
]

const filteredStream = collection.watch(pipeline)

// ─── Resume after interruption ────────────────────────────────────────
let resumeToken
const stream = collection.watch()

stream.on("change", (change) => {
  resumeToken = change._id  // save token
  processChange(change)
})

// Resume:
const resumedStream = collection.watch([], { resumeAfter: resumeToken })

// ─── Watch entire database ────────────────────────────────────────────
const dbStream = db.watch()

// ─── Watch entire deployment ──────────────────────────────────────────
const deploymentStream = client.watch()

// Close stream
await changeStream.close()
```

---

## 17. GridFS

GridFS is a specification for storing and retrieving files that exceed the 16MB BSON document limit.

```javascript
const { MongoClient, GridFSBucket } = require("mongodb")
const fs = require("fs")
const path = require("path")

const client = new MongoClient("mongodb://localhost:27017")
const db = client.db("fileStorage")
const bucket = new GridFSBucket(db, { bucketName: "uploads" })

// ─── Upload a file ───────────────────────────────────────────────────
async function uploadFile(filePath) {
  const filename = path.basename(filePath)
  const uploadStream = bucket.openUploadStream(filename, {
    chunkSizeBytes: 1024 * 255,   // 255 KB chunks (default)
    metadata: { uploadedBy: "admin", tags: ["photo"] }
  })

  const readStream = fs.createReadStream(filePath)
  await readStream.pipe(uploadStream)

  return new Promise((resolve, reject) => {
    uploadStream.on("finish", () => resolve(uploadStream.id))
    uploadStream.on("error", reject)
  })
}

// ─── Download a file ─────────────────────────────────────────────────
async function downloadFile(fileId, outputPath) {
  const downloadStream = bucket.openDownloadStream(fileId)
  const writeStream = fs.createWriteStream(outputPath)
  downloadStream.pipe(writeStream)

  return new Promise((resolve, reject) => {
    writeStream.on("finish", resolve)
    writeStream.on("error", reject)
  })
}

// ─── List files ──────────────────────────────────────────────────────
async function listFiles() {
  const files = await bucket.find({}).toArray()
  files.forEach(file => {
    console.log(`${file.filename} (${file.length} bytes) — ${file.uploadDate}`)
  })
}

// ─── Delete a file ───────────────────────────────────────────────────
async function deleteFile(fileId) {
  await bucket.delete(fileId)
}
```

---

## 18. Text Search

```javascript
// Create text index
db.articles.createIndex({
  title: "text",
  body: "text",
  tags: "text"
}, {
  weights: { title: 10, tags: 5, body: 1 },  // boost important fields
  name: "text_search_index",
  default_language: "english"
})

// Basic text search
db.articles.find({ $text: { $search: "mongodb database" } })

// Exact phrase search
db.articles.find({ $text: { $search: '"nosql database"' } })

// Exclude word
db.articles.find({ $text: { $search: "mongodb -relational" } })

// Case-insensitive (default) and diacritic-insensitive
db.articles.find({
  $text: { $search: "café", $diacriticSensitive: false }
})

// Language-specific stemming
db.articles.find({
  $text: { $search: "running", $language: "english" }
})
// Matches: "run", "runs", "running", "runner"

// Sort by text relevance score
db.articles.find(
  { $text: { $search: "mongodb performance" } },
  { score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } })

// Filter + text search
db.articles.find({
  $text: { $search: "aggregation" },
  category: "tutorial",
  publishedAt: { $gte: ISODate("2023-01-01") }
})
```

---

## 19. Geospatial Queries

```javascript
// ─── Create geospatial data ──────────────────────────────────────────
// GeoJSON Point
{
  name: "Central Park",
  location: {
    type: "Point",
    coordinates: [-73.9654, 40.7829]   // [longitude, latitude]
  }
}

// GeoJSON Polygon
{
  name: "Manhattan",
  area: {
    type: "Polygon",
    coordinates: [[
      [-74.0060, 40.7128],
      [-73.9712, 40.7614],
      [-73.9496, 40.7984],
      [-74.0060, 40.7128]   // close the polygon
    ]]
  }
}

// Create 2dsphere index
db.places.createIndex({ location: "2dsphere" })

// ─── $near — find documents near a point ────────────────────────────
db.places.find({
  location: {
    $near: {
      $geometry: { type: "Point", coordinates: [-73.9857, 40.7484] },
      $maxDistance: 1000,   // meters
      $minDistance: 100
    }
  }
})

// ─── $geoWithin — find points within a shape ─────────────────────────
// Within a polygon
db.places.find({
  location: {
    $geoWithin: {
      $geometry: {
        type: "Polygon",
        coordinates: [[
          [-74.01, 40.70], [-73.96, 40.70],
          [-73.96, 40.78], [-74.01, 40.78],
          [-74.01, 40.70]
        ]]
      }
    }
  }
})

// Within a circle (center + radius in radians)
db.places.find({
  location: {
    $geoWithin: {
      $centerSphere: [[-73.9857, 40.7484], 5 / 3963.2]  // 5 miles radius
    }
  }
})

// ─── $geoIntersects — geometries that intersect ──────────────────────
db.regions.find({
  area: {
    $geoIntersects: {
      $geometry: {
        type: "Point",
        coordinates: [-73.9857, 40.7484]
      }
    }
  }
})

// ─── $nearSphere — spherical near ────────────────────────────────────
db.places.find({
  location: {
    $nearSphere: {
      $geometry: { type: "Point", coordinates: [-73.9857, 40.7484] },
      $maxDistance: 5000
    }
  }
})

// ─── Aggregation with $geoNear ────────────────────────────────────────
db.places.aggregate([
  {
    $geoNear: {
      near: { type: "Point", coordinates: [-73.9857, 40.7484] },
      distanceField: "distance",  // add distance field in meters
      maxDistance: 2000,
      query: { type: "restaurant" },
      spherical: true,
      distanceMultiplier: 0.001   // convert to km
    }
  },
  { $limit: 10 },
  { $project: { name: 1, distance: 1 } }
])
```

---

## 20. Atlas Search (Full-Text)

MongoDB Atlas Search uses Apache Lucene under the hood for powerful full-text search capabilities.

```javascript
// Atlas Search aggregation pipeline
db.movies.aggregate([
  {
    $search: {
      index: "default",     // Atlas Search index name
      text: {
        query: "space adventure",
        path: ["title", "plot"],
        fuzzy: { maxEdits: 1 }  // typo tolerance
      }
    }
  },
  {
    $project: {
      title: 1, plot: 1,
      score: { $meta: "searchScore" }
    }
  },
  { $sort: { score: -1 } },
  { $limit: 10 }
])

// Autocomplete search
db.products.aggregate([
  {
    $search: {
      autocomplete: {
        query: "mongo",
        path: "name",
        tokenOrder: "sequential"
      }
    }
  }
])

// Compound search (must/should/mustNot/filter)
db.movies.aggregate([
  {
    $search: {
      compound: {
        must: [{ text: { query: "action", path: "genres" } }],
        should: [{ text: { query: "Tom Hanks", path: "cast" } }],
        mustNot: [{ text: { query: "documentary", path: "genres" } }],
        filter: [{ range: { path: "year", gte: 2000, lte: 2023 } }]
      }
    }
  }
])

// Range search
db.products.aggregate([
  {
    $search: {
      range: {
        path: "price",
        gte: 10,
        lte: 100
      }
    }
  }
])

// $searchMeta — get facets without documents
db.products.aggregate([
  {
    $searchMeta: {
      facet: {
        operator: { text: { query: "laptop", path: "name" } },
        facets: {
          categoryFacet: { type: "string", path: "category" },
          priceFacet: {
            type: "number",
            path: "price",
            boundaries: [0, 50, 100, 500, 1000]
          }
        }
      }
    }
  }
])
```

---

## 21. Time Series Collections

Optimized for time-series data with automatic compression and efficient date-based queries.

```javascript
// Create a time series collection
db.createCollection("sensorReadings", {
  timeseries: {
    timeField: "timestamp",      // required: field with datetime
    metaField: "metadata",       // optional: grouping field (e.g., sensor id)
    granularity: "minutes"       // "seconds", "minutes", "hours"
  },
  expireAfterSeconds: 86400 * 90  // auto-delete after 90 days
})

// Insert time series data
db.sensorReadings.insertMany([
  {
    timestamp: ISODate("2024-01-15T10:00:00Z"),
    metadata: { sensorId: "S001", location: "Room A" },
    temperature: 72.5,
    humidity: 45.2,
    co2: 420
  },
  {
    timestamp: ISODate("2024-01-15T10:01:00Z"),
    metadata: { sensorId: "S001", location: "Room A" },
    temperature: 72.8,
    humidity: 45.0,
    co2: 425
  }
])

// Query time series data
db.sensorReadings.find({
  "metadata.sensorId": "S001",
  timestamp: {
    $gte: ISODate("2024-01-15T00:00:00Z"),
    $lt: ISODate("2024-01-16T00:00:00Z")
  }
})

// Aggregate time series — hourly averages
db.sensorReadings.aggregate([
  {
    $match: { "metadata.sensorId": "S001" }
  },
  {
    $group: {
      _id: {
        year: { $year: "$timestamp" },
        month: { $month: "$timestamp" },
        day: { $dayOfMonth: "$timestamp" },
        hour: { $hour: "$timestamp" }
      },
      avgTemp: { $avg: "$temperature" },
      avgHumidity: { $avg: "$humidity" },
      maxCO2: { $max: "$co2" }
    }
  },
  { $sort: { "_id.year": 1, "_id.month": 1, "_id.day": 1, "_id.hour": 1 } }
])

// $densify — fill in time gaps
db.sensorReadings.aggregate([
  {
    $densify: {
      field: "timestamp",
      range: {
        step: 1,
        unit: "hour",
        bounds: [ISODate("2024-01-15T00:00:00Z"), ISODate("2024-01-16T00:00:00Z")]
      }
    }
  }
])

// $fill — fill in missing values
db.sensorReadings.aggregate([
  {
    $fill: {
      partitionBy: "$metadata.sensorId",
      sortBy: { timestamp: 1 },
      output: {
        temperature: { method: "linear" },   // linear interpolation
        humidity: { method: "locf" }         // last observation carried forward
      }
    }
  }
])
```

---

## 22. Transactions & Concurrency Control

### Read Concern Levels

```javascript
// "local"    — data from the node being queried (default, fastest)
// "available" — like local but for sharded clusters
// "majority"  — data acknowledged by majority of replica set members
// "linearizable" — strongest consistency guarantee (slowest)
// "snapshot"  — point-in-time snapshot (transactions only)

db.orders.find({}).readConcern("majority")

// In a transaction
session.startTransaction({
  readConcern: { level: "snapshot" },
  writeConcern: { w: "majority" }
})
```

### Optimistic Concurrency Control

```javascript
// Use version field to detect concurrent modifications
async function updateWithVersionCheck(id, updates) {
  const doc = await db.collection("items").findOne({ _id: id })

  const result = await db.collection("items").updateOne(
    { _id: id, __v: doc.__v },   // check version hasn't changed
    {
      $set: updates,
      $inc: { __v: 1 }           // increment version
    }
  )

  if (result.matchedCount === 0) {
    throw new Error("Document was modified by another process")
  }
}
```

---

## 23. Performance Tuning & Optimization

### 23.1 Index Optimization

```javascript
// Use covered queries — query answered entirely by index
// Index: { email: 1, name: 1 }
db.users.find({ email: "alice@example.com" }, { _id: 0, name: 1 })
// Covered! No document fetch needed.

// Compound index field order: Equality → Sort → Range (ESR rule)
// Query: { status: "active" (eq), createdAt: sort, age: range }
// Best index: { status: 1, createdAt: 1, age: 1 }

// Avoid index intersection (create compound indexes instead)
// Bad: two separate indexes, MongoDB intersects them
// Better: one compound index

// Check index usage
db.users.find({ email: "alice@example.com" }).explain("executionStats")
```

### 23.2 Query Optimization

```javascript
// 1. Project only needed fields
db.users.find({ role: "admin" }, { name: 1, email: 1 })  // faster
// vs.
db.users.find({ role: "admin" })  // returns full document

// 2. Use $match early in pipelines
db.orders.aggregate([
  { $match: { status: "completed" } },   // ✅ filter first
  { $group: { _id: "$userId", total: { $sum: "$amount" } } }
])

// 3. Avoid $where — use $expr instead
// Bad:
db.users.find({ $where: "this.age > 18" })
// Good:
db.users.find({ $expr: { $gt: ["$age", 18] } })

// 4. Use allowDiskUse for large aggregations
db.orders.aggregate(pipeline, { allowDiskUse: true })

// 5. Avoid regex without anchors on large collections
// Bad:  /mongodb/i  (no anchor, full scan)
// Good: /^mongodb/i (anchored, can use index)

// 6. Limit results early
db.logs.find().sort({ ts: -1 }).limit(100)

// 7. Use connection pooling (Node.js)
const client = new MongoClient(uri, {
  maxPoolSize: 50,
  minPoolSize: 5,
  maxIdleTimeMS: 60000
})
```

### 23.3 Profiling

```javascript
// Enable profiler
// Level 0: off, Level 1: slow ops, Level 2: all ops
db.setProfilingLevel(1, { slowms: 100 })   // log queries > 100ms
db.setProfilingLevel(2)                     // log ALL queries (dev only)

// Query the profiler
db.system.profile.find({
  ns: "myDatabase.orders",
  millis: { $gt: 100 }
}).sort({ ts: -1 }).limit(10)

// Get current profiling level
db.getProfilingStatus()

// Server status
db.serverStatus()
db.serverStatus().connections
db.serverStatus().opcounters
db.serverStatus().wiredTiger

// Current operations
db.currentOp({ active: true, secs_running: { $gt: 5 } })

// Kill a long-running operation
db.killOp(opId)

// Collection statistics
db.users.stats()
db.users.dataSize()
db.users.totalIndexSize()
```

### 23.4 WiredTiger Storage Engine Tuning

```yaml
# mongod.conf
storage:
  wiredTiger:
    engineConfig:
      cacheSizeGB: 8              # 50% of RAM recommended
      journalCompressor: snappy
    collectionConfig:
      blockCompressor: snappy     # or zstd, zlib, none
    indexConfig:
      prefixCompression: true
```

---

## 24. MongoDB with Node.js (Mongoose)

### 24.1 Native Driver

```javascript
const { MongoClient } = require("mongodb")

const client = new MongoClient("mongodb://localhost:27017", {
  maxPoolSize: 20
})

async function main() {
  await client.connect()
  const db = client.db("myDatabase")
  const users = db.collection("users")

  // CRUD
  await users.insertOne({ name: "Alice", email: "alice@example.com" })
  const user = await users.findOne({ email: "alice@example.com" })
  await users.updateOne({ _id: user._id }, { $set: { age: 30 } })
  await users.deleteOne({ _id: user._id })

  // Aggregation
  const result = await users.aggregate([
    { $group: { _id: "$role", count: { $sum: 1 } } }
  ]).toArray()

  await client.close()
}

main().catch(console.error)
```

### 24.2 Mongoose ODM

```javascript
const mongoose = require("mongoose")

// ─── Connect ─────────────────────────────────────────────────────────
await mongoose.connect("mongodb://localhost:27017/myDatabase", {
  maxPoolSize: 10,
  serverSelectionTimeoutMS: 5000,
  socketTimeoutMS: 45000
})

// ─── Define Schema ────────────────────────────────────────────────────
const userSchema = new mongoose.Schema({
  name: {
    type: String,
    required: [true, "Name is required"],
    trim: true,
    minlength: 2,
    maxlength: 50
  },
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true,
    match: [/^\S+@\S+\.\S+$/, "Invalid email"]
  },
  age: {
    type: Number,
    min: [0, "Age must be positive"],
    max: 120
  },
  role: {
    type: String,
    enum: ["user", "admin", "moderator"],
    default: "user"
  },
  tags: [String],
  address: {
    street: String,
    city: String,
    zip: String
  },
  createdAt: { type: Date, default: Date.now },
  isActive: { type: Boolean, default: true }
}, {
  timestamps: true,     // auto createdAt + updatedAt
  toJSON: { virtuals: true },
  toObject: { virtuals: true }
})

// ─── Virtuals ─────────────────────────────────────────────────────────
userSchema.virtual("fullProfile").get(function() {
  return `${this.name} <${this.email}>`
})

// Virtual populate (reference)
userSchema.virtual("orders", {
  ref: "Order",
  localField: "_id",
  foreignField: "userId"
})

// ─── Middleware (Hooks) ───────────────────────────────────────────────
const bcrypt = require("bcrypt")

// Pre-save hook
userSchema.pre("save", async function(next) {
  if (this.isModified("password")) {
    this.password = await bcrypt.hash(this.password, 12)
  }
  next()
})

// Post-save hook
userSchema.post("save", function(doc, next) {
  console.log(`User ${doc.name} saved`)
  next()
})

// Pre-find hook
userSchema.pre(/^find/, function(next) {
  this.find({ isActive: { $ne: false } })  // auto-filter deleted
  next()
})

// ─── Instance Methods ─────────────────────────────────────────────────
userSchema.methods.comparePassword = async function(candidatePassword) {
  return bcrypt.compare(candidatePassword, this.password)
}

// ─── Static Methods ───────────────────────────────────────────────────
userSchema.statics.findByEmail = function(email) {
  return this.findOne({ email: email.toLowerCase() })
}

// ─── Index on schema ─────────────────────────────────────────────────
userSchema.index({ email: 1 }, { unique: true })
userSchema.index({ role: 1, createdAt: -1 })

// ─── Create Model ─────────────────────────────────────────────────────
const User = mongoose.model("User", userSchema)

// ─── CRUD with Mongoose ───────────────────────────────────────────────
// Create
const user = await User.create({ name: "Alice", email: "alice@example.com" })

// Read
const allUsers = await User.find({ role: "user" }).select("name email").lean()
const oneUser = await User.findById(id).populate("orders")

// Update
const updated = await User.findByIdAndUpdate(
  id,
  { $set: { name: "Alice Smith" } },
  { new: true, runValidators: true }
)

// Delete
await User.findByIdAndDelete(id)
// Soft delete:
await User.findByIdAndUpdate(id, { isActive: false })

// Query Builder
const users = await User
  .find({ age: { $gte: 18 } })
  .where("role").equals("user")
  .select("-password -__v")
  .sort("-createdAt")
  .limit(10)
  .skip(0)
  .lean()   // returns plain JS object, no Mongoose overhead

// Aggregation with Mongoose
const stats = await User.aggregate([
  { $match: { isActive: true } },
  { $group: { _id: "$role", count: { $sum: 1 } } }
])
```

---

## 25. MongoDB Atlas & Cloud Features

### 25.1 Atlas Connection

```javascript
// Atlas connection string
const uri = "mongodb+srv://user:password@cluster0.abc123.mongodb.net/myDatabase?retryWrites=true&w=majority"

const client = new MongoClient(uri, {
  serverApi: {
    version: ServerApiVersion.v1,
    strict: true,
    deprecationErrors: true
  }
})
```

### 25.2 Atlas Data API

```javascript
// REST API (no driver needed — HTTP only)
const response = await fetch(
  "https://data.mongodb-api.com/app/data-abcde/endpoint/data/v1/action/find",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "api-key": "YOUR_API_KEY"
    },
    body: JSON.stringify({
      dataSource: "Cluster0",
      database: "myDatabase",
      collection: "users",
      filter: { role: "admin" },
      projection: { name: 1, email: 1 }
    })
  }
)

const { documents } = await response.json()
```

### 25.3 Atlas Vector Search

```javascript
// Create vector search index (via Atlas UI or CLI)
// {
//   "fields": [{
//     "type": "vector",
//     "path": "embedding",
//     "numDimensions": 1536,
//     "similarity": "cosine"
//   }]
// }

// Semantic search with embeddings
db.articles.aggregate([
  {
    $vectorSearch: {
      index: "vector_index",
      path: "embedding",
      queryVector: [0.1, -0.2, 0.3, /* ... 1536 dimensions */],
      numCandidates: 100,
      limit: 10,
      filter: { category: "technology" }  // pre-filter
    }
  },
  {
    $project: {
      title: 1,
      summary: 1,
      score: { $meta: "vectorSearchScore" }
    }
  }
])
```

### 25.4 Atlas Triggers

```javascript
// Database Trigger (runs on insert/update/delete)
// Configured in Atlas UI — Function code:
exports = async function(changeEvent) {
  const { operationType, fullDocument } = changeEvent

  if (operationType === "insert") {
    // Send welcome email
    const emailService = context.services.get("EmailService")
    await emailService.send({
      to: fullDocument.email,
      subject: "Welcome!",
      body: `Hello ${fullDocument.name}!`
    })
  }
}

// Scheduled Trigger
exports = async function() {
  const db = context.services.get("mongodb-atlas").db("myDatabase")
  const thirtyDaysAgo = new Date(Date.now() - 30 * 24 * 60 * 60 * 1000)

  await db.collection("sessions").deleteMany({
    lastAccessedAt: { $lt: thirtyDaysAgo }
  })
}
```

---

## 26. Backup & Restore

```bash
# ─── mongodump & mongorestore ──────────────────────────────────────────

# Dump entire server
mongodump --host localhost:27017 --out /backup/dump/

# Dump specific database
mongodump --db myDatabase --out /backup/dump/

# Dump specific collection
mongodump --db myDatabase --collection users --out /backup/dump/

# Dump with query filter
mongodump --db myDatabase --collection orders \
  --query '{"status":"completed"}' --out /backup/dump/

# Dump with authentication
mongodump --uri "mongodb://admin:password@localhost:27017/admin" \
  --out /backup/dump/

# Restore entire dump
mongorestore --host localhost:27017 /backup/dump/

# Restore specific database
mongorestore --db myDatabase /backup/dump/myDatabase/

# Restore with drop (overwrite existing)
mongorestore --drop --db myDatabase /backup/dump/myDatabase/

# ─── mongoexport & mongoimport (JSON/CSV) ────────────────────────────
# Export to JSON
mongoexport --db myDatabase --collection users \
  --fields name,email,role --out users.json

# Export to CSV
mongoexport --db myDatabase --collection users \
  --type csv --fields name,email,age --out users.csv

# Import from JSON
mongoimport --db myDatabase --collection users \
  --file users.json --jsonArray

# Import from CSV
mongoimport --db myDatabase --collection users \
  --type csv --headerline --file users.csv

# ─── Atlas Backup (Cloud) ─────────────────────────────────────────────
# Atlas offers: Continuous Cloud Backup, Snapshot-based backup
# Configured via Atlas UI → Clusters → Backup tab
# Supports point-in-time restore, cross-region restore
```

---

## 27. Monitoring & Diagnostics

```javascript
// ─── Server Status ────────────────────────────────────────────────────
db.serverStatus()
// Key metrics:
// .connections.current       — active connections
// .opcounters.insert/query   — operations since start
// .wiredTiger.cache          — cache usage
// .repl                      — replication lag
// .mem.resident              — memory usage (MB)

// ─── Collection Stats ─────────────────────────────────────────────────
db.users.stats({scale: 1024 * 1024})  // in MB
// .count          — document count
// .size           — data size
// .avgObjSize     — avg document size
// .totalIndexSize — all index sizes
// .indexSizes     — per-index sizes

// ─── Database Stats ───────────────────────────────────────────────────
db.stats({ scale: 1024 * 1024 })   // in MB

// ─── Current Operations ───────────────────────────────────────────────
db.currentOp({
  "active": true,
  "secs_running": { "$gt": 3 },
  "ns": /myDatabase/
})

// ─── Top Command (per-collection activity) ────────────────────────────
db.adminCommand({ top: 1 })

// ─── mongotop (CLI) ───────────────────────────────────────────────────
// mongotop --host localhost:27017 5   (refresh every 5 seconds)

// ─── mongostat (CLI) ──────────────────────────────────────────────────
// mongostat --host localhost:27017 1  (refresh every 1 second)
// Shows: insert/query/update/delete/command rates, connections, memory

// ─── Slow Query Log ───────────────────────────────────────────────────
// mongod.conf:
// operationProfiling:
//   mode: slowOp
//   slowOpThresholdMs: 100

// ─── Atlas Monitoring ─────────────────────────────────────────────────
// Atlas → Metrics tab: Real-time charts for:
// Opcounters, Connections, Network, Disk I/O, Replication lag
// Built-in alerts for high latency, low disk space, etc.
```

---

## 28. Advanced Aggregation Patterns

### 28.1 Window Functions

```javascript
db.sales.aggregate([
  { $sort: { date: 1 } },
  {
    $setWindowFields: {
      partitionBy: "$salesRep",      // group like GROUP BY
      sortBy: { date: 1 },
      output: {
        // Running total
        runningTotal: {
          $sum: "$amount",
          window: { documents: ["unbounded", "current"] }
        },
        // 7-day rolling average
        rollingAvg7: {
          $avg: "$amount",
          window: { range: [-6, 0], unit: "day" }
        },
        // Rank within partition
        rank: { $rank: {} },
        denseRank: { $denseRank: {} },
        rowNumber: { $documentNumber: {} },
        // Lead/lag
        prevAmount: { $shift: { output: "$amount", by: -1 } },
        nextAmount: { $shift: { output: "$amount", by: 1 } }
      }
    }
  }
])
```

### 28.2 Pivot / Transpose Data

```javascript
// Turn rows into columns (pivot)
db.scores.aggregate([
  {
    $group: {
      _id: "$studentId",
      subjects: {
        $push: { subject: "$subject", score: "$score" }
      }
    }
  },
  {
    $project: {
      math: {
        $reduce: {
          input: "$subjects",
          initialValue: null,
          in: {
            $cond: [{ $eq: ["$$this.subject", "math"] }, "$$this.score", "$$value"]
          }
        }
      },
      english: {
        $reduce: {
          input: "$subjects",
          initialValue: null,
          in: {
            $cond: [{ $eq: ["$$this.subject", "english"] }, "$$this.score", "$$value"]
          }
        }
      }
    }
  }
])
```

### 28.3 Recursive Lookups

```javascript
// Get full organization chart
db.employees.aggregate([
  { $match: { role: "CEO" } },
  {
    $graphLookup: {
      from: "employees",
      startWith: "$_id",
      connectFromField: "_id",
      connectToField: "reportsTo",
      as: "allReports",
      maxDepth: 10,
      depthField: "hierarchyLevel"
    }
  },
  {
    $project: {
      name: 1,
      orgChart: {
        $map: {
          input: { $sortArray: { input: "$allReports", sortBy: { hierarchyLevel: 1 } } },
          as: "emp",
          in: {
            name: "$$emp.name",
            level: "$$emp.hierarchyLevel",
            title: "$$emp.title"
          }
        }
      }
    }
  }
])
```

### 28.4 Complex Real-World Pipeline

```javascript
// E-commerce: monthly revenue by category with % of total
db.orders.aggregate([
  // 1. Only completed orders in 2024
  {
    $match: {
      status: "completed",
      createdAt: {
        $gte: ISODate("2024-01-01"),
        $lt: ISODate("2025-01-01")
      }
    }
  },
  // 2. Expand order items
  { $unwind: "$items" },
  // 3. Join with products
  {
    $lookup: {
      from: "products",
      localField: "items.productId",
      foreignField: "_id",
      as: "product"
    }
  },
  { $unwind: "$product" },
  // 4. Group by month + category
  {
    $group: {
      _id: {
        month: { $month: "$createdAt" },
        year: { $year: "$createdAt" },
        category: "$product.category"
      },
      revenue: { $sum: { $multiply: ["$items.qty", "$items.price"] } },
      orderCount: { $sum: 1 }
    }
  },
  // 5. Add % of monthly total using window function
  {
    $setWindowFields: {
      partitionBy: { month: "$_id.month", year: "$_id.year" },
      output: {
        monthTotal: { $sum: "$revenue", window: { documents: ["unbounded", "unbounded"] } }
      }
    }
  },
  {
    $addFields: {
      percentOfMonth: {
        $multiply: [{ $divide: ["$revenue", "$monthTotal"] }, 100]
      }
    }
  },
  // 6. Sort
  { $sort: { "_id.year": 1, "_id.month": 1, revenue: -1 } },
  // 7. Shape output
  {
    $project: {
      _id: 0,
      year: "$_id.year",
      month: "$_id.month",
      category: "$_id.category",
      revenue: { $round: ["$revenue", 2] },
      orderCount: 1,
      percentOfMonth: { $round: ["$percentOfMonth", 1] }
    }
  }
])
```

---

## 29. Schema Validation

MongoDB allows you to enforce document structure using **JSON Schema validation**.

```javascript
// Create collection with validation
db.createCollection("products", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      title: "Product Validation",
      required: ["name", "price", "category", "sku"],
      properties: {
        name: {
          bsonType: "string",
          minLength: 1,
          maxLength: 200,
          description: "Product name — required string"
        },
        price: {
          bsonType: ["double", "decimal"],
          minimum: 0,
          description: "Price — must be a non-negative number"
        },
        category: {
          bsonType: "string",
          enum: ["electronics", "clothing", "food", "books", "other"],
          description: "Must be one of the allowed categories"
        },
        sku: {
          bsonType: "string",
          pattern: "^[A-Z]{3}-[0-9]{6}$",
          description: "SKU format: 3 uppercase letters - 6 digits"
        },
        stock: {
          bsonType: "int",
          minimum: 0
        },
        tags: {
          bsonType: "array",
          items: { bsonType: "string" },
          uniqueItems: true
        },
        dimensions: {
          bsonType: "object",
          required: ["width", "height", "depth"],
          properties: {
            width: { bsonType: "double", minimum: 0 },
            height: { bsonType: "double", minimum: 0 },
            depth: { bsonType: "double", minimum: 0 },
            unit: { bsonType: "string", enum: ["cm", "in"] }
          }
        }
      },
      additionalProperties: false  // disallow extra fields
    }
  },
  validationLevel: "strict",    // "strict" (default) or "moderate"
  validationAction: "error"     // "error" (reject) or "warn" (log only)
})

// Add/modify validation on existing collection
db.runCommand({
  collMod: "products",
  validator: { $jsonSchema: { /* ... */ } },
  validationLevel: "moderate",
  validationAction: "warn"
})

// Bypass validation (requires bypassDocumentValidation)
db.products.insertOne(
  { name: "Test", price: -1 },
  { bypassDocumentValidation: true }
)

// List validation rules
db.getCollectionInfos({ name: "products" })[0].options.validator
```

---

## 30. Capped Collections & TTL Indexes

### 30.1 Capped Collections

Fixed-size collections that automatically overwrite the oldest documents when full — ideal for logs, caches, and event queues.

```javascript
// Create capped collection
db.createCollection("appLogs", {
  capped: true,
  size: 10485760,   // max size in bytes (10 MB)
  max: 10000        // max document count (optional)
})

// Convert existing to capped
db.runCommand({ convertToCapped: "appLogs", size: 10485760 })

// Capped collections maintain insertion order
// Natural sort (insertion order)
db.appLogs.find().sort({ $natural: -1 })   // newest first
db.appLogs.find().sort({ $natural: 1 })    // oldest first

// Tailable cursor (like tail -f on a log file)
const cursor = db.appLogs.find({}, { tailable: true, awaitData: true })
while (await cursor.hasNext()) {
  const doc = await cursor.next()
  console.log(doc.message)
}
```

### 30.2 TTL Indexes

Automatically delete documents after a specified time period.

```javascript
// Delete documents after 1 hour based on createdAt
db.sessions.createIndex(
  { createdAt: 1 },
  { expireAfterSeconds: 3600 }
)

// Delete at a specific absolute time (set expireAt field)
db.jobs.createIndex(
  { expireAt: 1 },
  { expireAfterSeconds: 0 }   // delete when current time passes expireAt
)

// Insert with specific expiration
db.jobs.insertOne({
  task: "send-newsletter",
  createdAt: new Date(),
  expireAt: new Date(Date.now() + 24 * 60 * 60 * 1000)  // expires in 24 hours
})

// Modify TTL on existing index
db.runCommand({
  collMod: "sessions",
  index: {
    name: "createdAt_1",
    expireAfterSeconds: 7200    // change to 2 hours
  }
})
```

---

## 🔑 Quick Reference Cheatsheet

```javascript
// ── Connections ──────────────────────────────────────────────────────
mongosh "mongodb+srv://user:pass@cluster.mongodb.net/db"

// ── Database ──────────────────────────────────────────────────────────
use myDb                    // switch database
db.dropDatabase()           // drop it
show dbs                    // list all

// ── Collections ───────────────────────────────────────────────────────
db.createCollection("name")
db.name.drop()
show collections

// ── CRUD Shortcuts ────────────────────────────────────────────────────
db.col.insertOne({})        db.col.insertMany([])
db.col.find({})             db.col.findOne({})
db.col.updateOne({},{})     db.col.updateMany({},{})
db.col.replaceOne({},{})    db.col.findOneAndUpdate({},{})
db.col.deleteOne({})        db.col.deleteMany({})

// ── Query Operators ───────────────────────────────────────────────────
$eq $ne $gt $gte $lt $lte $in $nin
$and $or $nor $not
$exists $type $regex $expr $where
$all $size $elemMatch

// ── Update Operators ──────────────────────────────────────────────────
$set $unset $rename $inc $mul $min $max $currentDate
$push $pull $pop $addToSet $pullAll
$ $[] $[identifier]

// ── Aggregation Stages ────────────────────────────────────────────────
$match $project $group $sort $limit $skip
$lookup $unwind $addFields $replaceRoot
$facet $bucket $bucketAuto $sortByCount
$count $sample $out $merge
$setWindowFields $densify $fill
$graphLookup $unionWith

// ── Indexes ───────────────────────────────────────────────────────────
db.col.createIndex({ field: 1 })         // ascending
db.col.createIndex({ field: "text" })    // text
db.col.createIndex({ loc: "2dsphere" })  // geospatial
db.col.getIndexes()
db.col.dropIndex("name")

// ── Admin ─────────────────────────────────────────────────────────────
db.serverStatus()
db.currentOp()
db.killOp(opId)
db.setProfilingLevel(1, {slowms: 100})
rs.status()
sh.status()
```

---

## 📖 Further Resources

- **Official Docs**: [docs.mongodb.com](https://docs.mongodb.com)
- **MongoDB University**: [learn.mongodb.com](https://learn.mongodb.com) (free courses)
- **Atlas**: [cloud.mongodb.com](https://cloud.mongodb.com) (free tier available)
- **Mongoose Docs**: [mongoosejs.com/docs](https://mongoosejs.com/docs)
- **MongoDB Compass**: GUI client for visual query building and index management
- **Atlas Charts**: Built-in data visualization tool

---

*Guide covers MongoDB 7.x. Some features may differ in older versions.*
