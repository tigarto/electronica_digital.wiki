# Full Adder #

-- Pendiente: Ir metiendo los conceptos a la marcha: ejemplo wait y wait for.
-- Hay un problema con los tiempos de la simulación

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

A continuación se muestra el archivo VHDL asociado al diseño: full_adder.vhd 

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

## Test bench del full adder ##

A continuación se muestra el archivo VHDL asociado test bench: full_adder_tb1.vhd 

```vhd
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_ARITH.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;

-- Entity definition --
Entity full_adder_tb1 Is
end full_adder_tb1;

-- Architecture definition --
Architecture behavior of full_adder_tb1 Is
-- Component Declarations --
Component full_adder
	port (
          x : in STD_LOGIC;
          y : in STD_LOGIC;
          ci : in STD_LOGIC;
          s : out STD_LOGIC;
          co: out STD_LOGIC
        );
	end Component;
	
-- Constants Declarations --
constant PERIOD: time := 10 ns;
	
-- Signal Declarations --

-- Signals to connect to DUT's inputs.
Signal x_sig 	: STD_LOGIC := '0';
Signal y_sig 	: STD_LOGIC := '0';
Signal ci_sig  : STD_LOGIC := '0';
-- Signals to connect to DUT's outputs.
Signal co_sig : STD_LOGIC;
Signal s_sig	: STD_LOGIC;
	
begin
  -- DUT: Data unit test --
  DUT:  full_adder PORT MAP (
          x => x_sig,
          y => y_sig,
	  ci => ci_sig,
	  co => co_sig,
	  s => s_sig
	);

   --------------------------|
   --   |-   signal names   -| 
   --------------------------|
   -- # | ci_sig x_sig y_sig |
   -- 0 |   '0'   '0'   '0'  |
   -- 1 |   '0'   '0'   '1'  |
   -- 2 |   '0'   '1'   '0'  |
   -- 3 |   '0'   '1'   '1'  |
   -- 4 |   '1'   '0'   '0'  |
   -- 5 |   '1'   '0'   '1'  |
   -- 6 |   '1'   '1'   '0'  |
   -- 7 |   '1'   '1'   '1'  |
   --------------------------|

  -- Stimulus to apply to check the full_adder --
  
  stimulus: process
  -- Simple Testbench: Manual Stimulus Assignment
	begin
	  -- Chech the combinations of inputs (ci,x,y)
	  ci_sig <= '0'; x_sig <= '0'; y_sig <= '0';                       -- (10 ns: ci,x,y <= "000")
	  wait for PERIOD; 
	  y_sig <= '1';                                                    -- (20 ns: ci,x,y <= "001")
	  wait for PERIOD; 
	  x_sig <= '1'; y_sig <= '0';                                      -- (30 ns: ci,x,y <= "010")
	  wait for PERIOD; 
	  y_sig <= '1';                                                    -- (40 ns: ci,x,y <= "011")
	  wait for PERIOD;
	  ci_sig <= '1'; x_sig <= '0'; y_sig <= '0';                       -- (50 ns: ci,x,y <= "100")
	  wait for PERIOD;
	  y_sig <= '1';                                                    -- (60 ns: ci,x,y <= "101")
	  wait for PERIOD;
	  x_sig <= '1'; y_sig <= '0';                                      -- (70 ns: ci,x,y <= "110")
	  wait for PERIOD; 
	  y_sig <= '1';                                                    -- (80 ns: ci,x,y <= "111")
	  wait for PERIOD; 
	  wait;
  end process stimulus;
end behavior;
```
El diagrama asociado al test bench anterior se muestra en la siguiente figura:

![full_adder_tb1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/full_adder_tb1.jpg)

## Simulación ##

### Comandos aplicados ###
A continuación se muestran los comandos asociados para simular el circuito digital anterior empleando ghdl:

```bash
ghdl -a --ieee=synopsys full_adder.vhd
ghdl -a --ieee=synopsys full_adder_tb1.vhd
ghdl -r --ieee=synopsys full_adder_tb1 --vcd=full_adder_tb1_results.vcd 
```

### Formas de onda a la salida ###

Para ver la señal de salida se aplica el siguiente comando (una vez se hayan aplicado previamente los comandos anteriormente mostrados).

```bash
gtkwave full_adder_tb1_results.vcd 
```
La forma de onda con los resultados se muestra a continuación:

![ouput waveform test bench 1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/test_bench/fa_test_bench1.jpg)

Como se puede ver en la figura anterior se probaron todas las posibles combinaciones de la entrada y al verificar con la tabla de verdad asociada al sumador completo los resultados coincidieron.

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
