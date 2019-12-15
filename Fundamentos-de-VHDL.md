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

## Descripción de sistemas digitales usando VHDL ##

Existen 3 métodos para describir sistemas digitales. Esto son:
1. Dataflow Modeling
2. Behavioral Modeling
3. Behavioral Modeling

Veamos con mas detalle cada uno de estos.

### 1. Dataflow Modeling ###
En este método (tambien conocido como **functional modeling**) la relación entre los puertos de entrada y de salida es realizada por una funcion. La sintaxis se hace empleando el operador asignación tal y como se muestra a continuación:

```vhdl
output <= function of inputs
```

### 2. Behavioral Modeling ###

La representación del sistema se hace describiendo su comportamiento. Para este caso, palabras reservadas como sentencias condicionales y recursivas pueden ser usadas dentro de este modelo.

(incompleto).


Behavioral Modeling


In behavioral modeling, statement(s) to be executed should be triggered by a signal (or signals) to operate.
 The keyword process is used to indicate this triggering operation.
 Once the signal changes its state, the statement(s) is executed.
 Syntax for this representation becomes as follows.

process (sensitivity_list)
-- process declarations
begin
-- system description
statement 1
statement 2
statement 3
...
end process;






### 3.  Estructural Modeling ###



### Ejemplo 2 ###

Recuerde el circuito del ejemplo 1:

![example](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_example.jpg)

Haga la descripción empleando cada uno de los metodos de modelamiento anteriormente vistos.

**Solución**:

**1. Dataflow Modeling**:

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
**2. Dataflow Modeling**:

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

architecture behavioral_model of first_system is
begin
  process (in1,in2)
  begin 
    out1 <= (in1 and in2) xor (in1 or in2);
    out2 <= not in1;
  end process;
end behavioral_model;
```

**3. Estructural Modeling**:

Para conectar los componentes entre sí se usan señales internas, siguiendo la siguiente sntaxis:

```vhdl
xxxxx
```

La siguiente figura resalta en rojo las conexiones (señales) definidas como internas con sus respectivos nombres.

![structural_ejemplo](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/structural_example.jpg)

```vhdl
------------------ and_module -------------------
library ieee;
use ieee.std_logic_1164.all;

entity and_module is
port( 
      ain1 : in std_logic;
      ain2 : in std_logic;
      and_out : out std_logic
    );
end and_module;

architecture dataflow_model of and_module is
begin
  and_out <= (ain1 and ain2);
end dataflow_model;
--------------------------------------------------

------------------ or_module -------------------
library ieee;
use ieee.std_logic_1164.all;

entity or_module is
port(
       oin1 : in std_logic;
       oin2 : in std_logic;
       or_out : out std_logic
    );
end or_module;

architecture dataflow_model of or_module is
begin
  or_out <= (oin1 or oin2);
end dataflow_model;
--------------------------------------------------

------------------ top_module -------------------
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

signal and_out, or_out : std_logic;

component and_module
port(
       ain1 : in std_logic;
       ain2 : in std_logic;
       and_out : out std_logic
);
end component;

component or_module
port(
       oin1 : in std_logic;
       oin2 : in std_logic;
       or_out : out std_logic
    );
end component;

begin

  U1: and_module port map(ain1 =>in1,ain2 =>in2,and_out =>and_out);
  U2:  or_module port map(oin1 =>in1,oin2 =>in2,or_out =>or_out);

  out1 <= and_out xor or_out;
  out2 <= not in1;

end dataflow_model;
```
