XVM uses virtual machines. Virtual machines are slow: you need to set up the image and boot up a new system to create one. Containers run processes on top of the existing kernel, but just make programs think like they are running on a separate machine by creating sub-namespaces for kernel realms.

Additionally, containers are not persistent. This lack of persistence allows us to more freely delete and spin up new containers, making the system more resistant to machine failure. We can allow for persistence through distributed filesystem structures like Ceph.

Containerization is difficult: Linux wasn't built with containerization in mind, so there are a lot of security considerations that are difficult to get right.

That's why we use rkt instead of Docker: it doesn't run a giant root deamon, etc. (welps didn't catch all the things cela rattled)

It inserts an intermediate stage between the root process and the containers, allowing for flexible configuration. This allows rkt to make this intermediate stage more secure according to the particular security requirements of the administrator.

Kubernetes manages these containers on different machines to make the network appear as one coherent service. Kubernetes manages data coordination with etcd, which fortunately uses raft instead of paxos because raft is more secure.

Containers are grouped by service, each of which is assigned a unique address by kube-proxy. Containers can use this to broadcast messages to services, for example to start new jobs.

Flannel allows containers to talk to each other on a one-to-one level. It does this by creating a subnet so that every node gets a /24 and ever container gets its own IP address. This is in addition to Kubernetes; Kubernetes doesn't need to know about it.