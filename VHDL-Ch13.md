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
## 13.4 Up/Down Counter - Behavioral Model With Asynchronous Reset and Synchronous Parallel Load
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY COUNT_8B IS
  PORT(
    RESET, LD, CLK: IN STD_LOGIC;
    UP: IN STD_LOGIC;
    DIN: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
    COUNT: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)
      );
END COUNT_8B;
  
ARCHITECTURE my_count OF COUNT_8B IS
  	SIGNAL t_cnt: UNSIGNED(7 DOWNTO 0);
 BEGIN
   count: PROCESS(CLK, RESET) IS
     BEGIN
       IF(RESET = '1') THEN
         t_cnt <= (OTHERS => '0');
       ELSIF(RISING_EDGE(CLK)) THEN
         IF(LD = '1') THEN t_cnt <= UNSIGNED(DIN);
         ELSE 
           IF(UP = '1') THEN t_cnt <= (t_cnt + 1);
           ELSE t_cnt <= (t_cnt - 1);
           END IF;
         END IF;
       END IF;
       
     END PROCESS count;  
         
   COUNT <= STD_LOGIC_VECTOR(t_count);
   
 END my_count;  
```
## 13.5 Shift Register With Synchronous Parallel Load - Behavioral Model
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY sr IS
  PORT(
    CLK, D_IN: IN STD_LOGIC;
    P_LOAD: IN STD_LOGIC;
    P_LOAD_DATA: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
    D_OUT: OUT STD_LOGIC
      );
END sr;
  
ARCHITECTURE sr_behavioral OF sr IS
  	SIGNAL REG_TMP: STD_LOGIC_VECTOR(7 DOWNTO 0);
  BEGIN
    shift: PROCESS(CLK) IS
      BEGIN
        IF(RISING_EDGE(CLK)) THEN
          IF(P_LOAD = '1') THEN REG_TMP <= P_LOAD_DATA;
          ELSE REG_TMP <= (REG_TEMP(6 DOWNTO 0) & D_IN);
          END IF;
        END IF;
        
        D_OUT <= REG_TMP(7);
      END PROCESS shift;            
  END sr_behavioral;   
```
## 13.6 8-Bit Comparator - Behavioral Model
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY COMPARE8B IS
  PORT(
   CLK: IN STD_LOGIC;
   A_IN, B_IN: IN STD_LOGIC_VECTOR(7 DOWNTO 0);
   ALB, AGB, AEB: OUT STD_LOGIC
      );
END COMPARE8B;

ARCHITECTURE COMPARE8B_behavioral OF COMPARE8B IS
  BEGIN
    compare: PROCESS(CLK) IS
  			BEGIN
              IF(A_IN < B_IN) THEN ALB <= '1';
              ELSE ALB <= '0';
              END IF;
                
              IF(A_IN > B_IN) THEN AGB <= '0';
              ELSE AGB <= '0';
              END IF;
                
              IF(A_IN = B_IN) THEN AEB <= '1';
              ELSE AEB <= '0';
              END IF;
            END PROCESS compare;  
    
  END COMPARE8B_bahvioral;  
```
## 13.7 BCD to 7-Segment Decoder - Data Flow Model
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY bcdto7segment IS
  PORT(
    BCD_IN: IN STD_LOGIC_VECTOR(3 DOWNTO 0);
    SSEG: OUT STD_LOGIC_VECTOR(6 DOWNTO 0)
      );
END bcdto7segment;
  
ARCHITECTURE bcdto7segment_dataflow OF bcdto7segment IS
  BEGIN
    WITH BCD_IN SELECT
    	SSEG <= "0000001" WHEN "0000",
                "1001111" WHEN "0001",
                "0010010" WHEN "0010",
                "0000110" WHEN "0011",
                "1001100" when "0100", -- 4
                "0100100" when "0101", -- 5
                "0100000" when "0110", -- 6
                "0001111" when "0111", -- 7
                "0000000" when "1000", -- 8
                "0000100" when "1001", -- 9
                "0001000" when "1010", -- A
                "1100000" when "1011", -- b
                "0110001" when "1100", -- C
                "1000010" when "1101", -- d
                "0110000" when "1110", -- E
                "0111000" when "1111", -- F
                "1111111" when others; -- turn off all LEDs
  END bcdto7segment_dataflow;  
```
## 13.8 4:1 Multiplexer - Behavioral Model
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY mux4t1 IS
  PORT(
    SEL: IN STD_LOGIC_VECTOR(1 DOWNTO 0);
    A, B, C, D: IN STD_LOGIC;
    MUX_OUT: OUT STD_LOGIC
      );
END mux4t1;
  
ARCHITECTURE mux4t1_behavioral OF mux4t1 IS
  BEGIN
    mux: PROCESS(SEL, A, B, C, D) IS
  		BEGIN
          CASE(SEL) IS
            WHEN "00" => MUX_OUT <= A;
            WHEN "01" => MUX_OUT <= B;
  			WHEN "10" => MUX_OUT <= C;
            WHEN "11" => MUX_OUT <= D;
			WHEN OTHERS => MUX_OUT <= (OTHERS => '0');
          END CASE;  
        END PROCESS mux;  
  END mux4t1_behavioral;  
```
## 13.9 4: 1 Multiplexer - Data-Flow Model
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY mux4t1 IS
  PORT(
   SEL: IN STD_LOGIC_VECTOR(1 DOWNTO 0);
   A, B, C, D: IN STD_LOGIC;
   MUX_OUT: OUT STD_LOGIC   
      );
END mux4t1;
  
ARCHITECTURE mux4t1_dataflow OF mux4t1 IS
  BEGIN
    WIH SEL SELECT
    	MUX_OUT <= A WHEN "00",
                   B WHEN "01",
                   C WHEN "10",
                   D WHEN "11",
                   (OTHERS => '0') WHEN OTHERS;
  END mux4t1_dataflow;  
```
## 13.10 Decoder
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY decoder IS
  PORT(
    D_IN: IN STD_LOGIC_VECTOR(2 DOWNTO 0);
    FOUT: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)
      );
END decoder;
  
ARCHITECTURE decoder_dataflow OF decoder IS
  BEGIN
    WITH D_IN SELECT
    	FOUT <= "00000001" WHEN "000",
                "00000010" WHEN "001",
                "00000100" WHEN "010",
                "00001000" WHEN "011",
                "00010000" WHEN "100",
                "00100000" WHEN "101",
                "01000000" WHEN "110",
                "10000000" WHEN "111",
                "00000000" WHEN OTHERS;
  END decoder_dataflow;  
```
## Traffic Lights Sheet Question
### Clock Divider
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;
USE IEEE.std_logiv_unsigned.all;

ENTITY clockdivider IS
  PORT(
    masterclock, clear: IN STD_LOGIC;
    clkderived: OUT STD_LOGIC
      );
END clockdivider;
  
ARCHITECTURE clkdiv OF clockdivider IS
  	SIGNAL q: STD_LOGIC_VECTOR(7 DOWNTO 0);
  BEGIN
    divide: PROCESS(masterclock, clr) IS
      		BEGIN
              IF(clr = '1') then
                 q <= (OTHERS => '0');
              ELSIF(RISING_EDGE(masterclock)) THEN  
                 q <= q + 1;
              END IF;                
            END PROCESS divide;
   clkderived <= q(6);  
  END clkdiv;   
```
### Traffic
 - Note that for the clock divider you either use:
   - **USE IEEE.numeric_std.all;** for Unsigned data type and arithmetic operations.
   - **USE IEEE.std_logic_unsigned.all;** for Std_logic_vector data type and arithmetic operations.
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;
USE IEEE.std_logic_unsigned.all;

ENTITY test IS
  PORT(
    clk, clr: IN STD_LOGIC;
    lights: OUT STD_LOGIC_VECTOR(5 DOWNTO 0)
      );
END test;
  
ARCHITECTURE traffic OF test IS
 	 TYPE state_type IS (ST0, ST1, ST2, ST3, ST4, ST5);
 	 ATTRIBUTE ENUM_ENCODING: STRING;
 	 ATTRIBUTE ENUM_ENCODING OF state_type: TYPE IS "";
  	 SIGNAL PS, NS: state_type;
     SIGNAL count: INTEGER;
  BEGIN
    sync_proc: PROCESS(clk, clr, NS) IS
      BEGIN
        IF(clr = '1') THEN
          PS <= ST0;
          COUNT <= 0;
        ELSIF(RISING_EDGE(clk)) THEN
          PS <= NS;
        END IF;
      END PROCESS sync_proc;  
          
    comb_proc: PROCESS(PS) IS
        BEGIN
          CASE(PS) IS
            WHEN ST0 =>
                IF(COUNT < 390625) THEN NS <= ST0; COUNT <= COUNT + 1;
          		ELSE NS <= ST1; COUNT <= 0;
      			END IF;
            WHEN ST1 =>
                IF(COUNT < 78125) THEN NS <= ST1; COUNT <= COUNT + 1;
				ELSE NS <= ST2; COUNT <= 0;
				END IF;
            WHEN ST2 =>
            	IF(COUNT < 78125) THEN NS <= ST2; COUNT <= COUNT + 1;
				ELSE NS <= ST3; COUNT <= 0;
				END IF;
            WHEN ST3 =>
                IF(COUNT < 390625) THEN NS <= ST3; COUNT <= COUNT + 1;
				ELSE NS <= ST4; COUNT <= 0;
				END IF;
            WHEN ST4 =>
            	IF(COUNT < 78125) THEN NS <= ST4; COUNT <= COUNT + 1;
				ELSE NS <= ST5; COUNT <= 0;
				END IF;
            WHEN ST5 =>
            	IF(COUNT < 78125) THEN NS <= ST5; COUNT <= COUNT + 1;
				ELSE NS <= ST0; COUNT <= 0;
				END IF;
            WHEN OTHERS =>
                NS <= ST0;
            END CASE;
        END PROCESS comb_proc;               
   END traffic;
   ```
  ## Another Shift Register With Clock Divider (/32)
  ```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;
USE IEEE.std_logic_unsigned.all;

ENTITY shift_register_top IS
  PORT(
    CLK: IN STD_LOGIC;
    D: IN STD_LOGIC;
    LED: OUT STD_LOGIC_VECTOR(7 DOWNTO 0)   
      );
END shift_register_top;
  
ARCHITECTURE behavioral OF shift_register_top IS
 	 SIGNAL clock_div: STD_LOGIC_VECTOR(4 DOWNTO 0) := X"00";
     SIGNAL shift_reg: STD_LOGIC_VECTOR(7 DOWNTO 0) := X"00";
  BEGIN
    clk: PROCESS(CLK) IS
      BEGIN
      IF(RISING_EDGE(CLK)) THEN
        clock_div <= clock_div + 1;
      END IF;
      END PROCESS clk;
        
     reg: PROCESS(clock_div(4)) IS
        BEGIN
          IF(RISING_EDGE(clock_div(4)) THEN
             shift_reg(7) <= D;
             shift_reg(6) <= shift_reg(7);
             shift_reg(5) <= shift_reg(6);
             shift_reg(4) <= shift_reg(5);
             shift_reg(3) <= shift_reg(4);
             shift_reg(2) <= shift_reg(3);
             shift_reg(1) <= shift_reg(2);
             shift_reg(0) <= shift_reg(1);
          END IF;
          
        END PROCESS reg;  
             
        LED <= shift_reg;
  END behavioral;  
```