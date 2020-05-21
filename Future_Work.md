
<h1 id="future_work">Future Work</h1>
<h2 id="hardware-recommendation">Hardware Recommendations</h2>
<p>This section includes the recommendations for several hardware components which were out of scope this this project. The recommendations for a wheel encoder system and mission command centre telemetry link can be found in the following sections. The hardware components which are still undecided include the mechanical brake, autonomy hardware mounting system, wire harnesses, encoder mounting system.</p>
<h3 id="sec:wheel_encoder_rec">Wheel Encoders</h3>
<p><strong>Final choice: <code>RLS LM13</code></strong></p>
<figure>
<img src="images/lm13.png" id="fig:encoder" alt="" /><figcaption>LM13 rotary encoder system: readhead and magnetic ring<span label="fig:encoder"></span></figcaption>
</figure>
<p><em>Selection Criteria</em></p>
<p>We need to use encoder to get the position and rotational speed of the motors to perform motion estimation and run localization algorithm as well. Initially, an optical encoder sensor along with a custom waterjet cut slotted disk was selected. However, after considering the performance of optical sensors given possible weather conditions (rain, dirt, mud, dust, low light, bright light, etc.) and the effects of the robot’s movement (vibrations and shock, jerk), it was concluded that non-optical encoding system would be necessary. Although a covered optical encoder could address most of the environmental concerns, optical encoders are very sensitive to physical vibrations.</p>
<p>Due to the mechanical constraints, this proved to be a difficult solution to determine as most off-the-shelf magnetic or capacitive encoders require a more with than what is possible given the system (measured to be less than 14mm). The ideal encoder must be resistant to vibrations, must provide adequate resolution (above 1000 points per rotation), and must be rated for the defined maximum speed of 10km/h.</p>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section 7.2.1 in the "Design Specifications" document in Propbot/docs/Reports.</strong> The best option so far would be to use the LM13IC10B (readhead) + MR100F085A160E00 (ring) rotary incremental magnetic encoder system, see the figure below <a href="#fig:mag_incr_enc" data-reference-type="ref" data-reference="fig:mag_incr_enc"></a> for functional information. The ring encoder features a compact sealed readhead and a magnetised ring. The actuator is a periodically magnetised ring with a pole length of 2 mm. Also, the readhead can ride at up to 0.4 mm from the ring’s surface. This system is ideal as a custom mounting system can be designed to fit the slim ring onto the wheel shafts. Further, the system has water-proof sealing to IP68 and is highly resistant to shock, vibrations and pressure.</p>
<p>The mounting system design is still in progress, and so the size of the magnetised ring may differ than the one selected (100mm OD). But the same readhead will be used.</p>
<figure>
<img src="images/incremental_encoder.png" alt="" /><figcaption>How a magnetic ring incremental encoder functions</figcaption>
</figure>
<p><span id="fig:mag_incr_enc" label="fig:mag_incr_enc"></span></p>
<h3 id="sec:telemetry_link_rec">Mission Command Centre Link</h3>
<p><strong>Final choice: <code>Cellular link</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>To allow the robot to transmit telemetry and receive missions, even if it is several kilometers away from the mission command centre, a mission command link option needs to be chosen. This link connects the mission command centre and the PropBot over a wireless connection. The required features for this wireless link are described in the table.</p>
<table>
<caption>Required features of mission command link<span label="tab:radiolink"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
<th style="text-align: left;">Specification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">F4.3, NF4.1</td>
<td style="text-align: left;"><p>The distance range is long enough.</p>
<p>Minimum of 2 km.</p></td>
<td style="text-align: left;">Since the PropBot will be moving throughout the campus, a long-distance range is necessary.</td>
<td style="text-align: left;">The link shall still work even if the PropBot is several kilometers away from the mission command centre.</td>
</tr>
<tr class="even">
<td style="text-align: left;">NF4.1</td>
<td style="text-align: left;">The robot shall report operational status at 1 Hz</td>
<td style="text-align: left;">PropBot needs to move around campus while continuously sending telemetry back to the mission command center.</td>
<td style="text-align: left;">The link needs high up time.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">NF4.1</td>
<td style="text-align: left;"><p>Sufficient bandwidth for telemetry at 1 Hz</p>
<p>Minimum of 16 Kbit/s</p></td>
<td style="text-align: left;">Should have enough bandwidth to transport basic telemetry.</td>
<td style="text-align: left;">Telemetry reporting should not be constrained by bandwidth.</td>
</tr>
</tbody>
</table>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section 7.2.2 in the "Design Specifications" document in Propbot/docs/Reports.</strong></p>
<p>After comparing the radio link, WiFi link, and cellular link, the telemetry option we choose is the <strong>cellular</strong> link. The main driving factor for the decision is the up time/availability. Since the robot drives around campus it is highly likely that buildings will obstruct a radio link that is on the ground. By contrast a cellular connection will work anywhere on UBC campus. WiFi is infeasible due to the poor connection availability outside of buildings. Bandwidth is not really a limiting factor for any of them as we only need to send a very small amount of telemetry data every second (less than 1KB).</p>
<h2 id="trade-studies-for-hardware-recommendations">Trade Studies for Hardware Recommendations</h2>
<h3 id="trade_encoder">Encoders</h3>
<table>
<caption>Comparison of encoder options<span label="tab:compareEncoders"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Parameter</th>
<th style="text-align: left;">PM-L45</th>
<th style="text-align: left;">OPB625</th>
<th style="text-align: left;"><strong>LM13IC10B + MR100F085A160E00</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Optical</td>
<td style="text-align: left;">Optical</td>
<td style="text-align: left;">Magnetic</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">5 - 24V</td>
<td style="text-align: left;">4.5 - 16V</td>
<td style="text-align: left;">4.7-7V</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">NPN - Open Collector</td>
<td style="text-align: left;">Pull-Up</td>
<td style="text-align: left;">Incremental, pulse</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">IP 64</td>
<td style="text-align: left;">-</td>
<td style="text-align: left;">IP68</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Dependent on disk</td>
<td style="text-align: left;">Dependent on disk</td>
<td style="text-align: left;">1024 counts per turn</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">USD 16.61</td>
<td style="text-align: left;">USD 3.03</td>
<td style="text-align: left;">USD 85.16</td>
</tr>
</tbody>
</table>
<p>Although the optical encoders are significantly less costly than the magnetic encoder, they are barebones sensors that require a custom slotted disk to be made. Further, readings could be compromised due to weather conditions such as rain, dust, mud, etc., all of which are possible operational conditions. Given this, a non-optical sensor is ideal given the encoders will be placed directly by the wheels. Although a custom encoder disk is not necessary for the LM13 as RLS (the manufacturer) provides a great deal of selection when it comes to the magnetised rings. A custom mounting system must designed to mount the rings onto the wheel shafts as well as to secure the readhead. However, this allows the constraint of the wheel shaft space (less than 14mm) to be somewhat avoided.</p>
<h3 id="trade_telemetry_link">Mission Command Link</h3>
<p>The main options for telemetry are Wi-Fi, Radio, and Cellular.</p>
<table>
<caption>Comparison of telemetry link options</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Link Type</th>
<th style="text-align: left;">Wi-Fi</th>
<th style="text-align: left;">Radio</th>
<th style="text-align: left;"><strong>Cellular</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Low - Close to buildings</td>
<td style="text-align: left;">Medium - Only within a certain range, and not obstructed</td>
<td style="text-align: left;">Very High - Available unless heavily obstructed</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">Very High (50+ Mbit/s)</td>
<td style="text-align: left;">Low (2+ Kbit/s)</td>
<td style="text-align: left;">Medium to High (1-50 Mbit/s)</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Unlimited</td>
<td style="text-align: left;">Unlimited</td>
<td style="text-align: left;">Limited by Plan</td>
</tr>
</tbody>
</table>

<h2 id="outstanding-tasks">Outstanding Tasks</h2>
<ol>
<li><p>Integrate new motor drivers</p></li>
<li><p>Integrate E-Stop</p></li>
<li><p>Integrate situational awareness sensor suite (lidar, RGB-Depth camera)</p></li>
<li><p>Integrate positional sensor suite (GPS, IMU)</p></li>
<li><p>Integrate cellular adapter</p></li>
<li><p>Integrate close range emergency sensors (ultrasonic)</p></li>
<li><p>Intergate wheel encoders</p></li>
</ol>
<h1 id="software">Software</h1>
<p>This section outlines the outstanding tasks for the software stack.</p>
<h2 id="vehicle-autonomy">Vehicle Autonomy</h2>
<p><strong>Object Detection</strong></p>
<ol>
<li><p>Track velocity and future path estimation of dynamic obstacles.</p></li>
<li><p>Integration with local planner <code>teb_local_planner</code>.</p></li>
</ol>
<p><strong>Cartographer SLAM</strong></p>
<ol>
<li><p>Integrate additional pointcloud from RGB-Depth camera.</p></li>
<li><p>Tune Cartographer parameters to optimize performace with the Lidar and RGB-Depth camera.</p></li>
</ol>
<h2 id="mission-command-centre">Mission Command Centre</h2>
<ol>
<li><p>Add plugins for wireless propagration data collection.</p></li>
<li><p>Add the Mapviz <code>robot_image_plugin</code> to project robot model on map.</p></li>
</ol>
<h2 id="simulation">Simulation</h2>
<ol>
<li><p>Tune the physics parameters of the Propbot model description (for e.g. mass of model, intertia of the wheels, friction constants).</p></li>
<li><p>Add larger simulation environments to execute longer missions.</p></li>
</ol>
</body>
</html>
