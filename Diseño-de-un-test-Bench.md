# Test bench #
Es una entidad VHDL que aplica un estimulo (señales de entrada) para verificar un diseño (DUT: Design Under Test). Opcionalmente, además de verificar el diseño, puede verificar las salidas esperadas.

## Estructura general de un test bench simple ##

Un testbench es un archivo compuesto de cinco partes como se muestra a continuación:
1. Declaraciones de la Entity y la architecture del testbench.
2. Declaracion de puertos de entrada y salida (Input/output port declaration).
3. Instanciación de la unidad bajo test (Instantiation of the unit under test (UUT)) tambien conocida como dta unit test (DUT).
4. Entradas a la UUT.
5. Despliegue de los resultados (por defecto se desfliegan como señales, sin embargo pueden ser desplegados tambien en consola o en archivos de texto). 

A continuación de muestra la sintaxis de un testbench tipico:

```vhdl
ENTITY tb_name IS
  --TB entity has no ports
END tb_name;

ARCHITECTURE tb_arch OF tb_name IS
  ---------------------------------------------------------
  -- Component Declaration for the Unit Under Test (UUT) --
  ---------------------------------------------------------
  
  ---------------------------------------------------------
  -- Local signals declarations                          --
  ---------------------------------------------------------

  ---------------------------------------------------------
  -- Constants declarations                              --
  ---------------------------------------------------------

  
BEGIN
  ---------------------------------------------------------
  -- Instantiate the Unit Under Test (UUT)               --
  ---------------------------------------------------------
  
  ---------------------------------------------------------
  -- Clock process definitions
  ---------------------------------------------------------
  testSequence: PROCESS
    -- Stimulus process
  END PROCESS;
END tb_arch;
```

### Ejemplo 3 ###

Crear un test bench para probar el diseño (ejemplo 1) mostrado en el siguiente archivo vhdl.

* **Archivo de diseño**: first_system.vhd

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

* **Archivo test bench**: first_system_tb.vhd

```vhdl
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_arith.all;
use ieee.std_logic_unsigned.all;

entity first_system_tb is
end first_system_tb;

architecture behavior of first_system_tb is

---------------------------------------------------------
-- Component Declaration for the Unit Under Test (UUT) --
---------------------------------------------------------
  
component first_system is
port(
      in1 : in std_logic;
      in2 : in std_logic;
      out1 : out std_logic;
      out2 : out std_logic
    );
end component;

---------------------------------------------------------
-- Local signals declarations                          --
---------------------------------------------------------

-- Señales que se conectaran a las entradas.
signal in1_sig 	    : STD_LOGIC := '0';
signal in2_sig 	    : STD_LOGIC := '0';

-- Señales que se conectaran a las salidas.
signal out1_sig     : STD_LOGIC;
signal out2_sig     : STD_LOGIC;

---------------------------------------------------------
-- Constants declarations                              --
---------------------------------------------------------
constant T: time := 20 ns;

begin
  -- Agregando la unidad a testear y conectandola con las señales (previamente definidas)
  DUT: first_system PORT MAP (
         in1 => in1_sig,
	 in2 => in2_sig,
         out1 => out1_sig,
	 out2 => out2_sig
       );

  ---------------------------------------------------------
  -- Clock process definitions
  ---------------------------------------------------------

  -----------------------|
  --   |- Signal names  -| 
  -----------------------|
  -- # | in_sig1 in_sig2 |
  -- 0 |   '0'     '0'   |
  -- 1 |   '0'     '1'   |
  -- 2 |   '1'     '1'   |
  -- 3 |   '1'     '1'   |
  -----------------------|

  stimulus: process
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

## Sobre la generación de señales ##

En este caso se da otro escenario de uso principal de un **process** que es para la generación de señales. Para el caso las instrucciones generadas para la definir los retardos son las diferentes variantes de la instrucción **wait**. Estas se muestran a continuación:

* **Wait**:

```vhdl
WAIT;
```
En este caso, la señal mantendra su estado despues de la ultima instrucción de wait (hasta que culmine la simulación) tal y como se muestra en la siguiente figura:

![wait](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/wait.jpg)

La siguiente figura muestra el efecto de usar la instrucción **wait** dentro de un proceso:

![wait_proceso](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/process_wait.jpg)
* **Wait for**:

```vhdl
WAIT for TIEMPO;
```

En este caso, La señal se repetirá asi misma por siempre (hasta que culmine la simulación). La siguiente figura muestra esto:


![wait_for](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/wait_for.jpg)

La siguiente figura muestra el efecto de usar solo la instrucción **wait** dentro de un proceso:

![wait_for_proceso](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/process_wait_for.jpg)

* **Wait after**:

```vhdl
WAIT after TIEMPO;
```

* **Wait until**:

```vhdl
WAIT until CONDICION;
```

Mediante los siguientes ejemplo analicemos el uso de las tres primeras.

### Ejemplos ###

1. Empleando **wait for** crear una señal periodica con igual duración en el tiempo en alto y en bajo tal y como se muestra en la siguiente figura.

![wf_50%](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/wait1.jpg)

El periodo de la señal será de T = 40ns.

A continuación se muestra el fragmento de código empleado para esto. Se selecciono un tiempo total de simulación de 200ns.

```vhdl
  # codigo ...
  # ...
  constant semiT: time := 20 ns;
  # codigo ...
  # ...
  stimulus: process
    begin
        x <= not x;	    -- Simple 50 % duty cycle clock
        wait for semiT;
    end process stimulus;
  # ...
  # ...
```

La forma de onda para la señal de salida se muestra a continuación:

![wf_tb1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/buffer_tb1_wf.jpg)

2. Empleando **wait for** que tenga la siguiente forma:

![wf_T1_T2](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/wait2.jpg)

Para el caso dado, defina T1 = 10ns y T2 = 30ns. Tome el tiempo final de simulación de 200 ns.

A continuación se muestra el codigo para tal fin:

```vhdl
  # codigo ...
  # ...
  constant T1: time := 10 ns;
  constant T2: time := 30 ns;
  # codigo ...
  # ...
  stimulus: process
    begin
        x <= '1'; wait for T1;    -- x high for T1 ns
        x <= '0'; wait for T2;    -- x low for T2 ns
    end process stimulus;
  # ...
  # ...
```

La forma de onda de la señal de salida se muestra a continuación:

![wf_tb2](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/buffer2_tb2_wf.jpg)

2. Empleando **wait after** que tenga la siguiente forma:

![wf_T1_T2](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/wait2.jpg)

Para el caso dado, defina T1 = 10ns y T2 = 30ns. Tome el tiempo final de simulación de 200 ns.

A continuación se muestra el codigo para tal fin:

```vhdl
  # codigo ...
  # ...
  signal x : std_logic := '1';   -- Se inicializo en '1' para llevar la entrada a un estado conocido    
  signal y : std_logic;     
  # codigo ...
  # ...
  stimulus: process
    begin
        x <= '0' after T1, '1' after T1 + T2;    -- Alternate format for x waveform
        wait for T1 + T2;                        
    end process stimulus;
  # ...
  # ...
```

La forma de onda de la señal de salida se muestra a continuación:

![wf_tb3](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/images_tb/buffer2_tb3_wf.jpg)


## Diseño de un test bench ##
A continuación se muestran los pasos basicos para realizar un test bench de manera general:
1. Realizar el diseño en VHDL.
2. Incluir el diseño previamente hecho en una entidad sin puertos (test bench).
3. Declarar las señales a las cuales irá conectadas cada uno de los puertos del diseño a evaluar.
4. Asignar los estimulos de entrada al diseño por medio de las señales conectadas a los puertos de este.

## Referencias ##
* https://allaboutfpga.com/vhdl-testbench-tutorial/
* https://vhdlguide.readthedocs.io/en/latest/index.html
* http://vhdl.renerta.com/mobile/index.html
* https://www.embeddedrelated.com/showarticle/89.php
* https://wavedrom.com/
* https://creately.com/lp/timing-diagram-software/
* https://pypi.org/project/wavedrom/
* https://wavedrom.com/editor.html
* https://www.matpic.com/esp/descargas/vhdl_beamer/Clase_3_Tipos%20de%20datos%20en%20VHDL.pdf
* https://lauri.xn--vsandi-pxa.com/hdl/ghdl.html
* http://www.iearobotics.com/personal/juan/publicaciones/art6/ghdl.pdf
