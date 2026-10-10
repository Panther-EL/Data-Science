 Brazilian E-Commerce Customer & Sales Analysis

Now things get more serious.

Kaggle dataset: Brazilian E-Commerce Public Dataset by Olist

This is an excellent dataset because it contains about 100,000 orders and information about orders, customers, products, payments, freight, sellers and reviews.

Real-world scenario

You work for an e-commerce company.

Management wants to know:

"Why are some customers happy while others aren't?"

and

"What is affecting our sales and delivery performance?"

This project is different

Instead of one CSV, you'll work with multiple related CSV files.

For example:

customers
orders
order_items
products
payments
reviews
sellers

You'll need to figure out:

Which tables should be joined?

That's a very important real-world data skill.

Questions
Customers
How many customers do we have?
Which states have the most customers?
How many customers make repeat purchases?
What is the average order value?

Products
Which product categories generate the most revenue?
Which categories have the highest number of orders?
Which products have the highest average review scores?
Delivery

Calculate:

Actual delivery date - Purchase date

Then investigate:

Average delivery time
Fastest deliveries
Slowest deliveries
Which states have the longest delivery times?
Customer satisfaction

Investigate:

Delivery time → Review score

For example:

Do customers who wait longer tend to give lower ratings?

NumPy challenge

Use NumPy to create classifications such as:

delivery <= 3 days → Fast
4–7 days → Normal
> 7 days → Slow

Then analyze the review scores for each group.

Difficulty
