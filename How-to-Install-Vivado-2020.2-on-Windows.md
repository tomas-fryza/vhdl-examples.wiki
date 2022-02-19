### Installation

1. Download Xilinx Unified Installer 2020.2: [Windows Self Extracting Web Installer](https://www.xilinx.com/support/download.html) (EXE - 248.44 MB). You will need a Xilinx account to do so.

2. (Optional) Check the MD5 sum to see if the installation file was downloaded correctly. If the checksum value is different, download the installation file again. Open a command prompt, use Windows 10 built in utility, and enter the following:

   ~~~bash
   CertUtil -hashfile <path to file> MD5
   # Correct MD5 SUM Value is: 102bb67c6806a6667dc7176be7997475
   ~~~

3. Run the installer.

   * Use your Xilinx.com "User ID" and "password" for user authentication (same as you used to download the installer).
   * Select **Download and Install Now**.
   * Select **Vivado** product to install.
   * Select **Vivado HL WebPACK** edition to install.
   * Customize your installation be selecting only **Vivado Design Suite**, **Artix-7** devices, and let **Enable WebTalk for Vivado...** checked.

      ![vivado_customize](Images/vivado_2020-2_customize_win.png)

   * Accept all license agreements.
   * Select the installation directory, such as: `C:\APPZ\Xilinx` (Admin privileges needed).

      ![vivado_directory](Images/vivado_2020-2_directory_win.png)

   * Click **Next >** button and install the tool.

### Nexys A7 board support

1. Add board definition files. [Download and extract Zip file](https://github.com/Digilent/vivado-boards/archive/master.zip) and copy content of `vivado-boards-master\new\board_files\` to your Vivado installation folder `YOUR_VIVADO_LOCATION\2020.2\data\boards\board_files\`.

   > You can find detailed instructions [here](https://reference.digilentinc.com/reference/software/vivado/board-files?redirect=1)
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
| Windows | Windows 10 | OK (2022-02-19) | Home office |
| Windows | Windows 10 | OK (2021-02-19) | Lab SC 6.61 |
