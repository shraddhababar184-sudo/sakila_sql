In the Sakila database, SQL join operators are essential for performing Exploratory Data Analysis (EDA), allowing you to combine data across multiple related tables like films, actors, rentals, and customers. This helps uncover patterns, relationships, and business insights.

## Join Operators in Sakila SQL
1. INNER JOIN
- Returns rows with matching values in both tables.
- Example: Find all films rented by customers:


2. LEFT JOIN
- Returns all rows from the left table and matched rows from the right table.
- Useful for identifying missing relationships (e.g., customers who haven’t rented anything).
3. RIGHT JOIN
- Less common in Sakila, but can be used to find films that haven’t been rented.
4. FULL OUTER JOIN
- Not supported directly in MySQL, but can be simulated using UNION of LEFT and RIGHT JOINs.

# EDA with Joins in Sakila
Using joins, you can answer key business questions:
- Customer Behavior:
- Which customers rent the most?
- Which cities have the highest rental activity?
- Film Popularity:
- Which films are rented most often?
- Which categories are most popular?
- Staff Performance:
- Which staff members handle the most rentals?
- Are staff and store addresses in the same city?
SELECT s.first_name, s.last_name, c.city
FROM staff s
JOIN address a1 ON s.address_id = a1.address_id
JOIN store st ON s.store_id = st.store_id
JOIN address a2 ON st.address_id = a2.address_id
JOIN city c ON a1.city_id = c.city_id AND a2.city_id = c.city_id;
- Revenue Analysis:
- Total payments per customer or per store.
- Average rental duration per film category.

## Tips for Effective EDA with Joins
- Use aliases to simplify long queries.
- Combine JOINs with GROUP BY and aggregations (COUNT, SUM, AVG) for summaries.
- Filter with WHERE to focus on specific time periods or categories.
- Use DISTINCT to avoid duplicate rows when joining many-to-many relationships.

