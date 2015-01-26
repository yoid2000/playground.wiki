
This page documents a new kind of bucket digest that lets us efficiently (in time and space) determine the amount of overlap (shared used) between two buckets.  The data record takes a little less than 1kB per bucket.  The interface is:

```digest = makeDigest(bucket)```

```overlap = computeOverlap(digest1, digest2)```

```makeDigest()``` doesn't require any sorting, so runs O(N), where N is the number of users in the bucket.  ```computeOverlap()``` costs around a dozen bitwise compare operations.

The reason we need to measure overlap between buckets is that there are a number of sophisticated attacks that involve buckets that overlap, but are not identical matches (and so won't be found by the bucket hash compare).