# Chapter 4 - VHDL Programming Paradigm
## 4.1 Concurrent Statements
 - At the heart of most programming languages are the statements that form a majority of the associated source code.
 - These statements represent finite quantities of actions to be taken.
 - A statement in an algorithmic programming language such as C or Java represents an action to be taken by the processor.
 - Once the processor finishes one action, it moves onto the next action specified somewhere in the associated source code.\
 &nbsp;
> Whereas a processor steps one by one through a set of statements, VHDL has the ability to execute a `virtually unlimited number of statements at the same time` and in a `concurrent` manner.

 - As you know the output of the gates are a `function` of the gate inputs.
 - Any time that any gate input changes, there is a possibility that, after an ***opportune delay***, the gate output will change.
 - Once changes to the gate inputs occur, the circuit status is re-evaluated and the gate outputs may change accordingly.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/sDcxkcvN1W8W1s0KILjVJeRZOxDyFQDfmhcpypZRy0dO8NMh9QMl6epjhDtZ8TsQWAFOIG3p7Xri)

##### Original Code
```vhdl
-- Library Declaration
-- Library Declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_circuit IS
  PORT(
      A_1, A_2, B_1, B_2, D_1: IN STD_LOGIC;
      E_out: OUT STD_LOGIC
      );
END my_circuit;
  
-- Architecture
ARCHITECTURE my_circuit_arc OF my_circuit IS
  SIGNAL A_out, B_out, C_out: STD_LOGIC;

  BEGIN
    A_out <= A_1 AND A_2;
    B_out <= B_1 OR B_2;
    C_out <= (NOT D_1) AND B_2;
    E_out <= A_out OR B_out OR C_out;

  END my_circuit_arc;  
```
##### Equivalent 1
```vhdl
C_out <= (NOT D_1) AND B_2;
A_out <= A_1 AND A_2;
B_out <= B_1 OR B_2;
E_out <= A_out OR B_out OR C_out;
```
##### Equivalent 2
```vhdl
A_out <= A_1 AND A_2;
E_out <= A_out OR B_out OR C_out;
B_out <= B_1 OR B_2;
C_out <= (NOT D_1) AND B_2;
```
##### Equivalent 3
```vhdl
B_out <= B_1 OR B_2;
A_out <= A_1 AND A_2;
E_out <= A_out OR B_out OR C_out;
C_out <= (NOT D_1) AND B_2;
```
## 4.3 Concurrent Signal Assignment Statements
 - **Target:** is a signal that receives the values of the expression.
 - **Expression:** defined by a `contant`, a `signal`, or by a `set of operators that operate on other signals`.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/zO5ZX5zxB0PQ8BxFBStXKOT3np_kftXe3HIK62zifBlZ2VHjQcawL99m99XBg3ZOxp4MB6x4z6Og)
### Example 1
> Write the VHDL code that implements a three-input NAND gate.

> The three inputs signals are called `A`, `B` and `C` and the output signal name is `F`.
#### Black Box
![enter image description here](https://lh3.googleusercontent.com/llP12cX0K5sr4eeX94ATdgwouLs2xvuxQAxvDBzqy9T4rqRgZQIB7IVBN4006kpIQPwS4yY8ySB7)
#### Code
```vhdl
-- Library Declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_nand3 IS
  PORT(
      A, B, C: IN STD_LOGIC;
      F: OUT STD_LOGIC
      );
END my_nand3;
  
-- Architecture
ARCHITECTURE exa_nand3 OF my_nand3 IS
  BEGIN
    F <= NOT(A AND B AND C);
  END exa_nand3;
```
### Example 2
> Write the VHDL code to implement the function expressed by the following logic equation: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F3&space;=&space;\overline{L}.\overline{M}.N&space;&plus;&space;L.M" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F3&space;=&space;\overline{L}.\overline{M}.N&space;&plus;&space;L.M" title="\large F3 = \overline{L}.\overline{M}.N + L.M" /></a>.

> The three inputs are called `L`, `M`,`N` and the output is called `F3`.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/SlHiBbCHSfsbwyO5G1fkCRVI0Rzvlef7WTHFmlPjtKcYi6uZrZ4-TWk-9yPwDhh2KAznmauL-iYQ)

#### Code
```vhdl
-- Library Declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity 
ENTITY my_ckt_f3 IS
  PORT(
      L, M, N: IN STD_LOGIC;
      F3: OUT STD_LOGIC
      );
END my_ckt_f3;
  
-- Architecture
ARCHITECTURE f3_2 OF my_ckt_f3 IS
  BEGIN
    F2 <= (NOT(L) AND NOT(M) AND N) OR (L AND M);
  END f3_2;
```
 - This example shows a *`one-line implementation`* of the given logic equation.
 - An alternative solution to Example 2 is provided and represents an important concept in VHDL.
   - It uses some special statements in order to implement the circuit.
   - These special statements are used to provide what is often referred to as ***intermediate results***.
   - This approach is equivalent to declaring extra variables in an algorithmic programming language to be used for storing intermediate results.
   - The need for intermediate results is accompanied by the declaration of extra signal values, which are often referred to as ***intermediate signals***.
   - The intermediate signals must be declared within the body of the architecture because they have no link to the outside world and thus do not appear in the entity declaration.

```vhdl
-- Library
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_ckt_f3 IS
  PORT(
      L, M, N: IN STD_LOGIC;
      F3: OUT STD_LOIGIC
      );
END my_ckt_f3;
  
-- Architecture
ARCHITECTURE f3_1 OF my_ckt_f3 IS
  SIGNAL A1, A2: STD_LOGIC; -- intermediate signals
  
  BEGIN
    A1 <= ((NOT L) AND (NOT M) AND N);
    A2 <= L AND M;
    F3 <= A1 OR A2;
  END f3_1;
```
## 4.4 Conditional Signal Assignment *when*
 - Concurrent signal assignment statements, seen before, associate one target with one expression
 - The term `conditional signal assignment` is used to describe statements that have ***only one target*** but can have ***more than one associated expression***.
 - Each of the expressions is associated with a ***certain condition***.
    - The individual conditions are evaluated `sequentially` in the conditional signal statement until the first condition that evaluates as true.
    - In this case, the associated expression is evaluated and assigned to the target.
    - Only one assignment is applied per assignment statement.\
  &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/Z0WzCkYxT7En7qz9NRgY-xzNGxOGs52Pg0HMzPjOF-XTihePGJpJrrZqgtdyOtnAgOm4QRQwcOAP)
### Example 3
> Write the VHDL code to implement the function expressed in expressed in Example 2. Use only conditional signal assignment statements in your VHDL code.
 - The solution uses relational operations. There are actually six different relational operators available in VHDL. Two of the more common relational operators are the `"="` and `"/="` relational operators which are the `"is equal to"` and `"is not equal to"` operators, respectively.
#### Code
```vhdl
-- Architecture 
ARCHITECTURE f3_3 OF my_ckt_f3 IS
  BEGIN
    F3 <= '1' WHEN (L = '0' AND M = '0' AND N = '1') ELSE
          '1' WHEN (L = '1' AND M = '1') ELSE
          '0'; 
  END f3_3;
```
### Example 4
> Write the VHDL code that implements a ***4:1 MUX*** using a single conditional signal assignment statement. The inputs to the MUX are data inputs `D3`, `D2`, `D1`, `D0` and a `two-input control bus SEL`. The single output is `MX_OUT`.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/rSfIp38YpiIcuNIzaphgBEQE3YO49PWDTjpT7QyC1P4LvBy1_KqIb0VNjWxkC8Ov96UTVIjqjRTe)\
&nbsp;
#### Code
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_4t1_mux IS
  PORT(
      D3, D2, D1, D0: IN STD_LOGIC;
      SEL: IN STD_LOGIC_VECTOR(1 DOWNTO 0);
      MAX_OUT: OUT STD_LOGIC
      );
END my_4t1_mux;
  
-- Architecture 
ARCHITECTURE mux4t1 OF my_4t1_mux IS
  BEGIN
    MAX_OUT <= D3 WHEN (SEL = "11") ELSE
               D2 WHEN (SEL = "10") ELSE
               D1 WHEN (SEL = "01") ELSE
               D0 WHEN (SEL = "00") ELSE
               '0';
  END mux4t1;
```

#### Notes
 - The solution looks somewhat efficient compared to the amount of logic that would have been required if CSA statements were used. The VHDL code looks good and is pleasing to the eye, qualities required for readability.
 - The "=" relational operator is used with a bundle. ***Single quotes*** are used to describe values of ***individual signals*** while ***double quotes*** are used to describe values associated with ***multiple signals***, or bundles.
 - In order to access individual signals within a bundle, a special syntax is used --> SEL(1) OR SEL(0).\
&nbsp;
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_4t1_mux IS
  PORT(
      D3, D2, D1, D0: IN STD_LOGIC;
      SEL: IN STD_LOGIC_VECTOR(1 DOWNTO 0);
      MAX_OUT: OUT STD_LOGIC
      );
END my_4t1_mux;
  
-- Architecture 
ARCHITECTURE mux4t1 OF my_4t1_mux IS
  BEGIN
    MAX_OUT <= D3 WHEN (SEL(1) = '1' AND SEL(0) = '1') ELSE
               D2 WHEN (SEL(1) = '1' AND SEL(0) = '0') ELSE
               D1 WHEN (SEL(1) = '0' AND SEL(0) = '1') ELSE
               D0 WHEN (SEL(1) = '0' AND SEL(0) = '0') ELSE
               '0';
  END mux4t1;
```

## 4.5 Selected Signal Assignment *with select*
- As with `conditional signal assignment statement`, `selected signal assignment statement` only have *one assignment operator*.
- Selected signal assignment statements differ from conditional signal assignment statements in that assignments are based upon the evaluation of one expression.\
&nbsp;
### Example 5
> Write VHDL code to implement the function expressed by the following logic equation: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F3&space;=&space;\overline{L}.\overline{M}.N&space;&plus;&space;L.M" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F3&space;=&space;\overline{L}.\overline{M}.N&space;&plus;&space;L.M" title="\large F3 = \overline{L}.\overline{M}.N + L.M" /></a>.

> Use only selected signal assignment statements in your VHDL code.
 - One thing to notice is the use of when others clause as the final entry in the selected signal assignment statement.
 - In reality , the middle clause '0' when '0' could be removed from the solution without changing the meaning of the statement.
 - In general, it is considered good VHDL programming practice to include all the expected cases in the selected signal assignment statement followed by the when others clause.
#### Code
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;


-- Entity
ENTITY my_ctk_f3 IS
  PORT(
      L, M, N: IN STD_LOGIC;
      F3: OUT STD_LOGIC
      );
END my_ctk_f3;
  
-- Architecture
ARCHITECTURE f3_4 OF my_ctk_f3 IS
  BEGIN
    WITH ((L = '0' AND M = '0' AND N = '1') OR (L = '1' AND M = '1')) SELECT
    F3 <= '1' WHEN '1',
          '0' WHEN '0',
          '0' WHEN OTHERS;
  END f3_4;
```
### Example 6
> Write the VHDL code that implements a 4:1 MUX using a single selected signal assignment statement.

> The inputs to the MUX are data inputs `D0`, `D1`,`D2`,`D3`, and a two-input control bus `SEL`. The single output is `MX_OUT`.

#### Code
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;


-- Entity
ENTITY my_4t1_mux IS
  PORT(
      D0, D1, D2, D3: IN STD_LOGIC;
      SEL: IN STD_LOGIC_VECTOR(1 DOWNTO 0);
      MX_OUT: OUT STD_LOGIC
      );
END my_4t1_mux;
  
-- Architecture
ARCHITECTURE mux4t1_2 OF my_4t1_mux IS
  BEGIN
    WITH SEL SELECT
    MX_OUT <= D0 WHEN "00",
              D1 WHEN "01",
              D2 WHEN "10",
              D3 WHEN "11",
              '0' WHEN OTHERS;
  END mux4t1_2;	
```
### Example 7
> Write the VHDL code that implements the following circuit.

> The circuit contains an input bundle of `four signals` and an output bundle of `three signals`.

> The input bundle, `D_IN`, represents a 4-bit binary number.

> The output bundle, `SZ_OUT`, is used to indicate the magnitude of the 4-bit binary input number.

> The relationship between the input and output is shown in the table below.

![enter image description here](https://lh3.googleusercontent.com/5GbL2gAmF8VhuCkvBWBTdDmHFtFSxD1hdfpumUX8dWHcXfUQrTSk_UFXtHp9B2DJR7mpIVK2bZUH)
 - The only comment for the solution of Exercise 7 is that the ***vertical bar*** is used as `selection character` in the choices section of the selected signal assignment statement. This increases the `readability` of the code as do the similar constructs in algorithmic programming languages.
> Use a selected signal assignment statement in the solution.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/MHZ2o5wRj0dIVDchboRpBSRb8ODEEWpXYKqMdb8SCYrU8PTfwk1oI8mE_WvK-ilYfGeiXigAakkh)

#### Code
```vhdl
-- Library decalration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_sz_ckt IS
  PORT(
      D_IN: IN STD_LOGIC_VECTOR(3 DOWNTO 0);
      SZ_OUT: OUT STD_LOGIC_VECTOR(2 DOWNTO 0)
      );
END my_sz_ckt;
  
-- Architecture
ARCHITECTURE spec_dec OF my_sz_ckt IS 
  BEGIN
    WITH D_IN SELECT
    SZ_OUT <= "100" WHEN "0000"|"0001"|"0010"|"0011",
              "010" WHEN "0100"|"0101"|"0110"|"0111"|"1000"|"1001",
              "001" WHEN "1010"|"1011"|"1100"|"1101"|"1110"|"1111",
              "000" WHEN OTHERS;
  END spec_dec;
```
### Example 8
> Write VHDL code to implement the function expressed by the following logic equation: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F3&space;=&space;\overline{L}.\overline{M}.N&space;&plus;&space;L.M" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F3&space;=&space;\overline{L}.\overline{M}.N&space;&plus;&space;L.M" title="\large F3 = \overline{L}.\overline{M}.N + L.M" /></a>.

 - The equivalent expression for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F3(L,&space;M,&space;N)&space;=&space;\overline{L}.\overline{M}.N&space;&plus;&space;L.M" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F3(L,&space;M,&space;N)&space;=&space;\overline{L}.\overline{M}.N&space;&plus;&space;L.M" title="\large F3(L, M, N) = \overline{L}.\overline{M}.N + L.M" /></a> and its karnaugh map are show below.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/xMf3qC_ujEe1hmlQ77LFQBJvPLxd0O2VgmCUec5_JU2WgGoLBzzaZ1qiUyoMphZXPfz1wt-muaKw)

#### Code
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEE.std_numeric.all;


-- Entity
ENTITY my_ckt_f3 IS
  PORT(
      L, M, N: IN STD_LOGIC;
      F3: OUT STD_LOGIC
      );
END my_ckt_f3;
  
-- Architecture
ARCHITECTURE f3_8 OF my_ckt_f3 IS
  SIGNAL t_signal: STD_LOGIC_VECTOR(2 DOWNTO 0);

  BEGIN
    t_signal <= (L & M & N);
    WITH (t_signal) SELECT
    F3 <= '1' WHEN "001"|"110"|"111",
          '0' WHEN OTHERS;
  END f3_8;
```

## 4.6 PROCESS statement
 - The process statement is a tool that you can use any time you want to execute a certain number of instructions in a sequential manner (one instruction after the other, from top to bottom).
 - The process statement in itself is a concurrent statement and therefore will be executed together with the other concurrent statements in the body of the architecture it is in.