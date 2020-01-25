# Chapter 7 - Using VHDL for Sequential Circuits
- All circuits we have examined till now are **combinatorial circuits**. 
   - None of the circuits are actually `able to store information`.

## 7.1 Simple Storage Elements Using VHDL
> The **cross coupled cell** forms what is referred to as a **latch**.

> The concept of a **clocking signal** is added to the device in order to enhance its **controllability**.

> Finally, some type of **pulse narrowing circuitry** is added to the clocking signal to get to the flip flop.

> The flip flop is nothing more than an **edge-triggered bit storage device**.

### Example 14
> Write the VHDL code that describes a **`D flip-flop`**.

> Use a behavioral model in your description.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/hg1VpFnmGiRv-tXL18v5TDMYDdnkqvogB8mUdLVz5XRQLPhIS62wM7KzffFpTqSfXSqK3QoFHP6i)

#### Code
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY d_ff IS
  PORT(
    D: IN STD_LOGIC;
    CLK: IN STD_LOGIC;
    Q: OUT STD_LOGIC
      );
END d_ff;
  
ARCHITECTURE my_d_ff OF d_ff IS
  BEGIN
    dff: PROCESS(CLK) IS
  		BEGIN
          IF(RISING_EDGE(CLK)) THEN
            Q <= D;
          END IF;
        END PROCESS dff;  
    
  END my_d_ff;  
```
#### Notes
 - In this case, the statements within the process are executed each time there is a change in logic level of the **CLK** signal.
 - The **rising_edge()** construct used is used in the **if** statement to indicate that the changes in the circuit output happen only on the rising edge of the **CLK** input.
 - The **rising_edge()** construct is actually an example of a VHDL function which has been defined in in one of the **included libraries**.\
 &nbsp;
 - The way the VHDL code has been written makes the whole circuit **`synchronous`**; in fact, changes in the circuit's output are synchronized with the rising edge of the clock edge.
 - The functionality of **rising_edge(CLK)** can be achieved using the quite popular VHDL "event" attribute via the construct: `CLK'event AND CLK = '1'`.
\
&nbsp;
 - The implied storage capability comes about as a result of `not providing a condition` that indicates what should happen if the listed **if** condition is not met.
 - In other words, if the **if** condition is not met, the device does not change the value of Q and therefore it must remember the `current value`.

### Example 15
> Write the VHDL code that describes a `D flip-flop`.

> Use a `behavioral model` in your description.

> Consider the **S** input to be an `active low`, `synchronous` `input` that `sets` the **D** flip-flop outputs when `asserted`.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/QKKn1Xzw3ajVhuwF56NV9SwRSL_DskZsADuZ_cucXhWSPLZ6E5eGzPFpxW5lVUVzbyqJVUhiou5n)
#### Code
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY d_ff_ns IS 
  PORT(
    D, S: IN STD_LOGIC;
    CLK: IN STD_LOGIC
      );
END d_ff_ns;  
  
  
ARCHITECTURE my_d_ff_ns OF d_ff_ns IS
  BEGIN
    dff: PROCESS(CLK) IS
  		BEGIN
          IF(RISING_EDGE(CLK)) THEN
            IF(S = '0') THEN
              Q <= '1';
            ELSE
              Q <= D;
            END IF;
          END IF;    
          
        END PROCESS dff;  
  END my_d_ff_ns;  
```
#### Notes
 - The **S** input to the flip flop is made **synchronous** by only allowing it to affect the operation of the flip flop on the rising edge of the system clock.
 - On the rising edge of the clock, the **S** input takes precedence over the **D** input because the state of the **S** input `is checked prior to examining the state of the D input`.

### Example 17
> Write the VHDL code that describes a `D flip flop`.

> Use a `behavioral model` in your description.

> Consider the **R** input to be an `active-high`, `asynchronous` `input` that `resets` the D flip flop when `asserted`.

#### Black Box
![enter image description here](https://lh3.googleusercontent.com/TyHGRp2vtMe-kQMVTvLWgOqoWDOQzVszr3aLRuReZXc_aEPcJDgdKGa3HitkafgPwSWtAay-WDuu)
####  Code
```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY d_ff_r IS
  PORT(
    D, R: IN STD_LOGIC;
    CLK: IN STD_LOGIC;
    Q: OUT STD_LOGIC    
      );
END d_ff_r;  
  
ARCHITECTURE my_d_ff_r OF d_ff_r IS
  BEGIN
    dff: PROCESS(R, CLK) IS
  		BEGIN 
          IF(R = '1') THEN
            Q <= '0';
          ELSIF(FALLING_EDGE(CLK)) THEN 
            Q <= D;
          END IF;
        END PROCESS dff;  
    
  END my_d_ff_r;  
```
#### Notes
 - The reset input is **independent of the clock** and **takes priority over the clock**.
 - This prioritization is done by making the reset condition the first condition in the if statement. Evaluation of the other conditions continues if the **R** input does not evaluate to `'1'`.
 - The **falling_edge()** is used to make the D flip-flop falling-edge-triggered. Once again this function is defined in one of the included libraries.

### Example 17
> Write the VHDL code that describes a `T flip flop`.

> Use a `behavioral model` in your description.

> Consider the **S** input to be an `active-low`, `asynchronous` `input` that `sets` the T flip flop outputs when `asserted`.
#### Black Box
![enter image description here](https://lh3.googleusercontent.com/EA3CIuSTIoq1mS-BwkfNMCVXC00arW5UcJ8R7YVe1F3v5MRQLG75O7UZtMa5aOU3UwL6UxPRAKIt)
#### Code
 ```vhdl
LIBRARY IEEE;
USE IEEE.std_logic_1164.all;
USE IEEE.numeric_std.all;

ENTITY t_ff_s IS
  PORT(
    T, S: IN STD_LOGIC;
    CLK: IN STD_LOGIC;
    Q: OUT STD_LOGIC
      );
END t_ff_s;
  
  
ARCHITECTURE my_t_ff_s Of t_ff_s IS
  	SIGNAL t_tmp: STD_LOGIC;
  BEGIN
    tff: PROCESS(CLK, S) IS
  		BEGIN
          IF(S = '0') THEN
            t_tmp <= '1';
          ELSIF(RISING_EDGE(CLK)) THEN
            t_tmp <= (T XOR t_tmp);
          END IF;
          
        END PROCESS tff;  
    Q <= t_tmp;       
  END my_t_ff_s;  
```
#### Notes
- The `output` of a **D** flip flop is only `dependent` upon the **D** `input` and is not a **`function`** of the present output of the flip-flop.
- The output of a T flip-flop is dependent upon both the **T** input and the **current output of the flip-flop**.

> **Signals that are declared as outputs can therefore not appear on the right-hand side of a signal assignment assignment operator.**

 - The standard approach to bypassing this apparent limitation in VHDL is to **use intermediate signals** which, as opposed to port signals, do not have mode specifications and can thus be used as either inputs or outputs (can appear on both sides of the signal assignment operator). 