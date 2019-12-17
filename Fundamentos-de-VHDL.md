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
### Ejemplo 1 ###

Empleando VHDL describa el siguiente circuito:

![example](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/first_system_gates.jpg)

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

La representación del sistema se hace describiendo su comportamiento. Para este caso, palabras reservadas como sentencias condicionales y recursivas pueden ser usadas dentro de este modelo. En behavioral modeling las instrucciones a ser ejecutadas deben ser activadas por una o varias señales para operar. La palabra clave **Process** para modelar este comportamiendo.

Un **process** es una secuencia de instrucciones que se ejecuta secuencialmente cuando una o mas señales de la lista de sensibilidad cambia de valor. La sintaxis de un proceso se muestra a continuación:

```vhdl
process (sensitivity_list)
-- process declarations
begin
-- system description
statement 1
statement 2
statement 3
...
end process;
```
Por ejemplo, asumiendo que se declaro una entidad asociada a un mux de la siguiente manera:

```vhdl
entity mux_4to1 is
  port( 
     A, B, C, D : in STD_LOGIC;
     S0, S1: in STD_LOGIC;
     Z: out STD_LOGIC
  );
end mux_4to1;
```

El **process** que describe la logica sería:

```vhdl
architecture behavioral of mux_4to1 is
begin
process (A, B, C, D, S0, S1) is
begin
  if (S0 ='0' and S1 = '0') then
      Z <= A;
  elsif (S0 ='1' and S1 = '0') then
      Z <= B;
  elsif (S0 ='0' and S1 = '1') then
      Z <= C;
  else
      Z <= D;
  end if; 
end process;
end behavioral;
```
Así, cada vez que cambia alguna de las señales de la lista de sensibilidad (A, B, C, D, S0, S1) el proceso es llamado y cada una de las instrucciones que allí se encuentran son ejecutadas secuencialmente.

Alternativamente, existe otro caso que permite la activación y suspencion de un proceso y es mediante el uso de la sentencia **wait**. Este escenario es muy común para definir las señales en entrada para los sistemas a probar en test bench (lo cual veremos mas adelante).

### 3.  Estructural Modeling ###

En el modelado estructural un sistema es representado en terminos de subsistemas interconectados por medio de señales, esto hace que este tipo de modelado sea similar a una descripción esquematica de un diseño pero implementada en modo texto en vez de en forma grafica. Este modelado es muy usado en diseños complejos donde el numero de modulos es masde uno.

Como en los casos anteriores, las expresiones claves se hacen para lo siguiente:

* **Declaración de un componente**: Muy similar a la entity, su sintaxis se muestra a continuación:

```vhdl
component system_name is
port (port_name : port_mode port_type ;
      port_name : port_mode port_type ;
      port_name : port_mode port_type)
end component;
```
* **Instanciación de un componente**: 

```vhdl
instance_label: component_name
  generic map (generic_association_list)
  port map (port_association_list);
```

### Ejemplo 2: Comprendiendo los diferentes estilos de modelado ###

Recuerde el circuito del ejemplo 1:

![example](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/first_system_gates.jpg)

Haga la descripción empleando cada uno de los metodos de modelamiento anteriormente vistos.

**Solución**:

La definición de puertos de entrada y salida del modulo dada la entidad se muestra en la siguiente figura:

![first_system_entity](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/first_system_entity.jpg)


**1. Dataflow Modeling**: La figura asociada a este modelo se muestra a continuación:

![first_system_entity](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/first_system_arch_df.jpg)

El condigo VHDL es el siguiente:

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

signal and_out, or_out : std_logic;

begin
  and_out <= in1 and in2;
  or_out <= in1 or in2;
  out1 <= and_out xor or_out;
  out2 <= not in1;
end dataflow_model;
```
**2. Behavioral Modeling**:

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


**3. Estructural Modeling**: Como se menciono previamente, en este modelo un sistema se construye a partir de varios subsistemas. Para el caso el sistema principal (top) es el modulo asociado a la entidad **first_system** tal y como se muestra en la siguiente figura:

![first_system_entity](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/first_system_entity.jpg)

Este modulo podemos decir que esta compuesto de dos subsistemas (muy sencillo en este caso); el subsitema **or_module** y el subsistema **and_module** cuyas entidades y arquitecturas se muestran a continuación:

* **and_module**:

![and_module_entity](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/and_entity.jpg)


![and_module__arch](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/and_arch.jpg)

* **or_module**:

![or_module_entity](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/or_entity.jpg)

![or_module__arch](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/or_arch.jpg)

Para conectar los componentes entre sí se usan señales internas, siguiendo la siguiente sntaxis:

```vhdl
signal and_out, or_out : std_logic;
```

La siguiente figura resalta en rojo las conexiones (señales) definidas como internas con sus respectivos nombres y la descripción estructural del sistema top (**fisrt_system**) a partir de los subsistemas (**or_module** y **and_module**)

![first_ststem_arch_df](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_images/first_system_arch.jpg)

El correspondiente codigo VHDL es el siguiente:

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

## Referencias ##
https://surf-vhdl.com/vhdl-syntax-web-course-surf-vhdl/vhdl-structural-modeling-style/