The default Mist configuration file is `/etc/mist/config`. The configuration file format is YAML, with one section for the Mist server and one for the Mist client, so you can have both server & client configuration in the same file.

# Server configuration options


# Client configuration options

* *ssh_private_key*: The path to the private key which can be used to log in to Mist instances. The private key should match the SSH public key which was used by the server when it created the instance.

* *servers*: A list of servers which the client can use. The client will choose one of the servers from the list, randomly. Normally a server will run multiple workers, with each worker on it's own TCP port, so you may list the same Mist server multiple times, with different port numbers I.e. each worker is listed as a seperate "server".

# Examples