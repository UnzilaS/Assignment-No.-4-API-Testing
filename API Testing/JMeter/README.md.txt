# JMeter Load Testing

## API Tested

GET https://jsonplaceholder.typicode.com/posts/1

## Test Configuration

- Threads (Users): 10
- Ramp-Up Period: 5 seconds
- Loop Count: 5
- Total Requests: 50

## Test Components

- Thread Group
- HTTP Request
- View Results Tree
- Summary Report

## How to Run

1. Open Apache JMeter.
2. Open `load_testing_jmeter.jmx`.
3. Click the green Start button.
4. Wait for the test to finish.
5. Open View Results Tree to see the API responses.
6. Open Summary Report to see the performance results.

## Test Results

- Total Requests: 50
- Average Response Time: 54 ms
- Minimum Response Time: 30 ms
- Maximum Response Time: 139 ms
- Error Rate: 0.00%
- Throughput: 10.4 requests/sec

## Result Analysis

The test completed 50 requests successfully with a 0.00% error rate.

The average response time was 54 ms.

The test achieved a throughput of approximately 10.4 requests per second.