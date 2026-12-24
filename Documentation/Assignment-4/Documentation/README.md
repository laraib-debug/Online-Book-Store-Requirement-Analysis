# Assignment No. 4 – API Testing

## 1. Project Overview

This project focuses on functional API testing using Postman and basic performance testing using Apache JMeter.

The API used for testing is **JSONPlaceholder**, a free public REST API designed for testing and learning API interactions.

## 2. Tools and Technologies

- Postman – API functional testing and automated validation.
- Apache JMeter – Performance and load testing.
- JSONPlaceholder – Public REST API.
- GitHub – Project submission and version control.

## 3. API Endpoints Tested

Base URL: `https://jsonplaceholder.typicode.com`

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | `/posts` | Retrieve all posts |
| GET | `/posts/1` | Retrieve a single post |
| POST | `/posts` | Create a new post |
| PUT | `/posts/1` | Update an existing post |
| DELETE | `/posts/1` | Delete a post |

## 4. Postman Functional Testing

A Postman collection was created to organize API requests.

The following operations were tested:

- GET – Retrieve all posts and a single post.
- POST – Create a new post.
- PUT – Update an existing post.
- DELETE – Delete an existing post.

### Automated Test Scripts

Automated Postman tests were added to validate:

- HTTP status codes.
- Response structure.
- Response fields and values.
- Successful API responses.

### Collection Runner Results

| Metric | Result |
|---|---:|
| Total tests passed | 21 |
| Failed tests | 0 |
| Skipped tests | 0 |

All 21 automated tests passed successfully.

## 5. Apache JMeter Performance Testing

Apache JMeter was used to perform basic load testing on the API.

### Test Configuration

- Thread Group: 10 virtual users.
- Ramp-up period: 5 seconds.
- Loop count: 5.
- Total requests: 50.

### Listeners Used

- View Results Tree
- Summary Report

### Performance Results

| Metric | Result |
|---|---:|
| Total Samples | 50 |
| Average Response Time | 81 ms |
| Minimum Response Time | 33 ms |
| Maximum Response Time | 763 ms |
| Error Percentage | 0% |
| Throughput | 10.7 requests/sec |

The test completed with a 0% error rate.

## 6. Project Files

The project contains:

- Postman Collection JSON file.
- Postman Collection Runner screenshots.
- JMeter Test Plan (.jmx).
- JMeter Summary Report (CSV).
- JMeter test result screenshots.

## 7. How to Run the Tests

### Postman

1. Open Postman.
2. Import the exported JSON collection.
3. Open the collection.
4. Select Run Collection.
5. Execute the requests and review the automated test results.

### Apache JMeter

1. Open Apache JMeter.
2. Open the provided `.jmx` test plan.
3. Review the Thread Group configuration.
4. Run the test plan.
5. Review the results using View Results Tree and Summary Report.

## 8. Conclusion

This project provided practical experience in API functional testing, HTTP methods, response validation, automated testing, and basic performance testing.

Postman was used to validate API functionality and execute automated tests, while Apache JMeter was used to simulate multiple virtual users and analyze API performance.
