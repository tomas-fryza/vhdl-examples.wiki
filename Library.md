## Library

Always start each VHDL file with following two lines. The **package** from IEEE **library** allow us to add additional types, operators, functions, etc. to VHDL.

```vhdl
library ieee;
use ieee.std_logic_1164.all;
```

If you need arithmetic operations add following line as well.

```vhdl
use ieee.std_logic_unsigned.all;    -- Provides unsigned numerical computation
```
