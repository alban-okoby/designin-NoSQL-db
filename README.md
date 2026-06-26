# NoSQL Database Design for E-Commerce Platform

This repository presents the design of a NoSQL database for a high‑throughput e‑commerce application.  
It addresses two stages: an **initial schema** based on core business requirements, and a **refactored schema** that introduces analytics, high availability, and massive scalability.

---

## 1. Initial Schema Design

### 1.1 Key Entities & Relationships
- **Users** – customer accounts (profile, addresses, credentials).
- **Products** – catalog items (name, description, price, stock, categories).
- **Orders** – purchase records (customer, items, total, status, delivery info).

Relationships:
- A user can place many orders (1‑to‑N).
- An order contains many products (N‑to‑N, captured as embedded order items).

### 1.2 NoSQL Model: Document‑Oriented (MongoDB)

**Why document model?**  
- Product catalogs map naturally to documents with flexible attributes.
- Orders can embed line items, avoiding costly joins.
- High write throughput is supported by horizontal scaling (sharding).
- Rich indexing (single field, compound, text) covers search and lookup patterns.

### 1.3 Collection Design

#### `users` Collection
```json
{
  "_id": ObjectId,
  "email": "string",
  "name": "string",
  "addresses": [
    { "type": "shipping", "street": "...", "city": "...", "zip": "..." }
  ],
  "createdAt": ISODate
}
```
indexes: unique on email.

###  Products Collection
```json
{
  "_id": ObjectId,
  "name": "string",
  "description": "string",
  "price": NumberDecimal,
  "categories": ["string"],
  "stock": NumberInt,
  "attributes": { "color": "red", "size": "M" },   // flexible
  "createdAt": ISODate
}
```
##### Indexes:

- { categories: 1 } for browsing.

- { name: "text", description: "text" } for full‑text search.

- { price: 1 } for price range queries.

### Orders Collection
```json 
{
  "_id": ObjectId,
  "userId": ObjectId,            // reference to users
  "items": [
    {
      "productId": ObjectId,
      "name": "string",          // denormalised product name
      "price": NumberDecimal,
      "quantity": NumberInt
    }
  ],
  "total": NumberDecimal,
  "status": "string",            // "pending", "shipped", "delivered", etc.
  "shippingAddress": { ... },
  "createdAt": ISODate,
  "updatedAt": ISODate
}
```

#### Indexes:

- { userId: 1, createdAt: -1 } to retrieve user’s order history.

- { status: 1 } for order‑state queries.

- { createdAt: 1 } for time‑based partitioning (shard key candidate).

### Scalability & Consistency Considerations
- High write throughput on orders: Use sharding on the orders collection with a monotonically increasing shard key like _id or a hashed userId. A hashed shard key distributes writes evenly.

- Product catalog read‑heavy: Ensure the products collection is replicated across all shards. Add read preference "nearest" to reduce latency.

- Consistency for order status: Use write concern { w: "majority" } and read concern "majority" for order updates to guarantee that customer‑facing order status is strongly consistent.

## Refactored Schema (New Requirements)
### 1 New Requirements
- Analytics: Run large‑scale analytical queries on product trends and sales data.

- High Availability & Partition Tolerance: The system must remain operational during network partitions and serve a global user base.

### 2 Refactoring Strategies
#### Sharding
- products: Shard by _id (hashed) to evenly distribute reads.
- orders: Switch shard key to { region: 1, createdAt: 1 }. The region field is added to the order document based on the customer’s shipping country. This allows geo‑localised shards for faster access and easier analytics per region.

- users: Shard by email hashed to avoid hot spots.

#### Replication & High Availability
- Deploy a multi‑region replica set for every shard. Each shard holds a primary and secondaries in different availability zones.

- Use a Global Cluster (MongoDB Atlas) with geo‑partitioned shards. Read and write operations are automatically routed to the nearest geographic region.

- Set write concern "majority" but with j: true (journal) for critical writes (orders, payments).

- For analytics and browsing, tolerate slightly stale reads by using read concern "local" or "available" on secondaries, improving performance and availability.

#### Denormalisation for Analytics
- Add an analytics_sales collection that stores pre‑aggregated daily summaries:

```json
{
  "_id": "2026-06-26:productId:123",
  "date": ISODate("2026-06-26"),
  "productId": ObjectId,
  "productName": "string",
  "totalQuantitySold": NumberInt,
  "totalRevenue": NumberDecimal,
  "orderCount": NumberInt
}
```

- This collection is maintained asynchronously via Change Streams on the orders collection. When an order status reaches "delivered", a background worker upserts the daily stats. This avoids heavy aggregation queries on the operational orders collection.

- Additional indexes: { date: 1, productId: 1 } and { productName: "text" } for search‑driven analytics.

- For ad‑hoc analytics that cannot be pre‑computed, use MongoDB Atlas Data Lake or export data to a column‑oriented store (e.g., BigQuery), but the core operational database stays optimised for OLTP.

## 3 Final Refactored Data Model Overview

| Collection         | Shard Key                          | Indexes (additional)                        | Remarks                                           |
|--------------------|------------------------------------|---------------------------------------------|---------------------------------------------------|
| `users`            | `hashed(email)`                    | –                                           | Globally balanced, high cardinality.              |
| `products`         | `hashed(_id)`                      | `{ name: "text", description: "text" }`     | Full‑text search still available on each shard.   |
| `orders`           | `{ region: 1, createdAt: 1 }`     | `{ userId: 1, createdAt: -1 }`              | Region enables locality and partition tolerance.  |
| `analytics_sales`  | (none – small, replicated)         | `{ date: 1 }`, `{ productId: 1 }`           | Pre‑aggregated, stored on a dedicated small shard.|

#### High‑level architecture:

- 3‑shard cluster per geographic region (NA, EU, APAC).

- Each shard is a 3‑node replica set.

- Orders contain a region field assigned at write time.

- The application uses zone sharding to associate each region’s data with its local shards.

- The analytics_sales collection is not sharded; it resides on a single, well‑provisioned replica set because it is read‑heavy and relatively small.

#### 4 CAP Trade‑offs
- The system prioritises Availability and Partition Tolerance (AP). In the event of a network partition, the local region can still accept orders because a primary exists in that region’s shard.

- Consistency for order status is maintained within a region using majority writes, but cross‑region replication is eventually consistent. A customer may see a slight delay in order status updates when travelling across regions – an acceptable trade‑off.

- The analytics data is eventually consistent by design (built from the order stream), which is perfectly acceptable for trend analysis.


## Short Reflection Report
Refactoring the e‑commerce schema to accommodate analytics and high availability forced me to think deeply about trade‑offs. The initial design was straightforward: normalised documents for users, products, and orders, with indexes to support the main queries. The biggest challenge came from the analytics requirement. Running aggregate queries directly on the orders collection, especially under high write loads, would degrade operational performance. To solve this, I introduced a denormalised analytics_sales collection that pre‑computes daily metrics using change streams. This removed the need to lock or scan millions of order documents for every analytical query.

Shifting to a globally available, partition‑tolerant architecture required a more complex sharding strategy. Adding a region field to every order allowed us to geographically pin data near its users, which improved latency and ensured that a network partition in one region would not impact another. The most difficult decision was accepting eventual consistency for cross‑region views. While order status is strongly consistent within a region, a user might briefly see outdated data when accessing their order history from a different continent. However, this trade‑off was necessary to meet the high‑availability goal without sacrificing write throughput.

The refactor significantly improved scalability and query performance. By pre‑aggregating sales data, the analytics dashboard loads in milliseconds instead of minutes. The geo‑sharding strategy allows the system to handle thousands of transactions per second per region, with automatic failover ensuring continuous operation. This exercise demonstrated that NoSQL schema design is not a one‑time task; it evolves as business needs grow, and careful denormalisation and sharding are essential for real‑world applications.

## 4. How to Use This Design
Clone this repository.

- Review the two schema files (initial-schema.md and refactored-schema.md) for the complete JSON examples and index definitions.

- Use mongosh or MongoDB Compass to create the collections and indexes as described.

- For the refactored version, refer to the sharding commands in setup-sharding.js.

- Run the provided analytics-worker.js (Node.js) to simulate the change stream that populates the analytics_sales collection.