# Chapter 5 - Standard Models in VHDL Architectures
## 5.1 Data-flow Style Architecture
 - A data-flow style architecture specifies a circuit as a `concurrent representation` of the `flow of data` `through the circuit`.
 - In the data-flow approach, circuits are described by showing the input and output relationships between the various ***built-in components*** of the VHDL language.
    - The built-in components of VHDL include operators such as AND, OR, XOR,ETC.
    - The three forms of concurrent statements we have talked about untill now (concurrent signal assignment, conditional signal assignment, selected signal assignment) are all statements that are found in data-flow style architectures.
 - To put this in other words, if you have a working knowledge of digital logic, it is fairly straightforward to imagine the `underlying circuitry` in terms of `standard logic gates`.

### Advantages
 - It is good that you can see the flow of data in the circuit by examining the VHDL code.
 - The data-flow models also allow you to make an intelligent guess as to how the actual logic will appear when you decide to synthesize the circuit.
 - Data-flow modeling works fine for **small** and **relatively simple** circuits.
 - But as circuits become **more complicated**, it is often advantageous to switch to behavioral style models.

## 5.2 Behavioral Style Architecture
 - In comparison to the data flow style architecture, the behavioral style architecture provides `no details` as to how the design is implemented in actual hardware.
 - VHDL code written in a behavioral style does not necessarily reflect how the `circuit is implemented when it is synthesized`.
 - Instead, the behavioral style models how the `circuit outputs will react to the circuit inputs`.
 - In other words, data-flow modeling describes how the circuit **should look like in terms of logic gates** whereas behavioral modeling describes how the circuit **should behave**.
 - The heart of the behavioral style is the *process statement*.

## 5.3 Process statement 
 - The process statement itself is a concurrent statement identified by its `(1) label`, `(2) sensitivity list`, `(3) declaration area`, `(4) begin-end area containing instructions executed sequentially`.
 - The process label is *optional* but should always be included to promote the self-description of your VHDL code.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/sLzmCAYfUSZukQoAi5jWqknX_L90P1L8wfOeNJOU_JYQMgAWK7dl5voFaA_lgJNmQZIq479BzhtW)

- In ***concurrent signal assignment statements***, every time there is a change in any of the `signals listed on the right hand-side of the signal assignment operator`, the signal on the left-hand side of the signal assignment operator is `re-evaluated`.
- In ***process statement***, every time there is a change in `signals in the sensitivity list`, all of the sequential statements in the process are `re-evaluated`.
##### Behavioral Architecture vs Data-flow architecture
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_xor IS
  PORT(
      A, B: IN STD_LOGIC;
      F: OUT STD_LOGIC
      );
END my_xor;
  
-- Architecture (dataflow)
ARCHITECTURE dataflow OF my_xor IS
  BEGIN
    F <= A XOR B;
  END dataflow;
  
-- Architecture (behavioral)
ARCHITECTURE behavioral OF my_xor IS
  BEGIN
    xor_proc: PROCESS(A, B) IS
       BEGIN
         F <= A XOR B;
       END PROCESS xor_proc;
  END behavioral;
```

## 5.4 Sequential Statements
 - Within a process, the execution of the sequential statements is **`initiated`** when a change in the signals contained in the process sensitivity list occurs.\
 &nbsp;
  - You should strive to keep your process statements simple.
  - Divide up your intended functionality into `several process statements` that `communicate with each other` rather than *one giant, complicated, bizarre process statement*.\
  &nbsp;
   - There are three types of sequential statements:
     - The **signal assignment statement** --> `<=` which has an analogue in the data-flow model.
     - The **if statement**.
     - The **case statement**.
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_system IS
  PORT(
      A, B, C: IN STD_LOGIC;
      F, Q: OUT STD_LOGIC
      );
END my_system;
  
-- Architecture 
ARCHITECTURE behav OF my_system IS
  SIGNAL A1: STD_LOGIC;
  
  BEGIN
    some_proc: PROCESS(A, B, C) IS
      VARIABLE x, y: INTEGER;
    
      BEGIN
        x:= 74;
	y:= 67;
        A1 <= A AND B AND C;
        IF (x>y) THEN
          F <= A1 OR B;
        END IF;
                
      END PROCESS some_proc;  
    
    Q <= NOT A;      
    
  END behav;  
```
### 5.4.2 if statement
 - The if statement is used to create a `branch` in the `execution flow` of the sequential circuits.
 - Depending on the conditions listed in the body of the *if* statement, either the instructions associated with `one or none of the branches` is `executed` when the *if* statement is `processed`.
 - The VHDL *if* statement is the *`sequential equivalent`* to the VHDL `conditional signal assignment statement`.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/ZBrrDXRGiFkcZ1pEmYJvvw_84HWSMX8hWdpDR1jgyQDVHxICDjQucmFph-SiiSlzB4CHCfIkZdy7)
#### Notes about the Syntax
 - The ***parentheses*** placed around the condition expressions are ***optional***. They should be included in most cases to increase the readability of the VHDL source code.
 - Each *if-type* statement contains an associated *then* keyword. The final *else* clause does not have the *then* keyword associated with it.
 - The final *else* clause is ***optional*** .

### Example 9
> Write some VHDL code using an if statement that implements the following logic function: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F_{OUT}(A,&space;B,&space;C)&space;=&space;A.\overline{B}.\overline{C}&space;&plus;&space;B.C" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F_{OUT}(A,&space;B,&space;C)&space;=&space;A.\overline{B}.\overline{C}&space;&plus;&space;B.C" title="\large F_{OUT}(A, B, C) = A.\overline{B}.\overline{C} + B.C" /></a>.

#### Code
```vhdl
-- Entity
ENTITY my_ex IS 
  PORT(
      A, B, C: IN STD_LOGIC;
      F_OUT: OUT STD_LOGIC
      );
END my_ex;

-- Architecture
ARCHITECTURE silly_example OF my_ex IS
  BEGIN
    proc1: PROCESS(A, B, C)
  		BEGIN
          IF(A = '1' AND B = '0' AND C = '0') THEN
            F_OUT <= '1';
          ELSIF(B = '1' AND C = '1') THEN
            F_OUT <= '1';
          ELSE
            F_OUT <= '0';
          END IF;
        END PROCESS proc1;  
 END silly_example; 
            
-- Architecture 
ARCHITECTURE bad_example OF my_ex IS
  BEGIN
    proc1: PROCESS(A, B, C) 
  		BEGIN
          IF((A = '1' AND B = '0' AND C = '0') OR (A = '1' AND B = '1')) THEN
            F <= '1';
          ELSE
            F <= '0';
          END IF;
        END PROCESS proc1;  
    
  END bad_example;   
```

### Example 10
> Write some VHDL code that implements the 8:1 MUX shown below.

> Use an if statement in your implementation.

##### Black Box
![enter image description here](https://lh3.googleusercontent.com/TiCSR2ZqQjfoxeb_OVBGi-080FV-UFnmfyZhwGHVwqSKhk3R8a5afk_rJW1tbS2WxJbZeOMI1_OG)

#### Code
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY mux_8t1 IS
  PORT(
      Data_in: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
      SEL: IN STD_LOGIC(2 DOWNTO 0);
      F_CTRL: OUT STD_LOGIC
      );
END mux_8t1;
  
-- Architecture
ARCHITECTURE mux_8t1_arc OF mux_8t1 IS
  BEGIN
    my_mux: PROCESS(Data_in, SEL) 
  	  BEGIN
          IF (SEL = "111") THEN 
            F_CTRL <= Data_in(7);
          ELSIF(SEL = "110") THEN 
            F_CTRL <= Data_in(6);
          ELSIF(SEL = "101") THEN
            F_CTRL <= Data_in(5);
          ELSIF(SEL = "100") THEN
            F_CTRL <= Data_in(4);
          ELSIF(SEL = "011") THEN
            F_CTRL <= Data_in(3);
          ELSIF(SEL = "010") THEN
            F_CTRL <= Data_in(2);
          ELSIF(SEL = "001") THEN
            F_CTRL <= Data_in(1);
          ELSIF(SEL = "000") THEN
            F_CTRL <= Data_in(0);
          ELSE 
            F_CTRL <= '0';
          END IF;
     END PROCESS my_mux;  
  END mux_8t1_arc;  
```

### Example 11
> Write some VHDL code that implements the 8:1 MUX shown here. 

> Use as many if statements as you deem necessary to implement your design.

> In the black-box diagram, the CE input is a `chip enable`.

> When CE = '1', the output acts like the MUX of Example 10.

> When CE = '0', the output of the MUX is '0'.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/OG0XwvqFuRsbtw64poHVoEKem5h2HD2QJ7-Hh6lLQX5261s27k9ZLgxz-QUPTZo32cyZYafBV1EA)

#### Code
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numberic.all;

-- Entity
ENTITY mux_8to1_ce IS
  PORT(
      Data_in: IN STD_LOGIC_VECTOR(7 DOWN TO 0);
      SEL: IN STD_LOGIC_VECTOR(2 DOWNTO 0);
      CE: IN STD_LOGIC;
      F_CTRL: OUT STD_LOGIC
      );
END mux_8to1_ce;

-- Architecture 
ARCHITECTURE mux_8to_ce_arc OF mux_8to1_ce IS
  BEGIN
    my_mux: PROCESS(Data_in, SEL, F_CTRL) 
  		BEGIN
          IF(CE = '0') THEN
            F_CTRL <= '0';
          ELSE 
            IF(SEL = "111") THEN
              F_CTRL <= Data_in(7);
            ELSIF(SEL = "110") THEN 
              F_CTRL <= Data_in(6);
            ELSIF(SEL = "101") THEN
              F_CTRL <= Data_in(5);
            ELSIF(SEL = "100") THEN
              F_CTRL <= Data_in(4);
            ELSIF(SEL = "011") THEN
              F_CTRL <= Data_in(3);
            ELSIF(SEL = "010") THEN
              F_CTRL <= Data_in(2);
            ELSIF(SEL = "001") THEN
              F_CTRL <= Data_in(1);
            ELSIF(SEL = "000") THEN
              F_CTRL <= Data_in(0);
            ELSE
              F_CTRL <= '0';
            END IF;
          END IF;
          
        END PROCESS my_mux;  
    
  END mux_8to1_ce_arc;  
```

### 5.4.2 case statement
 - The resulting choice is made depending the value of the `single control expression`.
 - Only one set of sequential statements is executed for each execution of the case statement.
 - The statements executed are determined by the first when branch to evaluate to as true.
 - The case statement is the sequential equivalent of the VHDL `selected signal assignment statement`.
 - The when others is ***not required*** but should be used as good programming practice.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/2Llwa4VKV6Z892KV9TAr0cgyh9WXhPAN1tZmqzNQqGVkA991WrowfHAe7rWGJwK1Ombb9As9lOm3)

### Example 12
> Write some VHDL code that implements the following function using the *case* statement: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;F_{OUT}(A,&space;B,&space;C)&space;=&space;A.\overline{B}.\overline{C}&space;&plus;&space;B.C" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;F_{OUT}(A,&space;B,&space;C)&space;=&space;A.\overline{B}.\overline{C}&space;&plus;&space;B.C" title="\large F_{OUT}(A, B, C) = A.\overline{B}.\overline{C} + B.C" /></a>.

> The first part of the solution requires that we list the function as a sum of minterms.

> This is done by multiplying the `non-minterm product` given in the example by `1`.

> In this case, 1 is equivalent to <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(A&space;&plus;&space;\overline{A})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(A&space;&plus;&space;\overline{A})" title="\large (A + \overline{A})" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/DyNcK-DwllM449IyxZILNIcFYMgvyxSSXJI7ZQR2GkFtwxCbeM4BCJfoumArkdT6Sel1TQ5ii6_T)
 - Another similar approach to Example 12 is to use the ***don't care*** std_logic value feature built into VHDL.
 - One possible drawback of using a don't care is in your VHDL code is that some `synthesizers` and some `simulators` do not handle it very well.
#### Code
```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_example IS
  PORT(
      A, B, C: IN STD_LOGIC;
      F_OUT: OUT STD_LOGIC
      );
END my_example;
  
-- Architecture without don't care
ARCHITECTURE my_soln_example OF my_example IS
  SIGNAL ABC: STD_LOGIC_VECTOR(2 DOWNTO 0);

  BEGIN
    ABC <= (A & B & C);
    my_proc: PROCESS(A, B, C)
      BEGIN
        CASE(ABC) IS
          WHEN "100" => F_OUT <= '1';
          WHEN "111" => F_OUT <= '1';
          WHEN "011" => F_OUT <= '1';
          WHEN OTHERS => F_OUT <= '0';
        END CASE;
      END PROCESS my_proc;  
    
  END my_soln_example;  
          
-- Architecture with don't care
ARCHITECTURE my_soln_example2 OF my_example IS
  SIGNAL ABC: STD_LOGIC_VECTOR(2 DOWN TO 0);
  
  BEGIN
    ABC <= (A & B & C);
    my_proc: PROCESS(A, B, C)
      BEGIN
        CASE(ABC) IS
          WHEN "100" => F_OUT <= '1';
          WHEN "-11" => F_OUT <= '1';
          WHEN OTHERS => F_OUT <= '0';
        END CASE;
      END PROCESS my_process;  
  END my_soln_example2;  
```
### Example 13
> Write some VHDL code that implements the `8:1 MUX` shown below.

> Use a `case statement` in your design.

> In the black-box diagram shown below, the CE input is a **chip enable**.

> When CE = '1', the output acts like the MUX of example 10.

> When CE = '0', the output of the MUX is '0'.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/OG0XwvqFuRsbtw64poHVoEKem5h2HD2QJ7-Hh6lLQX5261s27k9ZLgxz-QUPTZo32cyZYafBV1EA)

#### Code
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

ENTITY mux_8to1_ce IS 
  PORT(
    Data_in: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
    SEL: IN STD_LOGIC_VECTOR(2 DOWNTO 0);
    CE: IN STD_LOGIC;
    F_CTRL: OUT STD_LOGIC
      );
END mux_8to1_ce;  
  
  
ARCHITECTURE my_case_ex OF mux_8to1_ce IS
  BEGIN
    my_mux: PROCESS(Data_in, SEL, CE) IS
  	       BEGIN
             IF(CE = '1') THEN 
               CASE(SEL) IS
                 WHEN "111" => F_CTRL <= Data_in(7);
                 WHEN "110" => F_CTRL <= Data_in(6);
                 WHEN "101" => F_CTRL <= Data_in(5);
                 WHEN "100" => F_CTRL <= Data_in(4);
                 WHEN "011" => F_CTRL <= Data_in(3);
                 WHEN "010" => F_CTRL <= Data_in(2);
			     WHEN "001" => F_CTRL <= Data_in(1);
                 WHEN "000" => F_CTRL <= Data_in(0);
		         WHEN OTHERS => F_CTRL <= '0';
               END CASE;
             
            ELSE 
              F_CTRL <= '0';
            END IF;     
           END PROCESS my_mux;  
  END my_case_ex;  
```
- One very important point in the solution to Example 13 is the fact that a **case** statement was **`embedded`** into an **if** statement.
- The technical name for this style of coding is **nesting**.
- Nesting sequential statements is `typical` in behavioral models and is used often.
- This is actually one of the features make behavioral modeling so much more powerful than data-flow modeling.
  - The reality is that conditional and selective signal assignment statements cannot be nested.