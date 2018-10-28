# Coral DHT

Note, parts of this text are originally based on the [IPFS P2P Filesystem paper](https://ipfs.io/ipfs/QmR7GSQM93Cx5eAg6a6yRzNde1FQv7uL6X1o4k7zrJa3LX/ipfs.draft3.pdf).

IGCFS stores file data blocks directly in the DHT. However, this sometimes will wastes storage and bandwidth, as data must be stored at nodes where it is not needed. Also, for aggregated metadata, storing it directly in DHT might not be feasible or effective. 

The Coral DHT extends Kademlia in three particularly important ways:

1. Kademlia stores values in nodes whose ids are “nearest” (using XOR-distance) to the key. This does not take into account application data locality, ignores “far” nodes that may already have the data, and forces “nearest” nodes to store it, whether they need it or not. Instead, Coral stores addresses to peers who can provide the data blocks.

2. Coral relaxes the DHT API from `get_value(key)` to `get_any_values(key)`. This still works since Coral users only need a single (working) peer, not the complete list. In return, Coral can distribute only subsets of the values to the *nearest* nodes, avoiding hot-spots (overloading all the nearest nodes when a key becomes popular).

3. Coral organizes a hierarchy of separate DHTs called clusters depending on region and size. This enables nodes to query peers in their region first, finding nearby data without querying distant nodes and greatly reducing the latency of lookups.


### References

* [Democratizing content publication with Coral by Michael J. Freedman, Eric Freudenthal, David Mazieres](https://pdfs.semanticscholar.org/4143/006482848287f667067654d0a2f4a87a8bfb.pdf)

