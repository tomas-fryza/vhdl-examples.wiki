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
entity top_level is
generic (
    g_LEDS : natural := 4
);
port (
    a_i   : in  std_logic;
    b_i   : in  std_logic;
    c_o   : out std_logic;
    dec_o : out std_logic_vector(g_LEDS-1 downto 0)
);
end entity top_level;
```

`Generic` allows us to pass information into an entity and component. Since a generic cannot be modified inside the architecture, it is like a constant.
