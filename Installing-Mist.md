# Prerequisites

*  A machine running Linux. Cyclid has been developed to run on Ubuntu 14.04, but other distributions and versions should work just as well.
*  Ruby 2.x. Cyclid has been developed against Ruby 2.3 but any 2.x version should work. If you use Ubuntu you might want to to consider installing Ruby 2.3 from the [Brightbox RubyNG PPA](https://www.brightbox.com/docs/ruby/ubuntu/).
*  An SSH keypair that can be used with build hosts. The private key will need to be made available to every client that wishes to log in to a build host, so it's best if you create a dedicated key pair specifically for use with Mist:

        $ ssh-keygen -t rsa -f id_rsa_build

   This will create `id_rsa_build` and `id_rsa_build.pub` which you will use later with the Mist server & client.

# Installing the Server

These instructions assume you are installing Mist on an Ubuntu 14.04 machine, with the Brightbox RubyNG PPA enabled.

1.  Install the dependencies for installing the Gems that Mist requires:

        $ sudo apt-get install ruby2.3 ruby2.3-dev build-essential
2.  Install Mist:

        $ sudo gem install mist-server -s http://rubygems.cyclid.io

    Rubygems will install the Ruby dependencies for Mist automatically, which may include building native extensions for some Gems.

## Configuring Mist for use with LXC

Instructions go here.

## Configuring Mist for use with GCE

1.  Create the Mist configuration file:

        $ sudo mkdir /etc/mist
        $ sudo vim /etc/mist/config

        server:
          username: 'build'
          ssh_public_key: '/etc/mist/id_rsa_build.pub'
          instance_name: 'buildhost'

2.  Mist uses the Fog-Google driver, which requires a Fog configuration file:

        $ sudo vim /root/.fog

        :default:
          :google_project: <GCE project>
          :google_client_email: <GCE client email>
          :google_json_key_location: /etc/mist/<GCE json key file>

    Replace the placeholders above with the relevant information for your GCE project that you wish to use. You should place your GCE authentication key file (which is provided by Google and contains your projects private key information) in the `/etc/mist/` directory. See the [Fog Google](https://github.com/fog/fog-google) driver for more information on how to configure Fog for use with GCE.
3.  Copy the SSH public key that you created earlier to the `/etc/mist/` directory.
4.  Add the build host startup scripts:

        $ sudo mkdir /etc/mist/startup-scripts

    You can either write your own startup (pre-configuration) scripts, or use [the ones provided in the Mist Github repository](https://github.com/Liqwyd/Mist/tree/vanders/production/scripts).
5.  Start the Mist server:

        $ sudo mistd -d -t gce

    By default, Mist will create 6 workers each with their own network port. Ports start at 18800.

# Installing the Client

These instructions assume you are installing Mist on an Ubuntu 14.04 machine, with the Brightbox RubyNG PPA enabled.

1.  Install the dependencies for installing the Gems that Mist requires:

        $ sudo apt-get install ruby2.3 ruby2.3-dev build-essential
2.  Install Mist:

        $ sudo gem install mist-client -s http://rubygems.cyclid.io

    Rubygems will install the Ruby dependencies for Mist automatically, which may include building native extensions for some Gems.
3.  Create the Mist configuration file:

        $ sudo mkdir /etc/mist
        $ sudo vim /etc/mist/config

        client:
          ssh_private_key: '/etc/mist/id_rsa_build'
          servers:
            - server.example.com:18800
            - server.example.com:18801
            - server.example.com:18802
            - server.example.com:18803
            - server.example.com:18804
            - server.example.com:18804

    The list of servers (and their ports) should contain the hostname of your Mist server(s), with one entry per. worker.
4.  Copy the SSH private key that you created earlier to the `/etc/mist/` directory.

# Notes

You may want to run the Mist server under a process supervisor, rather than starting it directly as a daemon. I prefer [Runit](http://smarden.org/runit/) for this but any process supervisor or init scheme should work.