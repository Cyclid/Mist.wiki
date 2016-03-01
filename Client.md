The Mist client is a simple Gem that implement a Client & a Pool class.

The Pool class is intended to provide a thread-safe shared pool of servers that the Client can use.  In order to be shared safely across threads, it provides a class method called "get" which is used to return a single shared instance to all callers. However, it also needs to have a list of Mist servers available to it, which can only be loaded once (the first time get() is called and the one and only Pool instance is created). This is a problem.

Right now, the solution is to load the the list of servers from a fixed configuration file the first time the Pool instance is created. This file is either set via. the MIST_CONFIG environment variable, or defaults to /etc/mist/config. The file is JSON. Servers are defined under the "servers" array, E.g.
```json
{
  "servers": [
    "build-server01",
    "build-server02",
    "build-server03",
    "build-server04"
  ]
}
```