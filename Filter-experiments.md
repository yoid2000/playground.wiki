
A run whereby all pairs are identical:

TEST: testExactMatchingBuckets(), bucket sizes between 32 and 10000

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 631.04 | 184.43 | 32.00 | 908.00 | Common bits in filters |
| 10000 | 0.00 | 0.00 | 0.00 | 0.00 | Exclusive bits in first filter |
| 10000 | 0.00 | 0.00 | 0.00 | 0.00 | Exclusive bits in second filter |

-------

Some runs where all pairs are exclusive (no overlap at all):

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets, bucket sizes between 1000 and 1000

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 398.17 | 11.59 | 353.00 | 441.00 | Common bits in filters |
| 10000 | 240.45 | 10.59 | 202.00 | 279.00 | Exclusive bits in first filter |
| 10000 | 240.18 | 10.34 | 189.00 | 279.00 | Exclusive bits in second filter |