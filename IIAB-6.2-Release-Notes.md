IIAB/XSCE 6.2 Release Notes

What's New?

On the Raspberry Pi 2 and 3, IIAB/XSCE now runs on the Raspbian OS that has mainstream support from the Raspberry Pi Foundation.  This is built upon Debian GNU/Linux, often preferred in commercial hosting environments, for its stability, and long term support.  The reorganization of the IIAB/XSCE codebase permits ongoing support for CentOS, and legacy support for OLPC's XO laptops.  (Support will largely end for Fedora, other than for XO laptops, due its 6-month release cycle's lack and lack of LTS, with corollary support headaches.)

What's Upgraded?

* Emphasizing our new name, as we transition to Internet-in-a-Box!
* Sugarizer: Bumped from 0.7 to 0.8, brings One Laptop per Child activities to laptops, tablets and smartphones.
kiwix-serve has sometime been unreliable.
* An hourly restart of kiwix-serve was added, to ease teachers' burdens.
* Use of a USB drive (jump stick) has been simplified for quickly adding content to the server.  Access to the server by typing its name into a browser is shortened from http://schoolserver.lan to [http://box](http://box) teachers/librarians can instantly share lesson materials from their own USB sticks/drives, thanks to concise URL http://box/usb available to all kids, as soon as the USB stick/drive is inserted into the server kiwix-serve is now far more reliable (for offline Wikipedia, videos etc) so teachers/librarians/learners can keep focus on what matters!
* Many optimizations to Admin Console (http://box/admin) allowing cleaner server maintenance
* More streamlined installation of OpenStreetMap, thanks to xsce-factory toolkit/scripts
* Improved rapid layout of content offerings (content packs appearing at http://box using) thanks to improved Dynamic Menuing (no more HTML coding required, allowing rapid deployment!)


Known Problems

On the Raspberry Pi, in LAN Controller mode, (no internet connection), the Ethernet adapter does not pass data reliably. (The Wi-Fi seems reliable).