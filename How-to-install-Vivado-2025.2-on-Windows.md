# Installation

1. Download AMD Unified Installer for FPGAs & Adaptive SoCs 2025.2: [Windows Self Extracting Web Installer](https://www.xilinx.com/support/download.html) (EXE - 233.33 MB). You will need a AMD account to do so.

2. (Optional) Check the MD5 sum to see if the installation file was downloaded correctly. If the checksum value is different, download the installation file again. Open a Command Prompt, use Windows built in utility, and enter the following:

   ~~~bash
   CertUtil -hashfile <path to file> MD5
   # Correct MD5 SUM Value is: 1ecf89bb9f8f7d124637178c3e3ca396
   ~~~

3. Run the installer.

   1. Use your AMD "E-mail Address" and "Password" for user authentication (same as you used to download the installer).
   2. Select **Download and Install Now**.
   3. Select **Vivado** product to install.
   4. Select **Vivado ML Standard** edition to install.
   5. Customize your installation be selecting only **Vivado Design Suite** and **Artix-7** devices.

      ![vivado_customize](Images/vivado_2025-2_customize_win.png)

   6. Accept all license agreements.
   7. Select the installation directory, such as: `C:\APPZ\AMDDesignTools` (Admin privileges needed).

      ![vivado_directory](Images/vivado_2025-2_directory_win.png)

   8. Click **Next >** button and install the tool.

   **!!! IMPORTANT !!!** After the installation **DO NOT START VIVADO YET**.

4. Add exception to your [AVG](https://support.avg.com/SupportArticleView?l=en&urlname=AVG-Antivirus-scan-exclusions) or [Avast](https://support.avast.com/en-ww/article/Antivirus-scan-exclusions) antivirus software for Vivado install folder and your project folder. ESET probably does not need to be set up.

   Add **write** permissions to the Vivado install folder for local users. (Assuming you are not using a user with administrator rights to work normally on your computer.)

5. Run Vivado and follow instructions to [create and simulate](https://github.com/tomas-fryza/vhdl-labs/tree/master/lab1-gates) a new project.















# Install Nexys A7 board support

1. Add board definition files for Nexys A7, we are using in the lab. [Download and extract Zip file](https://github.com/Digilent/vivado-boards/archive/master.zip) and copy content of `vivado-boards-master\new\board_files\` to your Vivado installation folder `YOUR_VIVADO_LOCATION\2020.2\data\boards\board_files\`.

2. Install Windows communication drivers. From Digilent Adept 2 software, [download latest Windows](https://digilent.com/reference/software/adept/start) version of **System**. Install the tools.

3. Run Vivado and follow instructions to [program the Nexys A7 board](https://github.com/tomas-fryza/digital-electronics-1/tree/master/labs/03-vivado).

# Known issues and recommendations

1. Never use accented symbols and spaces in the path to program and project folder. Only letters of the English alphabet, numbers, underscores, (dash) are safe.

   ~~~bash
   C:\Users\Vivado         # GOOD
   C:\Škola VUT\Císař(1.)  # BAD. NEVER DO THIS!
   ~~~

2. List of known issues and solutions can be found on [Xilinx webpage](https://www.xilinx.com/support/answers/75186.html).

3. Switch to the Linux operating system (or to a virtualized form such as [VirtualBox](https://www.virtualbox.org/)) and install the [Linux-based](https://github.com/tomas-fryza/Digital-electronics-1/wiki/How-to-Install-Vivado-2020.2-on-Linux) version of Vivado:)

#### Tested on

| **Version** | **Result (yyyy-mm-dd)** | **Note**    |
| :---------- | :---------------------: | :---------- |
| Windows 11  | Ok (2026-01-12)         | Lab SC 6.61 |
