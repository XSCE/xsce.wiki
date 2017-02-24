# Internet-in-a-Box (IIAB/XSCE) Architecture

## Anatomy 101: Critical Server Internals & Configuration Overview

Building an IIAB/XSCE server requires a number of steps, and there is usually some configuration required at each step:

  1. Choice of OS (operating system), keyboard layout, disk format, and partitioning. XSCE/IIAB has [partitioning requirements](https://github.com/XSCE/xsce/wiki/IIAB-Platforms#disk-partitioning).

  2. IIAB/XSCE takes over after the OS is functioning on the target hardware. This step is usually done at a terminal console or via a ssh remote connection to the newly installed OS. (If all the requirements are in place, this step can be as simple as typing "cd /opt/schoolserver/xsce" then "./runansible").

 There is some automatic configuration built into IIAB/XSCE, during this text mode phase. There will almost always be a network connection to the internet left over from the first step. If a second Ethernet or Wi-Fi adapter is discovered, "Gateway" mode will be chosen.  If not, the mode selected will be "Appliance". See the discussion of [server modes](https://github.com/XSCE/xsce/wiki/IIAB-Networking-Overview#iiab-networking-overview).

 There is also the option of setting a large array of variables that govern the detailed installation process. In most cases, the supplied defaults will be sufficient. Any changes to defaults should be placed in [``./vars/local_vars.yml``](http://wiki.laptop.org/go/XS_Community_Edition/local_vars.yml) within /opt/schoolserver/xsce (See details of [variable precedence](#variable-precedence) below).

  3. The Admin Console is the Graphical User Interface (when you log in to [http://box/admin](http://box/admin)) for making most configuration changes.  There is also a HELP menu system in the Admin Console itself, reproduced in full here:
     1. [Overview](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/Overview.rst)
     1. [Control](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/Control.rst)
     2. [Configuration](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/Config.rst)
     3. [Install Content](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/InstContent.rst)
     1. [Utilities](https://github.com/XSCE/xsce/blob/release-6.2/roles/xsce-admin/files/console/help/Utilities.rst)

By default, most software required by the IIAB/XSCE server is installed during the text mode (step #2), but not enabled.  Then the enabling of services, and loading of content, is done during step #3.

### Detailed Description of Ansible control variables
The ./vars/default_vars.yml (typically within /opt/schoolserver/xsce) is the first place to look for variables that might control the install process. But the place to make any changes is in ./vars/local_vars.yml. Any variable assignments you make in local_vars.yml will override values in ./vars/default_vars.yml

In general, there is a ``<role name>_install`` and a ``<role name>_enabled`` variable for each role. (The roles can be found in the directories under /opt/schoolserver/xsce/roles/). For most roles, during the text mode install phase, the install variable is set to ``True``, and the enabled variable is set to ``False``.

#### Variable Precedence
There is a hierarchy of places to define variables in Ansible (progressing from lowest to highest priority):

  1. The setup module explores hardware, and defines a large number of variables. All of these have the prefix: "ansible_".
  1. Variables can be defaulted in each role by the existence of a ``<role name>/defaults/main.yml`` file.
  1. At the root of the repo, there is a ``./vars/default_vars.yml`` which gives initial values for repo wide settings, and also many role specific ones. **Note:** this file may be overwritten by later releases, and should not be modified by the end user.
  1. End user changes should be made in [``./vars/local_vars.yml``](https://github.com/XSCE/xsce/blob/master/docs/VARIABLES.rst) in /opt/schoolserver/xsce using a text editor such as vi, nano, or emacs.  Remember to then run "cd /opt/schoolserver/xsce" followed by "./runansible" (takes ~30min to complete on RPi3, done!)  Or, the essential 6 "post-install" roles of Ansible's 9 overall roles can be run from Admin Console (http://box/admin) -> Configure menu -> Install Configured Options button. Then monitor the progress (~25min on RPi3) within Utilities menu -> Display Job Status.  An [example local_vars.yml](http://wiki.laptop.org/go/XS_Community_Edition/local_vars.yml) is posted off our [Frequently Asked Questions](http://schoolserver.org/faq).
  1. Changes made in the Admin Console ([http://box/admin](http://box/admin)) take precedence over all above &mdash; after Configure menu -> "Install Configured Options" has completed successfully &mdash; as can be monitored within Utilities menu -> "Display Job Status".

### Documentation

A growing collection of Internet-in-a-Box [technical support docs](http://wiki.laptop.org/go/XS_Community_Edition/FAQ#What_technical_documentation_exists.3F) (and eventually videos) are being made available for offline users as well, at [http://box/info](http://box/info)