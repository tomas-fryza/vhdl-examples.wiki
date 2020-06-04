Download the Vivado Design Suite - HLx Editions - 2019.2: Xilinx Unified Installer 2019.2: Linux Self Extracting Web Installer (BIN - 115.4 MB) https://www.xilinx.com/support/download.html

Verify the MD5 checksum:

~~~bash
$ md5sum Xilinx_Unified_2019.2_1106_2127_Lin64.bin
# (MD5 SUM Value: b8d415a14a84241bdbae1f6a8a6e9a11)
~~~

Add execution permissions and start the installation:

~~~bash
$ chmod +x ./Xilinx_Unified_2019.2_1106_2127_Lin64.bin
$ sh ./Xilinx_Unified_2019.2_1106_2127_Lin64.bin
~~~

Use your Xilinx.com "User ID" and "password" for authentication, select **Download and Install Now**, accept all license agreements, select **Vivado** product to install, and **Vivado HL WebPACK** edition. Note, "Download Full Image" would download entire installer of size of 19 GB! Customize your installation be selecting "Vivado Design Suite" and "7 Series".

Select installation directory, such as:

~~~bash
/home/your_login/bin/Xilinx
~~~

or:

~~~bash
/opt/Xilinx
# (Admin privileges needed)
~~~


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
| Xubuntu | 18.04.1 LTS, Bionic Beaver | OK (2020-06-02) | Office |

~~~bash
# FYI: How to check OS version in Linux
cat /etc/os-release
~~~
