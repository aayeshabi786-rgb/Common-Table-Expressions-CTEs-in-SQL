# Common-Table-Expressions-CTEs-in-SQL
A CTE (Common Table Expression) is a temporary named result set that you can use inside a SELECT, INSERT, UPDATE, or DELETE query.
👉 Think of it as a temporary view that exists only for that query.
________________________________________
Basic CTE Syntax
WITH cte_name AS (
    SELECT column1, column2
    FROM table_name
    WHERE condition
)
SELECT *
FROM cte_name;
📌 Rules to remember
•	Starts with WITH
•	Can be referenced multiple times
•	Exists only during query execution
•	Improves readability & maintainability
________________________________________
1️⃣ Simple CTE Example
Problem
Get customers whose total purchase is more than 50,000.
Without CTE (messy)
SELECT customer_id, SUM(amount) AS total_spent
FROM orders
GROUP BY customer_id
HAVING SUM(amount) > 50000;
With CTE (clean)
WITH customer_spending AS (
    SELECT customer_id, SUM(amount) AS total_spent
    FROM orders
    GROUP BY customer_id
)
SELECT *
FROM customer_spending
WHERE total_spent > 50000;
✅ Easier to read
✅ Easier to debug
________________________________________
2️⃣ CTE with JOIN (Real-world use)
Problem
Find employees and their department names.
WITH emp_details AS (
    SELECT e.emp_id, e.emp_name, e.dept_id
    FROM employees e
)
SELECT ed.emp_name, d.dept_name
FROM emp_details ed
JOIN departments d
ON ed.dept_id = d.dept_id;
👉 You isolate logic step-by-step (like Python functions).
________________________________________
3️⃣ Multiple CTEs in One Query
WITH sales_2023 AS (
    SELECT order_id, amount
    FROM sales
    WHERE YEAR(order_date) = 2023
),
sales_2024 AS (
    SELECT order_id, amount
    FROM sales
    WHERE YEAR(order_date) = 2024
)
SELECT *
FROM sales_2023
UNION ALL
SELECT *
FROM sales_2024;
🔥 Common in reporting & dashboards.
________________________________________
4️⃣ Recursive CTE (Advanced & Interview Favorite)
Used for hierarchical data (manager → employee, category trees).
Example: Employee hierarchy
WITH RECURSIVE emp_hierarchy AS (
    -- Anchor query
    SELECT emp_id, emp_name, manager_id
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive query
    SELECT e.emp_id, e.emp_name, e.manager_id
    FROM employees e
    JOIN emp_hierarchy eh
    ON e.manager_id = eh.emp_id
)
SELECT *
FROM emp_hierarchy;
📌 Used in:
•	Org charts
•	Category trees
•	Bill of materials
________________________________________
CTE vs TEMP TABLE
Feature	CTE	Temp Table
Stored on disk	❌ No	✅ Yes
Scope	Single query	Session
Performance	Good for logic	Better for large reuse
________________________________________
⚠️ Common Mistakes
•	Forgetting comma between multiple CTEs
•	Using CTE when temp table is needed for huge datasets
•	Expecting CTE to persist like a table ❌
________________________________________
