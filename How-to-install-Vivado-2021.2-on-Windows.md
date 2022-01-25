### Installation

#### Step 1: Download Xilinx Vivado

Download Xilinx Unified Installer 2021.2: [Windows Self Extracting Web Installer](https://www.xilinx.com/support/download.html) (EXE - 212.41 MB). You will need a free Xilinx account to do so.

> **Note:**
Officially, only the following operating systems are supported: Windows 10 Professional and Enterprise versions 1903, 1909, 2004, 20H2 and 21H1: 64-bit.
>

#### Step 2 (optional): Check MD5

[Check the MD5 sum](https://ladedu.com/how-to-verify-a-md5-or-sha-checksum-on-windows-10/) to see if the installation file was downloaded correctly. If the checksum value is different, download the installation file again. Open a command prompt, use Windows 10 built in utility, and enter the following:

~~~bash
certutil -hashfile <path to file> MD5
# Correct MD5 SUM Value is 76b60fc6a74338066f4e4dd0a855ec93
~~~

#### Step 3: Run downloaded installer

* Use your Xilinx.com "User ID" and "password" for user authentication (same as you used to download the installer).
* Select **Download and Install Now**.
* Select **Vivado** product to install and **Vivado ML Standard** edition.
* Customize your installation be selecting only **Design Tools > Vivado Design Suite**, **Devices > Production Devices > 7 Series** devices, and **Installation Options > Install Cable Drivers**.

[TODO: SCREENSHOT]

* Accept all license agreements.
* Select the installation directory, such as: `C:\APPZ\Xilinx` (Admin privileges needed).

[TODO: SCREENSHOT]

> **Warning:**
Download size is 36 GB, disk space required 104 GB, and final disk usage is about 60 GB!
>

#### Step 4: Add Nexys A7-50T definition

Add board definition files. [Download and extract Zip file](https://github.com/Digilent/vivado-boards/archive/master.zip) and copy content of `vivado-boards-master\new\board_files\` to your Vivado installation folder `YOUR_VIVADO_LOCATION\2020.2\data\boards\board_files\`.

> **Note:**
You can find detailed instructions here:  
https://reference.digilentinc.com/reference/software/vivado/board-files?redirect=1
>


### Known issues and recommendations

1. Never use accented symbols and spaces in the path to program and project folder. Only letters of the English alphabet, numbers, underscores, (dash) are safe.

~~~bash
C:\Users\Vivado        # GOOD
C:\Císař Rudolf Druhý  # BAD
~~~

2. Add exception to your Antivirus software for Vivado install folder and project folder (see [1](https://forum.avast.com/index.php?topic=231821.0), [2](https://forums.xilinx.com/t5/Design-Entry/Vivado-2018-3-simulation-won-t-run-with-AntiVirus-turned-on/td-p/938151) for details).

3. Add rights for operating system users.

4. List of known issues and solutions can be found on [Xilinx webpage](https://www.xilinx.com/support/answers/75186.html).

5. Switch to the Linux operating system (or to a virtualized form such as [VirtualBox](https://www.virtualbox.org/)) and install the [Linux-based](https://github.com/tomas-fryza/Digital-electronics-1/wiki/How-to-Install-Vivado-2020.1-on-Linux) version of Vivado:)


### Tested on operating systems

| **Name** | **Version** | **Result** | **Note** |
| :-: | :-- | :-: | :-: |
| Windows | Windows 10 | ?? (2022-01-25) | Homeoffice |
