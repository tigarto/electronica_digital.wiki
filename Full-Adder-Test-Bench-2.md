Generating selected values of one input --
Asignacion manual --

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

A continuación se muestra el archivo VHDL asociado test bench: full_adder_tb2.vhd 

```vhd
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_ARITH.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;

Entity full_adder_tb2 Is
end full_adder_tb2;

Architecture behavior of full_adder_tb2 Is
   Component full_adder
     port (
       x : in STD_LOGIC;
       y : in STD_LOGIC;
       ci : in STD_LOGIC;
       s : out STD_LOGIC;
       co: out STD_LOGIC
     );
    end Component;
    
    -- test_vector: ci,x,y
	Signal test_vector : STD_LOGIC_VECTOR(2 DOWNTO 0) := "000";  
    
	Signal co_sig : STD_LOGIC;
	Signal s_sig	: STD_LOGIC;
	
begin
	DUT:  full_adder PORT MAP (
        x => test_vector(1),
		y => test_vector(0),
		ci => test_vector(2),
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
   
    stimulus: process
    -- Simple Testbench: Asignacion manual de estimulos
	constant PERIOD: time := 10 ns;

	begin
        test_vector <= "000";      -- (0 ns: ci,x,y <= "000")
        wait for PERIOD;           
        test_vector <= "001";      -- (10 ns: ci,x,y <= "001")
        wait for PERIOD;           
        test_vector <= "010";      -- (20 ns: ci,x,y <= "010")
        wait for PERIOD;           
        test_vector <= "011";      -- (30 ns: ci,x,y <= "011")
        wait for PERIOD;           
        test_vector <= "100";      -- (40 ns: ci,x,y <= "100")
        wait for PERIOD;           
        test_vector <= "101";      -- (50 ns: ci,x,y <= "101")
        wait for PERIOD;           
        test_vector <= "110";      -- (60 ns: ci,x,y <= "110")
        wait for PERIOD;           
        test_vector <= "111";      -- (70 ns: ci,x,y <= "111")
        wait for PERIOD;           -- (80 ns)
	wait;
	end process stimulus;
end behavior;
```
El diagrama asociado al test bench anterior se muestra en la siguiente figura:

![full_adder_tb1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/full_adder_tb2.jpg)

## Simulación ##

### Comandos aplicados ###
A continuación se muestran los comandos asociados para simular el circuito digital anterior empleando ghdl:

```bash
ghdl -a --ieee=synopsys full_adder.vhd
ghdl -a --ieee=synopsys full_adder_tb2.vhd
ghdl -r --ieee=synopsys full_adder_tb2 --vcd=full_adder_tb2_results.vcd 
```

### Formas de onda a la salida ###

Para ver la señal de salida se aplica el siguiente comando (una vez se hayan aplicado previamente los comandos anteriormente mostrados).

```bash
gtkwave full_adder_tb2_results.vcd 
```
La forma de onda con los resultados se muestra a continuación:

![ouput waveform test bench 1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/test_bench/fa_test_bench2.jpg)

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
