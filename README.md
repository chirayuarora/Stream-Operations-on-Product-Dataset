# Stream Operations on Product Dataset

## 📘 Objective
A Java program demonstrating **stream operations and lambda expressions** to efficiently process a product dataset. It groups products by category, finds the most expensive product per category, and calculates average prices.

---

## ⚙️ Features
- Defines a `Product` class with `name`, `price`, and `category`.
- Stores products in a `List<Product>`.
- Groups products by category using `Collectors.groupingBy()`.
- Finds the most expensive product per category with `Collectors.maxBy()`.
- Calculates average price of all products using `Collectors.averagingDouble()`.
- Additional analytics: average price per category, comprehensive price statistics, products above average price.

---

## 🧠 Concepts Covered
- **Streams API:** Functional-style data processing for collections.
- **Collectors:** Aggregation and transformation operations (`groupingBy`, `maxBy`, `averagingDouble`, `summarizingDouble`).
- **Lambda Expressions:** Concise, readable functional operations.
- **Filtering & Sorting:** Identify specific subsets and order data efficiently.
- **Real-world Data Analytics:** Simulates typical product dataset analysis.

---

## 🧩 Example Output
Total Products: 25

--- PRODUCTS GROUPED BY CATEGORY ---
Category: Electronics (6 products)

Product{name='Laptop Pro', price=$1299.99, category='Electronics'}
...

--- MOST EXPENSIVE PRODUCT IN EACH CATEGORY ---
Electronics : Laptop Pro - $1299.99
Clothing : Winter Coat - $249.99
Books : Algorithm Design - $54.99
...

--- PRICE STATISTICS ---
Average Price of All Products: $241.99

--- PRODUCTS ABOVE AVERAGE PRICE ---
Products above average ($241.99): 5
Product{name='Laptop Pro', price=$1299.99, category='Electronics'}
...

---

## 🖥️ How to Run
1. Save the file as `C_ProductStreamOperations.java`.
2. Compile the program:
   ```bash
   javac C_ProductStreamOperations.java

Run the program:
java C_ProductStreamOperations

Observe product grouping, statistics, and filtered outputs.

📄 Author
Chirayu Arora

🏷️ Tags
Java Streams Lambda Collectors Data Analytics Grouping Sorting Filtering