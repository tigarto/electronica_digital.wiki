1. Realizar el diseño en VHDL.

![entity1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_entity.jpg)

```vhdl
library ieee;
use ieee.std_logic_1164.all;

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

![entity2](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_entity_description.jpg)


2. Incluir el diseño previamente hecho en una entidad sin puertos (test bench).

![tb1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_tb_1.jpg)

3. Declarar las señales a las cuales irá conectadas cada uno de los puertos del diseño a evaluar.

![tb2](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_tb2.jpg)


4. Asignar los estimulos de entrada al diseño por medio de las señales conectadas a los puertos de este.

![tb3](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_tb3.jpg)
