
<h1 id="current state">Current State</h1>
<p>The current robot electrical system is illustrated as below:</p>
<figure>
<img src="images/current_system_diagram.png" id="fig:current system diagram" alt="" /><figcaption>Current system diagram<span label="fig:current system diagram"></span></figcaption>
</figure>
<h2 id="bldc-motor-specifications">BLDC Motor Specifications</h2>
<p>The current motors installed are untraceable. None of the first generation grad students, second generation grad students, and our capstone group could find documentation on this motor. The motors are however installed, and have been proven to be functional in the past.</p>
<p>The specification below is the only information we get from the tag on the current motors.</p>
<table>
<caption>Current BLDC motor specifications<span label="tab:bldc-motor-specs"></span></caption>
<thead>
<tr class="header">
<th style="text-align: center;">Parameter</th>
<th style="text-align: center;">Value</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: center;">Power rating</td>
<td style="text-align: center;">250W</td>
</tr>
<tr class="even">
<td style="text-align: center;">Nominal voltage</td>
<td style="text-align: center;">24VDC</td>
</tr>
<tr class="odd">
<td style="text-align: center;">Maximum continuous current</td>
<td style="text-align: center;">10A</td>
</tr>
</tbody>
</table>
<h2 id="dcdc-step-down-converters">DC/DC step-down converters</h2>
<p>Since the output voltage of the battery is greater than 36 V and the nominal voltage of the BLDC motor is only 24 V, the usage of the DC/DC step-down converters aims to decrease the voltage to the BLDC motors. But now, the output voltage of the DC/DC converters can only be lowered to around 35 V, which is still higher than the nominal voltage of the motor. This prevents our progress proceeding with the current motors and converters.</p>
<h2 id="speed-control">Speed Control</h2>
<p>The current method of speed control is to generate PWM signals which are then fed into the motor drivers. The system is an open-loop and therefore has no feedback mechanism.</p>
<h2 id="cable-management">Cable Management</h2>
<p>Currently, wires from the motor drivers and Arduino (controller) are plugged loosely into an unmounted breadboard to facilitate the connection between the drivers and the Arduino. In addition, some wires are directly connected to the Arduino headers. Regarding the DC/DC converter connections, the splitter has numerous sections that are exposed. This is unsafe and may cause faults.</p>