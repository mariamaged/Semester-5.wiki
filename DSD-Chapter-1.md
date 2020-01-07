
# DSD Chapter 1
## 1.1 Modern Digital Design
 - **Electronic circuit design** falls into two main areas, `analogue` and `digital`:
   - Digital --> digital integrated design.
   - Analogue --> radio frequency analogue design.
   - Digital and and Analogue --> mixed-signal design.
  
  ### 1.1.1 Design Automation
   - Digital design has become dependent on **`Computer Aided Design (CAD)/ Design Automation (DA)/ Electronic Design Automation (EDA)`**.\
  &nbsp;
   - The EDA tools allow two tasks to be performed:
       - ***Synthesis*** --> the `translation` of a `specification` into an `actual implementation` of the `design`.
       - ***Simulation*** --> in which the specification or the detailed implementation can be exercised in order to verify `correct operation`.
- ***Schematic capture*** --> drawing a diagram of the design using a graphical package.
- ***Textual description*** --> in which the design is represented using a textual form written in a modified programming language, like `C`,  or hardware design language (HDL), like ***Verilog/ VHDL (VHSIC) which stands for very high speed integrated circuit.***

### 1.1.2 Logic Gates
 - The building blocks of digital circuits are `gates`.
 - **Gate** --> is an `electronic component` with with a `number of inputs` and, generally, a `single output`.
 - The inputs and outputs are normally in two states: `logic 0` or `logic 1`.
 - These logic values are represented by `voltages` (0V for logic 0 and 3.3V for logic 1) or `currents`.
 - Digital gates are really analogue components, but we tend to ignore this analogue nature.\
 &nbsp;
  - It is possible to buy a single `integrated circuit` containing `four gates`.
  - The two connections, ***GND*** and ***VCC*** are for the positive and negative power supplies  to the device.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/YaaMsohjWLcrdO3cEfyzwBSw1680WC6zm61Ij_HDdO6DVfkrqeOdt60R1-yNkki11RGFoMIMiHch)

### 1.1.3 ASICs
 - The design of *high performance*, *full-custom*, *integrated* circuit is a difficult task.
 - **Gate Arrays** --> is an *integrated* circuit on which an array of logic gates has been created and is used to build *semi-custom*, *integrated* circuits.
    - The uncommitted gate arrays can be produced in `volume`, thus the cost of each device is `relatively small`.
 - **Application Specific Integrated Circuit ( ASIC )** --> 
     - Can be applied to `full-custom`, or `semi-custom` integrated circuits.
     - The design of an ASIC using a gate array involves the definition of how the gates in the array should be connected.
     - Two or more layers of `metal interconnect` must be designed.

### PLDs
 - **Programmable Logic devices ( PLD )** --> `Special chips`, which can be `configured` by the user to implement `different logic circuits`.
 - **Programmable switches** --> allow the user to `configure` the `internal circuitry` to perform the `desired function`.
 - The configuration change of the switches can be made by writing a program in one of the hardware definition languages described earlier and then *`downloading`* it into the circuit.

> Most types of PLDs can be `reprogrammed` for a `fixed number` of times.
> This makes them excellent for `prototyping` ASICs and standard chips.

- **Popular types of PLDs:**
  -  **Simple Programmable Logic Devices ( SPLDs )**.
  - Programmable Array Logic ( PALs ) --> carries a `few hundred` or `few thousands` gates.
  - Programmable Logic Arrays (PLAs ) --> carries a `few hundred` or `few thousands` gates.
  
| Schematic structure of PALs and PLAs | On the Inside |
|--|--|
| ![enter image description here](https://lh3.googleusercontent.com/koduGUZbXmOArr3gFLA3MXV67GPtZu_HhBov2x3Qr2k1yJdQycmS1iDH567qpIy1W88zMCLr1EWv) | ![enter image description here](https://lh3.googleusercontent.com/sWuEzGhoNeEv2-swD5e9xDUwo7jkX1_8mmHlCNKOm14EbmlM3i99y8tF_mIkAU0OejEyHx27FVE1) |

![enter image description here](https://lh3.googleusercontent.com/Q_mjYpwSR3FVadjEE6Vl6ZP4EXQkQx7kZx8Rz4J0qv__39V3nQti4x8sG3R3RkYwsyv2yKB0LtLX)

  - Generic Array Logic ( GALs ).\
  &nbsp;
  -  **Complex programmable logic devices ( CPLDs )**.\
  &nbsp;
  - **Field-programmable Gate Arrays ( FPGAs )** --> have `millions` of `transistors` in one chip, and have the `highest gate count`.
  - Field-Programmable Interconnect ( FPIC ).

### 1.1.4 Design Flow
|Name| Definition |
|:--|:--|
| *Sequential* | `digital systems` have `states`, and the `outputs `depend on the `present state`. |
| *Asynchronous*|the `transition to a new state` happened as soon as inputs had `stabilized`. |
| *Synchronous*| the `change of state` is triggered by one or more `clock signals`.|

  - The design of a `synchronous`, `sequential` digital system would follow these steps:\
     **1.** Write a specification.\
     **2.** If necessary, partition the design into `smaller parts` and write a specification for each part.\
     **3.** From the specification draw a `state machine chart`.This shows each state of the system and the input conditions that cause a change of state, together with the outputs.\
    **4.** `Minimize` the number of states. This is `optional` and may not be useful in all cases.

     **5.** Assign boolean variables to represent each state.\
     **6.** `Derive` the next state and output logic.\
     **7.** `Optimize` the next state and output logic to minimize the number of gates needed.

     **8.** Choose a suitable placement for the gates in terms of which gates share integrated circuits and in terms of where each integrated circuit is placed on the circuit board.\
     **9.** Design the routing between the integrated circuits.
     