
[Rhoda:  Rough Overlap Detection Anonymization](#rhoda:-rough-overlap-detection-anonymization)

[Attacks](#attacks)

## Rhoda:  Rough Overlap Detection Anonymization

This page documents a method of anonymization whereby the rough amount of overlap between different buckets is measured in an efficient manner.  This contrasts with our current form of overlap detection, whereby we can only detect complete matches (using a hash of the users in a bucket).  We'll give the new approach a working name of "Rhoda", which comes from "Rough Overlap Detection Anonymization".

Rhoda deals with a class of difference attack that only requires that the attacker can isolate a single user (the victim).  The attacker doesn't need to be able to isolate any other users.  The attacks are described in the following section.

### Attacks

The reason we need to measure overlap between buckets is that there are a number of sophisticated attacks that involve buckets that overlap, but are not identical matches (and so won't be found by the bucket hash compare).  The attacks are summarized here (note that none of these attacks require only the ability to isolate the victim...no other knowledge of the database is required):

**Attack 1:** Create two buckets.  Both buckets have the same set of "base" users B1 (doesn't matter what users or how many, as long as they are the same), but one bucket contains the victim if the victim has a given attribute, and the other bucket contains the victim is the victim does not have the attribute.  Generate 40 or 50 of these, each with a different set of base users.  The take the sum of all the first buckets, and the sum of all the second buckets. The higher sum contains the victim:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1+V] | [B1+(!V)] |

Note that creating the set of base users is as simple as hashing some attribute (location), and counting the users where the last X bits of the hash value are Y.  Each different Y generates a different set of orthogonal (non-overlapping) base users.

To defend against this attack, we identify bucket pairs that have high overlap (with pretty high probability), regenerate the full buckets by repeating the queries, then compare the full buckets.  If they differ by one or a few users, we can remove those users.

**Attack 2:** Create a bucket with base users B1, and another bucket with base users B2, where B1 and B2 are orthogonal.  Then create a third bucket that contains both B1 and B2, as well as the victim if the victim has the desired attribute (and without the victim otherwise).  Generate 40 or 50 of these three-bucket tuples.  Take the sum of the individual B1 and B2 buckets.  Take the sum of the combined B1+B2 buckets.  Divide each of the sums by the number of tuples.  The latter sum will be roughly 1 greater than the former sum if the victim has the attribute:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1],[B2] | [B1+B2+V] |

Here we take `V` to mean `V OR !V`, depending on whether or not V has the attribute.  Alternatively, we could put V in the first set if it has the attribute, and in the second set if not:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1+V],[B2+V] | [B1+B2+(!V)] |

(Moving forward, we'll assume that the attack can take either approach to inserting the victim, so we won't mention it again.)

Note that for this attack, B1 and B2 do not have to be the same size.  We can detect this attack by finding tuples of buckets A, B, and C, whereby:

1.  both A and B have complete or nearly complete overlap with C, 
1.  A and B have no overlap or almost no overlap with each other, and 
1.  the sum of the sizes of A and B is very nearly the same as the size of C.  

I say 'nearly' and 'almost' in the above because the attacker can introduce some chaff into the buckets if he can isolate additional users to use as plants.  The more plants, however, the more obvious the attack looks in the query code.

When we find this situation, we can re-construct the buckets, and look for the attack.  

**Attack 3:** This is a simple variant of attack 2, but where more than 2 bases are used:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1],[B2],...[Bn] | [B1+B2+...+Bn+V] |

This approach is harder for us to detect.  There is less overlap, which means that we might miss some of the pairs.  When this happens, it will be harder to generate a complete N-tuple, because the sum of users on the left won't equal the sum of users on the right.  On the other hand, it isn't necessary to generate the complete N-tuple.  Indeed, if we only find only two buckets on the left and the bucket on the right, we'll have a very strong signal:  zero overlap between left-hand buckets, and complete overlap left to right.

Note that this attack requires more samples from the attacker, because the left-hand buckets produce more noise (one noise component per bucket).

**Attack 4:** Another variant of the above is to have combinations of base groups on both the left and the right.  For instance:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1+B2],[B3+B4] | [B1+B3+V],[B2+B4+V] |

Here the signal is partial overlap left-to-right, no overlap among left-side buckets, and no overlap among right-side buckets.  This is pretty messy, because one can expect a legitimate set of buckets to often have partial overlap and no overlap.  What I think we'll have to do is to generate a graph, whereby a link in the graph denotes partial overlap, and then try to discover bipartite sub-graphs.  

Note that this attack can be taken to an extreme.  One could, for instance, make 16 buckets on each side, each with 1/16 overlap with buckets on the other side (using 256 blocks).  I don't think we'll be able to use overlap to detect something like this.  Rather, we'll have to look for some other signal.  (For instance, in this specific case, we would see some set of buckets with roughly the same size and little overlap.)


