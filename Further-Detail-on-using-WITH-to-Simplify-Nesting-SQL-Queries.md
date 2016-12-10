When using deeply nested queries, it is sometimes simplest to create and name several sub-queries, each of which can be referred to by an outer query. This often makes code more readable and easier to write and test. This can be achieved using the WITH query, referred to previously in this guide in the Advanced SQL section. With the WITH query, each sub-query produces a temporary table which is referred to by its alias. According to the the PostgreSQL website, each sub-query in a WITH clause can be a SELECT, INSERT, UPDATE, or DELETE; and the WITH clause itself is attached to a primary query that can also be a SELECT, INSERT, UPDATE, or DELETE.

Here's a general example from PostgreSQL's documentation: 
    
       WITH regional_sales AS (
        SELECT region, SUM(amount) AS total_sales
        FROM orders
        GROUP BY region
     ), top_regions AS (
        SELECT region
        FROM regional_sales
        WHERE total_sales > (SELECT SUM(total_sales)/10 FROM regional_sales)
     )    SELECT region,
       product,
       SUM(quantity) AS product_units,
       SUM(amount) AS product_sales
FROM orders
WHERE region IN (SELECT region FROM top_regions)
GROUP BY region, product;        
       

source: https://www.postgresql.org/docs/9.1/static/queries-with.html