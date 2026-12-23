# PWM-Signal-Generator-Duty-Cycle-Controller
Schematic, 2D PCB layout, and 3D board renders for a PWM generator and duty cycle controller designed in Altium Designer

The proposed circuit is designed using multiple op-amp stages to achieve stable and
efficient PWM generation. The first stage consists of a square wave oscillator combined
with an integrator circuit to generate a stable triangular waveform. The next stage
functions as a voltage comparator, where the triangular waveform is continuously
compared with a variable reference voltage to generate PWM signals with controllable
duty cycles. By varying the control voltage using a potentiometer, the duty cycle of
the output waveform can be adjusted continuously from approximately 0% to 100%
while maintaining nearly constant frequency.
In addition to the waveform generation and comparator stages, an additional buffer
stage using another op-amp has been incorporated to minimise loading effects between
stages and improve signal stability. The buffer stage provides high input impedance
and low output impedance, thereby preventing distortion of the triangular waveform
and ensuring proper isolation between the integrator and comparator circuits. This
improves overall circuit performance and enhances output waveform accuracy.
The complete circuit schematic, simulation, and PCB design were carried out using
Altium Designer under a student license. Simulation results verified stable PWM
output and smooth duty cycle variation before practical hardware implementation.
PCB layout considerations such as component placement, grounding, routing, and
noise reduction techniques were also studied during the design process.
