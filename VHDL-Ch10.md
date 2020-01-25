# Chapter 10 - Register and Register Transfer
- A register in VHDL is simply a **vector** version of the D flip-flop in which all operations on the flip-flops occur simultaneously.
- The **"Register Transfer Level"**, or **RTL**, is a flavor of design that is primarily concerned with `how` and `when` `data` is transferred between the various registers in a digital system.
- RTL-level design is often associated with **"data-path" designs** which require the careful control and timing of the data that is being transferred between registers.

### Example 23
> Use VHDL `behavioral modeling` to design the `8 -bit register` that has `synchronous` `active-high` `parallel` `load signal LD`.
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