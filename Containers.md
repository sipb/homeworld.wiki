In the beginning, there was XVM. XVM provides free computational resources to MIT affiliates through the use of virtual machines. However, there are a number of problems with virtual machines:

* They take up a fixed amount of resources, and it takes a lot of time to create and boot up new virtual machines. This means that services that run on virtual machines are not easily scalable.
* Each virtual machine has a large amount of overhead: it's wasteful to spin up an entire XVM just to run a Zephyr client.

This is because virtual machines emulate an entire machine, over which you run an operating system to run your paltry web apps. A better solution is to use containers, which run on top of the existing operating system. Different containers on the same machine can be isolated by, for example, allocating each of them a different root filesystem and different sub-namespaces in kernel realms.

[insert more stuff about how containers work here]

Since containers are lightweight, we can create and destroy them easily. The fact that containers can now be ephemeral suggests that we can build an entire computing resource distribution architecture resistant to random machine failure. This is what Hyades aims to be.