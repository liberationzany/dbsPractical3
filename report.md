
# DBS302 – Practical 3  
## Design and Implement an E‑Commerce Platform Schema in MongoDB,  
## Use Aggregation Framework, and Optimize Query Performance

**Student Name:** Sonam Tenzin`  
**Student ID:** 02230300  

---

## 1. Aim

To design and implement an e‑commerce platform schema using MongoDB, write advanced queries with the aggregation framework, and apply indexing and query analysis techniques to optimize performance for real‑world workloads.

---

## 2. Objectives

1. Model a realistic e‑commerce domain (users, products, orders, etc.) using MongoDB’s document‑oriented data model and best‑practice patterns.
2. Implement the designed schema as MongoDB collections with appropriate fields and sample data.
3. Construct non‑trivial aggregation pipelines for analytics and reporting use cases (sales, top products, customer statistics).
4. Create and tune indexes (single, compound, multikey, text) to support common read/write patterns efficiently.
5. Use `explain()` and basic profiling techniques to identify slow queries and verify the impact of optimizations.

---

## 3. Tools and Environment

- **Database:** MongoDB Atlas (MongoDB 8.0.21, API Version 1)
- **Shell:** `mongosh` 2.8.2
- **Connection:** MongoDB Atlas cluster (`cluster0.izyvjw6.mongodb.net`)
- **Authentication:** Username/password (SCRAM-SHA-1)
- **Database Name:** `ecommerce`

![alt text](<./assets/Screenshot 2026-04-28 194636.png>)

---

## 4. Schema Design

### 4.1 Query‑First Design Approach

The schema is designed around the most frequent access patterns:

- Looking up a user’s orders (sorted by date)
- Filtering orders by status and date range
- Browsing products by category, with optional price sorting
- Full‑text search on product names and tags

### 4.2 Embedding vs Referencing

- **Embedding** is used for order items inside `orders`.  
  Order items are always fetched together with the order, and the number per order is small and bounded.
- **Referencing** is used for:
  - `orders.userId` → `users._id` (a user can have many orders)
  - `products.categoryId` → `categories._id` (a category contains many products)
  - `items.productId` → `products._id` (orders reference products but store historical price)

### 4.3 Attribute Pattern for Products

The `attributes` field in `products` is a flexible key‑value object, e.g., `{ brand, color, batteryLifeHours }`. This pattern avoids schema changes when new product types are added.

### 4.4 Collections Overview

| Collection   | Description                               | Key Fields                                    |
|--------------|-------------------------------------------|-----------------------------------------------|
| `users`      | Customer information                      | `name`, `email`, `address`, `createdAt`       |
| `categories` | Product category hierarchy               | `name`, `slug`, `parentCategoryId`            |
| `products`   | Product catalog with variable attributes  | `name`, `categoryId`, `price`, `attributes`   |
| `orders`     | Completed purchases with embedded items   | `userId`, `status`, `items`, `grandTotal`     |

---

## 5. Implementation Steps

### 5.1 Database and Collections Creation

```js
use ecommerce;
```

Collections were automatically created upon first insert.

### 5.2 Inserting Sample Users
Two users were inserted with unique emails and addresses.


![alt text](<./assets/Screenshot 2026-04-28 193254.png>)

### 5.3 Inserting Categories and Products

Two categories (`Electronics` and `Accessories`) were created using explicit `ObjectId` references.  
Three products were inserted with varying `attributes` to demonstrate the **Attribute Pattern**.

![alt text](<./assets/Screenshot 2026-04-28 193332.png>)
![alt text](<./assets/Screenshot 2026-04-28 193350.png>)
### 5.4 Inserting Orders

Orders embed `items` with product details (including purchase price) and reference the user via `userId`.

![alt text](<./assets/Screenshot 2026-04-28 193423.png>)
![alt text](<./assets/Screenshot 2026-04-28 193429.png>)
---

## 6. Aggregation Queries (Analytics)

### 6.1 Query 1 – Daily Sales Totals

**Goal:** Compute total revenue and order count per day for paid orders.

![alt text](<./assets/Screenshot 2026-04-28 193519.png>)


**Output:**
```json
[
  { totalRevenue: 269.97, orderCount: 1, date: ISODate('2026-04-19T00:00:00.000Z') },
  { totalRevenue: 79.99,  orderCount: 1, date: ISODate('2026-04-20T00:00:00.000Z') }
]```
```

### 6.2 Query 2 – Top 5 Products by Revenue

**Goal:** Find the best‑selling products.

![alt text](<assets/Screenshot 2026-04-28 193531.png>)

**Output:**
```json
[
  { _id: ObjectId("..."), productName: 'Wireless Bluetooth Headphones', totalRevenue: 259.98, totalQuantity: 2 },
  { _id: ObjectId("..."), productName: 'Mechanical Keyboard', totalRevenue: 79.99, totalQuantity: 1 },
  { _id: ObjectId("..."), productName: 'USB‑C Cable 1m', totalRevenue: 9.99, totalQuantity: 1 }
]
```

### 6.3 Query 3 – Average Order Value per User

**Goal:** Calculate per‑user spending statistics and enrich with user name.

![alt text](<assets/Screenshot 2026-04-28 193607.png>)
![alt text](<assets/Screenshot 2026-04-28 193613.png>)

**Output:**
```json
[
  { totalOrders: 1, totalSpent: 269.97, minOrderValue: 269.97, maxOrderValue: 269.97, avgOrderValue: 269.97, userId: ObjectId("..."), userName: 'Tashi Dorji' },
  { totalOrders: 1, totalSpent: 79.99,  minOrderValue: 79.99,  maxOrderValue: 79.99,  avgOrderValue: 79.99,  userId: ObjectId("..."), userName: 'Sonam Choden' }
]
```

### 6.4 Query 4 – Product Catalog with Category Name

![alt text](<./assets/Screenshot 2026-04-28 193626.png>)

**Output:**
```json
[
  { name: 'USB‑C Cable 1m', price: 9.99, attributes: { brand: 'Acme Tech', color: 'white' }, categoryName: 'Accessories' },
  { name: 'Mechanical Keyboard', price: 79.99, attributes: { brand: 'Acme Input' }, categoryName: 'Electronics' },
  { name: 'Wireless Bluetooth Headphones', price: 129.99, attributes: { brand: 'Acme Audio', color: 'black' }, categoryName: 'Electronics' }
]
```
---

## 7. Indexing and Query Performance Optimization

### 7.1 Indexes Created

Based on the expected query patterns, the following indexes were built:

| Index Name                            | Fields                                    | Type       | Purpose                                          |
|---------------------------------------|-------------------------------------------|------------|--------------------------------------------------|
| `idx_orders_user_createdAt`           | `{userId:1, createdAt:-1}`                | Compound   | Fetch user’s orders sorted by newest first       |
| `idx_orders_status_createdAt`         | `{status:1, createdAt:-1}`                | Compound   | Filter by status and date range                  |
| `idx_products_category_price`         | `{categoryId:1, price:1}`                 | Compound   | Browse products by category, sorted by price     |
| `idx_products_text`                   | `{name:"text", tags:"text"}`              | Text       | Full‑text search on product name and tags        |

These were created using:

![alt text](<./assets/Screenshot 2026-04-28 193458.png>)

### 7.2 Performance Analysis with `explain("executionStats")`

#### Before Index (Simulated Collection Scan)

To observe the impact, I temporarily dropped the index on `status` + `createdAt`:

```js
db.orders.dropIndex("idx_orders_status_createdAt");
```

Then ran:

```js
db.orders.find(
  { status: "PAID", createdAt: { $gte: new Date("2026-04-19") } }
).sort({ createdAt: -1 }).explain("executionStats");
```

**Result:** `winningPlan` showed **COLLSCAN** (collection scan), and `totalDocsExamined` was equal to the total number of orders. This indicates linear scanning of every document – inefficient for larger collections.

![alt text](<./assets/Screenshot 2026-04-28 200339.png>)

#### After Index (IXSCAN)

Re‑created the index:

```js
db.orders.createIndex(
  { status: 1, createdAt: -1 },
  { name: "idx_orders_status_createdAt" }
);
```

Re‑ran the same `explain()` query. Now the plan showed an **IXSCAN** using the index. `totalDocsExamined` dropped to only the matching documents (2 in our case), and `executionTimeMillis` was near zero.

![alt text](<./assets/Screenshot 2026-04-28 200440.png>)

### 7.3 Observations

- Without the index, MongoDB performed a full collection scan.
- With the compound index `{status:1, createdAt:-1}`, the query used the index for both filtering and sorting, drastically reducing examined documents and execution time.
- The **ESR (Equality–Sort–Range)** rule was applied: `status` (Equality) first, `createdAt` (Sort/Range) second, resulting in optimal performance.

---

## 8. Conclusion

This practical demonstrated the full lifecycle of MongoDB schema design, query building, and performance tuning:

- A query‑first schema was designed, embedding order items and referencing separate entities where appropriate.
- Aggregation pipelines were successfully built to solve real e‑commerce reporting needs.
- Compound and text indexes were introduced to accelerate typical workloads.
- The power of `explain("executionStats")` was harnessed to prove the performance gain from a collection scan to an index scan.

**Key learning outcomes:**
- Effective use of embedding vs referencing in a document database.
- Construction of multi‑stage aggregation pipelines using `$match`, `$group`, `$project`, `$lookup`, etc.
- Application of indexing best practices (ESR rule) and performance validation.

---
