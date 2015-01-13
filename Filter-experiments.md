
### A run whereby all pairs are identical:

TEST: testExactMatchingBuckets(), bucket sizes between 32 and 10000

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 631.04 | 184.43 | 32.00 | 908.00 | Common bits in filters |
| 10000 | 0.00 | 0.00 | 0.00 | 0.00 | Exclusive bits in first filter |
| 10000 | 0.00 | 0.00 | 0.00 | 0.00 | Exclusive bits in second filter |

***

### Some runs where all pairs are exclusive (no overlap at all):

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets, bucket sizes between 100 and 100

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 8.90 | 2.73 | 1.00 | 21.00 | Common bits in filters |
| 10000 | 86.43 | 3.26 | 73.00 | 96.00 | Exclusive bits in first filter |
| 10000 | 86.43 | 3.26 | 73.00 | 98.00 | Exclusive bits in second filter |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets, bucket sizes between 500 and 500

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 153.02 | 8.71 | 125.00 | 183.00 | Common bits in filters |
| 10000 | 242.78 | 9.23 | 210.00 | 281.00 | Exclusive bits in first filter |
| 10000 | 242.71 | 9.41 | 207.00 | 279.00 | Exclusive bits in second filter |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets, bucket sizes between 1000 and 1000

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 398.17 | 11.59 | 353.00 | 441.00 | Common bits in filters |
| 10000 | 240.45 | 10.59 | 202.00 | 279.00 | Exclusive bits in first filter |
| 10000 | 240.18 | 10.34 | 189.00 | 279.00 | Exclusive bits in second filter |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets, bucket sizes between 5000 and 5000

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 509.08 | 15.12 | 457.00 | 570.00 | Common bits in filters |
| 10000 | 212.85 | 12.30 | 165.00 | 264.00 | Exclusive bits in first filter |
| 10000 | 212.96 | 12.44 | 170.00 | 260.00 | Exclusive bits in second filter |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets, bucket sizes between 10000 and 10000

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 213.94 | 12.96 | 165.00 | 266.00 | Common bits in filters |
| 10000 | 254.11 | 13.73 | 206.00 | 307.00 | Exclusive bits in first filter |
| 10000 | 254.10 | 13.78 | 203.00 | 313.00 | Exclusive bits in second filter |