# Coding Exercises

54 questions.

### Backend implementation exercises

#### Q1. Employee management

Build REST APIs for employees and departments using Spring Boot, JPA and a database.

1. Add an employee and get one by ID.
2. List employees by department, with pagination and sorting.
3. Find the highest-paid employee in each department using Streams.
4. Give a percentage raise to a whole department.

**Constraints:** Email must be unique (409). Missing employee returns 404. Salary uses BigDecimal. Maximum page size is 50. If one raise fails, cancel all.

#### Q2. Combine two microservices

Customer service has `getAllCustomers()`. Address service has `getAddresses(List<String> customerIds)`.

1. Create `getConsolidatedCustomerInfo()` and get all customers.
2. Collect the IDs of customers whose `customerType` is `"Business"`.
3. Get addresses for only those IDs and match them by customer ID.
4. Return all customers, with addresses filled in only for Business customers.

**Constraints:** Call the Address service in batches, never once per customer. Maximum 100 IDs per call. Make no call if there are no Business customers. Matching must be O(n).

#### Q3. Validate addresses

You are given a CSV: `id, street_address, state, postalCode, property_type, isValid`.

1. Get `facility_type`, `latitude` and `longitude` from `https://developer.nlr.gov/api/alt-fuel-stations/v1.json?limit=20&api_key=DEMO_KEY`.
2. Search the same address in `https://nominatim.openstreetmap.org/search?q=2951 Chestnut St&format=json`.
3. Mark the address as valid if both locations match.
4. Update the database and write `property_type` and `isValid` to the CSV.

**Constraints:** Maximum 30 calls per IP address to the stations API and 200 records per call. Maximum 1 call per second to the map API. Locations must be within 100 meters. Write a unit test.

#### Q4. Process orders from a CSV

You are given a CSV: `event_id, symbol, transaction_type, quantity`. Build an Order service and a Position service.

1. The Order service reads and validates each row.
2. It sends valid rows to the Position service.
3. The Position service adds for BUY and subtracts for SELL.
4. `GET /position` returns the quantity for every symbol.

**Constraints:** Quantity must be a positive whole number. Process each `event_id` once. Send a maximum of 50 calls per second. Log and skip bad rows without stopping.

#### Q5. Currency conversion with retry

Show an employee's salary in another currency using an external exchange-rate API.

1. Read the salary from the database.
2. Get the exchange rate from the external API.
3. Retry if the failure is temporary.
4. Return the converted salary.

**Constraints:** Connection timeout 2 seconds, read timeout 3 seconds. Maximum 3 attempts, waiting 500 ms and then 1 second. Retry only 5xx, 429 and timeouts. Return 503 if all fail.

#### Q6. Retry only for certain callers

Services A and C both call service B.

1. When A calls B and it fails, retry.
2. When C calls B and it fails, return the error immediately.
3. Read the retry settings from configuration.
4. Write a unit test for both cases.

**Constraints:** Maximum 3 retries for A and 0 for C. Do not retry 4xx errors. Do not copy the retry code. Changing the limit must not need a code change.

#### Q7. Order events with Kafka

Build Order, Inventory and Email services.

1. Save an order and publish an `"OrderCreated"` event.
2. Inventory reads the event and reduces the stock.
3. Email reads the same event and sends a confirmation.
4. Move failed messages to a dead letter topic.

**Constraints:** Maximum 3 retries. A duplicate event must have no effect. Events for one order must stay in sequence. Stock can never go below zero.

#### Q8. Load a large CSV

Load 1 million customer records into a database using Spring Batch.

1. Read and validate the rows.
2. Save valid rows to the database.
3. Write bad rows to an error file with the reason.
4. Create APIs to start the job and check its status.

**Constraints:** Use chunks of 1,000 rows. Do not load the full file into memory. Restart from the point of failure. Stop the job if more than 5% of rows are bad.

#### Q9. Product cache with Redis

Build a Product API with a database and a Redis cache.

1. Check the cache first when a product is requested.
2. If it is missing, read the database and fill the cache.
3. Remove old data from the cache on update or delete.
4. Test that the second request does not call the database.

**Constraints:** Cached data expires after 10 minutes. If Redis is down, the API must still work. Never return old data after an update has finished.

#### Q10. Call three APIs in parallel

Build a dashboard from the Customer, Order and Payment services.

1. Call all three at the same time using CompletableFuture.
2. Combine the results into one response.
3. If Order or Payment fails, return the rest with a warning.
4. If Customer fails, return an error.

**Constraints:** Maximum 2 seconds per call. Total response under 2.5 seconds. Use your own thread pool of 10 threads. Test success, failure and timeout.

#### Q11. Rate limiter

Limit how often each user can call an API.

1. Count the requests for each user.
2. Block the user after the limit.
3. Tell the user how many seconds to wait.
4. Allow requests again when the time has passed.

**Constraints:** Maximum 10 requests per minute per user. Return 429 when blocked. Must be thread-safe. Remove inactive users from memory. The limit must be configurable.

#### Q12. Login and roles

Secure an Employee API using Spring Security and JWT.

1. Create a login API that returns an access token and a refresh token.
2. Allow ADMIN to add, update and delete.
3. Allow USER only to view.
4. Create an API to refresh the access token.

**Constraints:** Access token lasts 15 minutes, refresh token 7 days. Hash all passwords. Return 401 for a bad token and 403 for a wrong role. Lock the account after 5 failed logins.

#### Q13. Money transfer

Transfer money between two bank accounts.

1. Check both accounts and the amount.
2. Take money from one account and add it to the other.
3. Save the transfer history.
4. Return the new balance.

**Constraints:** Amount must be more than zero. Balance can never go below zero. If one step fails, cancel both. The same request sent twice transfers once. Avoid deadlock when A pays B while B pays A.

#### Q14. Seat booking

Build a movie ticket booking API.

1. Show the available seats.
2. Hold the selected seats while the user pays.
3. Confirm the booking after payment.
4. Release the seats if payment fails or time runs out.

**Constraints:** Hold seats for 5 minutes. Maximum 6 seats per booking. If two users pick one seat, only one succeeds and the other gets 409. Test with two threads.

#### Q15. Nightly policy expiry job

Expire old insurance policies automatically.

1. Find active policies whose end date has passed.
2. Change their status to `"EXPIRED"`.
3. Email each customer.
4. Create an API to run the job manually.

**Constraints:** Run at 1 AM daily. Process 500 policies at a time. One failure must not stop the rest. Only one server may run the job. Send only one email per policy.

#### Q16. Fix a slow API

An API that returns 500 orders with customer names takes 15 seconds and runs 501 queries.

1. Explain the cause.
2. Fix the code.
3. Add pagination and the right index.
4. Prove that the fix worked.

**Constraints:** Maximum 3 queries per request. Response under 500 ms. Do not change the response format. Do not use eager loading everywhere.

#### Q17. Sales report

Use the `customers`, `orders` and `order_items` tables to create report APIs.

1. Total sales for each month.
2. Top 5 customers by amount spent.
3. Customers who have never placed an order.
4. The second highest order amount.

**Constraints:** Write each in SQL, then solve number 2 with Streams. Handle ties. Show months with no sales as 0. Do not count cancelled orders.

#### Q18. URL shortener

Turn long URLs into short ones.

1. Accept a long URL and return a short code.
2. Redirect the short URL to the long URL.
3. Count how many times it is opened.
4. Allow an optional expiry date.

**Constraints:** Code must be 7 characters and unique. Reject invalid URLs with 400. Return 404 if unknown and 410 if expired. The count must be correct with many users.

#### Q19. Insurance premium

Calculate the premium for a home insurance policy.

1. Accept the state, property type, coverage amount and dates.
2. Start with a base rate.
3. Multiply it by the factor for each input.
4. Return the premium with a breakdown of each factor.

**Constraints:** Store factors in the database. Minimum premium is $100. Round to 2 decimals only at the end. Use the factors that were active on the policy start date. Missing factor returns an error, not 0.

#### Q20. Insurance claim workflow

Create a claim and move it through its statuses.

1. Create a claim against a policy.
2. Move it from OPEN to IN REVIEW.
3. Move it to APPROVED or REJECTED, then CLOSED.
4. Record the payment for an approved claim.

**Constraints:** Policy must be active on the date of loss. Loss date cannot be in the future. Total payments cannot exceed coverage. Reject any other status order with 409.

#### Q21. Search with optional filters

Build a product search API.

1. Filter by name, category, brand, minimum price and maximum price.
2. Use only the filters the user sends.
3. Add pagination and sorting.
4. Test with no filters, one filter and all filters.

**Constraints:** Do not write one query per combination. Return 400 if minimum price is above maximum price. Maximum page size is 100. Allow sorting only by approved fields. Prevent SQL injection.

#### Q22. Document upload

Store customer documents.

1. Upload a file for a customer.
2. Store the file on disk or in AWS S3, and its details in the database.
3. Download a file by ID.
4. Delete a file.

**Constraints:** Only PDF, JPG and PNG, up to 5 MB. Check the real file type, not the name. Customers see only their own files. Do not leave a stored file if the database save fails.

#### Q23. Order saga

Order, Payment and Inventory services each have their own database.

1. Create an order as `"PENDING"`.
2. Reserve the stock, then take the payment.
3. If both succeed, mark the order `"CONFIRMED"`.
4. If one fails, undo the earlier steps and mark it `"CANCELLED"`.

**Constraints:** No shared database or distributed transaction. No order stays `"PENDING"` for more than 10 minutes. Never charge twice. Handle duplicate messages.

#### Q24. Notification service

Send messages by email, SMS and push notification.

1. Choose the channel from the customer's preference.
2. Send the message in the background.
3. Retry if it fails.
4. Create an API to check the message status.

**Constraints:** Use the Strategy pattern, so a new channel needs no change to existing code. API responds within 200 ms. Maximum 3 retries, then `"FAILED"`. SMS is limited to 160 characters.

#### Q25. Payment webhooks

A payment company calls your API when a payment status changes.

1. Receive the update through a POST API.
2. Check that the request is genuine.
3. Save it, then process it in the background.
4. Update the payment status.

**Constraints:** Return 200 within 2 seconds. Return 401 for a wrong signature. Ignore requests older than 5 minutes and duplicate events. Handle `"REFUNDED"` arriving before `"PAID"`.

#### Q26. Change history

Record every change made to a policy.

1. Save the old value, new value, user and time.
2. Show the full history of a policy.
3. Show how the policy looked on a given date.
4. Filter the history by user.

**Constraints:** Save the policy and its history together or not at all. Nobody can edit or delete history. Record only the fields that changed. Store time in UTC. Hide sensitive values.

#### Q27. Log file analysis (plain Java)

Each line has a date, time, level, service name and message.

1. Count the errors for each service.
2. Find the 3 most common error messages.
3. Find the hour with the most errors.
4. Count the lines in the wrong format.

**Constraints:** File size is 2 GB, but memory is 512 MB. Read the file only once. Use Streams. A bad line must not stop the program. No external libraries.

#### Q28. LRU cache (plain Java)

Build a cache that holds a fixed number of items.

1. `get(key)` returns the value, or null if missing.
2. `put(key, value)` adds or updates an item.
3. Remove the least recently used item when full.
4. Write tests for all cases.

**Constraints:** Both methods must be O(1). Capacity is from 1 to 10,000. Must be thread-safe. Do not use LinkedHashMap in the final version. Reject null keys.

#### Q29. Producer and consumer (plain Java)

Two threads create orders and three threads process them.

1. Producers add orders to a shared queue.
2. Consumers take and process them.
3. Producers wait when it is full, and consumers wait when it is empty.
4. Stop all threads cleanly at the end.

**Constraints:** Queue holds 10 orders. Process exactly 100 orders, each only once. No busy waiting. No deadlock. Solve with BlockingQueue, then with `wait()` and `notifyAll()`.

#### Q30. Parking lot (plain Java)

Design a parking lot using classes and interfaces.

1. Give a ticket and a suitable spot when a vehicle enters.
2. Calculate the fee when it leaves.
3. Free the spot after payment.
4. Show the free spots by type.

**Constraints:** Support bikes, cars and trucks. A truck cannot use a car spot. Charge part of an hour as a full hour. Two vehicles can never get one spot. A new vehicle type must not change existing code.

### Strings

- **String validation:** Write a method returning true/false if a string's length is within a range (2–8 or 2–9 inclusive); follow-ups on null handling, exceptions, custom exceptions.
- **Character frequency:** Count occurrences of each character in a string; handle spaces; compare HashMap vs array approaches; validate console input (null/empty/trim).
- **Anagrams:** Given a list of strings, find and collect all groups of anagrams; count strings that belong to any anagram group; write the `main` method to call it.
- **String merge/sort:** Merge two strings, split into words, and print the words sorted by length (shortest → longest).
- **Reverse a string:** Reverse a string without a built-in reverse method.
- **First unique character:** Find the first non-repeated character in a string.

### Arrays and searching

- **Two largest elements:** Find the two largest elements in a large array — compare sorting vs a single-pass approach in terms of performance.
- **Move zeros to end:** Move all zeros in an array to the end while preserving the order of non-zero elements — discuss the extra-array approach (O(n) space) vs the in-place two-pointer approach (O(1) space), and the trade-offs of each.
- **Binary search:** Given a descending sorted int array, find the first and last index of a target in O(log n) using modified binary search.
- **Number guessing:** Implement a method to guess a number using feedback: -1 (too high), 1 (too low), 0 (correct).

### Collections

- **List intersection:** Given List A and List B of rule numbers, write Java code to produce List C containing the common elements.
- **Remove duplicates:** Show two ways to remove duplicate transactions from a list of 10,000 transactions.
- **Unique combinations:** Given an Employee class with first and last name, return only unique combinations from a list (equals/hashCode + Set).
- **Sort a map:** Sort a `HashMap` by its values.

### Streams

- **Streams:** Sort a list of numbers ascending; filter odd numbers; combine filter + sort — all using the Streams API.
- **Sum of squares:** Write a program to return the sum of the squares of a list of integers.
- **Count by category:** Count how many Java, Oracle, C, or C++ books are in a list of books using Streams and `Collectors.groupingBy`/`counting`.
- **Highest paid by department:** Group a list of employees by department and find the highest-paid employee in each, using Streams and `Collectors.groupingBy`.
- **Duplicate values with Streams:** Given a list of integers, return the values that appear more than once.
- **Second-highest salary:** Given a list of salaries, return the second-highest distinct salary using Streams.

### Dates, files, and SQL

- **Datetime precision:** Trim a 9-digit nanosecond timestamp to 3-digit milliseconds using the Java DateTime API before saving to the database.
- **CSV rollup:** Parse a CSV of serial number, name, salary, and country, then count employees and sum salaries per country.
- **SQL live:** Write a query joining three tables (e.g., patient, case, report), filtering by active/final status, selecting one column from each.

### Code review

- **Code review:** Review a provided Java snippet line by line and identify problems (e.g., `boolean result = num + message` with an `int` and a `String`).
