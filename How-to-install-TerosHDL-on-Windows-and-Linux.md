### On Windows
1. Download and install [Python](https://www.python.org/downloads/).

2. Start Command Prompt (**Start > cmd**) and install all required packages for [TerosHDL](https://terostechnology.github.io/terosHDLdoc/) using Python package manager.

   ```bash
   pip3 install teroshdl
   ```

3. Download and install [`make` for Windows](http://gnuwin32.sourceforge.net/packages/make.htm) (`make-3.81.exe`) to default path. If other path used (such as `C:\APPZ\VHDL\GnuWin32\bin`), make sure you add it to `PATH` Environment Variables... and restart the computer.

4. Download and unzip [`ghdl` for Windows](https://github.com/ghdl/ghdl/releases) (ghdl-0.37-mingw32-mcode.zip) to `C:\APPZ\VHDL` (NEVER use accented symbols and spaces in the path to program.)

5. Download and unzip [gtkwave for Windows](https://sourceforge.net/projects/gtkwave/files/latest/download) to `C:/APPZ/VHDL` (NEVER use accented symbols and spaces in the path to program.)

### On Linux
1. Download and install [Python](https://www.python.org/downloads/).

2. Start Terminal (typically `Ctrl+Alt+T`) and install all required packages.

   ```bash
   # Download and install Python packages
   pip3 install teroshdl
   # Download and install required tools
   sudo apt-get install make ghdl gtkwave
   ```

### On both versions
6. Download and install [Visual Studio Code](https://code.visualstudio.com/) source code editor.

7. Run Visual Studio Code, open up the extensions viewer in menu **View > Extensions Ctrl+shift+X**, and then typing `TerosHDL` into the search bar. Press **Install** button on the result `TerosHDL`.

   It may take a few minutes depending on your connection speed. Do not close any window and do not open other folders until the installing process is completed.

8. Configure TerosHDL:

   1. Click on the TerosHDL icon in the left-hand margin, then on **TerosHDL configuration** gear at **TEROSHDL: PROJECT MANAGER**, and set the following:
   2. **General > Select a tool, framework, simulator...**: `Ghdl`
   3. **General > Select the waveform viewer**: `VCDrom`
   4. **GHDL > Installation path**: `C:\APPZ\VHDL\0.37-mingw32-mcode\bin` (on Windows) or `/usr/bin/` (on Linux)
   5. **GHDL > analyze options**: `--ieee=standard,--std=02`
   6. **Formatter settings > VHDL formatter**: `Standalone`
   7. **Formatter settings > VHDL stanalone formatter > Indentation**:     (four spaces:)
   8. If Vivado is installed, then: **Vivado > Installation path**: `/home/fryza/bin/Xilinx/Vivado/2018.3/bin` (on Linux)
   9. If Vivado is installed, then: **Vivado > Part**: `xc7a50ticsg324-1L` (device from Nexys A7-50T board)

9. Create a project and simulate:

TBD

* tlačítko "+" v menu **TerosHDL Projects > Empty project** a zadat název
* do nového projektu vložit EXISTUJÍCÍ zdrojové soubory z disku tlačítkem "+" vedle názvu projektu --> Select files from browser (Žádné mezery ani diakritika v cestě!)
* **Select project** tlačítkem "fajfky"
* Označit testbench soubor tlačítkem **Set as Top**
* Spustit kompilaci tlačítkem `Start` v horní nabídce **TEROSHDL: PROJECT MANAGER** nebo v části **Run list** tlačítkem `Run` u zvoleného testbenche/topu
* Zobrazit simulaci (na Windows mi funguje pouze VCDrom, na Linuxu vše) tlačítkem `Run with GUI` u zvoleného testbenche/topu
  Pozn.: Soubor `waveform.vcd` s vytvořeným průběhem se nachází v `YOUR_HOME_USER_FOLDER/.teroshdl/build` a lze ho "ručně" načíst do GTKWave
* Dokumentace ke zdrojovému designu se vygeneruje ikonou `Module documentation Preview` v levém horním rohu otevřeného zdrojáku

#### Tested on operating systems

| **Version**                | **Date (YYYY-MM-DD)** | **Note**    |
| :------------------------- | :-------------------: | :---------- |
| Windows 10                 | 2022-04-12            | Lab SC 6.61 |
| Linux Mint 20.3 (Una)      | 2022-04-05            | Office      |

```bash
# FYI: How to check OS version in Linux
cat /etc/os-release
```
