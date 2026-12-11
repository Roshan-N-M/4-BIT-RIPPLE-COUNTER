# 4-BIT-RIPPLE-COUNTER

**AIM:**

To implement  4 Bit Ripple Counter using verilog and validating their functionality using their functional tables

**SOFTWARE REQUIRED:**

Quartus prime

**THEORY**

**4 Bit Ripple Counter**

A binary ripple counter consists of a series connection of complementing flip-flops (T or JK type), with the output of each flip-flop connected to the Clock Pulse input of the next higher-order flip-flop. The flip-flop holding the least significant bit receives the incoming count pulses. The diagram of a 4-bit binary ripple counter is shown in Fig. below.

![image](https://github.com/naavaneetha/4-BIT-RIPPLE-COUNTER/assets/154305477/cb4b74d4-31ab-4359-95d0-d22e67daba13)

In timing diagram Q0 is changing as soon as the negative edge of clock pulse is encountered, Q1 is changing when negative edge of Q0 is encountered(because Q0 is like clock pulse for second flip flop) and so on.

![image](https://github.com/naavaneetha/4-BIT-RIPPLE-COUNTER/assets/154305477/a573a7d6-014e-4e54-93e6-e2ac9530960b)

![image](https://github.com/naavaneetha/4-BIT-RIPPLE-COUNTER/assets/154305477/85e1958a-2fc1-49bb-9a9f-d58ccbf3663c)

**Procedure**

1.Open Quartus and create a new Verilog file.

2.Copy and paste the corrected code and save the file.

3.Compile the program to check for errors.

4.Generate the RTL schematic and timing diagram.

5.Simulate the design to verify the serial shift operation.

**PROGRAM**

/* Program for 4 Bit Ripple Counter and verify its truth table in quartus using Verilog programming.

 Developed by: RegisterNumber:
*/
```
module exp10(clk, sin, q);
    input clk;
    input sin;
    output [3:0] q;
    reg [3:0] q;

    always @(posedge clk) begin
        q[0] <= sin;
        q[1] <= q[0];
        q[2] <= q[1];
        q[3] <= q[2];  
    end
endmodule
```

**RTL LOGIC FOR 4 Bit Ripple Counter**

<img width="1216" height="582" alt="image" src="https://github.com/user-attachments/assets/702e313f-5850-4444-aa29-cee3418630d1" />


**TIMING DIGRAMS FOR 4 Bit Ripple Counter**

<img width="1921" height="1201" alt="image" src="https://github.com/user-attachments/assets/39ff6dd2-e366-47b5-bc19-0df2eb54d898" />


**RESULTS**

Thus, the Serial-In Serial-Out shift register is implemented and verified.
