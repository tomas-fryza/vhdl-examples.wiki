![Logo](https://github.com/tomas-fryza/Digital-electronics-1/blob/master/logolink_eng.jpg)

The internal view describes how the module implements its function. In VHDL, we can describe one or more **architecture** bodies with alternative implementations. The architecture body generally applies some operations to the values on input ports and generates values to be assigned to the output ports. Operations can be described either by processes that contain sequential statements operating on values, or by a set of components representing sub-circuits.

If the operation requires generation of intermediate values, these can be described using signals, analogous to the internal wires of a module. The syntax rule for architecture bodies shows the general outline:

```vhdl
architecture identifier of entity_name is
    signal signal_name : data_type;
    other signals...
begin
    concurrent statements...
end architecture identifier;
```

An example of architecture body with two internal signals can is:

```vhdl
------------------------------------------------------------------------
-- Architecture body for top level
------------------------------------------------------------------------
architecture Behavioral of top_level is
    signal s_product0 : std_logic;
    signal s_product1 : std_logic;
begin
    -- Product terms
    s_product0 <= not(a_i) and not(b_i);
    s_product1 <= a_i and b_i;

    -- Sum of two product terms
    c_o  <= s_product0 or s_product1;
end architecture Behavioral;
```

Note, the main description between `begin` and `end` contains **concurrent statements**. Unlike a program in C language (where statements are executed sequentially), concurrent statements are like circuit parts that operate in parallel.
