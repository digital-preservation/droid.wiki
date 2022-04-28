# Signature matching

To match each file, DROID uses the PRONOM database.

## Search algorithm
Droid internally [Boyer–Moore–Horspool](https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore%E2%80%93Horspool_algorithm) ([video](https://youtu.be/PHXAOKQk2dw)) text search algorithm. Before search can be performed, we need to calculate the skip table. Historically this table was calculated in PRONOM, but from version 6.5 DROID can calculate the skiptable itself.

Unfortunately PRONOM signature format doesn't allow to use these signatures directly for text search algorithm, they need to be split to _sub signatures_. Whole process is specified in appendix 2 [DPTP-01 document](files/DPTP-01.pdf).




