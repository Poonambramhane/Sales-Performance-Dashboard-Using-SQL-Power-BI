# Sales-Performance-Dashboard-Using-SQL-Power-BI
SELECT SUM(Sales) AS Total_Sales
FROM Orders;
SELECT Region,
       SUM(Sales) AS Sales
FROM Orders
GROUP BY Region
ORDER BY Sales DESC;
SELECT Product,
       SUM(Sales) AS Revenue
FROM Orders
GROUP BY ProdSELECT MONTH(Order_Date) AS Month,
       SUM(Sales) AS Revenue
FROM Orders
GROUP BY MONTH(Order_Date)
ORDER BY Month;
ORDER BY Revenue DESC
LIMIT 10;
SELECT MONTH(Order_Date) AS Month,
       SUM(Sales) AS Revenue
FROM Orders
GROUP BY MONTH(Order_Date)
ORDER BY Month;
SELECT Category,
       SUM(Profit) AS Profit
FROM Orders
GROUP BY Category;
