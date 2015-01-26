
This page documents a new kind of bucket digest that lets us efficiently (in time and space) determine the amount of overlap (shared used) between two buckets.  The data record takes a little less than 1kB per bucket.  The interface is:

```digest = makeDigest(bucket)```

```overlap = computeOverlap(digest1, digest2)```