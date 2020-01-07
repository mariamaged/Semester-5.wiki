# DSD - Chapter 3
## CAD TOOL–BASED LOGIC DESIGN
 - Initially, the `specifications` of the system to be designed are derived from the `requirements`.
1.  **Design entry:** 
   - Write a hardware description language program in VHDL or Verilog , which can be compiled using CAD tools to simulate the design, synthesize, optimize, and generate the circuit implementation.
   - Schematic entry (the circuit is `drawn` using `symbols` from a `library` supported by the tool).
   - Entry using `truth tables` (where inputs and corresponding outputs are described using a truth table in a `text file`).

2. **Simulation:** the design is tested for correct functionality using simulation.
   - The CAD tool that performs this job is called a ***functional simulator***.
   - The user has to supply to the simulator `“test vectors”` for the `inputs` and `expected outputs`.
   - Also tests to ensure that the `timing constraints` of that the circuit are met.
   - Simulation is also performed after ***synthesis***.
   - ***Synthesis*** --> the process of translating the design entered (at the design-entry phase) to a `physically realizable circuit` using `logic gates` (in the ASIC design flow) or `logic blocks` inside a PAL/PLA/FPGA.

3. **Synthesis**
4. **Place and Route (PAR):**
  -  `Final step` in the design process `before actual hardware implementation` of a digital integrated circuit.
   -  `Physical design` phase where the gates are placed and interconnected (routing) to complete the circuit.
   - A final timing simulation is performed after PAR to make sure that the circuit meets timing constraints when the `parasitic capacitances` due to the `transistors` and `interconnecting metal wires` are added.

## VHDL PROGRAMMING STRUCTURE
 - A VHDL program is written in a text file and has the extension “.vhd” (sometimes, “.vhdl”).
 - VHDL is `not case sensitive`.
 - It is not required that an entity and the corresponding architecture be described in the same file.
 - Comments in a VHDL program begin with `“- -”` and every line requires a separate “- -” if the comment spans more than one line.

### Entity
 - Defines the external interface to the design.
 
![enter image description here](https://lh3.googleusercontent.com/ddVkThUAOoJQ28cJ4_rcDjWknNZgOKRvvnXuNdfVTVgZcHhFY6ud7i5vh5dthS0NswE9PHFNI0-9)\
&nbsp;
### Architecture
 - Describes the `internal structure` or `behavior` of the corresponding entity.
 - More than one architecture may be associated with an entity.
 - Statements inside the **architecture model** events that happen *`concurrently`*.
 - Statements inside a **process block** (which is defined inside a architecture body) model events that occur *`simultaneously`*.
 - In general, CAD tools have synthesis features that can be used to `optimize the function` without the user carrying out any `prior simplification`.

![enter image description here](https://lh3.googleusercontent.com/lUBC56pEcAdx-tJWTInc_nYQA7HW0JOjP8fbutikqlIVQfb7Zv3Nj49tcvhEVV8JgYlc-bONAgUk)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/1k6rU29WrojHhpG3-LjEPoWPhybuQqbpk8Hs3TRC-pQ3GFZ0pLy3YO6jELgqHRGZLLtYAiJl1IM4)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/840AjTuCIf0N4WvQfnq4nRkhZ2J6m3WQZpWTOo7sjqVzIEdvk__yBhdhGA2lQCHxrjjZOLIEw1lW)

### ASSIGNMENT STATEMENTS
![enter image description here](https://lh3.googleusercontent.com/tgyN8C-hdyJ-aTq8gtOGQQ1IetrazkUTUrEwn5SyenGLEc-rRP9kDzoXwO2DBpIe3wAtjmxULJeJ)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/djBesmaFrIfd9bu7AKoKHfeXEMx_W7Fsl7xUl4VQ8UG2tIOx-_7gu46YVr8iI4nAUDEFxPisVSrl)

### VHDL DATA TYPES
1. ***INTEGER type*** --> 
   - 2^32 integers.
   - Range from –2147483647 to 2147483647.
   - Equal number of positive and negative integers number in VHDL.

![enter image description here](https://lh3.googleusercontent.com/rRP_ULntjGs0bDFr8A0muhcE6QYEE3ED-V1MzxlRoM_o91JeqddmI4ZNj7WCd5fVRJ7aq-DeDWwj)

2.  ***REAL type*** -->
   - Range between –1.0E38 and 1.0E38.

3. ***Bit/BIT_VECTOR*** -->
 - Predefined in VHDL standards `IEEE 1076` and `IEEE 1164`.
 - No library is needed to use these data types.
 - A Bit object can take one of the values 0 and 1.
 - An object of bit_vector type is an array of Bit objects.

![enter image description here](https://lh3.googleusercontent.com/OTdpKuILpTbGbxHcZA-djA4FaZkN3Q26sCxs_84KgYqBXAwKpSg4PT10YScOruDRMPw4Km_Hqaey)

4. ***BOOLEAN type*** -->
  -  A Boolean object can take a value that is either true or false.

5. ***ENUMERATION type*** --> 
  - The user specifies a list of possible values that an object could take.
  
![enter image description here](https://lh3.googleusercontent.com/3mhB7OZmomI42cjOwQDPxTyjj2VSORjhpyk647HJN5yRYLxrsfC6AYSGbZCpuaShv89TmekdkKtd)

6. ***Physical type*** -->
 - Objects with physical type require associated units.
 - The range of units must be specified.
 - Notice that the “time” is the only physical type object predefined in the VHDL standards.

![enter image description here](https://lh3.googleusercontent.com/bjk3YkFpJicYdR8hoeCrmcWADbEGhbsJMNuauCLfLgOnKx6iavYe4lDnk_PsMB_zKIG6dCvGLutj)

7. ***Std_logic and std_logic_vector types*** -->
 - Part of IEEE standard 1164.
 - To use this type, `two statements` must be included in the `library declaration` (Figure 4.13). By including these statements, the user will have access to the `std_logic_1164 package`, which defines the std_logic type.
 - The std_logic_vector is a `linear array` of objects of std_logic type.

![enter image description here](https://lh3.googleusercontent.com/43NmTQUXl5sMMPtBVpuZGktcz5C_gHpo6PXq5seApOo5llMZHVY54qemV6aITv-DcVNZWkVvpwVj)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/OUZh9VUn0JmY5FiIOGBlggun_QiprEyIP48oS-uUW_5LtlQOUP0YaAYrJ2vyW05YlejM7V26AP-o)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pJaWkKyGxmtrrDaAg9aad_sKcD8GYTMdYER8dOlp4ncngK5AQaV2eyPLvKDDL2se62P3oen3-_LJ)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/gJZkLPZfOPJkLbx9lmN48YKqvD1gIRlCL8XPtzcqwkcoqYrNAoxp4T-CQm0CTefGn5CaNV811-on)

8. ***Array type*** -->
   - The array type is used to group elements of the same data type into a single VHDL object.
   - **Constrained** or **unconstrained**.
   - **One** or **multidimensional**.

![enter image description here](https://lh3.googleusercontent.com/wCNhJhPt8eFb49FzeeAEvIqVEpzXUxK4zVfgZ4NAvemo1lyRC0E-qkpn_rgytCIvxNR_TOSgICr4)

### VHDL Operators
![enter image description here](https://lh3.googleusercontent.com/029I0kPumxOBmscUEbOvUoTBg8I-n2CnXpsdcXhliN3xbjt1HARvCXuIgSsVEBI0apS8n8lYELSW)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/cWTPyDYsR_AQ69yI5CKVp31kEDrdWdQTB-gnCCJmbUPWXdHNK1f5Iy9jogIYqJIYnSZOwgAhk3nU)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/e1zVG32cybDVbekWtSpKl4qnEGnL4DWiuptnQpbG2NCF2cF8iixb8Rq-u6mI36pJ5TugmRqdtg-l)


### VHDL SIGNAL AND GENERATE STATEMENTS
 - Notice, that from the point of view of an entity declaration, the signals Sig1, Sig2, and Sig3 are `internal signals`.
 - They are `neither input ports` nor `output ports`, and therefore `do not have a direction`.

![enter image description here](https://lh3.googleusercontent.com/a7Y2X23aBR9idw8rj--nPR5in0iud4ZJsJ73Wx0StJjeRQm4v2p_dk9DBaixv3Ppxo_dY8KHyZ8S)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/ix0E4ZGUAqzaCTn1lj31VBvIGNHlYnbITpf6TFuxAPfBH-fCFQnx45yjVPy7omtybiWSDKbiREsS)

### SEQUENTIAL STATEMENTS
 - `Sequential statements` are found within `processes`, `functions`, and `procedures`.
 - Sequential statements differ from concurrent statements in that they have `order dependency`, which may or may not imply a sequential circuit (one involving memory elements).\
 &nbsp;
 - A ***process statement***, including all declarations and sequential statements within it, is actually a `single concurrent statement` within a VHDL architecture.
 - The process may have a `label`, which also appears at the close of the process statement.\
&nbsp;
 - The process statement may include a `sensitivity list`, which defines the `activation` and `suspension` of the process statement based on the changes in signals included in the sensitivity list.
 - It must include an `explicit wait statement` to control the activation and suspension of the process statement if it doesn't have a sensitivity list.

###  LOOPS AND DECISION-MAKING STATEMENTS
#### For Loop
![enter image description here](https://lh3.googleusercontent.com/arCEHN-4U4mJLQV34_fchIDmiQ-tidjR5PT8BsQTDx48Y3XvbaLCXaqfbSs3kayPcsQbP0BCvrdl)

#### While Loop
![enter image description here](https://lh3.googleusercontent.com/ic3v_bsdLvkz5b33hA3dXlTy8kC66g-9Su-FnpWljWk5FRy5zKxn5wMAc5FM8IAg2wFZdsRT_wxo)\
&nbsp;
#### If–Then–Else Statement
![enter image description here](https://lh3.googleusercontent.com/lIw03Dhp-msSlBDI_u-yUjjk875Iz6BpdyVLdf4O_sVxxE1uAjjzR2meGCF4_dg68DmZySSd9Fyl)

#### Case Statement
![enter image description here](https://lh3.googleusercontent.com/whyUfLMEB_pvWxHH2-WwkJ-B2JgcPufxXFEjxsvvzfcm_g_8fkvr6Gbhc3M-G-JTxI4bx0Apy8X-)

## Combinational Logic Blocks
### 1- Three state buffer
![enter image description here](https://lh3.googleusercontent.com/mi3vg2JjOGEZWTnjO-bG8VYSauiMslsxnXHEJdA_hJoQ4LdvZ5DspGaenJC_0P1x_xQ_770M9Lnv)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/ljd9JXws84CPHrNFWSXuFfIGKHFnJaVvtWe3fK2edLLZc5FqizKrBmisQh9fwwkzdkNOQV-rxawv)

### 2- Decoders
#### 2 to 4 decoder
 - A decoder converts data that has previously been encoded into some other form.
 - For example, `n bits` can represent `2n distinct values`.
 - `BIN/1-OF-4` indicates a binary decoder in which `one of four outputs` will be asserted.\
 &nbsp;
 - `NATURAL` is a predefined subtype with integer values from 0 to the maximum integer value.
 - `range <>` means an `undefined range`.\
 &nbsp;
 - If the final else is omitted, z continues to take the last value assigned to it.
 - This may be interpreted as z holding its value in a latch.
 - Each clause of a ***when . . . else statement*** is interpreted in turn until `one expression evaluates to ‘true’` or, failing that, the `final else is chosen`.
 - In a with . . . select statement all the `alternatives` are checked `simultaneously` to find a matching pattern.
 - Being of type std_logic_vector, the bits of a can take more than the values ‘0’ and ‘1’, so the `when others` clause must be included. If the when others line is omitted, `compilation` will fail.
![enter image description here](https://lh3.googleusercontent.com/Ioq_58yC9AvALAJEKFAMNHUHU9zzsDzq0qCypamtq5ua3bevTSh0C9suWLOtZ7OG3MShEFWs3GTr)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/XOyeCukItOEMcj6sv2Gyw3ZwYTiqeOynuZMI9mUzIK0jnRvy5Wk04BepZiVzSF7ShVjHZPsIf1Gr)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/v87Ubg2KjeDMAokglxeppze-lOdQ-7cK0iO7J4ODpguh962xKDdR8Oa_awbSlN2GDbLfj7EPijva)

#### Seven-segment decoder
1. Displays the digits '0' to '9'.
2. If the bit patterns corresponding to decimal values ‘10’ to ‘15’ are fed into the decoder, an ‘E’ (for ‘Error’) is displayed.
3. If the inputs contain X’s or other invalid values, the display is blanked.

![enter image description here](https://lh3.googleusercontent.com/bjMNgYO9xOm4ub7huK2UhbW6xDWbGVeKapmOhMCp5tDdFaoi7X56SX6lYlbRmu0Kxq7VVOcfMXj9)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/AUt-GvoN3Wce97BApQTTaAlzf6xooiQv-Gt3-W5BpzS3RYjrAfqUV_yA1nxwHX2yoHsKvCGixa4q)\
&nbsp;
### 3- Multiplexer
 - G is a select symbol. is not a fraction, but means 0–3. Therefore the binary value on the top two inputs is used to select one of the inputs 0–3.
 
![enter image description here](https://lh3.googleusercontent.com/XTIJMqlhFAfjOmLIGYUGh-D4Yp003Mz6LMuPmM7uC0H0u6FbQjRjfeWGoQgNRJM72YYOHDpaQMEI)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Aft5bLwC81MbiotpU7BPdYEnKKOKmM4EC2WHU-uSM1iH6_LEz0Nvke5JKmSg3K1vKgz8jc85fnQK)\
&nbsp;
##### Using multiple three state buffers
 - There are four assignments to ‘y’, and therefore `four drivers for ‘y’`.
 - At any time, three are ‘Z’ and one is an input value.
 - In order for the output value to be correctly determined, and in order not to cause a compilation error, y must be declared to be a resolved type – std_logic.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/8Ae3TZkiak_oz-5aEOl_ey8PDxCwcqx7qj0UC1N9H6OB4JZDCzcJtXx3_rb3gHtxjtliUvIRk8yI)

### 4- Parity checker
 - The symbol 2k indicates that the output is asserted if 2k inputs are asserted for any integer k.
     - Thus the output is `asserted` for `even` parity.
    - An `odd` parity checker has the output `inverted`.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/n3x9GylxHljf_LLCe8w0q9gm_Hn68i2a_uHVmnfOdNmDKI2YYsPWyPgI-KTodzYbi2UJZb0aVfpW)\
&nbsp;
#### Size of the vector, n, `stated explicitly`, perhaps using a generic.
- We could loop through all the bits of a vector of length n using a loop of the form:
 ```vhdl
for i in 0 to n-1 loop
```
 - The counting sequence can be reversed by using n-1 downto 0 using a loop of the form:
```vhdl
for i in n-1 downto 0 loop
```
#### Size is `not explicitly stated`.
```vhdl
for i in a'RANGE loop
```
  - Where a is the vector. 
  - 'RANGE is an attribute of a.
  - If a has been declared as a vector of range `(0 to n)` then a'RANGE is interpreted as (0 to n).
  - Similarly, if a has been declared to have a range `(n downto 0)`, a'RANGE is interpreted as (n downto 0).
  - The opposite interpretations can be made using the `'REVERSE_RANGE` attribute.

#### Difference between variable and signal
 - A variable can only be declared inside a process (a signal may not be declared in a process).
 - Variables hold on to their values between activations of a process.
 - An assignment to a variable (denoted by ‘:=’) takes immediate effect.
 
![enter image description here](https://lh3.googleusercontent.com/6hqFQd-pZYBhV4YoQU4lQpdbiFHnB_Zju7TNIUWc5oC4NRQisaLEUtEXvLNTsf8yxq6K--U9DyOy)
