**YAMMER AND YAMMER SEARCH**

I architect and lead a team to develop search system for Yammer at Microsoft. Yammer is an enterprise social network. Built on Elasticsearch, Yammers Search indexes updates near real time and allows users to search for posts, PMs, files, users and groups across the network. 

**WHAT TO PRESENT**

I’d like to show case how Elasticsearch is used to build compliant, scalable and performant enterprise search for social network in production environment. I’d also like to share the architecture of whole search stack, our journey of UPGRADING from 1.7 to 5.2, and running services/elasticserach in production for over 2 years’ time. I gave a similar talk to Outlook/Yammer group within Microsoft.

**SIZE OF DATA AND CLUSTER**

Yammer search system indexes 5 billion documents, about 6T data, and serves millions of active users at hundreds RPS. We have over 2+ years relationship with elastico and have Platinum licences for 100 node cluster. Model updates are indexed in real time from Kafka, and search is fast.

**UPGRADE ES**

My team spent 6 months to upgrade Yammer search stack from v1.7 to v5.2. This project involves upgrading query and index services to latest Java API, and updating data mapping, sharding strategy, cluster/index settings and cluster topology (e.g. ingest nodes and shard allocation filtering), and installing latest Xpack security and Kibana. All java services and ES cluster are deployed to Microsoft Azure. We patched ES plugin with client side encryption to take secured snapshot on Azure too.

**CHALLENGES AND PROBLEM SOLVED**

Ran into multiple challenges and started to use some good features. To name a few: Java security context, maven conflicts, JarHell, GC hotspot during re-indexing data, taking secure snapshot on cloud, to profile query with Kibana, index settings for indexing performance, using ESIntegTestCase to rewrite all unit tests and integration test, using ICU for internationalization, shard allocation filtering, active-active hot backup cluster, hotspot caused by repeatedly reading and updating large file from same node, etc. 

The project team addressed all the above. Besides, Elastico support team have been responsive and helpful too.
