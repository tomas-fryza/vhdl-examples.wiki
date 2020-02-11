1. Open Linux terminal from menu **Start > Terminal Emulator** or use shortcut **Ctrl+Atl+T** and run ISE application from terminal:

    ```bash
    $ ise
    ```

2. Create a New project in menu **File > New Project...**, enter a name `comparator` (use letters, digits, and underscore only; first character can not be a digit), set location to your Documents folder (such as `/home/lab661/Documents/your-name/Digital-electronics-1/Labs/02-ise`), keep Top-level source type to `HDL`, use `Next >` button, and specify the following device and project properties.

    | **Property Name** | **Value** |
    | --: | :-- |
    | Product Category | General Purpose |
    | Family | CoolRunner2 CPLDs |
    | Device | XC2C256 |
    | Package | TQ144 |
    | Simulator | ISim (VHDL/Verilog) |
    | Preferred Language | VHDL |

    Click on buttons `Next >` and `Finish`.

3.  Create a new source file **Project > New Source... > VHDL Module** with file name `top`, click on `Next >`, do not specify any ports for module and click on `Next >` and `Finish`. Replace the default `top.vhd` file by the following code.

```vhdl
------------------------------------------------------------------------
--
-- VHDL template for combinational logic circuits.
-- Xilinx XC2C256-TQ144 CPLD, ISE Design Suite 14.7
--
-- Copyright (c) 2018-2020 Tomas Fryza
-- Dept. of Radio Electronics, Brno University of Technology, Czechia
-- This work is licensed under the terms of the MIT license.
--
------------------------------------------------------------------------

library ieee;
use ieee.std_logic_1164.all;

------------------------------------------------------------------------
-- Entity declaration for top level
------------------------------------------------------------------------
entity top is
    port (BTN1, BTN0: in  std_logic;
          LD3, LD2:   out std_logic;
          LD1, LD0:   out std_logic);
end entity top;

------------------------------------------------------------------------
-- Architecture declaration for top level
------------------------------------------------------------------------
architecture Behavioral of top is
begin
    LD3 <= '0';
    LD2 <= '1';
    LD1 <= BTN1 and BTN0;
    LD0 <= (BTN1 and not(BTN0)) or (not(BTN1) and BTN0);
end architecture Behavioral;
```

4. Save all files in menu **File > Save All**.
