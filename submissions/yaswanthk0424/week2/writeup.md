# Week 2 Write-up
Average time per query (100 random queries):
- N = 2,000: 0.313 ms
- N = 5,000: 0.313 ms
- N = 10,000: 0.320 ms
- N = 20,000: 0.712 ms

**Scaling with N:**
Time stayed flat at 0.313–0.320 ms up to N = 10,000, then jumped about 2.2x from 10,000 to 20,000(**Not Linear**).
    
**Bottleneck:**
`db @ q` takes the most time (1.0805 ms at N = 20,000), compared to 0.0384 ms for `argpartition` and 0.0034 ms for the top-5 sort.
