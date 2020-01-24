# Chapter 6 - VHDL Operators
- Operators in VHDL are grouped into seven different types:
  - **Logical**.
  - **Relational**.
  - **Shift**.
  - **Adding**.
  - **Sign**.
  - **Multiplying**.
  - **Multiplying**.
  - **Miscellaneous**.
 - The ordering of this list is somewhat important because it presents the operators in order of **`increasing precedence`**.
 - We said somewhat because your VHDL code should **never rely** on operator precedence to describe circuit behavior.
 - Reliance on obscure precedence rules tend to make the VHDL **cryptic** and **hard to understand**.
 - A `liberal use of parentheses` is a better approach to VHDL coding. \
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/Fr8PDENJutl5n6qHXbOdNr-CQAVxN4DuoOLR8_jX2N5KVOyFULTpGqM-TZmba8NvyehEbO2Qd_mX)

## 6.3 Shift Operator
- Available from **IEEE.numeric_std.all**. or **IEEE.numeric_bit.all**.
- There are three types of shift operators: 
  - **Logical shift**.
  - **Arithmetic shift**.
  - **Rotations**.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/SQH2NGTRmKDF0Ixq33PW1IGlutLZb6iPaduGnbFEQmj3qJFjDj6kn3o4gtiBQoyAzRSKOrwau8tg)\
&nbsp;
 - Both logical shifts introduce **zeros** into one **end** of the operand that is affected by the shift operator.
 - In other words, zeros are fed into one end of the operand while bits are **essentially lost** from the other end.
 - The difference between logical and arithmetic shifts is that in arithmetic shift, the **sign-bit is never changed** and the bit that is fed into one end can differ.
    - For **arithmetic shift left** --> the last right bit is stuffed to the right end of the operand.
    - For **arithmetic shift right** --> the value of the left-most bit is fed into the left end of the operand.
 - Rotate operators grab n bits from one end of the word and stuff into the other end.
 - This operation is done independently of the value of the individual bits in the operand.

## 6.5 Concatenation Operator
![enter image description here](https://lh3.googleusercontent.com/5W1DJWfiZHVvcQ5HtlExnyKd07NQnxtD-0eNVGgm0BHkX4X7F1GJOuHN7W0lH6MNT3znyrguizgh)

## 6.2 Modulus and Remainder Operators
- Both the remainder operator **rem** and the modulus operator **mod** are applied to **integer types**.
- A general rule followed by many programmers is to avoid using the **mod** operator when dealing with **`negative numbers`** because answers are sometimes **`counter-intituitive`**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/2X0Yh2yj-gWQhfAMtuG0DzAVuBg2IJtESwUJH_Hx-w8FwfeJZyAwjfOk-5laaeCQC9S7Ys282JaX)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/PAotYPxBTxZVKrysiSWQXFroxYcRxJFAV9uZObqMMedsx3-qoS-oM-ZNxirrF-L6IFTdftoP248Z)