SkyBase roadmap to 1.0 needs to borrow key features from other golang projects:

1. Merge [go-kubo](https://github.com/ipfs/kubo) into SkyBase to load data from IPFS
2. Merge replication code [go-orbitdb](https://github.com/berty/go-orbit-db) into SkyBase to have feature parity.
3. Merge authentication code from [IceFireDB](https://github.com/IceFireDB/IceFireDB) to allow for web3 auth.
4. Expand authentication system to allow for encrypted datasets to be replicated ([Berty](https://berty.tech/docs/protocol/)/Peerbit).
5. Allow for searchable datasets
6. Allow for sharding.

After compelling these 6 features, the nostr project could run on SkyBase without needing to use the nostr message passing p2p or a postgresql and web application layer.  It would make nostr more scaleable and efficient.


