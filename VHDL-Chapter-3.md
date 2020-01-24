# Chapter 11 - VHDL Design Units
 - The **"Black Box"** approach to any type of design implies a `hierarchical structure` in which varying amounts of detail are available at each of the different levels of the hierarchy.
 - In the **"Black Box"** approach, `units of action` which share a similar purpose are grouped together and abstracted to a higher level.
 - Once this is done, the module is referred to by its inherently more simple black-box representation rather than by the details of the circuitry that actually performs that functionality.
#### Advantages
1. It simplifies the design from a system standpoint.
  - Examining a circuit diagram containing appropriately named black boxes is much more understandable than staring at a circuit containing a countless number of logic gates.
2. The black-box approach allows for the reuse of previously written code.

 - In VHDL, the black box is referred to as `Entity`.
 - The stuff that goes inside is referred to as `Architecture`.

## 3.1 Entity
 - The VHDL entity construct provides a method to abstract the functionality of a circuit description to a higher level.
 - It provides a simple `wrapper` for the `lower-level circuitry`.
 - This `wrapper` effectively describes how the `black box` `interfaces with the outside world`.
 - Since VHDL describes `digital circuits`, the entity simply lists the `various inputs and outputs` of the `underlying circuitry`.

```VHDL
ENTITY my_entity IS
	PORT(
		port_name_1: IN STD_LOGIC;
		port_name_2: OUT STD_LOGIC;
		port_name_3: INOUT STD_LOGIC
            );
```
#### Example
##### Black Box
![enter image description here](https://lh3.googleusercontent.com/MFe5FPwUohrzcwWL4B7ZE29BkYZeFxh-M2OzG2VLgSu9-8dcG68RGe7xYkmIrTlP2iQOqO4tBNf_)\
&nbsp;
##### Code
```vhdl
----------------------------
-- interface description  --
-- of killer_ckt          --
ENTITY killer_ckt IS 
	PORT(
		life_in1: IN STD_LOGIC;
		life_in2: IN STD_LOGIC;
		ctrl_a, ctrl_b: IN STD_LOGIC;
		kill_a: OUT STD_LOGIC;
		kill_b, kill_c: OUT STD_LOGIC
		);
END killer_ckt;
```
 - The VHDL `compiler` allows several port names to be included on a `single line`. Port names are separated by `commas`. Always strive for `readability`.
 - Port names are somewhat `lined-up` in a feeble attempt to increase `readabiliy`.\
 &nbsp;
  - Most of the more meaningful circuits that you will be designing, analyzing and testing have many similar and closely related inputs and outputs.
  - These are commonly referred to as "bus signals" in computer lingo.\
  &nbsp;
  - Bus lines are made of more than one signal that differ in name by only a ***numeric character***.
  - In other words, each separate signal in the bus name contains the bus name plus a number to separate it from other signals.
  - Individual bus signals are referred to as ***elements*** of the bus.\
 &nbsp;
  - Buses are often used in digital circuits.
  - The word bus also refers to established data transfer protocols.
  - To `disambiguate` the word bus, we will be using ***bundle*** to refer to refer to a `set of similar signals` and ***bus*** to refer to a `protocol`.

#### Bundle
 - All that is needed is a new `data type` and a `special notation` to indicate when a signal is a bundle or not.
 - There are two ways to describe the signals in a bundle.
    - These two methods are shown in the arguments lists that follow the data type declaration.
    - The signals in a bundle can be listed in one of two orders which are specified by the **to** and **downto** keywords.
    - If you want the `most significant bit` of your bundle to be the `first bit` on the `left` you use the **downto** keywords.
    - If you want the `most significant bit` of your bundle to be the `first bit` on the `right` you use the **to** keyword.
 - The slash across the signal line indicates that the signal is a bundle and the associated number specifies the number of signals in the bundles.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/PfDk18gROwVKeOpAQS6RY02mQZth7t9CZL9eINRkq27oVZV-rMkqLi0YZb-nLAltZD1aZAMBHpns)

```vhdl
------------------------------------------------------------------
-- Unlike the other examples, this is actually an interface     --
-- for a MUX that selects one of four bus lines for the output. --
------------------------------------------------------------------
ENTITY mux4 IS
PORT(
	a_data: IN STD_LOGIC_VECTOR(0 TO 7);
	b_data: IN STD_LOGIC_VECTOR(0 TO 7);
	c_data: IN STD_LOGIC_VECTOR(0 TO 7);
	d_data: IN STD_LOGIC_VECTOR(0 TO 7);
	sel1, sel0: IN STD_LOGIC;
	data_out: OUT STD_LOGIC_VECTOR(0 TO 7)
	);
END mux4;
```
## 3.2 VHDL packages
 - Once these packages are included, you will have access to a very large set of: 
   - Several data types.
   - Overloaded operators.
   - Various conversion functions.
   - Math functions, and so on.\
 &nbsp;
 ```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY my_ent IS
PORT(
		A,B,C: IN STD_LOGIC;
		F: OUT STD_LOGIC
		);
END my_ent;

-- Architecture
ARCHITECTURE my_arch OF my_ent IS
	SIGNAL v1,v2: STD_LOGIC_VECTOR(3 DOWNTO 0);
	SIGNAL u1: UNSIGNED(3 DOWN TO 0);
	SIGNAL i1: INTEGER;

	BEGIN
			u1 <= "1101";
			i1 <= 13;
			v1 <= STD_LOGIC_VECTOR(u1);
			v2 <= STD_LOGIC_VECTOR(TO_UNSIGNED(i1, v2'length));	 
-- "4" could be used instead of "v2'length", 
-- but the "length" attribute makes life easier if you want to change the size of v2.  
			F <= NOT(A AND B AND C);
	END my_arch;
```

## Architecture
 - The architecture describes what the circuit actually does.
 - In other words, the VHDL architecture describes the `internal implementation` of the associated entity.\
 &nbsp;
  - There can be any number of equivalent of architectures describing a single entity.
  - As you will eventually discover, the VHDL coding style used inside the architecture body has a significant effect on the way the circuit is synthesized (how the circuit will be implemented inside an actual silicon device).
  - This gives the VHDL programmer the flexibility of designing systems with `specific positive or negative features` such as `(1) particular physical size (measuring the number of needed basic digital elements)` or `(2) operational speed`.\
 &nbsp;
  - For various reasons, such as `facilitating code re-usability and connectibility`, an architecture can be modeled in different ways .
  - An architecture can be written by means of three modeling techniques plus any combination of these three.
     - ***Data flow model***.
     - ***Behavioral model***.
     - ***Structural model***.
     - ***Hybrid model***.
## 3.4 Signal and Variable Assignments
 - Before using any signal or variable, it is mandatory to declare them.
 - Signals are declared at the top of the architecture body before the keyword `begin`.
 - Variables must be declared inside the process construct and are local.
 - When you want to assign a new value to an object of type signal you use the operator `<=`.
 - Alternatively, when you want to assign a new value to an object of type variable you will use the operator `:=`.

```vhdl
-- Library declaration
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.std_numeric.all;

-- Entity
ENTITY circuit1 IS 
  PORT(
      A,B,C: IN STD_LOGIC;
      F,G: OUT STD_LOGIC
      );
END circuit1;
  
-- Architecture
ARCHITECTURE circuit1_arc OF circuit1 IS
  SIGNAL sig_1: STD_LOGIC;

  BEGIN
    PROCESS(A,B,C) 
    	VARIABLE var_1: INTEGER;

		BEGIN
          F <= NOT (A AND B AND C);
		  sig_1 <= A;
		  var_1 := 34;

		END PROCESS;
 
	G <= NOT(A AND B);

  END circuit1_arc;
```