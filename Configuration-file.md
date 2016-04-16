The default Mist configuration file is `/etc/mist/config`. The configuration file format is YAML, with one section for the Mist server and one for the Mist client, so you can have both server & client configuration in the same file.

# Server configuration options

## Common options

* *default_distro*: The distribution to use when creating a new instance if the client does not specify once. The default value is "ubuntu".
* *default_release*: The distribution version to use when creating a new instance if the client does not specify once. The default value is "trusty".
* *username*: The name of the user to create by default on new instances. The SSH public key will be installed for the user. The default value is "mist".
* *ssh_public_key*: SSH public key to install for the user on new instances. Client can use the matching private key to log in.
* *instance_name*: The base name to use for new instances.  The default value is "mist".
* *startup_scripts*: Path to the pre-configuration scripts that are run when a new instance is created. See the section "Startup Scripts" below for more information.

## GCE options

* *network*: The GCE network to place new instances in. The default value is "default".
* *zone*: The GCE zone to create new instances in. The default value is "us-central1-a".
* *machine_type*: The GCE instance size to create. The default value is "f1-micro".
* *use_public_ip*: GCE instance have both an internal (RFC1918) IP address and an external (internet addressable) IP address. By default default, Mist will return the public IP address of new instances for the client to use to log in. However, if you are running Mist inside GCE itself you can choose to use the internal IP address of the instance by setting this to "false". The default value is "true".

# Client configuration options

* *ssh_private_key*: The path to the private key which can be used to log in to Mist instances. The private key should match the SSH public key which was used by the server when it created the instance.

* *servers*: A list of servers which the client can use. The client will choose one of the servers from the list, randomly. Normally a server will run multiple workers, with each worker on it's own TCP port, so you may list the same Mist server multiple times, with different port numbers I.e. each worker is listed as a seperate "server".

# Startup Scripts

# Examples
