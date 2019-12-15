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

****

```
```


## Diseño de un test bench ##
A continuación se muestran los pasos basicos para realizar un test bench de manera general:
1. Realizar el diseño en VHDL.
2. Incluir el diseño previamente hecho en una entidad sin puertos (test bench).
3. Declarar las señales a las cuales irá conectadas cada uno de los puertos del diseño a evaluar.
4. Asignar los estimulos de entrada al diseño por medio de las señales conectadas a los puertos de este.




