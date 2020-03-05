#### Contents

1. [Library](#library)
2. [Data types](#data-types)
3. [Entity port generic](#entity-port-generic)
4. [Architecture](#architecture)
5. [Logic operators](#logic-operators)
6. [Structural description](#structural-description)
7. [Processes](#processes)
8. [Signal assignments](#signal-assignments)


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


## Data types

Two most common **data types** (defined in the `std_logic_1164` package) are:

```vhdl
std_logic
std_logic_vector(<N-1> downto 0)
```

The `std_logic` type represents an one-bit element and consists mainly of values '0' and '1'. (There are nine values in this type, but we are going to use only two of them.) The `std_logic_vector` data type is defined as an array of `std_logic` elements. Always define the range of an array in form `N-1 downto 0`.

Note, you can also define your own type:

```vhdl
type t_my_states is (UP, RIGHT, DOWN, LEFT);
signal s_my_state: t_my_state;
```


## Entity port generic

**Entity** defines an input/output interface for your module:

```vhdl
entity <entity_name> is
generic (
    <generic_name> : <data_type> := <default_value>;
    <other generics>...    
);
port (
    <port_name> : <mode> <data_type>;
    <other ports>...
);
end entity <entity_name>;
```

The `mode` term can be `in` or `out`, which indicates that the corresponding signals flow "into" or "out" of the circuit. Example of simple entity can be:

```vhdl
------------------------------------------------------------------------
-- Entity declaration for top level
------------------------------------------------------------------------
entity top is
generic (
    g_LEDS : natural := 4
);
port (
    a_i   : in  std_logic;
    b_i   : in  std_logic;
    c_o   : out std_logic;
    dec_o : out std_logic_vector(g_LEDS-1 downto 0)
);
end entity top;
```

`Generic` allows us to pass information into an entity and component. Since a generic cannot be modified inside the architecture, it is like a constant.


## Architecture

**Architecture** describes operation of the circuit. The architecture body may include an optional declaration section, which specifies constants, internal signals, etc.

```vhdl
architecture <arch_name> of <entity_name> is
    signal <signal_name> : <data_type>;
    <other signals>...
begin
    -- Architecture body
end architecture <arch_name>;
```

Example of simple architecture with two internal signals can be:

```vhdl
------------------------------------------------------------------------
-- Architecture declaration for top level
------------------------------------------------------------------------
architecture Behavioral of top is
    signal s_p0, s_p1 : std_logic;
begin
    -- Product terms
    s_p0 <= not(a_i) and not(b_i);
    s_p1 <= a_i and b_i;

    -- Sum of two product terms
    c_o  <= s_p0 or s_p1;
end architecture Behavioral;
```

Note, the main description between `begin` and `end` contains **concurrent statements**. Unlike a program in C language (where statements are executed sequentially), concurrent statements are like circuit parts that operate in parallel.


## Logic operators

Several logic operators are defined over the `std_logic` and `std_logic_vector` data type, such as `not`, `and`, `or`, `xor`, `nand`, etc.

**Concurrent assignment**. Describes a wired connection:

```vhdl
c_o <= a_i and b_i;
d_o <= a_i or not(y_i);
```

**Vector concatenation**. To merge vectors, use `&` operator:

```vhdl
y_o <= '0' & x_i(3 downto 0);   -- y_o = "0 x_i3 x_i2 x_i1 x_i0"
```


## Structural description

A digital system is often composed of several smaller blocks. VHDL provides a mechanism how to build a larger system from simpler or predesigned components. It is called a **component instantiation**. The syntax is

```vhdl
<unit_label> : entity <lib_name>.<entity_name>(<arch_name>)
generic map (
    <generic_name> : <data_type> := <default_value>;
    <other generics>...    
)
port map (
        -- <component_signal> => <actual_signal>,
        -- <component_signal> => <actual_signal>,
        -- <other signals>...
);
```

where `unit_label` gives a unique ID for an instance, `lib_name` indicates in which library the component is defined, and `entity_name` and `arch_name` terms indicate names of entity and architecture. Note, architecture name is optional.

Let 1-of-4 decoder entity is defined in `one_of_four.vhd` source file as follows

```vhdl
entity one_of_four is
port (
    a_i : in  std_logic_vector(2-1 downto 0);
    y_o : out std_logic_vector(4-1 downto 0)
);
end entity one_of_four;
```

Then the instance (sub-block) of such an entity could be used in `top.vhd` file as follows

```vhdl
-- Sub-block of one_of_four entity
ONE_OF_FOUR : entity work.one_of_four
port map (
    a_i => s_hex(3 downto 2),
    y_o => disp_dig_o
);
```

where `work` library is the default library in which the compiled entity and architecture units are stored.

The entity definition could also contain a generic. The instance (sub-block) example of such an entity is as follows

```vhdl
--------------------------------------------------------------------
-- Sub-block of binary_cnt entity
BIN_CNT_0 : entity work.binary_cnt
generic map (
    g_NBIT => 4
)
port map (
    clk_i    => clk_i,  -- 10 kHz
    srst_n_i => BTN0,   -- Synchronous reset
    en_i     => s_en,   -- Enable
    cnt_o    => s_hex   -- Output bits
);
```


## Processes

Combinational process is another way to describe combinational logic. A process is **combinational** if it does not infer any registers:

```vhdl
------------------------------------------------------------------------
-- p_label:
-- A description of the process and what it accomplishes goes here.
------------------------------------------------------------------------
p_label : process (<sensitivity list>)
begin
    <statements>
end process p_label;
```

**Sensitivity list** contains all signals that the process is sensitive to. If any of the signals change, the process will wake up, and the code within it is executed.

```vhdl
------------------------------------------------------------------------
-- p_alarm:
-- A combinational process of alarm clock.
------------------------------------------------------------------------
p_alarm : process (current_time, alarm_time)
begin
    if alarm_time = current_time then
        sound_alarm <= '1';
    else
        sound_alarm <= '0';
    end if;
end process p_alarm;
```

Sequential processes describes sequential logic. A process is **sequential** if it infers at least one register:

```vhdl
------------------------------------------------------------------------
-- p_sync_reset:
-- A sequential process with synchronous reset.
------------------------------------------------------------------------
p_sync_reset : process (clk_i)
begin
    if rising_edge(clk_i) then      -- Rising clock edge
        if srst_i = '1' then
            <synchronous reset statements>
        else
            <normal operation statements>
        end if;
    end if;
end process p_sync_reset;
```

```vhdl
------------------------------------------------------------------------
-- p_sync_reset_enable:
-- A sequential process with synchronous reset and clock enable.
------------------------------------------------------------------------
p_sync_reset_enable : process (clk_i)
begin
    if rising_edge(clk_i) then      -- Rising clock edge
        if srst_i = '1' then
            <synchronous reset statements>
        elsif en_i = '1' then
            <normal operation statements>
        end if;
    end if;
end process p_sync_reset_enable;
```

For a combinatorial process, all signals that are read should be included in the sensitivity list. For a clocked process, you need only the clock and reset signals in the sensitivity list.


## Signal assignments

The following two assignments can only be written **outside** a process. Assignment `With`-`Select` is so called **selected signal assignment**:

```vhdl
with addr_i select
    y_o <= a_i when "000",  -- If addr_i = "000" then y_o = a_i
           b_i when "001",
           c_i when "010",
           d_i when others; -- All other combinations
```

Assignment `When`-`Else` is called **conditional signal assignment**:

```vhdl
y_o <= a_i when (addr_i = "000" and en_i = '1') else
       b_i when (addr_i = "001" and en_i = '1') else
       c_i when (addr_i = "010" and en_i = '1') else
       d_i;                 -- All other combinations
```

The following two assignments can only be written **inside** a process. Assignment `If`-`Then`-`Else`:

```vhdl
p_label : process (a)
begin
    if a = '0' then
        q <= '0';
    else
        q <= '1';
    end if;
end process p_label;
```

Assignment `Case`-`When`:

```vhdl
p_label : process (a)
begin
    case a is
    when '0' =>
        q <= '0';
    when others =>
        q <= '1';
    end case;
end process p_label;
```
