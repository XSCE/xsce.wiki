# Internet-in-a-Box (IIAB/XSCE) Networking

IIAB/XSCE has [three possible modes of operation](https://github.com/XSCE/xsce/wiki/IIAB-Installation#supported-network-modes):

* **Appliance** - allows your server to behave like any other computer in the network,
exposing the configured services. Can have a single network interface. 
* **Gateway** - allows for creating a local area network, including dhcpd, content
filtering using squid, DansGuardian and traffic shaping. Requires two or more
network interfaces.
* **LAN Controller** - allows for creating a local area network, excluding dhcpd,
content filtering using squid and DansGuardian and traffic shaping.
Can have a single network interface.

The install by default finds the WAN device, defaulting to the "Appliance" mode.
The install will try to find other devices for use with the LAN and if found
defaults to "Gateway" mode. You need to make some adjustments to be able to use
"LAN Controller" as it will use all available network interfaces.

### List of open ports / services

|Protocol  | Port                      |Service               |
|:--------:|:-------------------------:|----------------------|
| TCP      | 22                        |    sshd              |
| TCP      | 80                        | httpd-xs             |
| TCP      | 631                       | cups                 |
| TCP      | 873                       | xs-rsync (xinetd)    |
| TCP      | 3000                      |     kiwix-serve      |
| TCP      | 3128                      | squid / dansguardian |
| TCP      | 3130                      |       squid          |
| TCP      | 5000                      |     xs-authserver    |
| TCP      | 4369,47893,5280,5222,5223 |    ejabberd-xs       |
| TCP      | 8000                      | sugar-stats-server   |
| TCP      | 8008                      |  kalite-serve        |
| TCP      | 8080                      |        idmgr         |
| TCP      | 8089                      |    sugarizer         |
| TCP      | 27018                     |    mongodb           |

### Common Customizations

Edit /opt/schoolserver/xsce/vars/local_vars.yml so it contains the following 2 lines:

    services_externally_visible: True     (opens ports like kiwix-serve's 3000 & an KA Lite's 8008 over Ethernet, as campuses/SOHO/families often need)
    xsce_gateway_enabled: False           (blocks random passersby who connect over Wi-Fi from reaching the live Internet, while still permitting them access to all local content)

Then run "cd /opt/schoolserver/xsce" followed by "./runansible" (takes about 25min to complete on RPi3, done!)

WARNING: Non-experienced operators should generally NOT run Ansible from the command line, but as follows: log in to Admin Console ([http://box/admin](http://box/admin)) -> Configure menu -> Install Configured Options button &mdash; then monitor the progress (about 25min on a RPi3) within http://box/admin -> Utilities menu -> Display Job Status.