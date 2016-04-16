**This page is almost entirely out of date***

The Mist server listens on port 18800 and waits for a msgpack-rpc request from a client. The only RPC calls it understands are "create" and "destroy".

## Create

* name : *Optional* : The name of the container to create.
* distro : *Optional* : The distribution to use.
* release : *Optional* : The distribution version to use.

All of the arguments are optional. If no name is supplied, the Mist server will create a unique name based on a simple sequence. If no distro and/or release are supplied, the server will used the configured defaults.

The Mist server attempts to use a "fast clone" method, where new containers are created as an overlayfs on top of an existing "template" container's root filesystem; this process can normally create a new container in <1s, with the tradeoff of the overlayfs overhead. However, if an existing "template" container for the requested distribution & release does not already exist, the Mist server must build a new template via. the (very slow) LXC container creation process; this can take several minutes. Once a new "template" container has been created, the Mist server will clone a new working container from it as above.

## Destroy

* name : *Required* : The name of the container to destroy

Stops & destroys the container; the "template" container that was used to create the working container is left intact.