# Test bench #
Es una entidad VHDL que aplica un estimulo (señales de entrada) para verificar un diseño (DUT: Design Under Test). Opcionalmente, además de verificar el diseño, puede verificar las salidas esperadas.

## Estructura general de un test bench simple ##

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

## Diseño de un test bench ##
A continuación se muestran los pasos basicos para realizar un test bench de manera general:
1. Realizar el diseño en VHDL.
2. Incluir el diseño previamente hecho en una entidad sin puertos (test bench).
3. Declarar las señales a las cuales irá conectadas cada uno de los puertos del diseño a evaluar.
4. Asignar los estimulos de entrada al diseño por medio de las señales conectadas a los puertos de este.

Aclaremos lo anterior con un ejemplo.