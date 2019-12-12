# Test bench #
Es una entidad VHDL que aplica un estimulo (señales de entrada) para verificar un diseño (DUT: Design Under Test). Opcionalmente, además de verificar el diseño, puede verificar las salidas esperadas.

Simple Testbench Anatomy

```vhdl
ENTITY my_entity_tb IS
  --TB entity has no ports
END my_entity_tb;

ARCHITECTURE behavioral OF tb IS
  -- Local signals and constants
  
  COMPONENT TestComp --All Design Under Test component declarations
    PORT ( 
      --
    );
  END COMPONENT;
  -----------------------------------------------------
BEGIN
  DUT:TestComp 
    PORT MAP( -- Instantiations of DUTs
    --   
  );

  testSequence: PROCESS
    -- Input stimuli
  END PROCESS;
END behavioral;
```

