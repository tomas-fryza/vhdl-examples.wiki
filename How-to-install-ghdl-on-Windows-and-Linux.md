* [Installation on Windows](#Installation-on-Windows)
* [Installation on Linux](#Installation-on-Linux)
* [Create a new project and simulate it](#Create-a-new-project-and-simulate-it)

### Installation on Windows

1. Download and install [GtkWave](https://sourceforge.net/projects/gtkwave/) waveform viewer.

2. Download and install [ghdl-0.29.1](http://ghdl.free.fr/ghdl-installer-0.29.1.exe) compiler. Note that, actual version can be found [here](http://ghdl.free.fr/site/pmwiki.php?n=Main.Download).

### Installation on Linux

1. Start Terminal (typically `Ctrl+Alt+T`) and install ghdl compiler and GtkWave waveform viewer.

   ```bash
   sudo apt-get install ghdl gtkwave
   ```

# Create a new project and simulate it

   1. Create a new project folder `gates` on your local disk. **Do NOT use accented symbols and spaces in the path to project folder!**

   2. Create a design VHDL file `gates/gates.vhd`. Open the [Example of basic gates](https://www.edaplayground.com/x/5L92) and copy/paste the `design.vhd` code to your local `gates/gates.vhd` file.

   3. Create a testbench VHDL file `gates/tb_gates.vhd`. Open the [Example of basic gates](https://www.edaplayground.com/x/5L92) and copy/paste the `testbench.vhd` code to your local `gates/tb_gates.vhd` file.

   4. Create a new file `gates/RUN.sh` and copy/paste the [content](https://raw.githubusercontent.com/tomas-fryza/digital-electronics-1/master/solutions/lab1-gates/RUN.sh) to it. In this file:
      * set the `TOP_ENTITY` according to your testbench
      * set path to your `gtkwave` installation on Windows or Linux

         ```bash
         TOP_ENTITY=tb_gates

         # For Windows
         GTK=c:/APPZ/gtkwave/bin

         # For Linux
         # GTK=/usr/bin
         ```

   5. Run Git Bash, Command Prompt (Windows) of Terminal (Linux), navigate to your project folder, and run the script.

      ```bash
      # Windows Git Bash or Linux:
      sh RUN.sh
      ```

      ![gtkwave gates](Images/gtkwave_gates.png)

#### Tested on operating systems

| **Version**           | **Date (YYYY-MM-DD)** | **Note**
| :--                   | :-:                   | :--
| Linux Mint 20.3 (Una) | 2022-02-24            | Laptop

```bash
# FYI: How to check OS version in Linux
$ cat /etc/os-release

# Or by Neofetch
$ neofetch
```
