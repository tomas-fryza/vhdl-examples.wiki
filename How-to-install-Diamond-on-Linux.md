
### Installation

1. Download the latest Lattice Diamond [for Linux](https://www.latticesemi.com/latticediamond) (such as `diamond_3_13-base-56-2-x86_64-linux.rpm` - 1.7 GB). You will need a free Lattice account to do it.

2. Go to your Download folder and from right-click menu, select open terminal here. Check the MD5 sum to see if the installation file was downloaded correctly. If the [checksum value](https://www.latticesemi.com/view_document?document_id=54011) is different, download the installation file again.

   ~~~bash
   md5sum diamond_3_13-base-56-2-x86_64-linux.rpm
   # Correct MD5 SUM Value is: e2a989f9d77cccf5fc3c25caf6b0b638
   ~~~

3. Ubuntu users, [convert RPM](https://www.latticesemi.com/support/answerdatabase/5/4/8/5487) file to DEB and run the installer.

   ~~~bash
   # Convert RPM file to DEB
   sudo apt update
   sudo apt install alien -y
   sudo alien --scripts diamond_3_13-base-56-2-x86_64-linux.rpm

   # Install the DEB file
   sudo dpkg -i diamond-3-13-base_3.13-57_amd64.deb
   ~~~




Request Node-locked license:
https://www.latticesemi.com/Support/Licensing/DiamondAndiCEcube2SoftwareLicensing/DiamondFree

Please enter your 12-digit NIC without any separator or spaces.
ifconfig | grep ether
        ether d4:25:8b:4b:8c:69  txqueuelen 1000  (Ethernet)

or

ip addr show | grep link
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    link/ether d4:25:8b:4b:8c:69 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::e835:5670:341:3bb1/64 scope link noprefixroute 

in my case:
d4258b4b8c69

Get the licence file via email and copy to the license directory:
sudo cp license.dat /usr/local/diamond/3.13/license/

vim ~/.bashrc
export LM_LICENSE_FILE="/usr/local/diamond/3.13/license/license.dat"

Reload the shell script by
source ~/.bashrc


To run:
/usr/local/diamond/3.13/bin/lin64/diamond &
