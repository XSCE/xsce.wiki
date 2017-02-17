## Most Configuration Is Performed by the Administrative Console

### There is a HELP system built into the Administrative Console (Linked here):
   1. [Overview.](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/Overview.rst)
   1. [Control.](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/Control.rst)
   2. [Configuration.](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/Config.rst)
   3. [Install Content.](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/InstContent.rst)
   1. [Utilities.](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/Utilities.rst)

### Ansible Variables Determine What Gets Installed and Enabled

In general, there is a ``<role name>_install`` and a ``<role name>_enabled`` variable for each role. (The roles can be found in the directories under /opt/schoolserver/xsce/roles/).

There is a hierarchy of places to define variables in ansible (progressing from lowest to highest priority):

  1. The setup module explores hardware, and defines a large number of variables. All of these have the prefix: "ansible_".
  2. Variables can be defaulted in each role  by the existence of a <role name>/defaults/main.yml file.
  1. At the root of the repo, there is a ./vars/defaults.yml which gives initial values for repo wide settings, and also many role specific ones. **Note:** this file may be overwritten by later releases, and should not be modified by the end user.
  1. End user changes should be made in ./vars/local_vars.yml using a text editor such as vi, nano, or emacs.
  1. Changes made in the graphical console, at <server host name>/admin, take precedence ahead of all the above.

## Changing the AP for the Wifi gateway

If you have a local interface (as in, a keyboard) to the machine, get a root prompt.

Make sure the machine can see the AP:

``iwlist eth0 scan | grep mywifi``

To manually connect, you can do:
    | **(WPA protected)**
    | ``nmcli dev wifi connect mywifi password mypassword``
    | **(Non password protected)**
    | ``nmcli dev wifi connect mywifi``

List all the APs the machine has previously connected to:
    | ``nmcli connection``

Forget a connection:
    | ``nmcli con delete id "mywifi"``

=================

It's good practice to make sure the interfaces are being recognized before installing the XSCE.  Please verify them.  If they're not showing up as they should do, reboot the machine and check again.

        | ``cd xsce``
        | ``sh roles/common/library/xsce_facts``    

**********************
Appliance Installation
**********************

* The appliance install is automatically done if the only network interface is the gateway.

   * The appliance install doesn't have:
      * dhcpd
      * squid
      * dansguardian
      * wondershaper

* The appliance install is for use cases where the XSCE needs to be integrated into an existing network.

* If you choose to implement an appliance install, make a note of the XSCE's IP.  On Sugar clients, they will register just fine if you edit their /etc/hosts file for the appliance schoolserver.  For example:


* First get a baseline speed first before anything else.

    | ``speedtest-cli``

*  Log into Ajenti, navigate to Wondershaper, then adjust either/or/both the upload and download speeds.  Check the speed again.



 
