# Chapter 1 - Introduction to VHDL
## 1.1 Golden Rules of VHDL
1. **VHDL is a hardware-design language.** 
   - It means that unless you are inside a certain construct, your code lines will be executed almost *all at once*.
2. **Have a general concept of what your hardware should look like.**
## 1.2 Tools needed for VHDL Development
 - VHDL is a language used to implement hardware which will run other software (for example C).
 - A Field Programmable Gate Array (FPGA) is probably the most common device that you can use for your VHDL implementations.
 - If you want to do VHDL coding for FPGAs you will have to play within the rules that current major FPGA manufacturers have drawn up to help you.\
&nbsp;
 - The successful implementation of a a VHDL-based system roughly calls for the following steps: 
   - VHDL code writing.
   - Compiling.
   - Simulation.
   - Synthesis.
 - All major FPGA manufacturers have a set of ***software*** and ***hardware*** tools that you can use to perform the mentioned steps.
# Chapter 2 - VHDL Invariants
## 2.1 Case Sensitivity
1. **VHDL is not case sensitive.** 
   - This means that the two statements shown in Listing 2.1 have the exact same meaning.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/5FcAGvt11Tkh7bKsd9wM1qmUDRFplrO6szTEppkYe_9_of1NDUfAfhDtjDzr0DemaNRQw_HdmDjt)
## 2.2 White Space
2. **VHDL is not sensitive to white space (spaces and tabs) in the source document.**
   - This means that the two statements shown in Listing 2.2 have the exact same meaning.\
 &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/NPOWuNhbVPNwmFX82LQ-O0mrgwZ4eIICoeAooxAxoTNpxGe7DniNMuQLVNbUWzJcnIZCIfxeGaOs)\
  &nbsp;
  ## 2.3 Comments
   - Comments in VHDL begin with the symbol `--` (two consecutive dashes).
   - The `VHDL synthesizer` ignores everything after the two dashes and up to the end of the line in which the dashes appear.
   - There are no `block-style comments` (comments that span multiple lines but do not require comment marks on every line).\
 &nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/3rlgqCRM1pydF2gBG18Nx8nqribhxfv8wrLlbE0CahNXI8sMkRn0Yub7V_qhyZt9JdxlaEy6e9dK)
## 2.4 Parentheses
 - VHDL is relatively lax on its requirements for using parentheses.
 - Like other computer languages, there are a few precedence rules associated with the various operators in the VHDL language.
 - A better idea is to practice liberal use of parentheses to ensure the human reader of your source code understands the purpose of the code.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/gBYW1iLcCe_vCABP8q7hBlXTrBoRo7PP5kcRcPym78FrCWq2Ak_ejmtWBMPIwXQyxf2LrfLnjIEc)

## 2.5 VHDL Statements 
 - Similar to other algorithmic computer languages, every VHDL statement is terminated with a semicolon.
 - The VHDL synthesizer is not as forgiving as as other languages when superfluous semicolons are placed in the code.
## 2.6 if, case and loop statements
![enter image description here](https://lh3.googleusercontent.com/ATCcsRVLiwixLt17UnjEAL0xQmdI53lZYeFDgTS_yj9Bi7uEe921NWMMaRYZHf6zwuF79ENpMfpB)
## 2.7 Identifiers
 - Examples of identifiers in VHDL include `variable names`, `signal names` and `port names`.
 - Rules :
   - Identifiers should be **self-describing**. In other words, the text you apply to identifiers should provide information as to the `use` and the `purpose` of the item the identifier represents.
   - Identifiers can be as long as you want (contain many characters). Shorter names make for better reading code, but longer names present more information.
   - Identifiers can only contain a combination of letters `(A-Z)` and `(a-z)`, digits `(0-9)` and the `underscore character (_)`.
   - Identifiers must `start` with an `alphabetic characters`.
   - Identifiers must `not end` with an `underscore` and must `never have two consecutive underscores`.
   - The best identifier for a function that calculates the position of the earth is **CalcEarthPosition** or **calc_earth_position**. Try to be consistent.
   - The best identifier for a variable that stores the age of your car is **AgeMyCar** or **age_my_car**. Again, try to be consistent.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/dAWHN2yWN0gRw6o6bwP0z45vb-ypNi2Aqpcgcrung_d-HgNW4avLC7jsQHUkYZvVLi1fXeAiMfdg)

## 2.8 Reserved Words
 - There is a **list of words** that have been assigned a **special meaning** by the VHDL language.
 - These special words, usually referred to as reserved words, cannot be used as identifiers when writing VHDL code.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/zad6H5LhRWjhOnxMp33u_feYNzI-5QI9b05UeUKGB3bNWmDx9gEJGQSaJZo93yJWQMsmUc7EmvBd)

## 2.9 VHDL Coding Style
 - Coding style refers to the `appearance` of the VHDL code.
 - Making the document **more readable** without changing the **functionality** of the code is primarily done by:
   - Indenting certain portions of the program.
   - Using self-describing identifiers.
   - Providing proper comments when an where necessary. 

1. Chances are that if your VHDL code is readable to you, it will be readable to others who may need to peruse your document.
2. If in doubt, your VHDL source code should be **modeled** after some other VHDL document that you find organized and readable. Emulate the good parts of their style while on the path to creating an even more readable style.
3. Adopting a good coding style helps you write code without mistakes. As with other compilers you have experience with, you will find that the VHDL compiler does a great job of knowing a document has an error but a marginal job at telling you where or what the error is.