# Chapter 9 - Structural Modeling in VHDL
## 9.1 VHDL Modularity with Components
> The main tool for modularity in higher-level languages such as C is the function.

> In other computer languages, similar modularity is accomplished through the use of **methods**, **procedures** and **subroutines**.

 - The approach used in C is to
    1. Name the function interface you plan on writing (the function declaration).
    2. Code what the function will do (the function body).
    3. Let the program know it exists and is available to be called (the prototype).
    4. Call the function from the main portion of the code.
> In VHDL modularity is achieved via the use of **packages**, **components** and **functions**.
  - The approach to use a component in VHDL:
     - Name the module you plan to describe (the entity).
     - Describe what the module will do (the architecture).
     - Let the program know the module exists and can be used (component declaration).
     - Use the module in your code (component instantiation, or mapping).\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/3H9_IKGP1l-khmrCXyRYb8VNDBif0tnwHXr5OMF3HqITo_1wYD2bZbUWIBA_mATEBaJwbEsVBI-L)

### Example 22
> Design a `3-bit comparator` using a VHDL `structural modeling`.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/_RztnDCtk4__NAUhboEqjL3CpisoRetgOSXfdZBMkxxRI__DZAq28LvYjZM77036MQOj1qy2cvOb)

#### Gate Implementation
![enter image description here](https://lh3.googleusercontent.com/HIwsaPiKfdKM-ZJoYeylJN0FJGxWa7EOmNu-g4sYqvNtKl7QkJUSlGMb9uEh3mOJxUOacMqtNaEl)

#### Code
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

----------------------------------
-- Description of XNOR function --
----------------------------------
ENTITY big_xnor IS
  PORT(
    A, B: IN STD_LOGIC;
    F: OUT STD_LOGIC
      );
END big_xnor;
  
  
ARCHITECTURE ckt1 OF big_xnor IS
  BEGIN
    F <= NOT ((A AND (NOT B)) OR ((NOT A) AND B));   
  END ckt1;   
  
-----------------------------------------
-- Description of 3-input AND function --
-----------------------------------------

ENTITY big_and3 IS
  PORT(
    A, B, C: IN STD_LOGIC;
    F: OUT STD_LOGIC
      );
END big_and3;

ARCHITECTURE ckt2 OF big_and3 IS
  BEGIN
    F <= (A AND B AND C);    
  END ckt2;  
```
#### Notes
 - The **dashed line** represents the `boundary` of the `top-level VHDL entity`.
   - Therefore signals that cross this boundary must appear in the entity declaration for this implementation.
  - Each of the **internal signals** is given a name.
    - In this case, internal signals are defined to be signals that do not cross the dashed entity boundary.
    - This is a requirement for VHDL structural implementations as these signals must be assigned to **various sub-modules** in the interior design.
 - We only need to provide one definition of the XNOR gate despite the fact that actually three are shown in the diagram.
   - The modular VHDL approach allows us to reuse circuit definitions and we take advantage of this feature.

#### Steps
- These steps assume that the entity declarations for the interior modules already exists.
- **Step 1:** Generate the top-level entity declaration.
- **Step 2:** Declare the lower-level design units used in design.
- **Step 3:** Declare required internal signals used to connect the design units.
- **Step 4:** Instantiate the design units.

#### Step 1
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

-----------------------------------------------
-- Interface description of 3-bit comparator --
-----------------------------------------------
ENTITY my_compare IS
  PORT(
    A_IN: IN STD_LOGIC_VECTOR(2 DOWNTO 0);
    B_IN: IN STD_LOGIC_VECTOR(2 DOWNTO 0);
    EQ_OUT: OUT STD_LOGIC
       );
END my_compare; 
```
#### Step 2
- The next step is to declare the design units that are used in the circuit.
- In VHDL lingo, **declaration** refers to the act of making a particular design unit **`available for use`** in a particular design.
- For our design, we need to declare **two** separate design units: the XNOR gate and a 3-input AND gate.\
&nbsp;
- A component declaration can be viewed as a `modification` of the associated entity declaration.
 - The difference is that the word **entity** is replaced with the word **component** and the word component must also be followed by the word **end component** to terminate the declaration.\
&nbsp;
 - The resulting component declaration is placed in the architecture declaration:
   - After the architecture line.
   - Before the begin line.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/xPAtFpiNcb6m52KkEUggQwiTIvfadASPAB1HcrHviqs4fL58KOCSepAsTyXxzVzE6mIu-xBRTjVO)

#### Step 4
- The final step is to (1) create **instances** of the **required modules** and (2) map the instances of the various components in the architecture body.
- The process of mapping provides the interface requirements for the individual components in the design.
- This mapping step associates **external connections from each of the components** to **signals in the next step upwards in the design hierarchy**.
   - Each of the signals associated with individual components maps to either an internal or external signal in the higher-level design.
 - Each of the individual mappings includes a `unique name` for the particular instance as well.
 - The actual mapping information follows the VHDL key words of **port map** as well as the **name of the entity**.

#### Final Code
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

----------------------------------
-- Description of XNOR function --
----------------------------------

ENTITY big_xnor IS
  PORT(
    A, B: IN STD_LOGIC;
    F: OUT STD_LOGIC
      );
END big_xnor;
  
ARCHITECTURE ckt1 OF big_xnor IS
  BEGIN
    F <= (A AND (NOT B)) OR ((NOT A) AND B);
  END ckt1;  
--------------------------------------------------------------------
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

-----------------------------------------
-- Description of 3-input AND function --
-----------------------------------------

ENTITY big_and3 IS
  PORT(
    A, B, C: IN STD_LOGIC;
    F: OUT STD_LOGIC
      );
END big_and3;
  
ARCHITECTURE ckt2 OF big_and3 IS
  BEGIN
    F <= (A AND B AND C);
  END ckt2;
  
--------------------------------------------------------------------
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY my_compare IS
  PORT(
    A_IN: IN STD_LOGIC_VECTOR(2 DOWNTO 0);
    B_IN: IN STD_LOGIC_VECTOR(2 DOWNTO 0);
    EQ_OUT: OUT STD_LOGIC
      );
END my_compare;
  
ARCHITECTURE ckt1 OF my_compare IS
  	COMPONENT big_xnor IS
  		PORT(
          A, B: IN STD_LOGIC;
          F: OUT STD_LOGIC
            );
    END COMPONENT;
  
    COMPONENT big_and3 IS
        PORT(
          A, B, C: IN STD_LOGIC;
          F: OUT STD_LOGIC
            );
     END COMPONENT;
   
    SIGNAL p1_out, p2_out, p3_out: STD_LOGIC;
  
 BEGIN
   x1: PORT MAP big_xnor (A => A_IN(2), 
                          B => B_IN(2),
                          F => p1_out);
   x2: PORT MAP big_xnor (A => A_IN(1),
                          B => B_IN(1),
                          F => p2_out);
   x3: PORT MAP big_xnor (A => A_IN(0),
                          B => B_IN(1),
                          F => p3_out);
   a1: PORT MAP big_and3 (A => p1_out,
                          B => p2_out,
                          C => p3_out,
                          F => EQ_OUT);
 END ckt1;  
```
