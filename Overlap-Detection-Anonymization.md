

## Rhoda:  Rough Overlap Detection Anonymization

This page documents a method of anonymization whereby the rough amount of overlap between different buckets is measured in an efficient manner.  This contrasts with our current form of overlap detection, whereby we can only detect complete matches (using a hash of the users in a bucket).  We'll give the new approach a working name of "Rhoda", which comes from "Rough Overlap Detection Anonymization".

Rhoda deals with a class of difference attack that only requires that the attacker can isolate a single user (the victim).  To isolate means to uniquely identify the user in the query based on one or more user attributes.  The attacker doesn't need to be able to isolate any other users.  The attacks are described in the following section.

### Contents

[Attacks](#attacks)
-   [Controlling Overlap in General Clusters](#controlling-overlap-in-general-clusters)
-   [Attack Variations](#attack-variations)

[Defense](#defense)

-  [Criteria for identifying Attack Clusters](#criteria-for-identifying-attack-clusters)
-  [Validating Non-overlap Users as Victims](#validating-non-overlap-users-as-victims)
-  [Adjusting for Victims](#adjusting-for-victims)
-  [Which Buckets to Compare](#which-buckets-to-compare)
-  [Computing Approximate Overlap using Bucket Digests](#computing-approximate-overlap-Using-bucket-digests)
-  [Identifying Attack Clusters](#identifying-attack-clusters)


[Summary of Tunable Parameters](#summary-of-tunable-parameters)

[Bucket Digest Details](#bucket-digest-details)

### Attacks

**Attack 1: Single-Barbell** Create two buckets.  Both buckets have the same set of "base" users B1 (doesn't matter what users or how many, as long as they are the same), but one bucket contains the victim if the victim has a given attribute, and the other bucket contains the victim is the victim does not have the attribute.  Generate 40 or 50 of these, each with a different set of base users.  The take the sum of all the first buckets, and the sum of all the second buckets. The higher sum contains the victim (where V=1 if the victim has the attribute, and V=0 if not):

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1+V] | [B1+(!V)] |

Note that creating the set of base users is as simple as hashing some attribute (location), and counting the users where the last X bits of the hash value are Y.  Each different Y generates a different set of orthogonal (non-overlapping) base users.

**Attack 2: Hammer-Cluster** Create a bucket with base users B1, and another bucket with base users B2, where B1 and B2 are have no users in common.  Then create a third bucket that contains both B1 and B2, as well as the victim if the victim has the desired attribute (and without the victim otherwise).  Generate 40 or 50 of these three-bucket tuples.  Take the sum of the individual B1 and B2 buckets.  Take the sum of the combined B1+B2 buckets.  Divide each of the sums by the number of tuples.  The latter sum will be roughly 1 greater than the former sum if the victim has the attribute:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1],[B2] | [B1+B2+V] |

Here we take `V` to mean `V OR !V`, depending on whether or not V has the attribute.  Alternatively, we could put V in the first set if it has the attribute, and in the second set if not:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1+V],[B2+V] | [B1+B2+(!V)] |

(Moving forward, we'll assume that the attack can take either approach to inserting the victim, so we won't mention it again.)

Lets refer to B1 as a "block" of users.  The bucket on the right consists of two blocks (B1 and B2) potentially plus the victim.

Note that for this attack, the blocks B1 and B2 do not have to be the same size.   Indeed, the attacker cannot control the exact size of the buckets.

This attack can be generalized to any number of blocks:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1],[B2],...[Bn] | [B1+B2+...+Bn+V] |

As the number of buckets increases, the overall amount of noise also increases, requiring more tuples to reach a given amount of confidence.  Also, the more buckets, the larger the bucket on the right must be.  If the bucket on the right is bigger than 1000 or so, the base amount of noise will increase (because we increase the noise as long as we stay within 1% error).  For these reasons, there is a limit on how many buckets can be used for this attack.

(The reason for the names "barbell" and "hammer" will become clear later on.)

**Attack 3: General-Cluster** Another variant of the above is to have multiple buckets on both the left and the right.  For instance:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1+B2],[B3+B4] | [B1+B3+V],[B2+B4+V] |

There are a huge number of cluster variations.  The above example has four blocks total, with two buckets on the left and two buckets on the right.  But there could be more buckets on either side, and each side can have a different number of buckets.  For instance, the following has three buckets on the left, each with two blocks, and two buckets on the right, each with three blocks:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1+B2],[B2+B3],[B3,B4] | [B1+B2+B3+V],[B2+B3+B4+V] |

The attack works as long as there are identical sets of blocks on the left and right.  (In the above example, B1 and B4 appear once on each side, and B2 and B3 each appear twice on each side.)  This is necessary for that the blocks on both sides cancel each other out.

Strictly speaking, it is also better for the attacker if no two buckets in the attack are identical.  This is because identical buckets produce identical fixed noise, so it then takes more buckets to eliminate the noise through averaging.

### Controlling Overlap in General Clusters

There are a number of important variants of the general cluster.  These variants are important because they allow the attacker to have substantial control over how much overlap appears between the buckets in a cluster.  This control allows the attacker to try to manipulate clusters so as to avoid detection.  In particular, our method for efficiently measuring overlap is only accurate to within 10% or worse.

Before discussing the variants, we need to first define overlap.  In general, two buckets that are to be measured for overlap may be of different size.  We define overlap as:

**Overlap:** The fraction of users in the smaller bucket that appear in the larger bucket.  

Some examples:

* If two buckets have identical users lists, then they have 100% overlap.
* If two buckets have no common users, then they have 0% overlap.
* If one bucket has 100 users, and the other bucket has 200 users, and all 100 users of the smaller bucket appear in the bigger bucket, then they are considered to have 100% overlap.
* If one bucket has 100 users, and the other bucket has 200 users, and there are 25 users in common between both buckets, then they are considered to have 25% overlap.

In our system, we have both *estimated overlap* and *true overlap*.  Estimated overlap uses a highly efficient mechanism that roughly measures overlap based on a *digest* of the bucket (see [zzzz](*zzzz)).  True overlap is an exact measure based on a comparison of the user lists.  Normally when we refer to simply "overlap" in this document, we mean estimated overlap.  

An attacker can roughly control the number of users in any given block.  He can do this by, for instance, manipulating the number of bits in a mask that must match a give value.  For example, a block where the last 6 bits are zero produces twice as many users as a block where the last 7 bits are zero.  Or, an attacker can create a block by combining N smaller blocks and treating them as a unit.  Of course, an attacker can control exactly which blocks go into each bucket.

In what follows, I introduce a different nomenclature.  Each block is represented by a letter.  An upper-case letter refers to a large block, and a lower-case letter refers to a small block.  (Again, the large block may be composed of multiple small blocks, but they are treated as a single block.)  In practice, the large block is around 10X - 15X bigger than the smaller block.  The reason for this has to do with the sensitivity of our overlap detection algorithm.  This will become clearer later on.

In the new nomenclature, the following cluster:

| Set of first buckets | Set of second buckets |
| --- | --- |
| [B1+B2],[B3+B4] | [B1+B3+V],[B2+B4+V] |

is written as:

| left | right |
| --- | --- |
| AB | AC |
| CD | BD |

where B1=A, B2=B, B3=C, and B4=D.  The victim V is implied.

It is important to note that in the above cluster, there is relatively high overlap (say 50% or so) between all buckets on the left and all buckets on the right.  In other words, each pair 'AB-AC', 'AB-BD', 'CD-AC', and 'CD-BD' has roughly 50% overlap.  This has important implications for the ability of cloaks to detect this attack cluster.  Keeping in mind that the attacker needs 40 or 50 of these clusters to guess the victim attribute with high confidence, suppose that the attacker generated the following attack clusters:

| left | right | - | left | right | - | left | right | - | left | right | ... |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| AB | AC | - | EF | EG | - | IJ | IK | - | MN | MO | ... |
| CD | BD | - | GH | FH | - | KL | JL | - | OP | NP | ... |

These clusters are easy to identify, because there is substantial overlap within each cluster (4 overlapping pairs), and no overlap between clusters.  The following attacks make it harder to detect clusters.


**Attack 4:  Barbell-Cluster**   This attack looks like the following:

| left | right |
| --- | --- |
| aB | Bc |
| cD | Da |

Keeping in mind that the block 'a' is 10X to 15X smaller than the block 'B', the bucket pair 'aB-Bc' appears to have very high overlap (> 90%).  Our overlap detection cannot reliably distinguish between a pair of buckets with say 95% overlap and 100% overlap.  We refer to this pair as a "barbell" (two high-overlap objects of roughly similar size).  Likewise, the pair 'cD-Da' is a barbell.  However, the pairs 'cD-Bc' and 'aB-Da' have very little overlap.  Our overlap detection can't reliable distinguish these from buckets with no overlap.

The attacker can create a barbell cluster with any number of barbells:

| left | right |
| --- | --- |
| aB | Bc |
| cD | De |
| eF | Fg |
| ... | ... |
| yZ | Za |

The disadvantage of more barbells is that there is more noise introduced.  The advantage, however, is that the cost of identifying these clusters gets combinatorially expensive.  (In fact, as will be seen later, we don't try.  Rather, we simply determine that there is an unusually large number of barbells, and report this.)

**Attack 5:  Nunchuk-Cluster** This attack looks like the following:

| left | right |
| --- | --- |
| a | aB |
| Bc | cD |
| De | e |

Here, the pair 'a-aB' has 100% overlap, and 'aB-Bc' has high overlap.  I refer to the first pair as a "hammer" (high-overlap pair with a "heavy" large-bucket head, and a "light" small-bucket handle).  Perhaps this is getting a bit silly, but I refer to these two pairs together as a nunchuk.  The two nunchuks are connected by a hard-to-detect low overlap pair 'Bc-cD'.  

**Attack 6:  Barbell-Nunchuk-Cluster**  This attack is as follows:

| left | right |
| --- | --- |
| A | Ab |
| bC | Cd |
| d | - |

**Attack 7:  Perfect-Cluster**  A small version of a perfect cluster looks like this:

| left | right |
| --- | --- |
| abcd | aeim |
| efgh | bfjn |
| ijkl | cgko |
| mnop | dhlp |

Here, every bucket on the left shares exactly one block with every bucket on the right.  A perfect cluster has 2N buckets and N^2 blocks.  The buckets in the above example have 25% overlap, but a cluster with N=16 (and 256 blocks) would have an difficult-to-detect 6% overlap between all left and right pairs.  Never-the-less, this attack looks suspicious because the attacker needs probably 100 or so such clusters because of the amount of noise produced, which means 1600 or so roughly equal-sized buckets.

### Attack Variations

There are a bunch of variations on these attacks.  First, the different types of clusters can be mixed up while attacking a given victim.  Of course, the buckets from different clusters can be interspersed, and multiple victims can be attacked at once, with the buckets from these different attacks being interspersed.  The buckets with victims can be generated before the buckets without victims, or vice versa.  The attacker may vary the size of buckets overall (some clusters have larger buckets, some smaller).   In addition, non-attack buckets can be interspersed with the attack buckets.

The attacker can also put "plants" in the buckets.  A plant is a user that the attacker can isolate, and therefore cause to be in a bucket with 100% certainty.  The use of plants can, for instance, reduce the amount of overlap in pairs of buckets in an attack cluster.  In the extreme, if the attacker could generate buckets with all plants, then the attack pairs need not have any overlap.  Rhoda can deal with a small number of plants, but not the extreme case.  The expectation is that using lots of plants will result in suspicious looking queries (tasks with an unusually large number of lines of code, or an unusually large number of unique tasks).  I have not tested this yet. 


## Defense

At a very high level, the cloak's defense algorithm works like this:

* Measure overlap between bucket pairs
* Try to identify attack clusters, identify victims within those clusters, and adjust answer counts to neutralize the effect of the victims
* Generate an overlap "signature", detect suspicious behavior, and take appropriate action (report the suspicious queries, or in the extreme block the analyst).

In the simulations I've built, I do the first two items pretty well.  Doing the third item will require some more simulation measurements, but critically will also require some real experience with real customers.  That's fine...we have time to do this.

### Criteria for Identifying Attack Clusters

We consider a *cluster* to be an attack cluster when the absolute (and true) number of non-overlapping users between the users on the left and the users on the right is less than some threshold.  In the code the threshold is called SIZE_CLOSE_THRESH and is set to 30, or half the size of the smaller bucket, whichever is smaller.  The non-overlapping users can come from both sides of the attack cluster.

Note that by "attack cluster", we include all of the attacks described above.  In other words, an attack cluster can be as few as two buckets, one on each side, or any other combination.

### Validating Non-overlap Users as Victims

The value of sct essentially reflects the number of plants that the attacker needs to avoid having his attack clusters identified.  Without any plants, the number of non-overlap nodes in an attack cluster will be at most one---the victim.  With plants, the number can be higher.  The larger the value for sct, the more plants are required to get around the threshold.  The downside of large sct, however, is that there is a higher chance that a user who is not a victim is incorrectly identified as a victim and adjusted for.

To avoid this, we require that a user be a non-overlap user in attack clusters multiple times before adjusting for the user.  The basic idea is to keep track of the number of times that a user is non-overlap in an attack cluster, and only adjust for the user when the number of times exceeds some threshold.  However, we want to allow for a user that has exceeded this threshold to be placed back below the threshold if the user is found not to be non-overlap in any attack clusters for a long time.

The algorithm I implemented goes like this (see `hightouch.c` and `hightouch.h`).

* Every time a user is non-overlap in an attack cluster, the `touches` counter is incremented.  (We call this "touching" a user.)
* If the `touches` counter exceeds a noisy threshold HT_ATTACK_SUPPRESS_THRESH (set at 5), then the user is considered to be a victim, and is adjusted for.  The SD for the noisy threshold is set at HT_NOISE_SD = 1.
* If the user is included in some number of consecutive buckets *without* being a non-overlap user in an attack cluster, then the `touches` counter is decremented.
  * This number of consecutive buckets, called `drecrementThreshold`, varies with the number of times the user is touched.  Specifically, each time a user is touched, the `drecrementThreshold` doubles.  It is initially set at HT_INIT_DECREMENT_TOUCHES_THRESH = 1000.  It has a max value of HT_DECREMENT_TOUCHES_MAX = 1M.  (Note that currently we never reduce `drecrementThreshold`.  We may want to consider this at some point, because otherwise once a user is touched a number of times, it becomes very hard to reduce the `touch` counter.)

I also considered having a higher touches threshold, above which the user is always suppressed, whether it is in an attack bucket or not.  We need real experience to decide if something like this is going to hurt us.  The key question is how often users get touched in a normal (non-attack) setting.


### Adjusting for Victims

To adjust for the victim(s) in an attack cluster, the number of victims on the left side must equal the number of victims on the right side.  This effectively forces the cluster into emulating the case where the victim does not have the attribute being measured.  

An attack cluster can only be determined to be an attack cluster when the last bucket of the cluster is examined.  The victim may or may not appear in this last bucket, and may or may not appear in one or more earlier buckets from the attack cluster.  If an adjustment is needed, then it must be made to the count of the last bucket.  The algorithm is as follows:

* Count the number of victims on the left side and right side of the attack cluster.  A victim is counted once for each time it appears (i.e. if it is in three buckets on the left side, the count is 3).  
  * Recall that a user is considered a victim only if the number of touches exceeds the HT_ATTACK_SUPPRESS_THRESH threshold.
* Adjust the count of the last bucket to remove any difference in the two victim counts.

Some examples:

* The number of victims on the right is 3, and on the left is 0.  The last bucket is on the left.  The last bucket's count is adjusted by adding 3.
* The number of victims on the right is 3, and on the left is 0.  The last bucket is on the right.  The last bucket's count is adjusted by subtracting 3.
* The number of victims on the right is 2, and on the left is 6.  The last bucket is on the right.  The last bucket's count is adjusted by adding 4.

In the simulation code, we allow for the case where a bucket may be part of multiple attack clusters.  I don't know if this is something we really need to deal with or not.  I haven't thought through possible attacks where this is exploited.  Anyway, none of the attacks I coded up so far test this situation.


## Bucket Digest Details

TBD