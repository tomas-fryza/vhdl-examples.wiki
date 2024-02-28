* [Installation](#installation)
* [Nexys A7 board support](#nexys-a7-board-support)
* [Un-install](#un-install)

### Installation

*__Important:__ In Jan-2024, the Self Extracting Web Installer 2020.2 can not be used ! It is obsolete:( The solution is to use the full installer and therefore the first three steps of the installation are as follows.*

**Solution:**

1. Download Vivado HLx 2020.2: [All OS installer Single-File](https://www.xilinx.com/member/forms/download/xef.html?filename=Xilinx_Unified_2020.2_1118_1232.tar.gz) (TAR/GZIP - 43.07 GB). You will need a free AMD (Xilinx) account to do so.

2. Check MD5 sum.

   ~~~bash
   md5sum Xilinx_Unified_2020.2_1118_1232.tar.gz
   # Correct MD5 SUM Value is: 523e8596f114ab5e389c14df50ecb1d8
   ~~~

3. Extract and run the installer.

   ~~~bash
   # Extract file
   tar -xvf Xilinx_Unified_2020.2_1118_1232.tar.gz 

   # Run the installer
   cd Xilinx_Unified_2020.2_1118_1232/
   ./xsetup
   ~~~

> 1. Download Xilinx Unified Installer 2020.2: [Linux Self Extracting Web Installer](https://www.xilinx.com/member/forms/download/xef.html?filename=Xilinx_Unified_2020.2_1118_1232_Lin64.bin) (BIN - 354.08 MB). You will need a free AMD (Xilinx) account to do so.
>
> 2. Go to your Download folder and from right-click menu, select open terminal here. Check the MD5 sum to see if the installation file was downloaded correctly. If the checksum value is different, download the installation file again.
>
>    ~~~bash
>    md5sum Xilinx_Unified_2020.2_1118_1232_Lin64.bin
>    # Correct MD5 SUM Value is: 0c74a74cbef649dceea34774c5bca490
>    ~~~
> 
> 3. Add execution permissions and run the installer.
> 
>    ~~~bash
>    # Add execution permissions
>    chmod +x ./Xilinx_Unified_2020.2_1118_1232_Lin64.bin
> 
>    # Run the installer
>    ./Xilinx_Unified_2020.2_1118_1232_Lin64.bin
>    ~~~

   * Use your AMD (Xilinx) `E-mail Address` and `Password` for user authentication (same as you used to download the installer).
   * Select **Download and Install Now**.
   * Select **Vivado** product to install.
   * Select **Vivado HL WebPACK** edition to install.
   * Customize your installation be selecting **Vivado Design Suite**, **Artix-7** devices, and let **Enable WebTalk for Vivado...** checked.

      ![vivado_customize](Images/vivado_2020-2_customize.png)

   * Accept all license agreements.
   * Select the installation directory, such as: `/home/your-login/bin/Xilinx` or `/opt/Xilinx` (Admin privileges needed).

      ![vivado_directory](Images/vivado_2020-2_directory.png)

   * Click **Next >** button and install the tool. The installation process will take tens of minutes to complete.

4. Ubuntu 20.04 users can also install needed libraries:

   ~~~bash
   # To run the tool
   sudo apt-get install libtinfo5

   # To run the simulator
   sudo apt-get install build-essential libncurses5
   ~~~

5. Open `.bashrc` file

   ~~~bash
   vim /home/your-login/.bashrc
   ~~~

   and add the following line at the end of the file.

   ~~~bash
   source /home/your-login/bin/Xilinx/Vivado/2020.2/.settings64-Vivado.sh
   ~~~

   Reload the shell script by

   ~~~bash
   source ~/.bashrc
   ~~~

6. Run Vivado using terminal emulator (or Desktop shortcut) and follow instructions to [create and simulate](https://github.com/tomas-fryza/vhdl-course/tree/master/lab1-gates#part1) new project.

   ~~~bash
   vivado
   ~~~

   Optionally set main properties in menu **Tools > Settings...**

   * **Project > Start in directory**: `Home directory`
   * **Project > Target Language**: `VHDL`
   * **Text Editor > Fonts and Colors > Name**: `Courier 10 Pitch`, **Size**: `14`

### Nexys A7 board support

1. Add board definition files. [Download and extract Zip file](https://github.com/Digilent/vivado-boards/archive/master.zip) and copy content of `vivado-boards-master/new/board_files/` to your Vivado installation folder `YOUR_VIVADO_LOCATION/2020.2/data/boards/board_files/`.

   > You can find detailed instructions [here](https://reference.digilentinc.com/reference/software/vivado/board-files?redirect=1).
   >

2. Install Linux cable driver. From Digilent Adept 2 software, [download latest Linux 64-bit deb](https://digilent.com/reference/software/adept/start) version of **Runtime** and **Utilities**.

   > **Note:** All files are also [here](https://github.com/tomas-fryza/vhdl-course/tree/master/docs).

   ~~~bash
   # Install both packages
   sudo dpkg -i ./digilent.adept.runtime_2.27.9-amd64.deb
   sudo dpkg -i ./digilent.adept.utilities_2.7.1-amd64.deb

   # If necessary, reboot Linux, or initialize the new udev rules file
   sudo udevadm control --reload-rules
   ~~~

   > You can find detailed and useful information [here](https://courses.e-ce.uth.gr/CE435/resources/VivadoTool_install_README.pdf).

3. Add local user `your-login` to Linux group `dip`.

   ```shell
   sudo usermod -a -G dip your-login
   ```

4. Run Vivado using terminal emulator (or Desktop shortcut) and follow instructions to [program the Nexys A7 board](https://github.com/tomas-fryza/vhdl-course/tree/master/lab2-logic#part4).

### Un-install

1. Run the shell script in `/home/your-login/bin/Xilinx/.xinstall/Vivado_2020.2/` in un-installation mode.

   ~~~bash
   cd /home/your-login/bin/Xilinx/.xinstall/Vivado_2020.2/

   ./xsetup -Uninstall
   ~~~

   Follow the graphical un-installer. Once installation is completed remove unwanted libraries.

   ~~~bash
   sudo apt-get autoremove
   ~~~

2. Remove line `source /home/your-login/bin/Xilinx/Vivado/2020.2/.settings64-Vivado.sh` from your `/home/your-login/.bashrc` file.

#### Tested on

| **Version**                | **Result (yyyy-mm-dd)** | **Note** |
| :------------------------- | :---------------------: | :------- |
| Linux Mint 21.2 (Victoria) | OK (2024-01-29)         | Laptop   |
| Linux Mint 20.3 (Una)      | OK (2022-02-22)         | Lab      |

~~~bash
# FYI: How to check OS version in Linux
cat /etc/os-release

# Or by Neofetch
neofetch
~~~
