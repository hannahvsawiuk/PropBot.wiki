

<h1 id="hardware">Hardware Design</h1>
<h2 id="overview">Overview</h2>
<p>The following figure provides an overview of the entire hardware architecture and shows the categories that each piece of hardware belong to.  The decision to use the sensors in the dotted box in this figure and the specific hardware selected is described in the following sections The next figure shows the communication protocol for each wired communication in the hardware architecture.</p>
<figure>
<img src="images/Updated_hardward_diagram.png" id="fig:high-level-hw" alt="" /><figcaption>Proposed hardware architecture<span label="fig:high-level-hw"></span></figcaption>
</figure>
<figure>
<img src="images/HardwareArchitecture.png" id="fig:hardware-com-protocl" alt="" /><figcaption>Communication protocol for wired communication<span label="fig:hardware-com-protocl"></span></figcaption>
</figure>
<h2 id="component-decisions">Component Decisions</h2>
<p>For all decided components, descriptions of the sensors and reasons for the decisions will be provided in the proceeding sections. Some components have still not been decided upon. These components include a mechanical brake, the autonomy hardware mounting system, wire harnesses, and an encoder mounting system, which all belong to the category of general mechanical components. All the undecided components are not critical to the early system design as they mostly pertain to field testing which will occur later in the project. <strong>Please refer to the Future Work page</a> for more information on the undecided components.</strong></p>
<p>Based on all the decided hardware components, a power consumption budget is provided in the following table</a>. Each battery on the robot supplies 540 Watts per hour. According to the power budget, four batteries will be needed to satisfy the operation duration requirement of 1.5 hours (NF1.2). Currently only two batteries are installed on the robot so it is recommended that two more be added in the future. <strong> For a detailed  power budget description, visit the Hardware section of our Design Document</strong></p>
<table>

<h2 id="localization-and-motion-planning">Localization and Motion Planning</h2>
<p>To provide accurate position information, a combination of a GPS (Global Positioning System) module, wheel encoders, IMU (Inertial Measurement Unit), LiDAR (Light Detection and Ranging), and RGB-D (Red Green Blue-Depth) camera data will be used. Fusing this data increases the accuracy of the robot’s position estimate. The combination of these sensors will ensure that we can meet the requirement of sub-meter position accuracy (with the use of a SLAM (Simultaneous Localization and Mapping) algorithm. In addition, the use of all of these sensors provides for a better map output and obstacle detection that can be used for motion planning (than using just one sensor). The hardware selection of these sensors is described in the following sections.</p>
<p><strong>Sensor Suite Justification</strong></p>
<p><em>Lidar</em></p>
<p>A LiDAR sensor allows the robot to map its surroundings with reliable range data, and in varying ambient light conditions. In combination with a GPS, and an IMU, a high resolution LiDAR scanner allows the autonomy computer to perform SLAM and obstacle detection with less processing power on the compared to systems with low resolution lidar which will require more computation to achieve similar range detection accuracy. It also provides an alternative to using solely cameras for object detection, as deterministic methods that do not involve any machine learning can be employed to detect obstacles.</p>
<p><em>GPS and IMU</em></p>
<p>Initially, off-the-shelf integrated GPS/GNSS (Global Navigation Satellite System) and IMU options were researched to provide accurate robot localization in an effort to meet our time constraints. Devices such as the VectorNav VN-200, Novatel SPAN CPT7, and Duro Inertial Ruggedized Receiver were compared, all of which cost between 3000-8000USD.</p>
<p>One of the features that these systems often implement is dynamic alignment. This occurs when sufficient motion allows the system to estimate heading based on the correlation of IMU acceleration measurement and change in velocity measured by the GPS receiver  <span class="citation" data-cites="GPS_receiver">(“VN-300 Dual Antenna Gnss/Ins,” n.d.)</span>.</p>
<p>However, further research showed that slow moving platforms, such as the PropBot under the set ODDs (Operational Design Domain), do not experience sufficient acceleration to perform dynamic alignment. Due to this, dynamic alignment is not a required or useful feature for the PropBot system.</p>
<p>An alternative to this is using a magnetometer for heading measurement, but this is only feasible when the magnetic environment can be controlled by the user. In the case of PropBot, the robot will be hosting different types of lab equipment, and the robot will need to drive through different types of environments.</p>
<p>Thus a method to infer heading without dynamic alignment and magnetometers will need to be used. This can be done with SLAM algorithms with the help of other sensors such as LiDAR, RGB-D, and wheel encoders. These SLAM algorithms use different sensors as inputs to a filter. Due to this, it is important that the sensor data is unfiltered, as the filter used in SLAM algorithms will not perform as well if the inputs are already filtered. Due to this line of reasoning, off–the-shelf integrated GPS/GNSS and IMU options are not feasible because they provide filtered position outputs and are significantly more expensive than buying GPS and IMU units separately. In addition, using just a GPS/IMU solution for positioning is not ideal under GPS loss conditions because IMU sensors on their own can build up a lot of errors over time.</p>
<p><em>RGB-D Camera</em></p>
<p>Cameras are highly effective in classification and object tracking. As deep-learning fueled vision algorithms improve, the robustness of dynamic obstacle detection with cameras will continue to improve, and thus will be very beneficial to the robot’s autonomy system. However, it does have the weakness of requiring non-deterministic algorithms to identify these obstacles, so it is beneficial to pair this sensor with others for motion planning.</p>
<h3 id="lidar">LiDAR</h3>
<p><strong>Final Choice: <code>Velodyne Puck</code></strong></p>
<p><em>Selection Criteria</em></p>

<caption>Required features of LiDAR<span label="tab:lidar"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">LiDAR shall have high sunlight resistance.</td>
<td style="text-align: left;">Intense sunlight can prevent scanner from being able to read its own returning light pulses.</td>
</tr>
<tr class="even">
<td style="text-align: left;">LiDAR shall support hardware or software methods to mitigate interference from rain/fog/dust</td>
<td style="text-align: left;">Precipitation can interfere with LiDARs ability to detect obstacles by reducing the intensity of the signal reflected from the target or by causing false positive detections.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">LiDAR shall have built-in temperature control system and operating range between -20<span class="math inline"><em></em><sup>∘</sup></span>C to 50<span class="math inline"><em></em><sup>∘</sup></span>C</td>
<td style="text-align: left;">Varying the temperature will vary the Wavelength of semiconductor laser. This will result in inaccurate detection of the returning laser beams</td>
</tr>
<tr class="even">
<td style="text-align: left;">LiDAR shall have environmental rating of at least IP67 (protection from dust and water)</td>
<td style="text-align: left;">Robot will be in operating outdoors in various weather conditions.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Sample rate 200000 points/sec</td>
<td style="text-align: left;">Capturing higher amounts of data-points results in more reliable mapping, localization, and moving object detection.</td>
</tr>
<tr class="even">
<td style="text-align: left;">LiDAR shall have distance range &gt; 40m</td>
<td style="text-align: left;">Robot travels at a maximum speed of 10km/h (4m/s).</td>
</tr>
<tr class="odd">
<td style="text-align: left;">LiDAR shall have Horizontal FOV of <span class="math inline">≥</span> 270 degrees</td>
<td style="text-align: left;">Robot should be able to track objects in its frontal and side zone.</td>
</tr>
<tr class="even">
<td style="text-align: left;">LiDAR shall have Vertical FOV of <span class="math inline">≥</span> 30 degrees</td>
<td style="text-align: left;">LiDAR will be mounted on the robot at least 0.75m above ground in order to create a comprehensive scan of its environment for wave propagation data analysis. The robot should be able to detect an object of 0.2 m height (height of small dog) from 2 m away.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Power consumption should be &lt; 20W</td>
<td style="text-align: left;">Minimize power consumption to achieve desired operation time.</td>
</tr>
</tbody>
</table>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_LiDAR" data-reference-type="ref" data-reference="trade_LiDAR">4.1.4</a></strong></p>
<p>The sensor configuration which meets the requirements stated in the table <a href="#tab:lidar" data-reference-type="ref" data-reference="tab:lidar"></a> while still minimizing cost and maximizing ease of integration is the <strong>Velodyne Puck</strong>. Mounting a single Puck at the front of the robot reduces the complexity of the SLAM and object detection/response algorithms and has a lower processing power requirements compared to more complex LiDAR setups. The Puck is widely used in mobile robotics projects so its specifications have been validated by many research groups who have also provided support in simulation software such as Airsim, CARLA, and other Gazebo. The Puck also supports multi-echo-technology which mitigates the interference from rain/fog/dust without loss in performance.</p>
<p>A drawback of this LiDAR configuration is that it does not provide a 360 degree view around the robot. This can be problematic when the robot makes sharp turns which increases the risk of colliding with moving objects approaching the robot’s side zone (i.e. cyclists). However, this can be mitigated in the future by installing safety blinkers to alert nearby road users at least 2 seconds before the robot is about to make a turn.</p>
<figure>
<img src="images/LidarSensorDiagram.png" id="fig:LiDAR" alt="" /><figcaption>Horizontal and vertical field of view of LiDAR configuration<span label="fig:LiDAR"></span></figcaption>
</figure>
<h3 id="gps">GPS</h3>
<p><strong>Final choice: <code>Ublox NEO-M8P-2</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>A potential solution to achieving high precision position accuracy is using a custom differential GPS system. Differential GPS adjusts real time GPS signals using a fixed known position  <span class="citation" data-cites="GPS">(Racelogic 2018)</span>. Some GPS chips (Ublox NEO-M8P) even allow the base station to move and calculate the relative position of the moving “rover” to a sub-cm accuracy. The following are the pros and cons of using a differential GPS system for PropBot.</p>
<p><strong>Custom Differential GPS Station</strong></p>
<p><strong>Pros</strong></p>
<ul>
<li><p>Provides up to cm level accuracy.</p></li>
</ul>
<p><strong>Cons</strong></p>
<ul>
<li><p>Will not work when robot loses GPS signal.</p></li>
<li><p>Will not provide too much added benefit in comparison to Real-Time Kinematic positioning systems <span class="citation" data-cites="dgps_rtk">(“Real-Time Kinematic and Differential Gps,” n.d.)</span>.</p></li>
<li><p>Base station GPS will require power.</p></li>
<li><p>Base station GPS will need to be mounted in open sky area and will need casing to shield against the elements.</p></li>
</ul>
<p>This type of system would add complexity to PropBot and make it reliant on base stations for its navigation. Since PropBot needs other sensors such as LiDAR and camera for autonomous decision making, it makes sense to use these sensors to aid in localization with normal GPS inputs. The localization algorithm that is to be used is described in a later section and boasts up to a 5cm position accuracy level.</p>
<p>Due to this, differential GPS systems will not be considered, but Real-Time Kinematic (RTK) GPS systems will be considered.</p>

<table>
<caption>Required features for GPS<span label="tab:GPS features"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">GPS system should have metre level accuracy and us GNSS.</td>
<td style="text-align: left;">According to the related tags, position data must be accurate to 0.5m (NF3.2), and at least metre level GPS accuracy will be required for the robot’s localization algorithms.</td>
</tr>
<tr class="even">
<td style="text-align: left;">GPS system should be a standalone device (no IMU) that does not do internal filtering on the position.</td>
<td style="text-align: left;">Due to the use of a localization algorithm that uses multiple inputs, the position estimate must be unfiltered for optimal results.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">GPS system should have casing that shields it from light rain, or allow for a plastic case to be easily implemented for an existing circuit board.</td>
<td style="text-align: left;">Due to time constraints and environmental conditions, a prepackaged GPS is needed that at most requires additional plastic casing to be made.</td>
</tr>
<tr class="even">
<td style="text-align: left;">GPS system should have a time-pulse (PPS) signal.</td>
<td style="text-align: left;">A time-pulse will mitigate the computer’s clock drift and ensure that the collected data is time stamped accurately.</td>
</tr>
</tbody>
</table>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_gps" data-reference-type="ref" data-reference="trade_gps">4.1.2</a></strong></p>
<p>The <strong>Ublox NEO-M8P-2</strong> has by-far the best position accuracy performance and is the only system that has an option to use RTK.</p>
<h3 id="imu-inertial-measurement-unit">IMU (Inertial Measurement Unit)</h3>
<p><strong>Final choice: <code>MPU-9250</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>The required features of the IMU are described in the table <a href="#tab:IMU features" data-reference-type="ref" data-reference="tab:IMU features"></a>.</p>
<table>
<caption>Required features for IMU<span label="tab:IMU features"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">IMU system should be a standalone device that does not do internal filtering on the position.</td>
<td style="text-align: left;">Due to the use of a localization algorithm that uses multiple inputs, the position estimate must be unfiltered for optimal results.</td>
</tr>
<tr class="even">
<td style="text-align: left;">IMU system should have casing that shields it from light rain, or allow for a plastic case to be easily implemented for an existing circuit board.</td>
<td style="text-align: left;">Due to time constraints and environmental conditions, a prepackaged IMU is needed that at most requires additional plastic casing to be made.</td>
</tr>
</tbody>
</table>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_imu" data-reference-type="ref" data-reference="trade_imu">4.1.3</a></strong></p>
<p>The <strong>MPU-9250</strong> is the best option because its accelerometer’s range is 2g, which is around 20m/s<sup>2</sup> Since the robot doesn’t move that fast or increase its speed in a sudden due to the maximum speed limit of 10 km/h (around 2.78 m/s), that range is more than enough for the PropBot. More importantly, in comparison with the other IMU option, <strong>MPU-9250</strong> has an open-source ROS driver. This will satisfy the above mentioned drivers and facilitate the integration between the IMU and the autonomy computer.</p>
<h3 id="rgb-d-camera">RGB-D Camera</h3>
<p><strong>Final choice: <code>Intel Realsense</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>In order to select an appropriate camera for forward vision many different vendors were considered. As well the existing cameras available such as the Intel Realsense were considered to see if the currently available resources are already sufficient.</p>
<p>The main considerations for selecting the camera are the camera’s connection interface and its imaging/sensor characteristics. The Jetson TX-1 is fairly limited in IO, particularly in USB 3.0 ports, in which only one exists. As a result cameras with other connectivity options like CSI-MIPI or Ethernet are preferred.</p>
<table>
<caption>Required features of camera</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">Global shutter is preferred over rolling shutter.</td>
<td style="text-align: left;"><p>Global shutter reduces imaging artifacts for fast moving objects.</p>
<p>Less artifacting improves object detection.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;">Resolution should be 720p or 1080p</td>
<td style="text-align: left;"><p>Low resolution makes it hard to resolve detail at long distance.High resolution uses too much processing power.</p>
<p>Low resolution sensors usually have bigger pixel sizes, which provides better low light imaging.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Wider FOV (but not too wide) is desired.</p>
<p>Minimum of 60 <span class="math inline">$\degree$</span> HFOV.</p></td>
<td style="text-align: left;"><p>Larger field of view allows the robot to see objects coming from the sides sooner.</p>
<p>Very high FOV lenses (fisheye) distort image, which is undesired for object detection.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;">Waterproof and/or rugged casing is desired</td>
<td style="text-align: left;"><p>Pre-made waterproofing and rugged cases would allow for more flexible mounting positions.</p>
<p>Removes the need to design custom waterproof casing which can be complex for cameras <span class="citation" data-cites="Camera">(“Compare Intel Realsense Depth Cameras (Tech Specs and Review),” n.d.)</span></p></td>
</tr>
</tbody>
</table>
<p><span id="tab:camera_req" label="tab:camera_req"></span></p>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_camera" data-reference-type="ref" data-reference="trade_camera">4.1.5</a></strong></p>
<p>It is important to note that our client has already provided us with a Intel Realsense camera. The Intel Realsense over has the second best sensor characteristics mainly due to the inclusion of global shutter. The depth data can also be used for localization. Due to its high performance and ability to be used for localization, the <strong>Intel Realsense</strong> is the best option.</p>
<p>A con of the Intel Realsense is the poor horizontal FOV of 70 degrees especially since the Leopard Imaging has a 92 degree horizontal FOV lens with 1% distortion. The low horizontal FOV means PropBot needs to rely more on LiDAR and other sensors to detect objects coming on its sides.</p>
<h2 id="robot-control">Robot Control</h2>
<p>The following figure shows all the hardware elements that are involved in the robot control subsystem. This section will elaborate on all these hardware elements.</p>
<p>Robot control involves receiving motion information from a source (RC or autonomy computer), and converting the information into a motion intention (PWM signals, CAN commands, RS-232 messages, etc.) that will be sent to the motor drivers. All of this must occur while considering inputs from the close-range sensor network and the E-stop (which is again a hardware zero speed or brake command assertion mechanism, not a power-off switch). All the information is ingested by the vehicle interface (one or more control devices) and then sent out to the various peripheral devices. The interface acts more like a command relay system, with a bit of extra functionality.</p>
<figure>
<img src="images/Robot_control_diagram.png" alt="" /><figcaption>Simplified Robot Control System Diagram</figcaption>
</figure>
<p><span id="fig:robot_control_diagram" label="fig:robot_control_diagram"></span></p>
<h3 id="vehicle-interface">Vehicle Interface</h3>
<p><strong>Final Choice: <code>Arduino Mega</code></strong></p>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to section 4.2.3 in the "Design Specifications" document in Propbot/docs/Reports</a></strong></p>
<p>The need for either drivers with integrated processors or a separate device for vehicle interfacing is motivated by the ability to have the autonomy side be hardware agnostic. Although the RoboteQ has integrated control electronics and can be daisy-chained to create a connected system, writing custom code for the RoboteQ drivers eliminates firmware portability. To ensure hardware decoupling and firmware portability and scalability, the decision was made to add in a separate controller: the "Vehicle Interface". The simplest option is an Arduino device due to its affordability, availability, and ease of use. Further, switching between various Arduino platforms requires little to no changes.</p>
<p><strong>Bi-directional interfaces</strong></p>
<p>The following table is an overview of what the vehicle interface communicates with and how.</p>
<table>
<caption>Overview of Vehicle Interface Communication</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Item</th>
<th style="text-align: left;">Interface</th>
<th style="text-align: left;">Details</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">Autonomy computer</td>
<td style="text-align: left;">USB (UART)</td>
<td style="text-align: left;">USB 2.0 or 3.0</td>
</tr>
<tr class="even">
<td style="text-align: left;">Remote controller</td>
<td style="text-align: left;">RC pulse</td>
<td style="text-align: left;">2.4GHz, 6 Channel</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Motor drivers</td>
<td style="text-align: left;">CAN</td>
<td style="text-align: left;">requires a CAN shield</td>
</tr>
</tbody>
</table>
<p><span id="tab:vi_comms" label="tab:vi_comms"></span></p>
<p><strong>Vehicle Interface and Motor Driver Communication</strong></p>
<p>The current motor drivers operate purely via PWM commands. The newly selected motor drivers - RoboteQ SBL1360A (see section <a href="#ssec:motor_drivers" data-reference-type="ref" data-reference="ssec:motor_drivers">2.4.2</a>) - use true serial (inverter twisted pairs, [-10V, +10V]), whereas the Arduino utilizes Transistor-Transistor Logic (TTL) serial, which is [0V, +3.3V/+5V]. To facilitate communication across the differing voltage levels, either resistors and level-shifters can be used on the driver side to convert to TTL, or a fully integrated RS-232 to TTL converter can be purchased. However, RS-232 would be mostly ideal for communicating with one device, such as a single motor driver. But, communicating over RS-232 to a single driver and then having that driver relay the message over CAN introduces latency. Instead, the vehicle interface should act as the master and the drivers as the slaves. Further, it is possible that more than one device will make up the vehicle interface as the number of input ports come to limit the integration of additional peripheral devices for improved emergency response, and driving capabilities. Therefore it is important to use a communication protocol that supports multiple master devices, such as CAN.</p>
<p><em>RS-232 vs. CAN</em></p>
<p>RS-232 can be accomplished via two wires and can be extended to complex multi-wire protocols. However, the main drawback of RS-232 is that the transmitter and receiver configurations are single-ended. This causes the system to be very susceptible to noise, especially at higher baud rates (up to 19.2Kbps <span class="citation" data-cites="rs232">(“How Rs232 Works,” n.d.)</span>)</p>
<p>CAN is a complex protocol, however it allows for multiple masters along with multiple connected communication nodes at a higher baud rate (up to 1Mbps for CANopen <span class="citation" data-cites="canopen">(“CANOPEN: An Application Layer Protocol for Industrial Automation,” n.d.)</span>) with more noise efficiency. Luckily, there is a lot of support on both the Arduino side and the RoboteQ side for CAN protocols (CANopen, RoboCAN, etc). In terms of hardware support, CAN adapter boards for the Arduino Mega are available so nothing custom has to be created. For these reasons, the vehicle interface will communicate with the motor drivers via CAN.</p>
<h3 id="ssec:motor_drivers">Motor Drivers</h3>
<p><strong>Final Choice: <code>RoboteQ SBL1360A</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>Currently, the system utilizes 24V/15A motor driver that is untraceable and has no datasheet online. We are assuming those motor drivers are BLDC (Brushless Direct Current) based on the similar motor drivers we find online  <span class="citation" data-cites="Current_motor_driver">(“24V 250W Brushless Motor Controller Electric Bicycle Speed Control for E-Bike and Scooter” 2019)</span>.</p>
<p>Given that the complexity of motor control will affect our approach to the rest of the self-driving system, it is necessary to move to the motor drivers that have established support and possess extensive functionality: tachometer, encoder integration, commutation sensor feedback, support for multiple communication protocols, daisy-chaining support, etc. Although implementing four such optimal motor drivers may cost over 1000 CAD, we believe it would significantly decrease the time to achieve safe non-autonomous driving capabilities and allow for more focus on the self-driving platform.</p>
<table>
<caption>Required features of motor driver<span label="tab:motioncontroller"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">Accurate speed control</td>
<td style="text-align: left;">As this robot is in initial stages, the speed is limited to 10km/h to ensure the safety of robot and other road users.This speed will allow for the robot user to achieve a small stopping distance during manual control, and easily hit the onboard E-stop if needed.</td>
</tr>
<tr class="even">
<td style="text-align: left;">Robot shall perform complex maneuvers (e.g. turn, decelerate, stop)</td>
<td style="text-align: left;">The robot must be able to perform the required maneuvers in order to appropriately navigate and avoid obstacles.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">Robot shall facilitate longitudinal motor set control via remote communication</td>
<td style="text-align: left;">The robot must be able to take commands from a remote controller. A user must be able to have control over the motion, so the longitudinal motor sets must be able to move independently.</td>
</tr>
</tbody>
</table>
<p>Given these requirements, we are now looking for either standalone motor drivers or a system of motor drivers that can be daisy-chained together to facilitate complete control of the robot. Further, cheaper motor drivers could be integrated into the system for the non-motion motors to improve braking by either de-energizing or energizing the braking system. The requirements of the motor drivers are listed in the table <a href="#tab:motioncontroller" data-reference-type="ref" data-reference="tab:motioncontroller"></a>.</p>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_motor" data-reference-type="ref" data-reference="trade_motor">4.2.2</a></strong></p>
<p>Among all the options, the <strong>RoboteQ SBL1360A</strong> best fits all the requirements outlined for the motor driver.</p>
<p>In addition, it requires no additional controller like a standalone motor driver would given that the motor driver can be daisy chained together:</p>
<blockquote>
<p>The SBL1360A accepts commands received from an RC radio, Analog Joystick, wireless modem, or microcomputer. Using CAN bus, up to 127 controllers can be networked on a single twisted pair cable. Numerous safety features are incorporated into the driver to ensure reliable and safe operation.  <span class="citation" data-cites="RoboteQ1">(“RoboteQ Sbl1360,” n.d.)</span></p>
</blockquote>
<p>Further, it is an intelligent system, and so the functionality and visibility of the system can be customized: (Note: the "controller" in the quotation below refers to the motor driver).</p>
<blockquote>
<p>The controller’s operation can be extensively automated and customized using Basic Language scripts. The driver can be configured, monitored and tuned in real time using a RoboteQ’s free PC utility. The controller can also be reprogrammed in the field with the latest features by downloading new operating software from RoboteQ.  <span class="citation" data-cites="RoboteQ2">(“RoboteQ Sbl1360a,” n.d.)</span></p>
</blockquote>
<h3 id="power-off-switch">Power-Off Switch</h3>
<p>Currently, a hardware switch connects the entire electrical system to the battery bank. In the unlikely event that power must be cut to the entire, the switch can be flipped to cut power to entire system, which acts as a <strong>power lockout assertion mechanism</strong>.</p>
<figure>
<img src="images/power_off.jpg" alt="" /><figcaption>Existing power-off switch</figcaption>
</figure>
<p><span id="fig:po_switch" label="fig:po_switch"></span></p>
<p><span id="tab:po" label="tab:po"></span></p>
<table>
<caption>Required features of power-off switch</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">The fallback ready user shall be able to kill power to the system via power-off switch.</td>
<td style="text-align: left;">In an extreme case, the switch can be flipped to cut power to the entire system.</td>
</tr>
</tbody>
</table>
<h3 id="e-stop">E-stop</h3>
<figure>
<img src="images/e_stop.JPG" id="fig:e-stop" alt="" /><figcaption>Selected E-stop button<span label="fig:e-stop"></span></figcaption>
</figure>
<p>To halt speed commands to the motor drivers, an emergency stop button will be used. The vehicle interface will be interrupted and shall put the system into "coast" in which no speed commands are sent. Provided the legacy motor drivers are swapped for ones that are fully functional, a "brake" command could be integrated (braking via inverting the wheel motor electromotive force (EMF)) and would replace "coast" in the E-stop context.</p>
<p>Additionally, a remote halt option is available via a switch on the remote controller. Again, this will not cut power to the motors, but will put the wheel motors into either "coast" ("brake" desired).</p>
<p><span id="tab:Estop" label="tab:Estop"></span></p>
<table>
<caption>Required features of e-stop</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">The fallback ready user shall be able halt motion commands to the robot via e-stop.</td>
<td style="text-align: left;">In the event of an emergency, the button can be pressed to stop sending motion commands to the system.</td>
</tr>
</tbody>
</table>
<h3 id="close-range-sensors">Close-Range Sensors</h3>
<p><strong>Final choice: <code>6 x MB1202 MaxSonar, 2 x MB7040</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>The main purpose of the close range sensors is to provide a final fallback collision avoidance mechanism for the robot. The requirements for the close-range sensor are described in the table <a href="#tab:crsensor" data-reference-type="ref" data-reference="tab:crsensor"></a>. The minimum requirements are fairly low due to the large variety of sensors with different characteristics.</p>
<table>
<caption>Required features of close range sensor<span label="tab:crsensor"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"><p>Detects long distance.</p>
<p>Minimum <span class="math inline">2</span> meters.</p></td>
<td style="text-align: left;">Longer range gives the robot more distance to react and stop.</td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Detects Wide Arc.</p>
<p>Minimum <span class="math inline">$30 \degree$</span>.</p></td>
<td style="text-align: left;">A wider arc reduces the blind spots of the robot.</td>
</tr>
<tr class="odd">
<td style="text-align: left;"><p>Good Resolution/Accuracy.</p>
<p>At most <span class="math inline">10</span> cm.</p></td>
<td style="text-align: left;">Should be accurate enough to be useful. But the main goal is not distance estimation.</td>
</tr>
<tr class="even">
<td style="text-align: left;"><p>Weather proof.</p>
<p>Minimum IPX3.</p></td>
<td style="text-align: left;">Allows the sensor to be placed in more optimal positions. No need to design a case.</td>
</tr>
</tbody>
</table>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_closerangesensor" data-reference-type="ref" data-reference="trade_closerangesensor">4.2.1</a></strong></p>
<p>Overall most sensors go far beyond our requirements for accuracy as the close-range sensors are used to detect whether an object is within a certain threshold distance rather than using its exact range values. Additionally the high sample rates of 50-60 Hz are not necessary, as PropBot moves slowly (max speed is 10km/h).</p>
<p>The sensor that is the best option is the MaxSonar. While it has high $100 price tag, no other sensor comes close in terms of detection range. It also has a good variety of digital interface options for easy integration and completely waterproof casing. The main disadvantage is the low 10Hz sample rate, but given the long 10m range and Propbot’s slow speeds, it is likely to be sufficient: given that the robot drives at a max speed of 10km/hr (2.8m/s) and stops 1 second after the stop command is given (as defined by requirement NF4.1), the sensors should trigger when the robot is at least 5m away from a obstacle (accounting for some latency in the braking system). This indicates an update rate which is larger than (2.8)/(10-5) = 0.56Hz is adequate.</p>
<p>From the comparison of sensors it shows that the MaxSonar line of ultrasonic sensors have the best performance characteristics. There are many models of the MaxSonar with different use cases. To choose the appropriate sensors we analyzed their usage on PropBot which is for a fallback to avoid collision.</p>
<p>The most desired characteristic for this use case is a wide coverage area. This is where the <strong>MB1202 MaxSonar</strong> provides the best performance with its wide beam. These wide beam sensors can be placed around the robot to provide 360 degree coverage. Additionally, two <strong>MB7040</strong> are added to do more accurate range prediction for the front and back of the robot. This is necessary as the robot primarily moves in these directions. Due to the wide beam of the MB1202, it may produce more false alarms, thus having a narrow beam sensor lets the robot more accurately see the free space in front.</p>
<p>Figure <a href="#fig:US_sensor" data-reference-type="ref" data-reference="fig:US_sensor"></a> shows the optimal sensor mounting for full coverage around the vehicle. It is important to note that the beam width and range values here are fairly conservative as the datasheet values for detection of very small objects (1 inch diameter dowel). Larger objects such as humans or vehicles can be detected at greater distances.</p>
<table>
<caption>MB1202 and MB7040<span label="tab:MB"></span></caption>
<thead>
<tr class="header">
<th style="text-align: center;">Model</th>
<th style="text-align: center;">Range</th>
<th style="text-align: center;">Beam Width</th>
<th style="text-align: center;">Connection</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: center;">4.0m</td>
<td style="text-align: center;">1.8m</td>
<td style="text-align: center;">I2C</td>
</tr>
<tr class="even">
<td style="text-align: center;">7.5m</td>
<td style="text-align: center;">0.6m</td>
<td style="text-align: center;">I2C</td>
</tr>
</tbody>
</table>
<figure>
<img src="images/UltrasonicSensorDiagram.png" alt="" /><figcaption>Ultrasonic sensor mounting and coverage</figcaption>
</figure>
<p><span id="fig:US_sensor" label="fig:US_sensor"></span></p>
<h3 id="manual-control">Manual Control</h3>
<p><strong>Final Choice: <code>FS-T6</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>The selection criteria for the remote controller is described in the table <a href="#tab:manualcontroller" data-reference-type="ref" data-reference="tab:manualcontroller"></a>.</p>
<table>
<caption>Required features of manual controller<span label="tab:manualcontroller"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
<th style="text-align: left;">Specification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">The E-stop button on the PropBot is remotely linked</td>
<td style="text-align: left;">Users do not need to get to the PropBot and press the E-stop button in emergency cases.</td>
<td style="text-align: left;">The manual control device shall have some programmable buttons or switches.</td>
</tr>
<tr class="even">
<td style="text-align: left;">Robot shall facilitate longitudinal motor set control via remote communication</td>
<td style="text-align: left;">The two sets of wheels move differently when the PropBot is making a turn.</td>
<td style="text-align: left;">The manual control device shall have two joysticks.</td>
</tr>
</tbody>
</table>
<p><em>Selection Justification</em></p>
<p>There are three types of remote controllers: infrared, voice, and radio frequency (RF). The infrared remote controller is unreliable in the sunlight and the voice remote controller can be easily affected by other non-users near the robot.</p>
<p>The RF remote controller is the best option. We want to use the remote controller to operate four basic functions, which are:</p>
<ul>
<li><p>Move the left-side wheels forward/backward</p></li>
<li><p>Move the right-side wheels forward/backward</p></li>
<li><p>Remote E-stop assertion mechanism (switch/button)</p></li>
<li><p>Remote wwitch between manual and autonomous control modes</p></li>
</ul>
<p>Hence, the remote controller should have at least four independent channels. The <strong>FS-T6</strong> is a six-channel transmitter with two joysticks and four programmable switches. This provides a joystick for each set of wheels and programmable switches for a remote kill switch and a autonomy to manual mode switch. Figure <a href="#fig:rc" data-reference-type="ref" data-reference="fig:rc">7</a> demonstrates how the four functions mentioned above are distributed on the transmitter. The remote controller receiver is <strong>FS-R6B</strong>, which is a six-channel receiver.</p>
<figure>
<img src="images/RC.png" id="fig:rc" alt="" /><figcaption>FS-T6 transmitter<span label="fig:rc"></span></figcaption>
</figure>