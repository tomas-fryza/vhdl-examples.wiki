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
