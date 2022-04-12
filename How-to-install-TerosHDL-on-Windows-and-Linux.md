TBD

Windows:
========
Stáhnout a nainstalovat Python: https://www.python.org/
Spustit terminál (Start --> cmd) nebo Git Bash (je součástí gitu) a stáhnout všechny potřebné balíčky:
pip3 install teroshdl

Download and install make for Windows (make-3.81.exe) to default path. If other path used (such as `C:\APPZ\VHDL\GnuWin32\bin`), make sure to add it to PATH Environment Variables... and restart computer
http://gnuwin32.sourceforge.net/packages/make.htm

Download and unzip ghdl for Windows (ghdl-0.37-mingw32-mcode.zip) to `C:\APPZ\VHDL` (Žádné mezery ani diakritika v cestě!)
https://github.com/ghdl/ghdl/releases

Download and unzip gtkwave for Windows to `C:/APPZ/VHDL` (Žádné mezery ani diakritika v cestě!)
https://sourceforge.net/projects/gtkwave/files/latest/download

https://terostechnology.github.io/terosHDLdoc/about/installing.html
Download and install VSCode: https://code.visualstudio.com/
Open VSCode, in Extensions (Ctrl+Shift+X) search for `TerosHDL` and install it.

konfigurace Terosu ve VSCode (zobrazit TerosHDL ikonou na levé straně okna + spustit konfiguraci "ozubeným kolem" nahoře):
General --> Select a tool, framework, simulator...: Ghdl
General --> Select the waveform viewer: VCDrom (Poz.: GTKWave mi následně nešlo přímo spustit z prostředí VSCode, i když "ručně" funguje?!)
GHDL --> Installation path: C:\APPZ\VHDL\0.37-mingw32-mcode\bin
GHDL --> analyze options: --ieee=standard,--std=02
Pozn.: Tohle je kombinace knihoven / VHDL verze, která mi fungovala pro projekty co mám v BPC-DE1
Formatter settings --> VHDL formatter: Stanalone
Formatter settings --> VHDL stanalone formatter --> Indentation:     (4x mezera:)
Vivado --> Installation path: /home/fryza/bin/Xilinx/Vivado/2018.3/bin (pozor, cesta pro Linux)
Vivado --> Part: xc7a50ticsg324-1L (pozor, toto je device z Nexys A7-50T)

Vytvoření nového projektu + simulace:
* tlačítko "+" v menu **TerosHDL Projects --> Empty project** a zadat název
* do nového projektu vložit EXISTUJÍCÍ zdrojové soubory z disku tlačítkem "+" vedle názvu projektu --> Select files from browser (Žádné mezery ani diakritika v cestě!)
* **Select project** tlačítkem "fajfky"
* Označit testbench soubor tlačítkem **Set as Top**
* Spustit kompilaci tlačítkem `Start` v horní nabídce **TEROSHDL: PROJECT MANAGER** nebo v části **Run list** tlačítkem `Run` u zvoleného testbenche/topu
* Zobrazit simulaci (na Windows mi funguje pouze VCDrom, na Linuxu vše) tlačítkem `Run with GUI` u zvoleného testbenche/topu
  Pozn.: Soubor `waveform.vcd` s vytvořeným průběhem se nachází v `YOUR_HOME_USER_FOLDER/.teroshdl/build` a lze ho "ručně" načíst do GTKWave
* Dokumentace ke zdrojovému designu se vygeneruje ikonou `Module documentation Preview` v levém horním rohu otevřeného zdrojáku


Linux:
======
https://terostechnology.github.io/terosHDLdoc/about/requirements.html
pip3 install teroshdl

sudo apt-get install make ghdl gtkwave

(TODO: https://terostechnology.github.io/terosHDLdoc/netlist/configuration.html
sudo apt-get install yosys
)

https://terostechnology.github.io/terosHDLdoc/about/installing.html
Download and install VSCode: https://code.visualstudio.com/
Open VSCode, in Extensions (Ctrl+Shift+X) search for `TerosHDL` and install it.

konfigurace Terosu ve VSCode (zobrazit TerosHDL ikonou na levé straně okna + spustit konfiguraci "ozubeným kolem" nahoře):
General --> Select a tool, framework, simulator...: Ghdl
General --> Select the waveform viewer: VCDrom (Poz.: GTKWave mi následně nešlo přímo spustit z prostředí VSCode, i když "ručně" funguje?!)
GHDL --> Installation path: /usr/bin/
GHDL --> analyze options: --ieee=standard,--std=02
Pozn.: Tohle je kombinace knihoven / VHDL verze, která mi fungovala pro projekty co mám v BPC-DE1
Formatter settings --> VHDL formatter: Stanalone
Formatter settings --> VHDL stanalone formatter --> Indentation:     (4x mezera:)
Vivado --> Installation path: /home/fryza/bin/Xilinx/Vivado/2020.2/bin/
Vivado --> Part: xc7a50ticsg324-1L (pozor, toto je device z Nexys A7-50T)

Vytvoření nového projektu + simulace:
* tlačítko "+" v menu **TerosHDL Projects --> Empty project** a zadat název
* do nového projektu vložit EXISTUJÍCÍ zdrojové soubory z disku tlačítkem "+" vedle názvu projektu --> Select files from browser (Žádné mezery ani diakritika v cestě!)
* **Select project** tlačítkem "fajfky"
* Označit testbench soubor tlačítkem **Set as Top**
* Spustit kompilaci tlačítkem `Start` v horní nabídce **TEROSHDL: PROJECT MANAGER** nebo v části **Run list** tlačítkem `Run` u zvoleného testbenche/topu
* Zobrazit simulaci (na Windows mi funguje pouze VCDrom, na Linuxu vše) tlačítkem `Run with GUI` u zvoleného testbenche/topu
  Pozn.: Soubor `waveform.vcd` s vytvořeným průběhem se nachází v `YOUR_HOME_USER_FOLDER/.teroshdl/build` a lze ho "ručně" načíst do GTKWave
* Dokumentace ke zdrojovému designu se vygeneruje ikonou `Module documentation Preview` v levém horním rohu otevřeného zdrojáku
