---
layout: default
title: Portfolio |  Analogue to Digital Voice Recorder
---

[Home](../../index.md) / [Engineering](index.md) /

# Half Adder Using BJT Transistors

<a href="/assets/files/engineering/ltspice/halfadder.asc" class="yellow-link" download>
    Download the LTspice circuit, halfadder.asc
</a>

A half adder takes two inputs, and returns the sum and carry. This component is highly usefull, especially when combined into a full adder, for the arithmetic logic unit (ALU) in CPUs. The truth table for the half adder is in the table:

| A | B | SUM | CARRY |
|----|----|----|----|
|0|0|0|0|
|0|1|1|0|
|1|0|1|0|
|1|1|0|1|

Using the fundamental sum of products (SoP), the two outputs can be expressed as the boolean expressions:

$$SUM = \overline{A}B + A\overline{B}$$

$$CARRY = AB$$

## Logic Gates with Transistors

BJS transistors can create logic gates using it as an electronic switch. The transistor must be biased such that it is in cutoff when the input is low, and saturation when high. Saturation is preferred over the active region, to not reduce the output voltage.

|Region|Base-emitter Bias|Collector-base Bias|Application|Conditions|
|-----|-----|-----|-----|-----|
|Cutoff|Reverse|Reverse|Switch (OFF)|$$I_c = 0$$|
|Active|Forward|Reverse|Amplifier|$$V_{ce} > V_{cesat}$$ $$I_c != 0$$|
|Saturation|Forward|Forward|Switch (ON)|$$V_{ce} = V_{cesat}$$|

AND gates are constructed as two transistors in series, with the common collector configuration (output taken from the emitter). OR gates use two in parallel instead. When the transistors are in cutoff, the output is disconnected from Vcc, outputting 0V. The problem with these circuits, are that, using an input voltage equal to Vcc, it is impossible to reach saturation. This reduces the performance of the logic gate, which are fixed using inverters.

Inverters are constructed by biasing a transistor in the common emitter configuration. When the transistor is in cutoff, there is almost no current across Rc, introducing almost not voltage drop, outputting Vcc. When the transistor is in saturation, Ic increases driving the output to 0. This configuration allows the circuit to reach the saturation region, increasing the output reliability of the logic gate. Using one transistor in this configuration creates a NOT gate. Swapping the configuration of the AND and OR gates to common emitter create NAND and NOR gates. Another benefit of common emitter is high input impedance buffering each stage, and the unity gain.

Therefore, instead of representing the circuit in AND and OR gates, it is much more performant to use NAND, NOT and NOR, since each stage can reach saturation. De Morgan’s laws are used to convert any Boolean expression to only using these gates.

## CARRY Circuit

It is assumed Vcc and both inputs (AB) are 5V. For the circuit topology, the resistor values have minimal impact on the biasing conditions, and as such induce a minimal voltage drop. Therefore, the values are chosen to limit current. For simplicity, all resistor values are set to 10k. The transistor 2N2222 is chosen, since it is the most common. The input voltages are defined as pulse waveforms, giving 11 10 01 00 bit combinations. Figure 1 and 2 represent the waveforms for A and B respectively.

<img src="/assets/files/engineering/images/waveform_input_A.png" alt="Pulse Waveform for Input A">
**Figure 1 Waveform of input A, showing input high (1) from 0-10ms, and low (0) from 10-20ms.**

<img src="/assets/files/engineering/images/waveform_input_B.png" alt="Pulse Waveform for Input B">
**Figure 2 Waveform of input B, showing input high (1) from 0-5ms and 10-15ms, and low (0) from 5-10ms and 15-20ms.**

Using De Morgan’s laws, the CARRY Boolean expression becomes $$CARRY = \overline{\overline{AB}}$$.

This transfers to a NOT NAND gate, requiring three transistors. The circuit is in figure 3. Vcc is a spiceline, connected directly from the output of a 5V voltage source.

<img src="/assets/files/engineering/images/carry_circuit.png" alt="CARRY circuit schematic from LTspice">
**Figure 3 Transistor circuit for the output CARRY, using a NOT NAND gate.**

The output of the circuit is given in figure 4, using an LTspice simulation. The output is 5V when both A and B are high (0-5ms), and 0 for the rest, giving an AND gate. Using a standard AND gate without the inverter, the output voltage drops to 4V, and gives a small 400mV spurious output when only B is active (10-15ms). The removal of the voltage drop is the benefit of reaching saturation, and the removal of the spurious output is the benefit of the commom emitter configuration.

<img src="/assets/files/engineering/images/carry_circuit_output.png" alt="CARRY circuit output from an LTspice simulation">
**Figure 4 CARRY output of the logic gate, active from 0-5ms corresponding to the AB bit combination 11. The high output is 5V, and the low output is 20mV.**

## SUM Circuit

The SUM circuit is much more complicated, requiring at least three gates instead of the one for CARRY. Using only NAND gates, the Boolean expression converts to $$SUM = \overline{\overline{\overline{A}B} \overline{A\overline{B}}}$$.

This is equivalent to the output of two NAND gates used as the input to a final NAND gate. The inverted input into the NAND gate does not have to consider loading, due to the high input impedance of the NAND gate. The circuit is shown in figure 5.

<img src="/assets/files/engineering/images/sum_circuit.png" alt="SUM circuit built in LTspice">
**Figure 5 SUM transistor circuit, giving an overall XOR gate.**

The output of the circuit is given in figure 6, showing the output is high when either A or B are active, but not both. The spike in the centre is due to transistor response times, and does not impact the performance of the circuit.

<img src="/assets/files/engineering/images/sum_circuit_output.png" alt="SUM circuit output from LTspice simulation">
**Figure 6 SUM output of the logic gate. Active between 5-15ms, corresponding to the AB bit combinations 10 and 01.**


## Conclusion
Combining the two circuits, the output matches the desired logic conditions. The measured output is displayed in the following table. The low input is set to 200mV to demonstrate the circuit will not give false positives with random voltages. The output remains low until the input voltage is $$> V_{be}$$, which for this circuit is 700mV. The same applies for the high voltage. It will always output high if it is above 700mV. However, lower input voltages may bias the circuit in active region instead of saturation.

| A (V) | B (V) | SUM (V) | CARRY (V) |
|----|----|----|----|
|200m|200m|44m|18m|
|200m|5|5|18m|
|5|200m|5|18m|
|5|5|40m|5|

Overall, the circuit maintains the proper output voltages with a large error margin. These circuits can therefore be reused in places where a singlular AND gate, or an XOR gate is required. The full circuit can also be used to create a full adder.


