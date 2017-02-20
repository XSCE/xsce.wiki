IIAB/XSCE 6.2 Release Notes

What's New?

On the Raspberry Pi 2 and 3, IIAB/XSCE now runs on the Raspbian OS that has mainstream support from the Raspberry Pi Foundation.  This is built upon Debian GNU/Linux, often preferred in commercial hosting environments for its stability, and long term support.  The reorganization of the IIAB/XSCE codebase builds upon our legacy with CentOS, and ongoing support for OLPC's XO laptops.  (Support will largely end for Fedora, other than for XO laptops, due its 6-month release cycle's lack and lack of LTS, with corollary support headaches.)

What's Upgraded?

* Emphasizing our new name, as we transition from XSCE to IIAB (Internet-in-a-Box!)
* Sugarizer bumped from 0.7 to the dramatically improved 0.8: brings One Laptop per Child activities to laptops, tablets and smartphones.  Kids can explore & build immediately, starting at [http://box/sugarizer](http://box/sugarizer)
* An hourly restart of kiwix-serve was added, to ease teachers' burdens.  kiwix-serve has sometime been unreliable, preventing access to Wikipedia and educational videos.  Now it's far more reliable (for offline Wikipedia, videos etc) so teachers/librarians/learners can keep focus on learning instead of IT headaches.
* USB sticks/drives (thumb drives, or full USB-connected drives) permit teachers/librarians to instantly share lesson materials from their own USB sticks/drives.  This ad hoc content is instantly available to all kids at [http://box/usb](http://box/usb) as soon as the USB stick/drive is inserted into the server.  Better yet, teachers can take back their own USB sticks/drives whenever their need to run, without bureaucracy!
* Training much simplified, as [http://box](http://box) almost always works in the place of older long-winded URL's like http://schoolserver.lan and http://172.18.96.1
* Many optimizations to Admin Console (http://box/admin) allowing cleaner server maintenance.
* OpenStreetMap installation streamlined, thanks to xsce-factory toolkit/scripts.
* Improved rapid layout of content offerings (content packs appearing at http://box using) thanks to improved Dynamic Menuing (no more HTML coding required, allowing rapid deployment!)


Known Problems

On the Raspberry Pi, when in "LAN Controller" mode (no internet connection), the Ethernet adapter does not pass data reliably. (Wi-Fi however appears reliable).