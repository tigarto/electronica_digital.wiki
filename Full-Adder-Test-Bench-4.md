# En construcción...

## Nota
1. Poner informacion y un ejemplo sobre los vectores
2. Poner informacion y un ejemplo sbre los records

**Records -- lo que va**

Genero un ARREGLO de VECTORES con valores para las entradas (opcionalmente para las salidas también). Para tal fin se declara un dato tipo record (similar a una estructura en lenguaje C). A continuación se muestra la sintaxis asociada (tomada del siguiente [enlace](http://www.vhdl.renerta.com/mobile/source/vhd00055.htm)):

```vhdl
type record_type_name is record
    element_name : element type;
    element_name : element type;
    ...
end record record_type_name;
```

Aterrizando esto con un ejemplo:

1. Crear un dato tipo birthday cuyos miembros sean day (entero de 0 a 31) y month (mes).

* **Solución**:

```vhdl
TYPE birthday IS RECORD
  day: INTEGER RANGE 1 TO 31;
  month: month_name;
END RECORD;
```

**Para nuestro caso particular**




Como vamos a trabajar con un sumador...

**Parte 1 - Definición de los vectores de prueba**

Pasos:

1. Genero un ARREGLO de VECTORES con valores para las entradas (opcional para las salidas también). Para el caso del ejemplo tenemos el siguiente record tipo **test_vector**

```vhdl
type test_vector is record
  ci   :  STD_LOGIC;
  x    :  STD_LOGIC;
  y    :  STD_LOGIC;
    end record;
```

El vector asociado al record tipo test_vector con sus 3 respectivos campos de entrada (**ci**, acarreo de entrada; **x**, bit del sumando 1 y **y**, bit del sumando 2) se muestra a continuación.

![record_input_full_adder](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/record_full_adder.png)

2. Se declara un array asociado al **tipo** de vectores de test (**test_vector** para el caso). Para este ejemplo empleo la siguiente instrucción.

```vhdl
TYPE test_vector_array is ARRAY (natural range <>) OF test_vector;
```

3. Declaración y llenado de un arreglo constante con los valores de prueba:

```vhdl
constant test_vectors : test_vector_array := (
  (ci => '0', x => '0', y => '0'), -- or ('0','0', '0')
  (ci => '0', x => '0', y => '1'),
  (ci => '0', x => '1', y => '0'),
  (ci => '0', x => '1', y => '1'),
  (ci => '1', x => '0', y => '0'),
  (ci => '1', x => '0', y => '1'),
  (ci => '1', x => '1', y => '0'),
  (ci => '1', x => '1', y => '1')
);
```

A continuación se muestra el esquema asociado con los vectores de prueba. Notese que los valores con los cuales este se lleno estaban a las diferentes combinaciones de las entradas. 

![record_input_full_adder](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/test_vector_full_adder.png)


**Parte 2 - Empleo de los vectores de prueba en el test bench**

El empleo de los vectores de prueba de llevan a cabo en el proceso asociado a la aplicación de los estimulos. Esto se hace recorriendo en un **for in loop** el arreglo para obtener sus valores y asignarlos a la DUT. A continuación se muestran el fragmento de codigo vhdl para este caso especifico:

```vhdl
stimulus: process
-- Simple Testbench: Asignacion manual de estimulos
constant PERIOD: time := 10 ns;

begin
  for i in test_vectors'range loop
    wait for PERIOD;  
    x_sig <= test_vectors(i).x;       
    y_sig <= test_vectors(i).y;       
    ci_sig <= test_vectors(i).ci;                                                  
  end loop;           
  wait for 2*PERIOD;		             -- (100 ns) 
  wait;
end process stimulus;
```










---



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

A continuación se muestra el archivo VHDL asociado test bench: full_adder_tb4.vhd 

```vhd
--------------------------------------------
-- Module Name: fulladder_tb
--------------------------------------------

library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.STD_LOGIC_ARITH.ALL;
use IEEE.STD_LOGIC_UNSIGNED.ALL;

Entity full_adder_tb4 Is
end full_adder_tb4;

Architecture behavior of full_adder_tb4 Is

	Component full_adder
	port (
       x : in STD_LOGIC;
       y : in STD_LOGIC;
       ci : in STD_LOGIC;
       s : out STD_LOGIC;
       co: out STD_LOGIC
      );
    end Component;


    Signal x_sig : STD_LOGIC;
    Signal y_sig	: STD_LOGIC;
    Signal ci_sig : STD_LOGIC;
    Signal co_sig : STD_LOGIC;
    Signal s_sig	: STD_LOGIC;

    -- declare record type
    type test_vector is record
      ci   :  STD_LOGIC;
      x   :  STD_LOGIC;
      y   :  STD_LOGIC;
    end record;

    
    TYPE test_vector_array is ARRAY (natural range <>) OF test_vector;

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

    --­­ Declaración y llenado un arreglo constante de valores.
    constant test_vectors : test_vector_array := (
      (ci => '0', x => '0', y => '0'), -- or ('0','0', '0')
      (ci => '0', x => '0', y => '1'),
      (ci => '0', x => '1', y => '0'),
      (ci => '0', x => '1', y => '1'),
      (ci => '1', x => '0', y => '0'),
      (ci => '1', x => '0', y => '1'),
      (ci => '1', x => '1', y => '0'),
      (ci => '1', x => '1', y => '1')
    );

    begin
	DUT:  full_adder PORT MAP (
        x => x_sig,
		y => y_sig,
		ci => ci_sig,
		co => co_sig,
		s => s_sig
	);
		 
    stimulus: process
    -- Simple Testbench: Asignacion manual de estimulos
	constant PERIOD: time := 10 ns;

	begin
        for i in test_vectors'range loop
            wait for PERIOD;  
            x_sig <= test_vectors(i).x;       
            y_sig <= test_vectors(i).y;       
            ci_sig <= test_vectors(i).ci;                                                  
        end loop;           
		wait for 2*PERIOD;		             -- (100 ns) 
		wait;
	end process stimulus;
end behavior;
```
El diagrama asociado al test bench anterior se muestra en la siguiente figura:

![full_adder_tb4](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/full_adder_tb4_2.jpg)

## Simulación ##

### Comandos aplicados ###
A continuación se muestran los comandos asociados para simular el circuito digital anterior empleando ghdl:

```bash
ghdl -a --ieee=synopsys full_adder.vhd
ghdl -a --ieee=synopsys full_adder_tb4.vhd
ghdl -r --ieee=synopsys full_adder_tb4 --vcd=full_adder_tb4_results.vcd 
```

### Formas de onda a la salida ###

Para ver la señal de salida se aplica el siguiente comando (una vez se hayan aplicado previamente los comandos anteriormente mostrados).

```bash
gtkwave full_adder_tb3_results.vcd 
```
La forma de onda con los resultados se muestra a continuación:

![ouput waveform test bench 1](https://github.com/tigarto/electronica_digital/blob/master/imagenes/fundamentos_vhdl/full_adder_images/test_bench/fa_test_bench3.jpg)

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
