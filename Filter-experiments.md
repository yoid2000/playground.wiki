
This page documents a new kind of bucket digest that lets us efficiently (in time and space) determine the amount of overlap (shared used) between two buckets.  The data record takes a little less than 1kB per bucket.  The interface is:

```digest = makeDigest(bucket)```

```overlap = computeOverlap(digest1, digest2)```

```makeDigest()``` doesn't require any sorting, so runs O(N), where N is the number of users in the bucket.  ```computeOverlap()``` costs around a dozen bitwise compare operations.

The reason we need to measure overlap between buckets is that there are a number of sophisticated attacks that involve buckets that overlap, but are not identical matches (and so won't be found by the bucket hash compare).  The attacks are summarized here (note that none of these attacks require only the ability to isolate the victim...no other knowledge of the database is required):

**Attack 1:** Create two buckets.  Both buckets have the same set of "base" users (doesn't matter what users or how many, as long as they are the same), but one bucket contains the victim if the victim has a given attribute, and the other bucket contains the victim is the victim does not have the attribute.  Generate 40 or 50 of these, each with a different set of base users.  The take the sum of all the first buckets, and the sum of all the second buckets. The higher sum contains the victim.

Note that creating the set of base users is as simple as hashing some attribute (location), and counting the users where the last X bits of the hash value are Y.  Each different Y generates a different set of base users (non-overlapping).




