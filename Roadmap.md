SkyBase is Apache2.0 licensed. For the first two version releases, we are adopting important developments in the golang database space under one project that can work for a wide range of web applications.  

1. Merge [go-kubo](https://github.com/ipfs/kubo) into SkyBase to load data from IPFS
2. Merge replication code [go-orbitdb](https://github.com/berty/go-orbit-db) into SkyBase to have feature parity.
3. Merge authentication code from [IceFireDB](https://github.com/IceFireDB/IceFireDB) to allow for web3 auth.
4. Merge the Orbit UI from the [OrbitDB Control Center](https://github.com/orbitdb/orbit-db-control-center) with the existing admin panel.
5. Allow for searchable datasets [Peerbit](https://github.com/dao-xyz/peerbit)
6. Allow for sharding [Peerbit](https://github.com/dao-xyz/peerbit)
7. Expand authentication system to allow for encrypted datasets to be replicated ([Berty](https://berty.tech/docs/protocol/)/Peerbit).

After completing the above features - the nostr project could run on SkyBase without needing to use the nostr message passing p2p or a postgresql and web application layer.  It would make nostr more scaleable and efficient.

SkyBase 2.0: 
The move to 2.0 allows for traditional web and mobile apps that support MySQL to use SkyBase as a drop-in replacement:

8. Merge git revisioning and MySQL from [Dolt](https://github.com/dolthub/dolt)
9. Support for iOS [XPC](https://developer.apple.com/library/mac/documentation/macosx/conceptual/bpsystemstartup/chapters/CreatingXPCServices.html)
10. Support for Android [AIDL](https://developer.android.com/guide/components/aidl)


After version 2.0 LAMP and Django apps can start using SkyBase. This is an important milestone, as it allows a rich application to have a traditional 2.0 API interface which integrates seemlinessly with a near-chain CRDT replicated datasets.  This allows for signed user-generated content to be managed by dapp clients - as well as build traditional web applications that are expecting SQL and ACID compliance.  

