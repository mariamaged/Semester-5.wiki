# Chapter 10 - Register and Register Transfer
- A register in VHDL is simply a **vector** version of the D flip-flop in which all operations on the flip-flops occur simultaneously.
- The **"Register Transfer Level"**, or **RTL**, is a flavor of design that is primarily concerned with `how` and `when` `data` is transferred between the various registers in a digital system.
- RTL-level design is often associated with **"data-path" designs** which require the careful control and timing of the data that is being transferred between registers.

### Example 23
> Use VHDL `behavioral modeling` to design the `8-bit register` that has `synchronous` `active-high` `parallel` `load signal LD`.
#### Black Box
![enter image description here](https://lh3.googleusercontent.com/DhfE4-xcrLLv2kYFez4aj0MnYsMX_P0waBsEK3w8amjrlm2M2QCAPDnNWLaxb2Xf3CI4eCBh3s-s)
#### Code
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY reg8 IS
  PORT(
    REG_IN: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
    LD, CLK: IN STD_LOGIC;
    REG_OUT: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)
      );
END reg8;
  
ARCHITECTURE reg8 OF reg8 IS
  BEGIN
    reg: PROCESS(CLK) IS
  		BEGIN
          IF(RISING_EDGE(CLK)) THEN
            IF(LD = '1') THEN
              REG_OUT <= REG_IN;
            END IF;
          END IF;
        END PROCESS reg;  
  
  END reg8;  
```

#### Notes
 - Note that if there is an **if** statement that does not contain a corresponding **else** statement which is what generates the memory element.
 - For this example the flip-flops are considered to be D-type flip-flops.
 - The code uses a bundle signal for both the input and output. In many cases there is no need to use a bundle access operator in the VHDL model.
 - Since signals REG_IN  and LD are required to be synchronous they do not appear in the sensitivity list of the process.

### Example 24
> Use `VHDL behavioral modeling` to design the the circuit.

> Consider both the `loading signals` to be `active high`.

> Consider the circuit to be `synchronized` to the `rising edge` of the clock.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/AOs5M9c4NFYTHBIhA3u4ue6LQBD0Zi4zMGlP186V-QE-oYRWluEO3vJbsBz_l6byLBAwQuONsh7o)
#### Code
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;


ENTITY ckt_rtl IS
  PORT(
    D1_IN, D2_IN: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
    SEL, CLK: IN STD_LOGIC;
    LDA, LDB: IN STD_LOGIC;
    REG_A, REG_B: OUT STD_LOGIC_VECTOR(7 DOWNTO 0);   
      );
END ckt_rtl;
  
ARCHITECTURE rtl_behavioral OF ckt_rtl IS
  	SIGNAL s_mux_result: STD_LOGIC_VECTOR(7 DOWNTO 0);
  BEGIN
    ra: PROCESS(CLK) IS
      BEGIN
        IF(RISING_EDGE(CLK)) THEN
          IF(LDA = '1') THEN
            REG_A <= s_mux_result;
          END IF;
        END IF;
      END PROCESS ra;  
    
    rb: PROCESS(CLK) IS
       BEGIN
         IF(RISING_EDGE(CLK)) THEN
           IF(LDB = '1') THEN
             REG_B <= s_mux_result;
           END IF;
         END IF;
       END PROCESS rb;  
           
    WITH SEL SELECT
        s_mux_result <= D1_IN WHEN '0',
                        D2_IN WHEN '1',
                        (OTHERS => '0') WHEN OTHERS;
  END rtl_behavioral;  
```
#### Notes
- The circuit shown includes **two 8-bit** registers and a **2:1 MUX**.
- This is an example of a **bus-based** `data transfer` in the output of the MUX that is connected to the inputs of the the two registers.
- Each of the registers has its own **`independent`** load control input.
- The model for the 2:1 MUX uses the terminology **(others => '0')**.
  - This is a short hand terminology for assigning all of the outputs to '0'. 
  - The real nice part about this instruction is that you do not need to know how many 0's you need to write.
  - This is a nice feature in that the width of the associated bundle were to change, this particular line of code would need to be modified.

### Example 25
> Use VHDL `structural modeling` to design the circuit.

> Consider both of the `loading control signals` to be `active high`.

> Consider the circuit to be `synchronized` to the `rising edge` of the clock.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/AOs5M9c4NFYTHBIhA3u4ue6LQBD0Zi4zMGlP186V-QE-oYRWluEO3vJbsBz_l6byLBAwQuONsh7o)
#### Code
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

------------------------------------------------------------
-------------- The 8-bit register design unit --------------
------------------------------------------------------------
ENTITY reg8 IS
  PORT(
    REG_IN: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
    CLK, LD: IN STD_LOGIC;
    REG_OUT: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)   
      );
END reg8;
  
ARCHITECTURE reg8 OF reg8 IS
  BEGIN
    reg: PROCESS(CLK) IS
  		BEGIN
          IF(RISING_EDGE(CLK)) THEN
            IF(LD = '1') THEN
              REG_OUT <= REG_IN;
            END IF;
          END IF;
        END PROCESS reg;   
  END reg8;
------------------------------------------------------------
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

------------------------------------------------------------
-------------- The 2:1 MUX design unit ---------------------
------------------------------------------------------------ 

ENTITY mux2t1 IS
  PORT(
    A, B: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
    SEL: IN STD_LOGIC;
    M_OUT: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)
      );
END mux2t1;

ARCHITECTURE my_mux OF mux2t1 IS
  BEGIN
    WITH SEL SELECT
    	M_OUT <= A WHEN '0',
                 B WHEN '1',
                 (OTHER => '0') WHEN OTHERS;
  END my_mux; 
  
------------------------------------------------------------
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

------------------------------------------------------------
-------------- The Top Level design unit -------------------
------------------------------------------------------------ 
  
ENTITY ckt_rtl IS
  PORT(
    D1_IN, D2_IN: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
    SEL, CLK: IN STD_LOGIC;
    LDA, LDB: IN STD_LOGIC;
    REG_A, REG_B: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)
      );
END ckt_rtl1;
  
ARCHITECTURE rtl_structural OF ckt_rtl IS
  	SIGNAL s_mx_out: STD_LOGIC_VECTOR(7 DOWNTO 0);
    COMPONENT reg8 IS
  		PORT(
          REG_IN: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
          CLK, LD: IN STD_LOGIC;
          REG_OUT: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)
            );
    END COMPONENT;
    
    COMPONENT mux2t1 IS
        PORT(
            A, B: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
            SEL: IN STD_LOGIC;
            M_OUT: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)
            );
    END COMPONENT;
  BEGIN
    ra: reg8 PORT MAP (REG_IN => s_mx_out,
                       CLK => CLK,
                       LD => LDA,
                       REG_OUT => REG_A);
    rb: reg8 PORT MAP (REG_IN => s_mx_out,
                       CLK => CLK,
                       LD => LDB,
                       REG_OUT => REG_B);
    m: mux2t1 PORT MAP (A => D1_IN,
                        B => D2_IN,
                        SEL => SEL,
                       M_OUT => s_mx_out);
  END rtl_structural; 
```