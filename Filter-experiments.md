### Pairs are exact match

The following data is where there is an exact match between buckets.  Note the absence of exclusive bits!

TEST: testMatchingBuckets: Exact Match

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 1000 | 236.09 | 91.14 | 35.00 | 416.00 | Common bits in filters |
| 1000 | 0.00 | 0.00 | 0.00 | 0.00 | Exclusive bits in first filter |
| 1000 | 0.00 | 0.00 | 0.00 | 0.00 | Exclusive bits in second filter |
| 1000 | 4935.00 | 2864.26 | 35.00 | 9999.00 | Bucket Size First Filter |
| 1000 | 4935.00 | 2864.26 | 35.00 | 9999.00 | Bucket Size Second Filter |
| 1000 | 2.93 | 0.74 | 1.00 | 4.00 | Level Used |

### All pairs have the same size, no overlap

In the following figure, each pair of buckets have the same size (number of users).  We show both no overlap, and half overlap.  

![figure](https://cloud.githubusercontent.com/assets/2162345/5743769/bf245484-9c1b-11e4-8cc5-15930e821224.png)

Here is the same including 1/4 overlap:

![figure](https://cloud.githubusercontent.com/assets/2162345/5744247/47631a58-9c1f-11e4-8161-038dc0db20ee.png)

The following tables show the statistical data for varying bucket sizes.  Note that the standard deviations are relatively small.

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 1000 | 8.94 | 2.73 | 2.00 | 18.00 | Common bits in filters |
| 1000 | 86.44 | 3.29 | 74.00 | 96.00 | Exclusive bits in first filter |
| 1000 | 86.43 | 3.27 | 75.00 | 95.00 | Exclusive bits in second filter |
| 1000 | 100.00 | 0.00 | 100.00 | 100.00 | Bucket Size First Filter |
| 1000 | 100.00 | 0.00 | 100.00 | 100.00 | Bucket Size Second Filter |
| 1000 | 1.00 | 0.00 | 1.00 | 1.00 | Level Used |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 1000 | 153.21 | 8.99 | 126.00 | 179.00 | Common bits in filters |
| 1000 | 242.44 | 9.46 | 214.00 | 275.00 | Exclusive bits in first filter |
| 1000 | 242.40 | 9.94 | 211.00 | 279.00 | Exclusive bits in second filter |
| 1000 | 500.00 | 0.00 | 500.00 | 500.00 | Bucket Size First Filter |
| 1000 | 500.00 | 0.00 | 500.00 | 500.00 | Bucket Size Second Filter |
| 1000 | 1.00 | 0.00 | 1.00 | 1.00 | Level Used |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 1000 | 48.40 | 6.55 | 29.00 | 70.00 | Common bits in filters |
| 1000 | 173.91 | 11.11 | 139.00 | 211.00 | Exclusive bits in first filter |
| 1000 | 173.46 | 11.03 | 136.00 | 216.00 | Exclusive bits in second filter |
| 1000 | 1000.00 | 0.00 | 1000.00 | 1000.00 | Bucket Size First Filter |
| 1000 | 1000.00 | 0.00 | 1000.00 | 1000.00 | Bucket Size Second Filter |
| 1000 | 2.00 | 0.00 | 2.00 | 2.00 | Level Used |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 1000 | 70.70 | 7.88 | 47.00 | 96.00 | Common bits in filters |
| 1000 | 198.51 | 12.16 | 155.00 | 241.00 | Exclusive bits in first filter |
| 1000 | 198.70 | 11.97 | 158.00 | 231.00 | Exclusive bits in second filter |
| 1000 | 5000.00 | 0.00 | 5000.00 | 5000.00 | Bucket Size First Filter |
| 1000 | 5000.00 | 0.00 | 5000.00 | 5000.00 | Bucket Size Second Filter |
| 1000 | 3.00 | 0.00 | 3.00 | 3.00 | Level Used |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 1000 | 20.38 | 4.42 | 6.00 | 35.00 | Common bits in filters |
| 1000 | 124.81 | 10.18 | 96.00 | 164.00 | Exclusive bits in first filter |
| 1000 | 124.42 | 10.55 | 91.00 | 157.00 | Exclusive bits in second filter |
| 1000 | 10000.00 | 0.00 | 10000.00 | 10000.00 | Bucket Size First Filter |
| 1000 | 10000.00 | 0.00 | 10000.00 | 10000.00 | Bucket Size Second Filter |
| 1000 | 4.00 | 0.00 | 4.00 | 4.00 | Level Used |

The following figure is the bitmap for the above data:

![figure](https://cloud.githubusercontent.com/assets/2162345/5744120/2e6cf36c-9c1e-11e4-9486-3d0bc03e8d7a.png)

## Historical Experiments

In the following experiments, the software picked the first possible matching level between the two buckets being compared.  This means that the largest number of bits possible was being selected.  This had the down side that often more bits than necessary were set in the filters, thus causing a lot of "false positive" matching bits.  This can be seen especially in the last graph, whereby non-overlapping buckets and half-overlapping buckets are indistinguishable.  After this data was gathered, the comparison routine was modified to look for levels where between 100 and 500 users were selected (but always greater than 32 if possible).

### A run whereby all pairs are identical:

TEST: testMatchingBuckets: Exact Match

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 626.12 | 183.41 | 33.00 | 906.00 | Common bits in filters |
| 10000 | 0.00 | 0.00 | 0.00 | 0.00 | Exclusive bits in first filter |
| 10000 | 0.00 | 0.00 | 0.00 | 0.00 | Exclusive bits in second filter |
| 10000 | 5060.66 | 2917.24 | 34.00 | 10063.00 | Bucket Size First Filter |
| 10000 | 5060.66 | 2917.24 | 34.00 | 10063.00 | Bucket Size Second Filter |
| 10000 | 1.99 | 0.63 | 1.00 | 3.00 | Level Used |

***

### Some runs where all pairs are exclusive (no overlap at all):

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 8.85 | 2.68 | 0.00 | 20.00 | Common bits in filters |
| 10000 | 86.45 | 3.29 | 73.00 | 97.00 | Exclusive bits in first filter |
| 10000 | 86.44 | 3.22 | 73.00 | 96.00 | Exclusive bits in second filter |
| 10000 | 100.00 | 0.00 | 100.00 | 100.00 | Bucket Size First Filter |
| 10000 | 100.00 | 0.00 | 100.00 | 100.00 | Bucket Size Second Filter |
| 10000 | 1.00 | 0.00 | 1.00 | 1.00 | Level Used |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 152.98 | 8.59 | 116.00 | 188.00 | Common bits in filters |
| 10000 | 242.79 | 9.18 | 205.00 | 276.00 | Exclusive bits in first filter |
| 10000 | 242.63 | 9.31 | 208.00 | 280.00 | Exclusive bits in second filter |
| 10000 | 500.00 | 0.00 | 500.00 | 500.00 | Bucket Size First Filter |
| 10000 | 500.00 | 0.00 | 500.00 | 500.00 | Bucket Size Second Filter |
| 10000 | 1.00 | 0.00 | 1.00 | 1.00 | Level Used |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 398.34 | 11.53 | 359.00 | 438.00 | Common bits in filters |
| 10000 | 240.35 | 10.47 | 205.00 | 281.00 | Exclusive bits in first filter |
| 10000 | 240.09 | 10.33 | 196.00 | 285.00 | Exclusive bits in second filter |
| 10000 | 1000.00 | 0.00 | 1000.00 | 1000.00 | Bucket Size First Filter |
| 10000 | 1000.00 | 0.00 | 1000.00 | 1000.00 | Bucket Size Second Filter |
| 10000 | 1.00 | 0.00 | 1.00 | 1.00 | Level Used |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 508.89 | 15.02 | 451.00 | 567.00 | Common bits in filters |
| 10000 | 212.94 | 12.33 | 161.00 | 258.00 | Exclusive bits in first filter |
| 10000 | 212.99 | 12.32 | 173.00 | 256.00 | Exclusive bits in second filter |
| 10000 | 5000.00 | 0.00 | 5000.00 | 5000.00 | Bucket Size First Filter |
| 10000 | 5000.00 | 0.00 | 5000.00 | 5000.00 | Bucket Size Second Filter |
| 10000 | 2.00 | 0.00 | 2.00 | 2.00 | Level Used |

TEST: testMatchingBuckets: Exclusive Match, Same Size Buckets

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 213.77 | 12.69 | 168.00 | 257.00 | Common bits in filters |
| 10000 | 253.92 | 13.66 | 197.00 | 304.00 | Exclusive bits in first filter |
| 10000 | 254.23 | 13.79 | 205.00 | 305.00 | Exclusive bits in second filter |
| 10000 | 10000.00 | 0.00 | 10000.00 | 10000.00 | Bucket Size First Filter |
| 10000 | 10000.00 | 0.00 | 10000.00 | 10000.00 | Bucket Size Second Filter |
| 10000 | 3.00 | 0.00 | 3.00 | 3.00 | Level Used |


TEST: testMatchingBuckets: Exclusive Match, Vary Bucket Size

| Total | Av | SD | Min | Max | Desc |
| --- | --- | --- | --- | --- | --- |
| 10000 | 272.73 | 199.43 | 5.00 | 785.00 | Common bits in filters |
| 10000 | 248.47 | 162.37 | 1.00 | 852.00 | Exclusive bits in first filter |
| 10000 | 249.05 | 163.53 | 4.00 | 867.00 | Exclusive bits in second filter |
| 10000 | 5065.00 | 2914.02 | 33.00 | 10063.00 | Bucket Size First Filter |
| 10000 | 5040.75 | 2887.72 | 34.00 | 10060.00 | Bucket Size Second Filter |
| 10000 | 2.29 | 0.54 | 1.00 | 3.00 | Level Used |

The following graph plots the number of common bits for a pair of exclusive buckets (X axis) against the number of exclusive bits for one of the buckets (the total number of exclusive bits would be roughly double).  What is happening is that, as the number of users grows (from only 32), the number of exclusive bits grows.  The growth slows, however, because more and more bits are common just by random probability.  As this probability continues to grow with more bits, the number of exclusive bits starts to shrink.  Note that the variance isn't very big, which is good.

![FIgure A](https://cloud.githubusercontent.com/assets/2162345/5721841/8dd1809a-9b36-11e4-874b-0f9f4953fda8.png)

Following is the same sort of data, but with buckets sizes of 100, 500, 1000, 5000, and 10000 (corresponding to the clusters left to right).

![Figure C](https://cloud.githubusercontent.com/assets/2162345/5722301/5b8e9708-9b3b-11e4-8ea7-61b458357093.png)


The following graph plots the number of common bits (X axis) against the total number of users (Y axis).  The three stripes correspond to level 1 (all users sampled), level 2 (1/4 users sampled), and level 3 (1/8 users sampled).

![Figure B](https://cloud.githubusercontent.com/assets/2162345/5722148/156c26f6-9b3a-11e4-901d-df99e761e319.png)

***

### Runs where there is partial overlap.

In the following figure, we show the previous data for zero overlap (but with 1000 instead of 10000 samples), along with the data for 1/2 overlap.  The good news is that they are quite distinct (they had better damned well be!).  The bad, I supposed, is that on the right they start to overlap, suggesting that we want fewer set bits.

![FIGURE](https://cloud.githubusercontent.com/assets/2162345/5741410/3b0f816a-9c0b-11e4-9572-98880f040dfb.png)