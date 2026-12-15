+++
title = "Cache"
date = 2025-05-04
updated = 2026-12-15
+++

A cache is used to save request-response pairs to handle repetitive requests quickly without making expensive API or database call over and over again.

## Cache type

-   First In First Out (FIFO)
-   Least Recently Used (LRU)
-   Least Frequently Used (LFU)

## Key space partitioning

### Range partitioning

1.  Split the key space into fixed fractions. Each node is given a fraction which has fixed boundaries.
1.  Adding a new node requires transferring a large contiguous block of keys from one neighbor, creating a bottleneck.

### Consistent hashing

1.  Spread the nodes randomly across the hash ring. Each node is given the fraction that starts from the previous node position (exclusive open end) and ends at the node position (inclusive closed end).
1.  Given a hash ring from 0 to 10 and two nodes, node-1 and node-2, we assign node-1 to 4 and node-2 to 8, so node-1 gets 60% of the ring (8-10 and 0-4) and node-2 gets 40% of the ring (4-8).
    -   node-1 at 4
    -   node-2 at 8
1.  Adding a new node node-3 faces the same challenge as the range partitioning.
    -   node-3 at 2 (taking data from node-1 only)
    -   node-1 at 4
    -   node-2 at 8

### Consistent hashing with virtual nodes

1.  Instead of spreading the nodes once, we first give each node a fixed number of virtual nodes (VNodes) and spread the virtual nodes in an interleaved manner.
1.  Assume we give each node 2 VNodes, then we place the VNodes like below.
    -   node-1-1 at 4
    -   node-2-1 at 6
    -   node-1-2 at 8
    -   node-2-2 at 10
1.  Adding a new node node-3 pulls small amount of data from both node-1 (node-1-1) and node-2 (node-2-2) in parallel instead of choking a single node.
    -   node-3-1 at 2
    -   node-1-1 at 4
    -   node-2-1 at 6
    -   node-1-2 at 8
    -   node-3-2 at 9
    -   node-2-2 at 10

## References
