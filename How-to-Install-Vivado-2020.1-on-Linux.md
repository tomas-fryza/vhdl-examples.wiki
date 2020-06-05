> **Note:**
Oficialy, only the following Linux versions are supported:
* xxx
* xxx
>

**Step 1:** Download [Xilinx Unified Installer 2020.1](https://www.xilinx.com/support/download.html): Linux Self Extracting Web Installer (BIN - 116.89 MB). You will need a free Xilinx account to do so.

**Step 2:** Go to download folder and from right-click menu, select open terminal here. Check the MD5 sum to see if the installation file was downloaded correctly. If the checksum value is different, download the installation file again.

~~~bash
$ md5sum Xilinx_Unified_2020.1_0602_1208_Lin64.bin
# (Correct MD5 SUM Value: 1f21c8a5858b947c003f741826b5bce5)
~~~

**Step 3:** Add execution permissions and run the installer.

~~~bash
$ chmod +x ./Xilinx_Unified_2020.1_0602_1208_Lin64.bin
$ ./Xilinx_Unified_2020.1_0602_1208_Lin64.bin
~~~

* use your Xilinx.com "User ID" and "password" for user authentication (same as you used to download the installer),
* select **Download and Install Now**,
* accept all license agreements,
* select **Vivado** product to install,
* and **Vivado HL WebPACK** edition.
* Customize your installation be selecting "Vivado Design Suite", "7 Series" devices, and let "Enable WebTalk for Vivado..." checked.
* Select the installation directory, such as:

~~~bash
/home/your_login/bin/Xilinx
~~~

or:

~~~bash
/opt/Xilinx
# (Admin privileges needed)
~~~

**Step 4:** After a successful installation, you can delete the contents of the `/home/your_login/bin/Xilinx/Downloads/Vivado_2020.1/` directory where the installation files were downloaded. These files are no more needed.







### Add board definition files

Download and extract Zip file https://github.com/Digilent/vivado-boards/archive/master.zip and copy content of `vivado-boards/new/board_files/` to your Vivado installation folder `YOUR_VIVADO_LOCATION/2018.3/data/boards/board_files/`.

> **Note:**
You can find detailed instructions here:  
https://reference.digilentinc.com/reference/software/vivado/board-files?redirect=1
>


### Install Linux cable driver

From **Digilent Adept 2** software, download latest Linux versions of **Runtime** and **Utilities**:  
https://store.digilentinc.com/all-products/software/

Install both packages:

~~~bash
$ sudo dpkg -i ./digilent.adept.runtime_2.20.2-amd64.deb
$ sudo dpkg -i ./digilent.adept.utilities_2.3.2-amd64.deb
~~~

If necessary, reboot Linux, or initialize the new udev rules file:

~~~bash
$ sudo udevadm control --reload-rules
~~~

> **Note:**
You can find detailed and useful information here:  
https://courses.e-ce.uth.gr/CE435/resources/VivadoTool_install_README.pdf
>


### Useful tips

Run Vivado 2019.2 and in menu **Tools > Settings...** set default settings:

* Project > Specify project directory
* Project > Target Language: VHDL


### Tested on operating systems

| **Name** | **Version** | **Result** | **Note** |
| :-: | :-- | :-: | :-: |
| Xubuntu | 18.04.1 LTS, Bionic Beaver | OK (2020-06-05) | Office |

~~~bash
# FYI: How to check OS version in Linux
cat /etc/os-release
~~~
