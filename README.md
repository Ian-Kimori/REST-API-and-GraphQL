# REST API & GraphQL

---

## 1️ What is GraphQL

**GraphQL** is a **query language for APIs** developed by **Facebook in 2015**.

* It’s a **specification for how clients can request exactly the data they need**.
* Instead of multiple endpoints for different resources, a GraphQL API usually exposes a **single endpoint**, and the client defines the shape of the response.

Think of it like a **menu at a restaurant**:

* REST API → You order full dishes (fixed endpoints with full responses).
* GraphQL → You specify **exactly which ingredients** you want in your dish.

### Key properties

* **Single endpoint** → e.g., `https://api.example.com/graphql`
* **Flexible queries** → request only the fields you want
* **Strongly typed schema** → server defines data types, fields, and relationships
* **Supports real-time updates** via subscriptions (optional)

---

## 2️ How GraphQL differs from normal REST APIs

| Feature                 | REST API                                                             | GraphQL                                                      |
| ----------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------ |
| **Endpoints**           | Multiple (e.g., `/users`, `/posts`)                                  | Single (`/graphql`)                                          |
| **Data returned**       | Fixed structure defined by server                                    | Flexible; client specifies fields                            |
| **Over-fetching**       | Common (server returns full objects even if you only need one field) | Rare (you request exactly what you need)                     |
| **Under-fetching**      | Common (need multiple requests for related data)                     | Rare (nested data can be fetched in one query)               |
| **Versioning**          | Often need `/v1`, `/v2` endpoints                                    | Usually versionless; schema evolves over time                |
| **Schema**              | Informal / via docs                                                  | Strongly typed; introspectible                               |
| **HTTP Methods**        | GET, POST, PUT, DELETE                                               | Usually POST (all queries/mutations), GET for simple queries |
| **Mutations (updates)** | PUT, PATCH, DELETE endpoints                                         | Special `mutation` type inside GraphQL query                 |
| **Subscriptions**       | Separate mechanism (e.g., WebSocket)                                 | Native support for real-time subscriptions                   |

---

## 3️ Structure of a GraphQL query

A simple example:

```graphql id="qn1ny3"
{
  getPublicUsers(size:5, page:0) {
    totalElements
    users {
      userId
      fullName
      jobTitle
    }
  }
}
```

**Explanation**:

* `getPublicUsers` → the *query function*
* `size` and `page` → arguments/parameters
* `users { ... }` → the *fields you want*
* `totalElements` → an additional field you want in the same request

> Notice how you can get multiple types of data in **one request**.

---

## 4️ Why people use GraphQL

* **Efficient** → reduces multiple network requests
* **Flexible for clients** → frontend can request exactly the fields it needs
* **Easier evolution** → adding new fields doesn’t break existing clients
* **Powerful introspection** → tools like GraphQL Playground or Postman can automatically explore API schema

---

## 5️ How it works in practice (compared to Postman REST requests)

* **REST**: You might do:

```http
GET /users/123
GET /posts?userId=123
```

* **GraphQL**: You do:

```graphql
{
  user(id:123) {
    id
    name
    posts {
      id
      title
    }
  }
}
```

**One request** gets everything you need.

* With Postman, testing GraphQL is just sending a POST with your query as JSON:

```json
{
  "query": "{ getPublicUsers(size:5,page:0){users{userId fullName jobTitle}} }"
}
```

---

## 6️ Mutations (updates in GraphQL)

If you want to **create or update data**, you use a `mutation`:

```graphql id="05vsk0"
mutation {
  createUser(name: "Alice", jobTitle: "Engineer") {
    userId
    fullName
  }
}
```

* In REST, this would be a POST or PUT to `/users`
* In GraphQL, it’s **part of the same endpoint** under the `mutation` operation

---

**GraphQL = flexible, single-endpoint API where the client decides the exact data shape.**
**REST = multiple endpoints, server decides response shape.**

Think of it as:

* REST → *“Here’s the whole pizza, take it or leave it.”*
* GraphQL → *“I’ll have 2 slices of cheese, 1 slice of pepperoni, and hold the olives.”*

---
