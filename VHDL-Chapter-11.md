# Chapter 11- Data Objects
> An object is an item in VHDL that has both a name (associated identifier) and a specific type.

> There are **many different data types** in VHDL.

> There are four types of data objects in VHDL: **signals**, **variables**, **constants** and **files**.

 - The actual VHDL that can be translated into an FPGA/CPLD **bit-stream** is called **RTL VHDL** and represents only a **subset** of what is included in the **current VHDL standard**.
 - The file data objects are an example of a data object that cannot be implemented in a `silicon device`.

## 11.2 Data Object Declarations
![enter image description here](https://lh3.googleusercontent.com/YECofgKROLC7JrGBSQMvhy56fDmye5XgLNuKLGTvJuyv2WAyI3KZW4gwa5yx5W-fxuw4fxWJsRbj)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/td1pQtpSAVSWAnf8-erD-nZvqun-sta5kMJFpYm2FfM86pAyYseqM5Ds7NR3Yk3ixoEIxEMmufzm)
 - Signal declarations do not usually include initial values as opposed to constants which generally do.
 - Initial values for signals are in fact `not implementable on silicon` by the `synthesizing tool` but are `taken into consideration` by VHDL `simulation tools`.

## 11.3 Variables and Assignment Operator :=
 - Although variables are similar to signals, variables are not `not as functional`.
 - Variables can only be declared and used inside of `(1) processes`, `(2) functions` and `(3) procedures.`
 - Implied in this statement is the sequential nature of variable assignment statements in that all statements appearing in the body of a process are sequential.\
&nbsp;
 - The **signal assignment operator** `<=` was used to transfer the value of one signal to another while dealing with signal data objects
 - The **variable assignment operator** `:=` is used to transfer the value of one variable data object to another.


## 11.4 Signals vs Variables

- Generally speaking, a signal can be thought of as representing a **wire** or some type of **physical connection** in a design.
- Signals thus represent a means to **interface VHDL modules** which include **connections to the outer world**.\
&nbsp;
- In terms of circuit simulation, signals can be `scheduled` to `task` on `multiple values` at `specific times` in the `simulation`.
- More specifically, assignments made to signals inside a process are actually only scheduled when the **same process is completed**. The actual assignment is not made until after the **process is terminated**.\
&nbsp;
- The assignment of variables inside processes is considered to `happen immediately` and cannot have a list of scheduled events.
- When a variable is assigned a value inside of a process, the assignment is immediate and the newly assigned value can be used immediately inside of the process.\
&nbsp;
- Variables have *`no concept of memory`* since they *`cannot store events`*.
- Variables should only be used as *`iteration counters in loops`* or as *`temporary values`* when executing an algorithm that performs some type of calculation.\
&nbsp;
- VHDL instructions take `less than one clock cycle` and the price to pay for that `enormously fast execution time` is that any signal assignment inside a process only takes place at the end of the process.

## 1.6 User Defined Types

- Custom Integer type:

```vhdl
TYPE my_type IS RANGE 0 TO 100;
CONST my_const : my_type := 31;
```

- Custom data type when you want to implement a ROM (read-only memory):

```vhdl
TYPE memory IS ARRAY(0 TO 19) OF STD_LOGIC_VECTOR(7 DOWNTO 0);
CONST my_rom : memory := (
0 => "11111111"
2 => "11110111"
5 => "11001111"
12 => "10110101"
18 => "10001101"
OTHERS => "00000000"
);
```
## 11.8 Integer Types

- The use of integer types aids in the design of `algorithmic-type VHDL code`.
- The range of the integer type is -2,147,483,648 to 2,147,483,647.
- These numbers should seem familiar since they represent the standard `32-bit range` for a `signed number`: <a  href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;-&space;(2^{31})&space;$&space;to&space;$&space;&plus;(2^31&space;-1)"  target="_blank"><img  src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;-&space;(2^{31})&space;$&space;to&space;$&space;&plus;(2^31&space;-1)"  title="\large - (2^{31}) $ to $ +(2^31 -1)"  /></a>.
- Other type of integers include natural and positive types.
- These types are basically integers with shifted ranges.
```vhdl
SIGNAL my_int : INTEGER RANGE 0 TO 255 := 0;
VARIABLE max_range : INTEGER := 255;
CONSTANT start_addr : INTEGER := 512;
```

- Although it could be possible to use only basic integer declarations in your code, VHDL allows you to define your own data types with their own `personalized range constraints`.
- Although each of these types are basically integers, they are still considered different types and cannot `be assigned to each other`.

```vhdl
TYPE scores IS RANGE 0 TO 100;
TYPE years IS RANGE -3000 TO 3000;
TYPE apples IS RANGE 0 TO 15;
TYPE oranges IS RANGE 0 T0 15;
```

## 1.9 Signed and Unsigned Types

- Signed and Unsigned data types are available once you declare the standard IEEE ***ieee.numeric_std*** package.
- Mind that these two data types are also defined in the non-standard ***std_logic_arith*** package.
- The use of `non standard packages` is however `highly discouraged`.\
&nbsp;
- A **signed** value --> ranges from <a  href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;-&space;2^{N-1}&space;$&space;to&space;$&space;&plus;2^{N-1}&space;-1"  target="_blank"><img  src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;-&space;2^{N-1}&space;$&space;to&space;$&space;&plus;2^{N-1}&space;-1"  title="\large - 2^{N-1} $ to $ +2^{N-1} -1"  /></a> where N is the number of bits.
- An **unsigned** value --> ranges from <a  href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;0&space;$&space;to&space;$&space;2^N&space;-1"  target="_blank"><img  src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;0&space;$&space;to&space;$&space;2^N&space;-1"  title="\large 0 $ to $ 2^N -1"  /></a> where N is the number of bits.\
&nbsp;
-  `signed` and `unsigned` types can be conveniently used for internal variables as well as for entity ports.
- Additionally, the `ieee.numeric_signed` library and the `ieee.numeric_unsigned` library offer arithmetic and type conversion for both types.
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all; --defines std_logic_vector type
USE IEEE.numeric_std.all; --defines signed and unsigned types.
--entity
ENTITY double_sum IS
PORT (
in1: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
in2: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
out1: OUT STD_LOGIC_VECTOR(7 DOWNTO 0);
unsign_in: IN UNSIGNED(7 DOWNTO 0);
unsign_out: OUT UNSIGNED(7 DOWNTO 0));
END double_sum;
--architecture
ARCHITECTURE arch OF double_sum IS
BEGIN
out1 <= in1 + 1; -- ILLEGAL OPERATION, 1 is an integer
out1 <= in1 + in2; -- ILLEGAL OPERATION, addition is not defined
insign_out <= unsign_in + 1; -- Legal operation
unsign_out <= unsigned(in1) + 1; -- Legal operation
out1 <= std_logic_vector(unsigned(in1) + 1); -- Legal operation 
END arch;
```

## 11.10 std_logic Types
 - One of the data types, similar to std_logic, neither used nor endorsed in this book is the **bit** type.
 - This type can take only on the values `'0'` or `'1'`.
 - While this set of values seems appropriate for designing digital circuits, it is actually `somewhat limited`.
 - Due to its versatility and a more complete range of possible values, the std_logic type is preferred over bit types.\
 &nbsp;
 - The std_logic type is defined in the VHDL package **ieee.std_logic_1164** and provides a common standard that can be used by all programmers.
 - The std_logic type is officially defined as an **enumerated** type.
 - Two of the possible enumerations of course include `'1'` and `'0'`.
 - Using lower-case for the letters will `generate an error`.\
 &nbsp;
 - The std_logic type is a *`resolved version`* of the *`std_ulogic`* types.
 - Resolved means that unlike std_ulogic types, when you std_logic type signals, you can assign multiple drivers to the same signal without having the **compiler** complaining about it.\
 &nbsp;
  - The 'Z' is generally used when dealing with bus structures.
  - This allows a signal or set of signals (a bus) to have the possibility of being driven by multiple sources without the need to generate a resolution function.
  - When the signal is driven to its high-impedance state, the state is not driven from that source and is effectively removed from the circuit.
```vhdl
TYPE std_logic IS (
'U', -- uninitialized
'X', -- forcing unknown
'0', -- forcing 0
'1', -- forcing 1
'Z', -- high impedence
'W', -- weak unknown
'L', -- weak 0
'H', -- weak 1
'-' -- unspecified (do not care)
);
```


### Clock Divider Example
> Design a clock divider circuit that `reduces` the `frequency` of the `input signal` by a `factor of 64`.
 - The circuit has two inputs as shown in the diagram.
   - The **div_en** input allows the **clk** signal to be divided when `asserted` and the **sclk** output will exhibit a frequency `1/64` that of the **clk** signal.
   - When **div_en** is not asserted, the **sclk** output remains low.
   - Frequency division resets when the **div_en** signal is reasserted.
 - The type declaration for `my_count` appears in the architecture body before the ***begin*** statement.
 - A constant is used for `max_count` variable. 
   - This allows for quick adjustments in the clock frequency. 
   - In this example, the concept is quite trivial because the `max_count` variable is used only once.
 - The variable `div_count` is declared in the process body before the process ***begin*** line.
 - **Clock signal:** square wave with a `50%` duty cycle (same time active and inactive).
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;


-- Entity
ENTITY clk_div IS
  PORT(
    clk: IN STD_LOGIC;
    div_en: IN STD_LOGIC;
    sclk: OUT STD_LOGIC   
      );
END clk_div;
  
-- Architecture
ARCHITECTURE my_clk_div OF clk_div IS
  TYPE mycount IS RANGE 0 TO 100; -- user defined type
  CONSTANT max_count: mycount := 31; -- user defined constant
  SIGNAL tmp_sclk: STD_LOGIC;

  BEGIN
    my_div: PROCESS(clk, div_en)
      VARIABLE div_count: my_count := 0;

	  BEGIN
        IF(div_en = '0') THEN
          div_count := 0;
	      tmp_sclk <= '0';
		ELSIF(RISING_EDGE(clk)) THEN
          -- divider enabled
          IF(div_count = max_count) THEN
            tmp_sclk <= NOT tmp_sclk;
          	div_count := 0;
		  ELSE
            div_count := div_count + 1;
	      END IF;
        END IF;
      END PROCESS my_div;
   sclk <= tmp_sclk;
   END my_clk_div;      
```