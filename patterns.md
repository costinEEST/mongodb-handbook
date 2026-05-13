# MongoDB schema & data modeling patterns

MongoDB stores data as flexible JSON-like documents that can contain nested objects and arrays. That flexibility is exactly why schema design matters _more_ here than in SQL — there is no enforced normal form, so the wrong shape can silently kill performance. The golden rule: **model for how your application reads data, not for how the data exists in the real world.**

---

## 1. Embedded document pattern (denormalization)

Store related data inside the same document. Best when the sub-data is always read together with the parent and has a bounded size.

```js
{
  _id: 1,
  name: "Ana",
  addresses: [
    { type: "home", city: "Cluj",      street: "Main 10"   },
    { type: "work", city: "Timisoara", street: "Office 3"  }
  ]
}
```

```js
db.users.findOne({ name: "Ana" }); // user + addresses in one read
```

**Good for:** one-to-few relationships; data always read/written together.  
**Avoid when:** the embedded array is unbounded (documents are capped at 16 MB).

---

## 2. Reference pattern (normalization)

Store an `ObjectId` pointing to another collection — equivalent to a foreign key, resolved via `$lookup` or a second query.

```js
// customers
{ _id: 100, name: "Ana", email: "ana@test.com" }

// orders
{ _id: 1, customerId: 100, total: 250 }
```

```js
db.orders.find({ customerId: 100 });
```

**Good for:** one-to-many or many-to-many; data that changes independently; large sub-documents.  
**Tradeoff:** requires a join (`$lookup`) or an extra round-trip.

---

## 3. Extended reference pattern

Keep the reference ID _and_ duplicate a small, stable subset of the referenced document's fields to avoid a `$lookup` on every read.

```js
// Full customer lives in its own collection
{ _id: 100, name: "Ana", email: "ana@test.com", loyaltyPoints: 840 }

// Order embeds only what order screens need — snapshotted at creation time
{
  _id: 1,
  customer: {
    _id: 100,
    name: "Ana",
    shippingAddress: { city: "Cluj", street: "Main 10" }
  },
  total: 250
}
```

The snapshot semantics are intentional: a shipping address on a historical order should _not_ change if the customer later moves.

**Good for:** orders, invoices, audit trails, read-heavy pages.  
**Tradeoff:** mutable duplicated fields (e.g. a display name) must be updated in both places when they change.

---

## 4. Subset pattern

When a document has a large array but the application usually needs only a small part of it, keep a bounded "hot" subset inline and move the rest to a separate collection.

```js
// products — only the two most recent reviews inline
{
  _id: 1,
  name: "Laptop",
  recentReviews: [
    { user: "u1", rating: 5, text: "Great keyboard" },
    { user: "u2", rating: 4, text: "Good value"     }
  ],
  reviewCount: 1200
}

// product_reviews — full history
{ productId: 1, user: "u3", rating: 3, text: "Fan is loud" }
```

**Good for:** latest N reviews, top comments, preview of related items.  
**Tradeoff:** keeping the inline subset fresh requires extra write logic.

---

## 5. Bucket pattern

Group many small related records into time-windowed (or otherwise bounded) "bucket" documents instead of one document per event. Reduces document count and improves range queries dramatically.

```js
{
  sensorId: "temp-01",
  hour: ISODate("2026-05-13T14:00:00Z"),
  count: 60,
  readings: [
    { t: "14:00", v: 22.1 },
    { t: "14:01", v: 22.3 }
    // … up to 60 entries
  ],
  // pre-aggregated — no scan needed for dashboards
  minTemp: 21.8,
  maxTemp: 22.5,
  sumTemp: 1327.4
}
```

**Good for:** IoT, metrics, logs, financial ticks — any high-volume append-only stream.  
**Tip:** pre-aggregate `min`, `max`, `sum` inside the bucket; reads become O(1) for common dashboard queries.

---

## 6. Computed pattern

Store pre-computed values that would otherwise require an expensive aggregation on every read. Update the stored value whenever the source data changes.

```js
// Updated on every sale, never recomputed at read time
{
  _id: "product:A1:2026-05",
  productId: ObjectId("aaa"),
  month: "2026-05",
  totalSold: 4312,
  revenue: 517440,
  avgOrderQty: 1.8
}
```

**Good for:** dashboards, leaderboards, order totals, average ratings, view counts — any read-heavy aggregation.  
**Tradeoff:** source-data writes must also update the computed document; eventual consistency is a risk if that update is async.

---

## 7. Outlier pattern

Handles cases where _most_ documents are small but a few become enormous (the long tail). Flag oversized documents and spill their excess into a secondary collection so common queries are unaffected.

```js
// Normal user
{ _id: "user:42", name: "Ana",     followers: ["u1","u2","u3"], hasOverflow: false }

// Celebrity — first page inline, rest in overflow collection
{ _id: "user:1",  name: "PopStar", followers: ["u1",…,"u999"], hasOverflow: true  }

// overflow_followers
{ userId: "user:1", page: 2, followers: ["u1000",…,"u1999"] }
```

**Good for:** social graphs, viral posts, bestselling products, users with huge follower lists.

---

## 8. Attribute pattern

When a document has many similar, optional, or dynamic fields, normalize them into a `specs` key-value array. This dramatically reduces the number of indexes needed.

```js
// Before — one field per variant, hard to index
{ _id: 1, name: "Bottle", volumeMl: 500, volumeOz: 16, heightCm: 20, heightIn: 8 }

// After — attribute pattern
{
  _id: 1,
  name: "Bottle",
  specs: [
    { k: "volume", v: 500, unit: "ml"     },
    { k: "volume", v: 16,  unit: "oz"     },
    { k: "height", v: 20,  unit: "cm"     }
  ]
}
```

```js
// One compound index covers all attributes
db.products.createIndex({ "specs.k": 1, "specs.unit": 1, "specs.v": 1 });

db.products.find({ "specs.k": "volume", "specs.unit": "ml", "specs.v": { $lte: 500 } });
```

**Good for:** product specs, release dates by country/region, dynamic metadata, asset characteristics.  
**Tradeoff:** queries are more verbose; values lose their native types (everything becomes a mixed `v` field).

---

## 9. Polymorphic pattern

Documents in the same collection share a common shape but differ in type-specific fields. A `type` discriminator drives application logic.

```js
{ _id: 1, type: "email", to: "ana@test.com", subject: "Welcome"  }
{ _id: 2, type: "sms",   phone: "+407…"                          }
{ _id: 3, type: "push",  deviceToken: "abc123"                   }
```

**Good for:** notification systems, CMS content blocks, event sourcing, payment methods, activity logs.

---

## 10. Schema versioning pattern

Embed a `schemaVersion` field and migrate documents lazily as they are touched, rather than running a big-bang migration.

```js
// Old document (v1)
{ _id: 1, schemaVersion: 1, name: "Ana Ionescu" }

// New document (v2) — name is split
{ _id: 2, schemaVersion: 2, firstName: "Ana", lastName: "Ionescu" }
```

```js
function normalize(doc) {
  if (doc.schemaVersion === 1) {
    const [first, ...rest] = doc.name.split(" ");
    return { ...doc, schemaVersion: 2, firstName: first, lastName: rest.join(" ") };
  }
  return doc;
}
```

**Good for:** any live system that needs to evolve its schema without downtime or a full collection scan.

---

## 11. Tree / Hierarchy patterns

For parent-child structures (categories, org charts, comment threads):

| Approach               | Shape                      | Best for                         |
| ---------------------- | -------------------------- | -------------------------------- |
| **Parent reference**   | `{ parent: "B" }`          | Walking _up_ the tree            |
| **Child reference**    | `{ children: ["C","D"] }`  | Walking _down_ (shallow trees)   |
| **Materialized path**  | `{ path: "A,B,C" }`        | Subtree queries via prefix index |
| **Array of ancestors** | `{ ancestors: ["A","B"] }` | Breadcrumbs; `$in` lookups       |
| **Nested sets**        | `{ left: 3, right: 4 }`    | Fast subtree reads, slow writes  |

---

## Choosing the right pattern

```
Is data always read together?
  ├── Yes, bounded size?        → Embed
  ├── Yes, large array?         → Subset (hot slice inline, rest referenced)
  └── No                        → Reference
        └── Need a few fields without a join?  → Extended Reference

High read/write ratio with heavy aggregation?    → Computed
Many small related records / time-series?        → Bucket (+ pre-aggregate inside)
Long-tail size distribution?                     → Outlier
Many similar/optional/dynamic fields?            → Attribute
Same collection, varying shapes?                 → Polymorphic
Schema needs to evolve without downtime?         → Schema Versioning
Parent-child hierarchy?                          → Tree pattern (pick by traversal direction)
```
