Bassma
# K6 Stress Test Benchmark Report
##  Purpose
This benchmark aims to evaluate the scalability and resilience of the target web application by simulating thousands of concurrent users. The goal is to identify performance bottlenecks such as slow response times, dropped requests, and connection saturation under heavy load.


##  Test Environment

| Component           | Details                                  |
| ------------------- | ---------------------------------------- |
| Virtual Users       | 2 diffrent levels of virtual users       |
| Load Generator      | K6 running on a remote Ubuntu machine    |
| Target System       | Web application listening on port `3000` |
| Stress Testing Tool | K6                                       |
| Script Used         | `stress-test.js`                         |

##  First Stress Test Results (10,00 VUs)
![K6 100k VUs Test Screenshot](assets/10000vs.png)
| Metric                  | Value               |
| ----------------------- | ------------------- |
| Total Virtual Users     | 10,000              |
| Test Duration           | 1 minute 50 seconds |
| Total Requests Sent     | ~275,000            |
| Successful Requests (%) | 98.9%               |
| Failed Requests (%)     | 1.1%                |
| Avg. Response Time      | 490 ms              |
| Max Response Time       | 2100 ms             |
| Throughput (reqs/sec)   | ~2,500              |

![K6 100k VUs Test Screenshot](assets/htop-10k.png)

###  Extended Test Results (100,000 VUs)
![K6 100k VUs Test Screenshot](assets/100k-vs.png)

| Metric                         | Value                             |
|--------------------------------|-----------------------------------|
| Total Virtual Users            | 100,000                           |
| Test Duration                  | 2 minutes 42 seconds              |
| Total Requests Sent            | 160,304                           |
| Successful Requests (%)        | 89.91%                            |
| Failed Requests (%)            | 10.09%                            |
| Avg. Response Time             | 14.92 s                           |
| Max Response Time              | 1 minute 16 seconds               |
| Throughput (reqs/sec)          | ~985                              |

![K6 100k VUs Test Screenshot](assets/htop-100k.png)

## Observations First Test

- The application handled the simulated 10,000 users under peak load with acceptable performance but crashed at 100,000 users
- A connection peak of ~56,000 sockets was observed

## Summary of first 2 VUs

| Users            | Test Duration     | Total Requests Sent | Successful Requests (%) | Failed Requests (%) | Avg. Response Time | Max Response Time      | Throughput (reqs/sec) |
|------------------|-------------------|----------------------|--------------------------|----------------------|-----------------|------------------------|-----------------------|
| 10,000 Users     | 1m 50s            | ~275,000             | 98.9%                    | 1.1%                 | 490 ms          | 2100 ms                 | ~2,500               |
| 100,000 Users    | 2m 42s            | 160,304              | 89.91%                   | 10.09%               | 14.92 s         | 1m 16s                  | ~985                 |

At **10,000 users**, the application remained stable with fast response times and high success rate.

At **100,000 users**, the application experienced significant delays and higher failure rates, indicating it **couldn’t handle the peak load** efficiently.


                                                                                                    By: Bassma Mandour
