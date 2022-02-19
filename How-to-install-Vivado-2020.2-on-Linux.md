### Installation

1. Download Xilinx Unified Installer 2020.2: [Linux Self Extracting Web Installer](https://www.xilinx.com/member/forms/download/xef.html?filename=Xilinx_Unified_2020.2_1118_1232_Lin64.bin) (BIN - 354.08 MB). You will need a Xilinx account to do so.

2. Go to Download folder and from right-click menu, select open terminal here. Check the MD5 sum to see if the installation file was downloaded correctly. If the checksum value is different, download the installation file again.

   ~~~bash
   $ md5sum Xilinx_Unified_2020.2_1118_1232_Lin64.bin
   # Correct MD5 SUM Value is: 0c74a74cbef649dceea34774c5bca490
   ~~~

3. Add execution permissions

   ~~~bash
   $ chmod +x ./Xilinx_Unified_2020.2_1118_1232_Lin64.bin
   ~~~

   and run the installer.

   ~~~bash
   $ ./Xilinx_Unified_2020.2_1118_1232_Lin64.bin
   ~~~

   > Supported operating systems for 2020.2 are: 
   > - Windows 10 Professional and Enterprise versions 1809, 1903, 1909 and 2004: 64-bit - Red Hat Enterprise Linux 7.4-7.8, and 8.1-8.2: 64-bit - CentOS Linux 7.4-7.8, and 8.1-8.2: 64-bit - SUSE Enterprise Linux 12.4: 64-bit - Amazon Linux 2 AL2 LTS: 64-bit - Ubuntu Linux 16.04.5, 16.04.6, 18.04.1, 18.04.2, 18.04.3, 18.04.4 and 20.04 LTS: 64-bit - Additional library installation required.
   >

   * Use your Xilinx.com "User ID" and "password" for user authentication (same as you used to download the installer).
   * Select **Download and Install Now**.
   * Select **Vivado** product to install.
   * Select **Vivado HL WebPACK** edition to install.

   * Customize your installation be selecting **Vivado Design Suite**, **Artix-7** devices, and let **Enable WebTalk for Vivado...** checked.

   [TODO screenshot]()

   * Accept all license agreements.

   * Select the installation directory, such as: `/home/your_login/bin/Xilinx` or `/opt/Xilinx` (Admin privileges needed).

   [TODO screenshot]()

   * Click **Next >** button and install the tool.

4. Ubuntu 20.04 users can also install needed libraries:

   ```bash
   # To run the tool
   $ sudo apt-get install libtinfo5
   # To run the simulator
   $ sudo apt-get install libncurses5
   ```

5. Update `/home/your_login/.bashrc` file and add the following line at the end of the file.

   ~~~bash
   source /home/your_login/bin/Xilinx/Vivado/2020.2/.settings64-Vivado.sh
   ~~~

   Reload the shell script by

   ~~~bash
   $ source ~/.bashrc
   ~~~

6. Run Vivado using terminal emulator (or Desktop shorcut) and follow XXXXXX LINK NA LAB3, založení a simulace projektu XXXXXXXX

   ~~~bash
   $ vivado
   ~~~

### Usage of Nexys A7 board

1. Add board definition files. [Download and extract Zip file](https://github.com/Digilent/vivado-boards/archive/master.zip) and copy content of `vivado-boards-master/new/board_files/` to your Vivado installation folder `YOUR_VIVADO_LOCATION/2020.2/data/boards/board_files/`.

   > You can find detailed instructions here: https://reference.digilentinc.com/reference/software/vivado/board-files?redirect=1
   >

2. Install Linux cable driver. From Digilent Adept 2 software, download latest Linux 64-bit deb version of **Runtime** and **Utilities**: https://digilent.com/reference/software/adept/start

   Install both packages:

   ~~~bash
   $ sudo dpkg -i ./digilent.adept.runtime_2.20.2-amd64.deb
   $ sudo dpkg -i ./digilent.adept.utilities_2.3.2-amd64.deb
   ~~~

   If necessary, reboot Linux, or initialize the new udev rules file:

   ~~~bash
   $ sudo udevadm control --reload-rules
   ~~~

   > You can find detailed and useful information here: https://courses.e-ce.uth.gr/CE435/resources/VivadoTool_install_README.pdf
   >

3. Run Vivado using terminal emulator (or Desktop shorcut) and follow XXXXXX LINK NA LAB3, vytvoření konstrejna fajlu a implementace na desku XXXXXXXX

### Un-install

1. Run the shell script in `/home/your_login/bin/Xilinx/.xinstall/Vivado_2020.2/` in un-installation mode.

   ~~~bash
   $ cd /home/your_login/bin/Xilinx/.xinstall/Vivado_2020.2/
   $ ./xsetup -Uninstall
   ~~~

2. Follow the graphical un-installer. Once installation is completed remove unwanted libraries.

   ~~~bash
   $ sudo apt-get autoremove
   ~~~

3. Remove line `source /home/your_login/bin/Xilinx/Vivado/2020.2/.settings64-Vivado.sh` from your `/home/your_login/.bashrc` file.

### Tested on operating systems

| **Name** | **Version** | **Result** | **Note** |
| :-: | :-- | :-: | :-: |
| Linux Mint | 20.3 (Una) | OK (2022-02-19) | Laptop |

~~~bash
# FYI: How to check OS version in Linux
$ cat /etc/os-release
~~~
