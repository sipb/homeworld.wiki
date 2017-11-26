Containerization is difficult. Linux was not built with containerization in mind, so many parts of it are intrinsically monolithic. This makes it not only difficult to build container software, but also difficult to make it secure.

Docker is the most well-known container software. Instead, we chose to use rkt, a more recent container software built with security in mind.

For example, Docker requires a root-privileged daemon that manages container creation, running the risk of people getting root privileges if they break out of the container. rkt instead uses a multi-stage process to create containers. Stage0 first allocates resources associated with the new container as root. Then, a non-privileged stage0 uses those resources to actually create the container. (Stage2 refers to the container itself.)

[insert more stuff about why rkt is awesome here]