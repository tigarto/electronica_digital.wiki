# Test Bench por pasos #

```vhdl
--forma general de un test bench
```

Para realizar un test bench con el fin de verificar el correcto funcionamiento de un diseño se siguen los siguientes pasos:

1. **Realizar el diseño en VHDL**: La descripción de la entidad define los puertos de entrada y salida que tendrá el diseño. Para el caso, supongase que se definio la entidad mostrada en la siguiente figura:

![entity1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_entity.jpg)

Teniendo en cuenta esto, se define la arquitectura la cual describe como funciona la entidad. Estructuralmente, el diseño anterior se muestra en la siguiente figura:

![entity2](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_entity_description.jpg)

Empleando el lenguaje VHDL el codigo (first_system.vhd) para el diseño se muestra a continuación.

```vhdl
library ieee;
use ieee.std_logic_1164.all;

library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_ARITH.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;

entity first_system is
port(
      in1 : in std_logic;
      in2 : in std_logic;
      out1 : out std_logic;
      out2 : out std_logic
    );
end first_system;

architecture dataflow_model of first_system is
begin
  out1 <= (in1 and in2) xor (in1 or in2);
  out2 <= not in1;
end dataflow_model;
```

2. **Incluir el diseño previamente hecho en una entidad sin puertos (test bench)**: En este paso define la entidad asociada al test bench y se incluye el diseño empleando la sentencia componente. Asumiendo que el archivo VHDL para el test bench se llama para este caso first_system_tb.vhd, la siguiente figura representa esta acción:

![tb1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_tb_1.jpg)

El código VHDL relacionado se muestra a continuación:

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_arith.all;
use ieee.std_logic_unsigned.all;

entity first_system_tb is
end first_system;

architecture behavior of first_system_tb is

-- Inclusion del diseño
component first_system is
port(
      in1 : in std_logic;
      in2 : in std_logic;
      out1 : out std_logic;
      out2 : out std_logic
    );
end component;

begin
  
end behavior;

3. Declarar las señales a las cuales irá conectadas cada uno de los puertos del diseño a evaluar.

![tb2](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_tb2.jpg)


4. Asignar los estimulos de entrada al diseño por medio de las señales conectadas a los puertos de este.

![tb3](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_tb3.jpg)
