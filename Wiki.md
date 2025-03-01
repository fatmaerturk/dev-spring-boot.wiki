Welcome to the dev-spring-boot wiki!

**# Postman Request for Listing Customer Assets (GET Request)**
This request will retrieve all assets belonging to a specific customer.API Request Details
Method: GET
URL:http://localhost:8080/api/assets/list/1

## Ensure Database Has TRY Balance for the Customer
My order logic depends on the customer having TRY balance for BUY orders.
Run this query in the H2 Console (http://localhost:8080/h2-console):
SELECT * FROM assets WHERE asset_name = 'TRY' AND customer_id = 1;

If no TRY balance exists, insert one manually:
INSERT INTO assets (customer_id, asset_name, size, usable_size)
VALUES (1, 'TRY', 10000, 5000);
http://localhost:8081/api/orders/create
{
  "customerId": 1,
  "assetName": "AAPL",
  "orderSide": "BUY",
  "size": 10,
  "price": 150.0,
  "status": "PENDING",
  "createDate": "2025-03-02T12:00:00"
}


## Postman Request for Listing Orders (GET Request)
This request will retrieve all orders placed by a specific customer.
http://localhost:8081/api/orders/list/1

## 📌 Postman Request for Deleting an Order (DELETE Request)
This request will delete a specific order by its id.
1️⃣ API Request Details
Method: DELETE
http://localhost:8080/api/orders/cancel/1

📌 Postman Request for Listing Assets (GET Request)
This request will retrieve all assets owned by a specific customer.
1️⃣ API Request Details
Method: GET
http://localhost:8081/api/assets/list/1