Jettywrapper

In order to get jettywrapper to run on our shared infrastructure, three ports have to be set so that they are not conflicting with any other ports in use.  One port for the jetty app server and two ports for the activemq machinery of fedora4.  These ports can be configured in the config/jetty.yml file:

```
default:
  startup_wait: 90
  jetty_port: YOUR_FIRST_PORT_HERE
  java_opts:
    - "-Xmx512m"
    - "-XX:MaxPermSize=128m"
    - "-Dfcrepo.dynamic.jms.port=YOUR_SECOND_PORT_HERE"
    - "-Dfcrepo.dynamic.stomp.port=YOUR_THIRD_PORT_HERE"
```

The port ranges reserved for each developer can be found at the bottom of `/etc/apache2/sites-available/quod_developers` in the section lists the vhosts and the port prefixes for all the users of the host.  

An example:
`Use vhost_quod_developer_private uniquename 325`.  User uniquename can expect that ports 32500 through 32599 will not be used by other developers.  Additionally, the port numbers ending in 01 - 05 are reverse proxied in the apache config from vhost/demo[01-05].  e.g. http://uniquename.quod.lib.umich.edu/demo01 is being served from port 32501.
