# Fundamentos de VHDL #

## Entity y Architecture ##

Un sistema digital puede ser delarado en dos partes en VHDL: Entity y Architecture

### Entity ###

Parte que define las caracteristicas de la entrada y salida del sistema que será implementado. La estructura de esta se muestra a continuación:

```vhdl
library library_name;
use library_elements;

entity system_name is
   port (port_name : port_mode port_type ;
         port_name : port_mode port_type ;
         port_name : port_mode port_type)
end system_name;
```

### Architecture ###

Parte que define la arquitectura del sistema, es decir, su funcionamiento interno. La estructura se muestra a continuación:

```vhdl
architecture architecture_name of system_name is
--declarations part for
--variable , signal, constant , component
begin
-- Description of the digital system
statement 1
statement 2
statement 3
...
end architecture_name;
```

### Ejemplo ###

Empleando VHDL describa el siguiente circuito:

![example](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_example.jpg)

**Solución**: A continuación se muestra el archivo VHDL asociado al circuito:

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

