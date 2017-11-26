Welcome to the Hyades wiki!

Containers
==========

XVM uses virtual machines. Virtual machines are slow: you need to set up the image and boot up a new system to create one. Containers run processes on top of the existing kernel, but just make programs think like they are running on a separate machine by creating sub-namespaces for kernel realms.

Additionally, containers are not persistent. This lack of persistence allows us to more freely delete and spin up new containers, making the system more resistant to machine failure. We can allow for persistence through distributed filesystem structures like Ceph.

Containerization is difficult: Linux wasn't built with containerization in mind, so there are a lot of security considerations that are difficult to get right.

That's why we use rkt instead of Docker: it doesn't run a giant root deamon, etc. (welps didn't catch all the things cela rattled)

It inserts an intermediate stage between the root process and the containers, allowing for flexible configuration. This allows rkt to make this intermediate stage more secure according to the particular security requirements of the administrator.

Kubernetes manages these containers on different machines to make the network appear as one coherent service. Kubernetes manages data coordination with etcd, which fortunately uses raft instead of paxos because raft is more secure.

Containers are grouped by service, each of which is assigned a unique address by kube-proxy. Containers can use this to broadcast messages to services, for example to start new jobs.

Flannel allows containers to talk to each other on a one-to-one level. It does this by creating a subnet so that every node gets a /24 and ever container gets its own IP address. This is in addition to Kubernetes; Kubernetes doesn't need to know about it.

How Spike Works
===============

Spike is a load balancer based on Google's Maglev. For performance reasons, packets are randomly disperse packets to a set of Spike nodes (equal-cost multi-path routing), which then route the packets to containers over flannel. To ensure session coherency, Spike ensures that packets from the same client get routed to the same container.

To achieve this, Spikes on different machines need to coordinate data on which container each client is assigned to. However, coordinating data is hard. Maglev solves this by hashing the client data deterministically (along with a lookup cache) and using this to determine how to assign clients to containers, so no communication between Spikes are required.

This is however problematic because this set of containers can change (and by the very nature of Hyades, does so quite often). This is solved by using a hashing algorithm that preserves most of the client-container assignments.

Security
========

TLS is used to authenticate connections. This means that everything must have their set of keys. A keyserver is used to manage key creation and distribution. This raises the question of how you could distribute keys without existing keys.

When an administrator creates a new node, the keyserver gives the administrator a token that he can give the node that it can use to authenticate with the keyserver, which will then give the node an initial set of keys.

Building Homeworld
==================

First, build Go. The Go 1.8.3 compiler is written in Go, so it is necessary to bootstrap by building Go 1.4, which is written in C. The compiled binary can then be used to build Go 1.8.3.

Next, build acbuild. It's a tool used to build App Container Images. No idea what that is. Also the project appears to be unmaintained. Presumably for rkt, which uses ACI.

Now, we need to build a whole set of upstream packages. Homeworld does this using Debian packaging. No idea how that works. Or why you need to "set up an sbuild chroot".

The packages are:

- admin-tools, or Spire. These are a set of custom tools written in Python used to manage the cluster.
- apt-setup. Used to make output packages work with apt, I think. Not sure exactly what it does, probably something to do with Debian packaging.
- bootstrap-registry. "This hostname exists to provide a location for autodiscovery of rkt ACIs for homeworld clusters." No idea. Probably a skeleton configuration for servers?
- etcd. Used by Kubernetes to coordinate information between nodes.
- hyperkube. An all-in-one Kubernetes executable, which is actually composed of many smaller component programs. Kubernetes manages container lifecycle and provisioning -- Hyades' core feature.
- keysystem. Custom Go code. Manages Kerberos authentication. Not sure if it manages other stuff too, looks like a lot of code. Seems to do some RSA stuff, possibly to give Kerberos-authenticated clients SSH access to containers.
- knc, or Kerberised NetCat. netcat is a tool that transfers data over TCP/IP. Presumably knc is just that except with Kerberos authentication. Not sure where this feature is used in homeworld.
- rkt. The container system to be used by Kubernetes. Apparently it's Better and More Secure than Docker.
- services. Not sure. As far as I can tell, it just contains scripts to start all the relevant services (components of Kubernetes and etcd) with the correct configuration.

build-all.sh calls build-package.sh for each package, which sets up the environment with functions from common/package-build-helpers.sh, then calls build(), also from common/package-build-helpers.sh. This calls sbuild, which presumably creates debs according to instructions in the debian directory.

Most of the time, a build procedure is provided in inner-build.sh. sbuild is told to run that in debian/rules. The deb provides instructions to copy files to various locations in the system according to debian/install.

Accessing
=========

You need Kerberos tickets.