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
end first_system_tb;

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
  -- Continuara... 
end behavior;

```

3. **Declarar las señales a las cuales irá conectadas cada uno de los puertos del diseño a evaluar**: Aqui se instancia el componente a probar (DTU) mediante un port map conectandolo a las señales definidas para pasar los estimulos. La siguiente figura resalta este paso:

![tb2](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_tb2.jpg)

El siguiente fragmento de código VHDL muestra lo que se agrega al código del paso 2 para hacer esta tarea:

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_arith.all;
use ieee.std_logic_unsigned.all;

entity first_system_tb is
end first_system_tb;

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

-- Agregando señales

-- Señales que se conectaran a las entradas.
signal in1_sig 	    : STD_LOGIC := '0';
signal in2_sig 	    : STD_LOGIC := '0';

-- Señales que se conectaran a las salidas.
signal out1_sig     : STD_LOGIC;
signal out2_sig     : STD_LOGIC;

begin

  -- Agregando la unidad a testear y conectandola con las señales (previamente definidas)
  DUT: first_system PORT MAP (
         in1 => in1_sig,
	 in2 => in2_sig,
         out1 => out1_sig,
	 out2 => out2_sig
       );
  -- Continuara...
  
end behavior;

```

4. **Asignar los estimulos de entrada al diseño por medio de las señales conectadas a los puertos de este**: Los estimulos son aplicados a la DUT por medio de las señales que se conectaron a las entradas de esta. Para generar las señales se crea un proceso; en este lo que se hace es generar una forma de onda que representa las diferentes combinaciones de entrada para validar el correcto funcionamiento del diseño. La siguiente figura ilustra esto:

![tb3](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/first_system_tb3.jpg)

Teiendo en cuenta que como se tienen 2 entradas (in1 e in2) existen 4 posibles combinaciones las cuales se muestran en la siguiente tabla. 

| in1      | in2 |
| -------- | -------- |
| 0      | 0       |
| 0      | 1       |
| 1      | 0       |
| 1      | 1       |

Finalmente el código VHDL ya terminado se muestra a continuación:

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_arith.all;
use ieee.std_logic_unsigned.all;

entity first_system_tb is
end first_system_tb;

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

-- Agregando señales

-- Señales que se conectaran a las entradas.
signal in1_sig 	    : STD_LOGIC := '0';
signal in2_sig 	    : STD_LOGIC := '0';

-- Señales que se conectaran a las salidas.
signal out1_sig     : STD_LOGIC;
signal out2_sig     : STD_LOGIC;

begin

  -- Agregando la unidad a testear y conectandola con las señales (previamente definidas)
  DUT: first_system PORT MAP (
         in1 => in1_sig,
	 in2 => in2_sig,
         out1 => out1_sig,
	 out2 => out2_sig
       );
  stimulus: process
  constant T: time := 20 ns;
  begin
    -- Asignacion manual de estimulos
    in1_sig <= '0'; in2_sig <= '0';	-- in1_sig,in2_sig = '0','0'
    wait for T;                         -- 10 ns
    in2_sig <= '1';	                -- in1_sig,in2_sig = '0','1'
    wait for T;                         -- 20 ns
    in1_sig <= '1'; in2_sig <= '0';     -- in1_sig,in2_sig = '1','0'
    wait for T;                         -- 30 ns
    in2_sig <= '1';	                -- in1_sig,in2_sig = '1','1'
    wait for T;                         -- 40 ns
    wait;
  end process stimulus;
end behavior;
```

## Resultado final ##

Despues de codificar todo se tendrán para el caso, los siguientes dos archivos:

**Archivo 1 - Diseño**: first_system.vhd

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

**Archivo 2 - Test bench **: first_system_tb.vhd

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_arith.all;
use ieee.std_logic_unsigned.all;

entity first_system_tb is
end first_system_tb;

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

-- Agregando señales

-- Señales que se conectaran a las entradas.
signal in1_sig 	    : STD_LOGIC := '0';
signal in2_sig 	    : STD_LOGIC := '0';

-- Señales que se conectaran a las salidas.
signal out1_sig     : STD_LOGIC;
signal out2_sig     : STD_LOGIC;

begin

  -- Agregando la unidad a testear y conectandola con las señales (previamente definidas)
  DUT: first_system PORT MAP (
         in1 => in1_sig,
	 in2 => in2_sig,
         out1 => out1_sig,
	 out2 => out2_sig
       );
  stimulus: process
  constant T: time := 20 ns;
  begin
    -- Asignacion manual de estimulos
    in1_sig <= '0'; in2_sig <= '0';	-- in1_sig,in2_sig = '0','0'
    wait for T;                         -- 10 ns
    in2_sig <= '1';	                -- in1_sig,in2_sig = '0','1'
    wait for T;                         -- 20 ns
    in1_sig <= '1'; in2_sig <= '0';     -- in1_sig,in2_sig = '1','0'
    wait for T;                         -- 30 ns
    in2_sig <= '1';	                -- in1_sig,in2_sig = '1','1'
    wait for T;                         -- 40 ns
    wait;
  end process stimulus;
end behavior;
```  

Para simular el codigo anterior se empleo [ghdl](http://ghdl.free.fr/). Los comandos aplicados para tal fin fueron:

```bash
ghdl -a --ieee=synopsys first_system.vhd
ghdl -a --ieee=synopsys first_system_tb.vhd
ghdl -r --ieee=synopsys first_system_tb --vcd=first_system_tb_results.vcd 
gtkwave first_system_tb_results.vcd 
```
La forma de onda para las señales de entrada y salida se muestra a continuación:

![waveforms_first_system](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/waveform_first_system_tb.jpg)
