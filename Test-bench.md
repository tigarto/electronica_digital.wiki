# Test bench #
Es un modelo VHDL que genera señales estimulo para testear un circuito digital escrito en VHDL.

## Aspectos previos ##
Haciendo uso de VHDL describa un sumador completo.


```vhdl
--------------------------------------------
-- Module Name: full_adder_dataflow
--------------------------------------------

library IEEE;
use IEEE.STD_LOGIC_1164.ALL;

Entity full_adder Is
port (
       x : in STD_LOGIC;
       y : in STD_LOGIC;
       ci : in STD_LOGIC;
       s : out STD_LOGIC;
       co: out STD_LOGIC
      );
end full_adder;

Architecture data_flow of full_adder Is

Signal x_y : STD_LOGIC;
Signal x_ci : STD_LOGIC;
Signal y_ci : STD_LOGIC;

begin        
  s <= x xor y xor cin;
  x_y <= x and y;
  x_ci <= x and ci;
  y_cin <= y and cin;
        cout <= x_y or x_cin or y_cin;
end behavior;
```



## Structure of a VHDL Testbench File ##

A VHDL testbench file is composed of five parts as follows:
1. Testbench entity and architecture declarations.
2. Input/output port declaration.
3. Instantiation of the unit under test (UUT).
4. Providing input to the UUT.
5. Displaying test results.

TB entity:
Empty declaration

TB architecture:
Component declaration
Local signal declaration
Component instantiation
Stimulus statements
Check values statements



## Displaying Test Results ##
The reader can observe simulation results through input/output waveforms.
1. VHDL provides an explicit method to display results on Vivado’s Tcl console.
2. VHDL also allows writing simulation results to a text file.

## Simple Test bench ##

En este tipo de TB solo la DUT (Data unit for test) es instanciada dentro del test bech. En lo que respecta al estimulo, este es generado dentro del test bench de forma manual lo que hace pobre la reusabilidad siendo util solo para diseños muy simples.


Solo el DUT es instanciado en el test bench.
- El estimulo es generado dentro del test bench.
  - No es automaticamentes generado.
  - Pobre de reusabilidad.
- Util solo para diseños muy simples.
