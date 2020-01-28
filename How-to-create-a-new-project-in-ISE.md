1. Open Linux terminal from menu **Start > Terminal Emulator** or use shortcut **Ctrl+Atl+T** and run ISE application from terminal:

    ```bash
    ise
    ```

2. Create a New project in menu **File > New Project...**, enter a name (use letters, digits, and underscore only; first character can not be a digit), set location to your Documents folder (such as `/home/lab661/Documents/your-name/Digital-electronics-1`), keep Top-level source type to `HDL`, and specify the following device and project properties:

    **Property Name**  | **Value**
    ------------------ | -------------------
    Product Category   | General Purpose
    Family             | CoolRunner2 CPLDs
    Device             | XC2C256
    Package            | TQ144
    Simulator          | ISim (VHDL/Verilog)
    Preferred Language | VHDL

    ![device](../../images/ise_device_org.png)


3.  Create a new source file **Project > New Source... > VHDL Module** with file name `top`, do not specify any ports for module, copy the following code, and replace it in source file `top.vhd`.

> **Note:**
If you already have a source file in project folder, add this file in menu **Project > Add Source...**.
>

```vhdl
------------------------------------------------------------------------
-- Brno University of Technology, Department of Radio Electronics
------------------------------------------------------------------------
-- Author:      Tomas Fryza (tomas.fryza@vut.cz)
-- Created:     2019-01-14 10:24:01
-- Last update: 2019-04-24 10:58
-- Platform:    XC2C256
-- Design:      top
------------------------------------------------------------------------
-- Description: Template for basic digital circuits.
------------------------------------------------------------------------
-- TODO: Verify active levels of on-board slide switches, push buttons
-- and LEDs.
------------------------------------------------------------------------

library ieee;
use ieee.std_logic_1164.all;

------------------------------------------------------------------------
-- Entity declaration for top level
------------------------------------------------------------------------
entity top is
    port (btn_i: in  std_logic_vector(2-1 downto 0);
          led_o: out std_logic_vector(4-1 downto 0));
end entity top;

------------------------------------------------------------------------
-- Architecture declaration for top level
------------------------------------------------------------------------
architecture Behavioral of top is
begin
    led_o[3] <= '0';
    led_o[2] <= btn_i[0] xor btn_i[1];
    led_o[1] <= (btn_i[0] and not(btn_i[1])) or (not(btn_i[0]) and btn_i[1]);
    -- WRITE YOUR CODE HERE

end architecture Behavioral;
```

Save all files in menu **File > Save All**.
