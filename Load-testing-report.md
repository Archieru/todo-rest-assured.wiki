# Purpose
The purpose of this test is to measure the response time depending on the number of requests

# Test stand
- i9-10885H / 2,4 GHz / 8 cores / 16 logical processors / L1=0,5M, L2=2M, L3=16M
- 32GB RAM, SODIMM 2933 GHz
- NVME SSD (DiskSpd seq_write = 1833 MB/s)

# Load profile
- Number of threads: 1000
- Rump-up: 10 seconds
- Requests/thread: 1000

- Total requests: 1 000 000

# Results
- Execution time: 17:58
- Average response time: 999 ms
- Median response time: 1041 ms
- Minimum response time: <1 ms
- Maximum response time: 2102 ms
- Error rate: 0%
- Throughput: 928/sec

![](https://i.ibb.co/x6FK1ws/photo-2021-08-23-16-30-25.jpg)
