# Prefetcher

  Prefetcher promotes the BLOBs in Hermes to improve the I/O performance.
It predicts the next BLOBs to get and place them in a queue.

## Algorithms

* Frequency: Count the number of times a BLOB has been read since its creation.
* Recency: Calculate the interval between the present and the last access time of a BLOB.
