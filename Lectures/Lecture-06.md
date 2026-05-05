# 🌐 Azure Cosmos DB

## 📌 Cosmos DB Account

Cosmos DB Account is the top-level resource in Azure Cosmos DB that contains:

- Databases
- Containers
- Data

---

## ⚙️ Throughput Models

### 🚀 Provisioned Throughput

- Define RU/s (Request Units per second)
- Fixed performance
- Suitable for production systems

#### Pros:

- Stable performance
- Predictable cost

#### Cons:

- Pay even if not used

---

### ⚡ Serverless

- Pay per request
- No predefined RU/s
- Suitable for low traffic

#### Pros:

- Cost efficient for small workloads
- Easy to start

#### Cons:

- Variable performance
- Not ideal for high scale

---

## 🧠 Key Takeaways

- Cosmos DB Account = container for all NoSQL resources
- Provisioned = fixed performance
- Serverless = pay per usage

# 🗄️ SQL Server vs Cosmos DB

## 📌 SQL Server

- Relational database
- Uses tables and relationships
- Strong consistency (ACID)
- Best for business applications

---

## 📌 Cosmos DB

- NoSQL database
- Schema-less (flexible structure)
- Highly scalable and distributed
- Best for real-time and large-scale apps

---

## ⚖️ Key Differences

| Feature   | SQL Server    | Cosmos DB        |
| --------- | ------------- | ---------------- |
| Type      | Relational    | NoSQL            |
| Schema    | Fixed         | Flexible         |
| Relations | Strong        | Weak             |
| Scaling   | Limited       | High             |
| Use Case  | Business apps | Distributed apps |

---

## 🧠 Key Takeaways

- SQL Server → structured data + relationships
- Cosmos DB → scalable + flexible data
