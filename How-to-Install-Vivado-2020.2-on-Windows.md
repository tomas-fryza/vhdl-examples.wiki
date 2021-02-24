### Installation

#### Step 1: Download Xilinx Vivado

Download Xilinx Unified Installer 2020.2: [Windows Self Extracting Web Installer](https://www.xilinx.com/support/download.html) (EXE - 248.44 MB). You will need a Xilinx account to do so.

> **Note:**
Officially, only the following operating systems are supported: Windows 10 Professional and Enterprise versions 1809, 1903, 1909 and 2004: 64-bit.
>

#### Step 2 (optional): Check MD5

Check the MD5 sum to see if the installation file was downloaded correctly. If the checksum value is different, download the installation file again. Open a command prompt, use Windows 10 built in utility, and enter the following:

~~~bash
CertUtil -hashfile <path to file> MD5
# Correct MD5 SUM Value is 102bb67c6806a6667dc7176be7997475
~~~

#### Step 3: Run installer

* Use your Xilinx.com "User ID" and "password" for user authentication (same as you used to download the installer).
* Select **Download and Install Now**.
* Select **Vivado** product to install and **Vivado HL WebPACK** edition.
* Customize your installation be selecting only **Design Tools > Vivado Design Suite**, **Devices > Production Devices > 7 Series** devices, and let **Enable WebTalk for Vivado...** checked.
* Accept all license agreements.
* Select the installation directory, such as: `C:\APPZ\Xilinx` (Admin privileges needed).

> **Note:**
Download size is about 13 GB and final disk usage is about 30 GB.
>

#### Step 4: Add Nexys A7-50T definition

Add board definition files. [Download and extract Zip file](https://github.com/Digilent/vivado-boards/archive/master.zip) and copy content of `vivado-boards-master\new\board_files\` to your Vivado installation folder `YOUR_VIVADO_LOCATION\2020.2\data\boards\board_files\`.

> **Note:**
You can find detailed instructions here:  
https://reference.digilentinc.com/reference/software/vivado/board-files?redirect=1
>


### Tested on operating systems

| **Name** | **Version** | **Result** | **Note** |
| :-: | :-- | :-: | :-: |
| Windows | Windows 10 | OK (2021-02-19) | Lab SC 6.61 |
