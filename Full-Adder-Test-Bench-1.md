# Full Adder #

### Tabla de verdad ### 

| ci | x | y  | s |co |
| ----------- | ----------- |----------- |----------- |----------- |
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 1 | 1 | 1 |

### Circuito digital ###

![digital adder circuit](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/full_adder_arch.jpg)

## Archivo de diseño del full adder ##

![entity full adder](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/full_adder_entity.jpg)

A continuación se muestra el archivo VHDL asociado: full_adder.vhd 

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_ARITH.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;

-- Entity definition --
Entity full_adder Is
port (
       x : in STD_LOGIC;
       y : in STD_LOGIC;
       ci : in STD_LOGIC;
       s : out STD_LOGIC;
       co: out STD_LOGIC
      );
end full_adder;

-- Architecture definition --
Architecture data_flow of full_adder Is

-- Signals --
Signal x_y : STD_LOGIC;
Signal x_ci : STD_LOGIC;
Signal y_ci : STD_LOGIC;

begin        
  s <= x xor y xor ci;        -- s (sum output)
  x_y <= x and y;
  x_ci <= x and ci;
  y_ci <= y and ci;
  co <= x_y or x_ci or y_ci;  -- co (Carry out output)
end data_flow;
```