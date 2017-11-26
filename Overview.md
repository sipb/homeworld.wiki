In the beginning, there was XVM. XVM provides free computational resources to MIT affiliates through the use of virtual machines. However, there are a number of problems with virtual machines:

* They take up a fixed amount of resources, and it takes a lot of time to create and boot up new virtual machines. This means that services that run on virtual machines are not easily scalable.
* Each virtual machine has a large amount of overhead: it's wasteful to spin up an entire XVM just to run a Zephyr client.

This is because virtual machines emulate an entire machine, over which you run an operating system to run your paltry web apps. A better solution is to use containers, which run on top of the existing operating system. Different containers on the same machine can be isolated by, for example, allocating each of them a different root filesystem and different sub-namespaces in kernel realms.

[insert more stuff about how containers work here]

Since containers are lightweight, we can create and destroy them easily. The fact that containers can now be ephemeral suggests that we can build an entire computing resource distribution architecture resistant to random machine failure. This is what Hyades aims to be.

We can allow for persistence through distributed filesystem structures like Ceph.

Containerization is difficult: Linux wasn't built with containerization in mind, so there are a lot of security considerations that are difficult to get right.

That's why we use rkt instead of Docker: it doesn't run a giant root deamon, etc. (welps didn't catch all the things cela rattled)

It inserts an intermediate stage between the root process and the containers, allowing for flexible configuration. This allows rkt to make this intermediate stage more secure according to the particular security requirements of the administrator.

Kubernetes manages these containers on different machines to make the network appear as one coherent service. Kubernetes manages data coordination with etcd, which fortunately uses raft instead of paxos because raft is more secure.

Containers are grouped by service, each of which is assigned a unique address by kube-proxy. Containers can use this to broadcast messages to services, for example to start new jobs.

Flannel allows containers to talk to each other on a one-to-one level. It does this by creating a subnet so that every node gets a /24 and ever container gets its own IP address. This is in addition to Kubernetes; Kubernetes doesn't need to know about it.