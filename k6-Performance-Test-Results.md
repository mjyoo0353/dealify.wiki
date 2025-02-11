
## Server & Load Test Specifications
- CPU: 12th Gen Intel(R) Core(TM) i5-1240p
- Memory: 16GB
- Operating System: Windows 11

----

## 1. Improving Real-Time Inventory Reads

#### 1) Test Results Before Optimization

<img width="800" alt="재고 조회 성능 테스트_개선 전" src="https://github.com/user-attachments/assets/92d24b7d-9ce1-4f70-a409-8e1a47169594" />

#### 2) Test Results After Optimization

<img width="800" alt="재고 조회 성능 테스트_개선 후" src="https://github.com/user-attachments/assets/05ec4728-30c4-4759-8839-cc2bc12aea54" />

## Test Environment

- Scenario:
  - Virtual Users (VUs): 5,000
  - Test Duration: 1m30s

## Key Performance Metrics Comparison

| Metric                        | Before Redis | After Redis  | Improvement |
| ----------------------------- | ------------ | -----------  | ----------- |
| Total HTTP Requests           | 38,348       | 98,408       | 156.6% ↑    |
| Average Response Time         | 4.33s        | 0.342s       | 92.1% ↓     |
| 95th Percentile Response Time | 8.34s        | 1.08s        | 87.05% ↓    |
| Throughput                    | 417.09 req/s | 1070.22 req/s| 156.6% ↑    |
 
<h2></h2>

<img width="750" alt="재고 조회 성능 테스트 표" src="https://github.com/user-attachments/assets/a04a213d-0921-4fdc-9f20-fdb2690021fa" />

## Key Improvements

#### 1) Response Time Enhancement

- Average response time dramatically decreased from 4.33s to 341.92ms
- p95 (95th percentile) response time improved from 8.34s to 1.08s
- Maximum response time reduced from 9.27s to 1.44s

#### 2) Increased Throughput

- Requests processed per second increased from 417.09 to 1070.22
- Total number of processed requests increased by 156.6%
- Higher data processing capacity achieved

#### 3) Improved Stability

- More consistent response times across all percentiles

## Conclusion

The implementation of Redis cache has significantly improved overall service performance. <br>
Notably, the average response time decreased by 92.1%, while throughput increased by 156.6%, demonstrating substantial enhancement in system efficiency. <br>
The system now handles a much higher volume of requests while maintaining stable performance and reliability.

<br>

----

## 2. Performance Improvements for Flash Sale Event Listing

#### 1) Test Results Before Optimization

<img width="800" alt="행사 조회 성능 테스트_개선 전" src="https://github.com/user-attachments/assets/958fb8f3-7eac-4621-a975-983ff1ae06bd" />

#### 2) Test Results After Optimization

<img width="800" alt="행사 조회 성능 테스트_개선 후" src="https://github.com/user-attachments/assets/55031a9a-2524-44a0-83dc-21082dde764b" />

## Test Environment
- Scenario:
  - Virtual Users (VUs): 5,000
  - Test Duration: 1m

## Key Performance Metrics Comparison

| Metric                        | Before Redis | After Redis | Improvement |
| ----------------------------- | ------------ | ----------- | ----------- |
| Total HTTP Requests           | 10,825       | 19,714      | 82.1% ↑     |
| Average Response Time         | 19.41s       | 6.91s       | 64.4% ↓     |
| Throughput                    | 131 req/s    | 319 req/s   | 142.4% ↑    |
| 95th Percentile Response Time | 32.09s       | 11.72s      | 63.48% ↓    |

<h2></h2>

<img width="750" alt="행사 조회 성능 테스트 표" src="https://github.com/user-attachments/assets/c50b00c8-cbed-492d-81f1-a3faa03bfd38" />

## Key Improvements

#### 1) Response Time Enhancement

- Average response time decreased from 19.41s to 6.91s
- p95 (95th percentile) response time improved from 32.09s to 11.72s
- Significant reduction in maximum response time from 33.51s to 12.79s

#### 2) Increased Throughput

- Requests processed per second increased from 131.67 to 319.14
- Total number of processed requests increased by 82.1% during the test period

#### 3) Improved Stability

- Reduced interrupted iterations (from 499 to 0)
- More consistent response times across all percentiles

## Conclusion

The implementation of database optimizations has significantly improved the overall system performance. The combination of replica DB reads, batch fetching, and cursor-based pagination has effectively reduced database bottlenecks and enhanced query efficiency. The dramatic improvement in response times and throughput, along with the elimination of interrupted iterations, demonstrates the success of these optimization strategies.


----


## 3. Resolving Data Consistency Issues and Improving Response Performance in Order-Payment Process

### Test Environment

- Test Scenario: Over 1,000 concurrent users attempting to purchase a product with 10 items in stock
- **Expected Outcome: Exactly 10 successful orders**, remaining attempts fail

#### 1) Test Result with Pessimistic Lock

<img width="750" alt="정합성 테스트_비관적 락" src="https://github.com/user-attachments/assets/6c2d876f-199e-4ee3-97be-7fe024d23afa" />

#### 2) Test Result with Redisson RLock

<img width="750" alt="정합성 테스트_레디슨 분산락" src="https://github.com/user-attachments/assets/6d0866eb-3a59-4d7e-9dac-37f3eba34d69" />

#### 3) Test Result with Redis Lua Script

<img width="750" alt="정합성 테스트_루아 스크립트" src="https://github.com/user-attachments/assets/4b10db9b-4abd-467a-b792-c41ded3f60f1" />


## Key Performance Metrics Comparison

| Metric                        | Pessimistic Lock | Redisson RLock | Redis Lua Script | Improvement |
| ----------------------------- | ---------------- | -------------- | ---------------- | ----------- |
| Completed Orders              | 100              | 10             | 10               | 100% Data Consistency |
| Average Response Time         | 8.08s            | 4.41s          | 2.4s             | 70.3% ↓     |
| Throughput                    | 96.74 req/s      | 163.81 req/s   | 294.93 req/s     | 205% ↑      |
| 95th Percentile Response Time | 9.79s            | 5.95s          | 3.33s            | 66% ↓       |

<img width="900" alt="정합성 테스트 표" src="https://github.com/user-attachments/assets/4869f9b0-d6e3-4c6f-b2a2-aa3751521270" />

## Key Improvements

#### 1) Concurrent Order Processing

- Eliminated overselling issues
- Maintained perfect inventory accuracy

#### 2) Performance Optimization

- 70.3% reduction in average response time
- 205% increase in throughput


## Conclusion
The final implementation using Redis Lua Script demonstrated superior performance and reliability in handling high-concurrency scenarios. <br>
The system successfully maintained data consistency while processing exactly 10 orders from over 1,000 concurrent requests, with significantly improved response times and throughput. The elimination of overselling issues and reduction in response times from 8.08s to 2.4s represents a substantial improvement in both accuracy and performance.
