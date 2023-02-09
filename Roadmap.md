SkyBase is Apache2.0 licensed and is a culmination of efforts in the community to build the best dapp database.

## SkyBase v1.0
This version is adopting important developments in the golang database space under one project that can work for a wide range of web applications.  

1. Merge [go-kubo](https://github.com/ipfs/kubo) into SkyBase to load data from IPFS
2. Merge replication code [go-orbitdb](https://github.com/berty/go-orbit-db) into SkyBase to have feature parity.
3. Merge web3 authentication code from [IceFireDB](https://github.com/IceFireDB/IceFireDB) to allow for web3 auth.
4. Merge the Orbit UI from the [OrbitDB Control Center](https://github.com/orbitdb/orbit-db-control-center) with the existing admin panel.
5. Adopt searchable datasets from [Zinc](https://github.com/zinclabs/zinc) text search for documents with [buldge](https://github.com/blugelabs/bluge) datatypes.
6. Expand authentication system to allow for encrypted datasets to be replicated ([Berty](https://berty.tech/docs/protocol/)/[Peerbit](https://github.com/dao-xyz/peerbit)).

After completing the above features - the nostr project could run on SkyBase without needing to use the nostr message passing p2p or a postgresql and web application layer.  It would make nostr more scaleable and efficient.

## SkyBase v2.0
The move to 2.0 allows for traditional web and mobile apps that support MySQL to use SkyBase as a drop-in replacement:

7. Merge git revisioning and MySQL support from [Dolt](https://github.com/dolthub/dolt)
8. Support [Zinc](https://github.com/zinclabs/zinc) text search for documents with [buldge](https://github.com/blugelabs/bluge) datatypes
9. Create an iOS embedded library
10. Create an Android embedded library

After version 2.0 - major applications stacks such as LAMP and Django apps can start using SkyBase without having to install any additional software. This is an important milestone, as it allows a rich application to have a traditional 2.0 API interface which seemlinessly integrates SkyBase data collections.  This allows for signed user-generated content to be managed by dapp clients - as well as build traditional web applications that are expecting SQL and ACID compliance.  

The dream is that instead of an API driving world - it is a data access driven system.  Applications subscribe to data collections and try to fulfill as many queries locally before querying other nodes in the network. The savings are two fold, a query answered locally is very fast and is also free for the service provider.


## SkyBase v3.0 
Allowing for traditional Web2.0 scaling strategies to work seamlessly with SkyBase:

11. Use [libp2p mplex](https://docs.libp2p.io/concepts/multiplex/mplex/) in data replication.
12. Consider a sharing scheme - perhaps [Peerbit](https://github.com/dao-xyz/peerbit)
13. Consider integration with (Riak)[https://riak.com/index.html] use of [Bitcask CRDTs](https://docs.riak.com/riak/kv/2.2.3/setup/planning/backend/bitcask/index.html) for data-center scaling.
14. DAO voting on application data (IPNS+CID), and database schema. 

## ... and beyond
Maximize compatibility with existing applications and increase efficiency so it is easier to adopt SkyBase.