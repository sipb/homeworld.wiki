Containers are stateless, but applications that run on Hyades often need to store state. Since this has to be resistant to machine failure, this means that data will need to be replicated across nodes in a consistent fashion. Of the possible alternatives, Ceph has been determined to be the best for Hyades.

[insert stuff about why Ceph is good]

However, Ceph is insecure as it distributes encryption keys in plaintext across the network. Since Hyades' thread model is an attacker with full access to the network, this is clearly untenable. To solve this, we use Wireguard to protect communication between Ceph nodes in a secure, TLS-encrypted VPN.

Wireguard provides two modes of operation: having all nodes connect through a central server, or allowing them to communicate with each other directly. We choose the latter mode, since having a central server creates a single point of failure and creates a network bottleneck. With the latter mode, however, all nodes will need to be aware of changes to the network topology. This is important because we expect the topology to change it all the time as we add and remove nodes from the cluster. To solve this, we extend Wireguard in a separate project called Faraday.

There are two types of changes to the network topology: additions and removals. Faraday handles them differently. Additions to the network are propagated to all nodes through a central server. Removals from the network (which can happen not just when a machine is intentionally turned off, but also when it fails) are tracked by the nodes themselves.

Since the central server is only used to track changes in network topology, momentary failure of the central server will not be harmful to the cluster. Even if the central server reboots, it will be able to reconstruct the network topology as it receives periodic health updates from nodes.

We don't use the central server to track removals (except to communicate cluster information to new nodes) because broken links in the network can cause instances where the central server can't communicate with a node (hence thinking that it's offline) but other nodes can. In such cases, we would still like those other nodes to communicate with that node.

There is also the case where the link between two nodes is momentarily broken. Using this architecture, they would stop communicating with each other even when the link starts working again. To prevent this, nodes will check with the central server that a node is indeed offline before considering that node removed from the network.