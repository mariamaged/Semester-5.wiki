# Chapter 13 - Standard Digital Circuits in VHDL
 - **RET** refers to **Rising Edge Triggered**.
 - **FET** refers to **Falling Edge Triggered**.
## 13.1 RET D FLIP FLOP - Behavioral Model
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY ret_d_ff IS
  PORT(
    D: IN STD_LOGIC;
    CLK: IN STD_LOGIC;
    Q: OUT STD_LOGIC
      );
END ret_d_ff;
  
ARCHITECTURE ret_d_ff_behavioral OF ret_d_ff IS
  BEGIN
    ff: PROCESS(CLK) IS
       BEGIN
         IF(RISING_EDGE(CLK)) THEN
           Q <= D;
         END IF;
       END PROCESS ff;  
  END ret_d_ff_behavioral; 
```
## 13.2 FET D Flip-flop Active-low Asynchronous Preset - Behavioral Model
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY fet_d_ff IS
  PORT(
    D: IN STD_LOGIC;
    CLK, S: IN STD_LOGIC;
    Q: OUT STD_LOGIC
      );
END fet_d_ff;
  
ARCHITECTURE fet_d_ff_behavioral OF fet_d_ff IS
  BEGIN
    ff: PROCESS(CLK, S) IS
  		BEGIN
          IF(S = '0') THEN
            Q <= '1';
          ELSIF(FALLING_EDGE(CLK)) THEN
            Q <= D;
          END IF;
        END PROCESS ff;  
  END fet_d_ff_behavioral;  
```
## 13.3 8-bit Register with Load Enable - Behavioral Model
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY reg8 IS 
  PORT(
   D_IN: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
   CLK, LD: IN STD_LOGIC;
   D_OUT: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)
      );
END reg8;
  
ARCHITECTURE reg8 OF reg8 IS
  BEGIN
    reg: PROCESS(CLK) IS
  		BEGIN
          IF(RISING_EDGE(CLK)) THEN
            IF(LD = '1') THEN
              D_OUT <= D_IN;
            END IF;'
          END IF;         
        END PROCESS reg;  
  END reg8;  
```