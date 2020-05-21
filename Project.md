<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="" xml:lang="">
<head>
  <meta charset="utf-8" />
  <meta name="generator" content="pandoc" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes" />
  <title>main</title>
  <style>
      code{white-space: pre-wrap;}
      span.smallcaps{font-variant: small-caps;}
      span.underline{text-decoration: underline;}
      div.column{display: inline-block; vertical-align: top; width: 50%;}
  </style>
  <!--[if lt IE 9]>
    <script src="//cdnjs.cloudflare.com/ajax/libs/html5shiv/3.7.3/html5shiv-printshiv.min.js"></script>
  <![endif]-->
</head>
<body>
<hr />
<p><br />
</p>
<hr />
<p><br />
<span>Design Specifications</span><br />
</p>
<hr />
<p><br />
</p>
<p>Capstone PL-116</p>
<p>April <span class="math inline">8<sup>th</sup></span>, 2020</p>
<p>Hannah Sawiuk (HS), 51196160</p>
<p>Divya Budihal (DB), 24512155</p>
<p>Yan Hong (YH), 31510150</p>
<p>Jack Guo (JG), 31373153</p>
<p>Zhaosheng Li (ZL), 43032168</p>
<hr />
<p><br />
</p>
<hr />
<p><span> name=IMU (Inertial Measurement Unit), description=<span>An electronic device that measures and reports a body’s specific force, angular rate, and sometimes the orientation of the body, using a combination of accelerometers, gyroscopes, and sometimes magnetometers  <span class="citation" data-cites="IMU">(“Inertial Measurement Unit” 2019)</span></span> </span></p>
<p><span> name=BLDC (brushless DC), description=<span>Synchronous motors powered by direct current electricity via an inverter or switching power converter</span> </span> <span> name=Differential Drive, description=<span>A two-wheeled drive system with independent actuators for each wheel. The name refers to the fact that the motion vector of the robot is sum of the independent wheel motions, something that is also true of the mechanical differential (however, this drive system does not use a mechanical differential)</span> </span> <span> name=RC (Remote Control), description=<span>An electronic device used to operate another device from a distance, typically wirelessly</span> </span> <span> name=E-Stop (Emergency Stop), description=<span>A safety mechanism used to shut off power in an emergency, when it cannot be shut down in the usual way. We use it in the context of both the physical switch on the robot as well as the remote halt command</span> </span> <span> name=FOV (Field of View), description=<span>The field of view is the extent of the observable world that is seen at any given moment</span> </span></p>
<p><span> name=SLAM (Simultaneous Localization and Mapping), description=<span>A computational algorithm of constructing or updating a map of an unknown environment while simultaneously keeping track of an agent’s location within it</span> </span></p>
<p><span> name=PWM (Pulse Width Modulation), description=<span>A method of reducing the average power delivered by an electrical signal, by effectively chopping it up into discrete parts.</span> </span></p>
<p><span> name=Dynamic Driving Task (DDT), description=<span>This term encompasses all of the real-time operational and tactical functions required to operate a vehicle</span> </span></p>
<p><span> name=Object and Event Detection and Response (OEDR), description=<span>The action of detecting an object or event near the robot and responding accordingly. This specifically refers to the subtasks of the DDT that include monitoring the driving environment  <span class="citation" data-cites="US_report">(<em>A Framework for Automated Driving System Testable Cases and Scenarios</em>, n.d.)</span></span> </span></p>
<p><span> name=Operational Design Domain (ODD), description=<span>Describes the operating domains in which the system is designed to function. ODD examples include speed range, lighting conditions, weather conditions, roadway types, etc.  <span class="citation" data-cites="US_report">(<em>A Framework for Automated Driving System Testable Cases and Scenarios</em>, n.d.)</span></span> </span></p>
<p><span> name=Operational Scenario, description=<span>The environment in which a feature is designed to function, and it is described by a set of ODDs  <span class="citation" data-cites="US_report">(<em>A Framework for Automated Driving System Testable Cases and Scenarios</em>, n.d.)</span></span> </span></p>
<p><span> name=Point Of Interest (POI), description=<span>A specific location of interest. Within the context of path-planning, a POI is a waypoint that the path must include. Within the context of propagation data collection, a POI is the point where measurements are to occur</span> </span></p>
<p><span> name=Extended Functional/Non-functional Requirement (EFR/ENFR), description=<span>Given the broad scope of the PropBot initiative and the relevance of the requirements of the initiative to the narrowed scope of our project, functional and their non-functional requirement counterparts that are out of the scope of our contributions have been renamed to "extended" functional and non-functional requirements (abbr: EFR and ENFR)</span> </span></p>
<p><span> name=National Highway Traffic Safety Administration (NHSTA), description=<span>An agency of the U.S. federal government, part of the Department of Transportation</span> </span></p>
<p><span> name=COCO Mean Average Precision (COCO mAP), description=<span>A metric used to evaluate object detection algorithms</span> </span></p>
<p><span> name=Transistor Transistor Logic (TTL), description=<span>A class of digital circuit built from transistors and resistors. It is called transistor–transistor logic because the logic function (e.g., AND) and amplification is performed by transistors. Many integrated have TTL technology. They are used in applications such as computers, industrial controls, test equipment and instrumentation, synthesizers, etc. TTL gates define a voltage below 0.5V as 0, and a voltage of 4–5V as 1. <span class="citation" data-cites="ttl">(“Transistor–Transistor Logic,” n.d.)</span></span> </span></p>
<p><span> name=Plugins, description=<span>Software components that add specific functionalities to a program.</span> </span></p>
<p><span> name=Robot Pose, description=<span>The position and orientation of a robot in the 3-D space.</span> </span></p>
<p><span> name=Robot State, description=<span>The position, velocity, orientation and angular velocity of the robot in 3-D space.</span> </span></p>
<p><span> name=World Geodetic System (wgs84), description=<span>The standard coordinate system referenced by Global Positioning System (GPS).  <span class="citation" data-cites="wgs_gps">(“World Geodetic System (Wgs84),” n.d.)</span></span> </span></p>
<h1 id="system-overview">System Overview</h1>
<h2 id="autonomy-system-overview">Autonomy System Overview</h2>
<h3 id="components-of-autonomy">Components of Autonomy</h3>
<p>The autonomy of a system is a largely dependent on its "brain". That is why the system at a high level is most easily described by the basic software components of an autonomous mobile robot. Although hardware components of this system are very important, they are moreso a "means to an end" that give the system’s software access to the right information to make meaningful decisions in a safe way. This is why our entire system is designed around the basic software components that make up an autonomous ground vehicle. These components and their interactions are illustrated in Figure <a href="#fig:high-level-sw" data-reference-type="ref" data-reference="fig:high-level-sw">1</a>. This architecture is derived from various previous autonomous mobile robot projects (ex. <em>TIGRE</em> <span class="citation" data-cites="martins_amaral_dias_almeida_almeida_silva_2013">(Martins et al. 2013)</span> and <em>CaRINA</em> <span class="citation" data-cites="fernandes_2012">(Fernandes 2012)</span>) and papers on autonomy: <span class="citation" data-cites="gobillot_lesire_doose_2014 littlefield_krontiris_kimmel_dobson_shome_bekris_2014 becker_helmle_pink_2016">(Gobillot, Lesire, and Doose 2014; Littlefield et al. 2014; Becker, Helmle, and Pink 2016)</span>.</p>
<figure>
<img src="software_high_level.png" id="fig:high-level-sw" alt="" /><figcaption>Proposed system software components<span label="fig:high-level-sw"></span></figcaption>
</figure>
<p>The diagram is color coded with the following categories:</p>
<ul>
<li><p><strong>Localization:</strong> This refers to the robot using sensor data to determine its location with respect to its environment <span class="citation" data-cites="huang_dissanayake_2016">(Huang and Dissanayake 2016)</span>. This also involves building a map of the environment it traverses through. This information is often represented in a 2D occupancy grid. For example, in Figure <a href="#fig:high-level-sw" data-reference-type="ref" data-reference="fig:high-level-sw">1</a>, in the localization block, the red dot represents the robot location, the white represents free space, black represents an obstacle, and grey represents unexplored areas.</p></li>
<li><p><strong>Motion Planning:</strong> This refers to the robot generating a path that moves the robot from its starting location to a goal without colliding with any obstacles <span class="citation" data-cites="burgard_stachniss_bennewitz_arras">(Burgard et al., n.d.)</span>. This achieved by using maps and obstacle information to generate a feasible trajectory and output velocity commands for the robot. For the sake of simplicity, we have grouped obstacle detection with motion planning, as this will drive the considerations we make throughout the document.</p></li>
<li><p><strong>Mission Command:</strong> This refers to the user-facing software component that will allow for a mission to be created and transmitted to the robot. A typical mission will consist of waypoints that are points of interest for data collection. This mission is sent to the robot motion planner so the robot can create its goal locations accordingly.</p></li>
<li><p><strong>Robot Control:</strong> This refers to taking a velocity command and generating the wheel speeds for the robot that will make the robot move in the desired direction at the desired speed.</p></li>
</ul>
<p>These components are used in the rest of the document to categorize the different aspects of our proposed system. The cited projects  <span class="citation" data-cites="martins_amaral_dias_almeida_almeida_silva_2013 fernandes_2012">(Martins et al. 2013; Fernandes 2012)</span> use similar categories as us to describe their software. This is because each of the components have well-defined inputs and outputs that do not change regardless of the specific algorithms or packages that are used to implement the components. For example, localization will always output a map with the robot’s position, reglardless of the specific type of localization package used.</p>
<p>Dividing our project into these subsystems have helped us modularize our software and hardware as well as helped us evaluate our priorities. For example, it is useful to understand that the mission command must interface with the motion planning, but it is unconcerned with what localization is doing. Using these distinct categories we are able to define the selection criteria for their relevant hardware and software.</p>
<h3 id="summary-of-our-contributions">Summary of our Contributions</h3>
<p>Our project has focused on the systems level design of the hardware and software components for Propbot’s autonomy package. In addition our contributions include the development of the key software components of the autonomy package, as well as the build up of a hollistic simulation environment to test software with.</p>
<p>More specifically our contributions are as follows:</p>
<p><strong>Hardware</strong></p>
<ul>
<li><p>Evaluation of the legacy electro-mechanical system and proposing new electrical system components.</p></li>
<li><p>Evaluation the legacy sensor suite and selecting a new autonomy sensor suite.</p></li>
<li><p>Design of a comprehensive connection diagram outlining system integration, as well as sensor mounting guidelines for the robot.</p></li>
<li><p>Developing a vehicle interface firmware stack for interfacing with the drive system, the autonomy computer, and peripheral sensors.</p></li>
<li><p>Demonstration of the of tele-operation, close-range obstacle avoidance, and vehicle firmware on a surrogate robot (small amateur remote control car).</p></li>
</ul>
<p><strong>Software</strong></p>
<ul>
<li><p>Development of an autonomy package so a robot will safely follow a programmed route throughout campus.</p></li>
<li><p>The integration of sensors for situational awareness and position estimation that improve the robot’s safety and navigation features</p></li>
<li><p>Development of a mission command centre graphical user interface (GUI) package so that the user can configure a mission and monitor its progress remotely</p></li>
<li><p>Development of a simulation package which integrates the sensor suite, the Robot’s 3D model, and a custom simulation environment which mimics the robot’s operational zones in the real world.</p></li>
</ul>
<p><strong>Software</strong></p>
<h3 id="safety">Safety</h3>
<p>It is important to note that with all autonomous systems, safety is of the utmost priority. The reason that "Safety" is not one of the categories illustrated in the above section is that safety is an important consideration across <em>all</em> subsystems. Throughout our design document, there are statements labelled "<strong>Safety Feature</strong>" that specifically highlight the safety considerations in certain design decisions. These decisions are explained in .</p>
<p>The following is a list of safety features and the page numbers on which they are mentioned:</p>
<h2 id="legacy-system">Legacy System</h2>
<p>Propbot is a six-wheel autonomous robot developed by UBC Radio Science Lab (RSL). The RSL conducts a lot of research on wireless systems, which requires a lot of wireless data measurement. Researchers can utilize the robot to deliver the data measurement equipment and avoid recording location data manually.</p>
<p>Figure <a href="#fig:propbot_formation" data-reference-type="ref" data-reference="fig:propbot_formation">[fig:propbot_formation]</a> illustrates the current formation of Propbot.</p>
<figure>
<img src="Images/rendered_propbot.jpg" alt="" /><figcaption>Rendering of the Propbot CAD</figcaption>
</figure>
<p><span id="fig:propbot_formation" label="fig:propbot_formation">[fig:propbot_formation]</span></p>
<p>Currently, the robot is powered by two 36 V lithium ion batteries in parallel. The power of the batteries is sent to four DC/DC step-down converters and an emergency stop (E-stop) button. The six wheels are controlled by six independent brushless DC motors but only four of them receive power from the DC/DC converters.</p>
<p>The user can send commands to the vehicle interface, through Ethernet. After receiving those commands, the vehicle interface sends Pulse Width Modulation (PWM) signal to the wheel’s motors.</p>
<p>However, the electrical system is not currently safe or operational as several components including the DC/DC and brushless motors are not performing as expected and the wires connecting the system components can easily be loosened. These faults have led to the malfunction of the E-stop button and the vehicle drive module. <strong>For more information on the existing robot, please refer to Appendix <a href="#current state" data-reference-type="ref" data-reference="current state">5</a></strong>.</p>
<h2 id="proposed-system">Proposed System</h2>
<p>Figure <a href="#fig:high-level-hw-combined" data-reference-type="ref" data-reference="fig:high-level-hw-combined">2</a> shows our proposed system, at a high level and each component is described below.</p>
<figure>
<img src="combined_robot.png" id="fig:high-level-hw-combined" alt="" /><figcaption>High-level system architecture<span label="fig:high-level-hw-combined"></span></figcaption>
</figure>
<p><em>Vehicle Interface</em></p>
<p>The vehicle comprises the mechanical system along with the motors, the motor drivers, vehicle interface/control module (which may be one or more device), RC link, e-stop, and the power system. The choice to separate the vehicle interface from autonomy computer is due to the following factors:</p>
<ol>
<li><p>The autonomy computer will be processing all the situational awareness sensors and running the autonomy algorithms, which requires a lot of processing power. If the autonomy computer was responsible for the emergency stop and motor driving, the latency caused by the other processes would decrease the reaction time of the vehicle could cause collisions.</p></li>
<li><p>The vehicle interface will allow the remote controller to interface on the lowest level. This ensures that manual control is decoupled from the autonomy computer, which is not a Real Time Operating System, and thus does not have real time guarantees.</p></li>
<li><p>The close-range sensors should be able to halt the robot’s movement as quick as possible. Feeding the sensor network into the vehicle interface ensures that the triggering of the sensors will be prioritized. This also satisfies requirement EF5.1 for manual control.</p></li>
<li><p>The autonomy computer is not suitable for interfaces via GPIO.</p></li>
</ol>
<p>The choice to use a dedicated vehicle interface ensures that the system that interfaces with the motors is real-time safe. Since the vehicle autonomy computer uses a Linux OS, it is not real-time safe and its processes could potentially fail during operation. Having a separate vehicle interface removes issues caused by software processes dying, latency, and low frequency updates from the autonomy software.</p>
<p><em>Close Range Sensors</em></p>
<p>As mentioned above, the close-range sensors are active even in manual mode because they are connected directly to the vehicle interface, thus bypassing the autonomy computer. This satisfies requirement EF5.1.</p>
<p>The choice to connect close-range sensors directly to the vehicle interface ensures that there is "last-minute" collision avoidance in the event of miscalculations by the autonomy stack or erroneous remote commands by the user. This ensures that on the lowest level, there is some form of automatic collision avoidance for small distances.</p>
<p><em>Sensors</em></p>
<p>These include the situational awareness and position estimation sensors which will provide the robot with an understanding of its surroundings and its current state. These sensors will be used for localization, motion planning, and robot control.</p>
<p><em>E-Stop</em></p>
<p><strong>Note: this is not a power-off switch and does NOT cut power to any systems.</strong></p>
<p>The E-Stop serves as an emergency stop for the vehicle. As shown, the emergency stopping capabilities can be activated by the vehicle controller. Once the E-stop button is pressed, the vehicle controller stops sending any PWM signal to the wheels’ motors and activates the brake inside each motor. But there is still a potential hazard. When the E-stop is pressed and the robot is on a downhill, the brakes in the motors can be engaged but the robot may keep slipping. Due to our time constraint, a mechanical brake system is necessary for the future capstone teams to implement on the robot.</p>
<p>Although the current E-stop is not guaranteed to fully stop the robot, especially when the robot is on a downhill surface, it is still useful on many surfaces, given that the batteries are able to supply enough current to the motors. An on-board E-stop allows road users (an important stakeholder for our project) to press the button on the robot itself if they notice unwanted behaviour. This concern is taken into account by project constraint C1.5 which limits the operation of the robot to flat terrain.</p>
<p><em>Power-Off Switch</em></p>
<p>For very extreme situations in which power to the system must be completely cut (power lockout), there is an existing switch that can sever the entire system’s connection to the battery bank.</p>
<p>This switch allows road users as well as the robot use to cut power to the robot in emergency cases if necessary.</p>
<p><em>Mission Command Centre</em></p>
<p>The robot reports its position and status to the mission command center via wireless link. The mission command center can be either a desktop at the Radio Science Lab or a laptop that a tester uses to monitor the robot, as long as the desktop or the laptop has <em>Linux</em> operating system. For our capstone team, the mission command center refers to the latter, but we still develop a software package that is compatible with the desktop at RSL. According to the mission command centre requirements in our <em>Requirements Document</em>, the wireless link between the robot and the mission command center allows for a limited set of commands: mission start, mission end, and mission upload.</p>
<p><em>Vehicle Autonomy Computer</em></p>
<p>The autonomy computer brings together the localization, motion planning, and control of the robot. The algorithms running on the computer take in the sensor information to generate its “world” and then makes motion decisions based off of the surroundings and the user-generated path. It is important to note, as listed in C1.3, the autonomy computer has already been chosen and acquired by the client. Thus, the autonomy computer is the NVIDIA Jetson TX1, and it is referenced in the following sections.</p>
<h1 id="hardware">Hardware Architecture</h1>
<h2 id="overview">Overview</h2>
<p>Figure <a href="#fig:high-level-hw" data-reference-type="ref" data-reference="fig:high-level-hw">3</a> provides an overview of the entire hardware architecture and shows the categories that each piece of hardware belong to. Figure <a href="#fig:hardware-com-protocl" data-reference-type="ref" data-reference="fig:hardware-com-protocl">4</a> shows the communication protocol for each wired communication in the hardware architecture. The decision to use the sensors in the dotted box in Figure <a href="#fig:high-level-hw" data-reference-type="ref" data-reference="fig:high-level-hw">3</a> and the specific hardware selected is described in the following sections.</p>
<figure>
<img src="Images/Updated_hardward_diagram.png" id="fig:high-level-hw" alt="" /><figcaption>Proposed hardware architecture<span label="fig:high-level-hw"></span></figcaption>
</figure>
<figure>
<img src="Images/HardwareArchitecture.png" id="fig:hardware-com-protocl" alt="" /><figcaption>Communication protocol for wired communication<span label="fig:hardware-com-protocl"></span></figcaption>
</figure>
<h2 id="component-decisions">Component Decisions</h2>
<p>For all decided components, descriptions of the sensors and reasons for the decisions will be provided in the proceeding sections. Some components have still not been decided upon. These components include a mechanical brake, the autonomy hardware mounting system, wire harnesses, and an encoder mounting system, which all belong to the category of general mechanical components. All the undecided components are not critical to the early system design as they mostly pertain to field testing which will occur later in the project. Please refer to Appendix <a href="#future_work" data-reference-type="ref" data-reference="future_work">7</a> for more information on the undecided components.</p>
<p>Based on all the decided hardware components, a power consumption budget is provided in Table <a href="#tab:power" data-reference-type="ref" data-reference="tab:power">[tab:power]</a>. Each battery on the robot supplies 540 Watts per hour. According to the power budget, four batteries will be needed to satisfy the operation duration requirement of 1.5 hours (NF1.2). Currently only two batteries are installed on the robot so it is recommended that two more be added in the future.</p>
<table>
<caption>Power consumption budget<span label="tab:power"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;"><strong>Hardware Components</strong></th>
<th style="text-align: left;"><strong>Power/Unit (W)</strong></th>
<th style="text-align: left;"><strong>Quantity</strong></th>
<th style="text-align: left;"><strong>Total (W)</strong></th>
<th style="text-align: left;"><strong>Reference</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">0.1</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">0.1</td>
<td style="text-align: left;"> <span class="citation" data-cites="rc_receiver">(“RC Receiver Power Consumption,” n.d.)</span></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">0.1155</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">0.1155</td>
<td style="text-align: left;"> <span class="citation" data-cites="gps_power">(“GPS Power Consumption,” n.d.)</span></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;"> <span class="citation" data-cites="antenna_power">(“GPS Antenna Power Consumption,” n.d.)</span></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">0.0072</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">0.0072</td>
<td style="text-align: left;"> <span class="citation" data-cites="imu_power">(“IMU Power Consumption,” n.d.)</span></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">0.245</td>
<td style="text-align: left;">4</td>
<td style="text-align: left;">0.98</td>
<td style="text-align: left;"> <span class="citation" data-cites="encoder_power">(“Encoder Power Consumption,” n.d.)</span></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">0.017</td>
<td style="text-align: left;">8</td>
<td style="text-align: left;">0.136</td>
<td style="text-align: left;"> <span class="citation" data-cites="us_power">(“Ultrasonic Sensor Power Consumption,” n.d.)</span></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">8</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">8</td>
<td style="text-align: left;"> <span class="citation" data-cites="lidar_power">(“Lidar Power Consumption,” n.d.)</span></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">3.5</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">3.5</td>
<td style="text-align: left;"> <span class="citation" data-cites="camera_power">(“RGB-d Camera Power Consumption,” n.d.)</span></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">15</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">15</td>
<td style="text-align: left;"> <span class="citation" data-cites="tx1_power">(“NVIDIA Jetson Tx1 Power Consumption,” n.d.)</span></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">0.34</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">0.34</td>
<td style="text-align: left;"> <span class="citation" data-cites="arduino_power">(“Vehicle Interface Power Consumption,” n.d.)</span></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">480</td>
<td style="text-align: left;">4</td>
<td style="text-align: left;">1920</td>
<td style="text-align: left;"> <span class="citation" data-cites="driver_power">(“Motor Driver Power Consumption,” n.d.)</span></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">130</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">130</td>
<td style="text-align: left;"> <span class="citation" data-cites="rf_equip_power">(“RF Equipment Power Consumption,” n.d.)</span></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
</tbody>
</table>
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
<p>The required features for the LiDAR are described in Table <a href="#tab:lidar" data-reference-type="ref" data-reference="tab:lidar">[tab:lidar]</a>.</p>
<table>
<caption>Required features of LiDAR<span label="tab:lidar"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">O4.2</td>
<td style="text-align: left;">LiDAR shall have high sunlight resistance.</td>
<td style="text-align: left;">Intense sunlight can prevent scanner from being able to read its own returning light pulses.</td>
</tr>
<tr class="even">
<td style="text-align: left;">O4.1</td>
<td style="text-align: left;">LiDAR shall support hardware or software methods to mitigate interference from rain/fog/dust</td>
<td style="text-align: left;">Precipitation can interfere with LiDARs ability to detect obstacles by reducing the intensity of the signal reflected from the target or by causing false positive detections.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">O4.1, O4.2</td>
<td style="text-align: left;">LiDAR shall have built-in temperature control system and operating range between -20<span class="math inline"><em></em><sup>∘</sup></span>C to 50<span class="math inline"><em></em><sup>∘</sup></span>C</td>
<td style="text-align: left;">Varying the temperature will vary the Wavelength of semiconductor laser. This will result in inaccurate detection of the returning laser beams</td>
</tr>
<tr class="even">
<td style="text-align: left;">O4.1</td>
<td style="text-align: left;">LiDAR shall have environmental rating of at least IP67 (protection from dust and water)</td>
<td style="text-align: left;">Robot will be in operating outdoors in various weather conditions.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">F1.2</td>
<td style="text-align: left;">Sample rate 200000 points/sec</td>
<td style="text-align: left;">Capturing higher amounts of data-points results in more reliable mapping, localization, and moving object detection.</td>
</tr>
<tr class="even">
<td style="text-align: left;">F1.2, O2.1</td>
<td style="text-align: left;">LiDAR shall have distance range &gt; 40m</td>
<td style="text-align: left;">Robot travels at a maximum speed of 10km/h (4m/s).</td>
</tr>
<tr class="odd">
<td style="text-align: left;">F2.1, F2.2, F2.3, NF2.1</td>
<td style="text-align: left;">LiDAR shall have Horizontal FOV of <span class="math inline">≥</span> 270 degrees</td>
<td style="text-align: left;">Robot should be able to track objects in its frontal and side zone.</td>
</tr>
<tr class="even">
<td style="text-align: left;">F2.1, NF2.1</td>
<td style="text-align: left;">LiDAR shall have Vertical FOV of <span class="math inline">≥</span> 30 degrees</td>
<td style="text-align: left;">LiDAR will be mounted on the robot at least 0.75m above ground in order to create a comprehensive scan of its environment for wave propagation data analysis. The robot should be able to detect an object of 0.2 m height (height of small dog) from 2 m away.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">NF1.2</td>
<td style="text-align: left;">Power consumption should be &lt; 20W</td>
<td style="text-align: left;">Minimize power consumption to achieve desired operation time.</td>
</tr>
</tbody>
</table>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_LiDAR" data-reference-type="ref" data-reference="trade_LiDAR">4.1.4</a></strong></p>
<p>The sensor configuration which meets the requirements stated in Table <a href="#tab:lidar" data-reference-type="ref" data-reference="tab:lidar">[tab:lidar]</a> while still minimizing cost and maximizing ease of integration is the <strong>Velodyne Puck</strong>. Mounting a single Puck at the front of the robot reduces the complexity of the SLAM and object detection/response algorithms and has a lower processing power requirements compared to more complex LiDAR setups. The Puck is widely used in mobile robotics projects so its specifications have been validated by many research groups who have also provided support in simulation software such as Airsim, CARLA, and other Gazebo . The Puck also supports multi-echo-technology which mitigates the interference from rain/fog/dust without loss in performance.</p>
<p>A drawback of this LiDAR configuration is that it does not provide a 360 degree view around the robot. This can be problematic when the robot makes sharp turns which increases the risk of colliding with moving objects approaching the robot’s side zone (i.e. cyclists). However, this can be mitigated in the future by installing safety blinkers to alert nearby road users at least 2 seconds before the robot is about to make a turn.</p>
<figure>
<img src="Images/LidarSensorDiagram.png" id="fig:LiDAR" alt="" /><figcaption>Horizontal and vertical field of view of LiDAR configuration<span label="fig:LiDAR"></span></figcaption>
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
<p>The required features of the GPS are described in Table <a href="#tab:GPS features" data-reference-type="ref" data-reference="tab:GPS features">[tab:GPS features]</a>.</p>
<table>
<caption>Required features for GPS<span label="tab:GPS features"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">NF3.2</td>
<td style="text-align: left;">GPS system should have metre level accuracy and us GNSS.</td>
<td style="text-align: left;">According to the related tags, position data must be accurate to 0.5m (NF3.2), and at least metre level GPS accuracy will be required for the robot’s localization algorithms.</td>
</tr>
<tr class="even">
<td style="text-align: left;">NF3.2</td>
<td style="text-align: left;">GPS system should be a standalone device (no IMU) that does not do internal filtering on the position.</td>
<td style="text-align: left;">Due to the use of a localization algorithm that uses multiple inputs, the position estimate must be unfiltered for optimal results.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">O4.1</td>
<td style="text-align: left;">GPS system should have casing that shields it from light rain, or allow for a plastic case to be easily implemented for an existing circuit board.</td>
<td style="text-align: left;">Due to time constraints and environmental conditions, a prepackaged GPS is needed that at most requires additional plastic casing to be made.</td>
</tr>
<tr class="even">
<td style="text-align: left;">NF3.2</td>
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
<p>The required features of the IMU are described in Table <a href="#tab:IMU features" data-reference-type="ref" data-reference="tab:IMU features">[tab:IMU features]</a>.</p>
<table>
<caption>Required features for IMU<span label="tab:IMU features"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">NF3.2</td>
<td style="text-align: left;">IMU system should be a standalone device that does not do internal filtering on the position.</td>
<td style="text-align: left;">Due to the use of a localization algorithm that uses multiple inputs, the position estimate must be unfiltered for optimal results.</td>
</tr>
<tr class="even">
<td style="text-align: left;">O4.1</td>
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
<p>The main considerations for selecting the camera are the camera’s connection interface and its imaging/sensor characteristics. The Jetson TX-1 is fairly limited in IO, particularly in USB 3.0 ports, in which only one exists. As a result cameras with other connectivity options like CSI-MIPI or Ethernet are preferred. The required features of the camera are described in Table <a href="#tab:camera_req" data-reference-type="ref" data-reference="tab:camera_req">[tab:camera_req]</a>.</p>
<table>
<caption>Required features of camera</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">O2.1, O3.2, O3.4, F1.2</td>
<td style="text-align: left;">Global shutter is preferred over rolling shutter.</td>
<td style="text-align: left;"><p>Global shutter reduces imaging artifacts for fast moving objects.</p>
<p>Less artifacting improves object detection.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;">F2.2, NF2.1</td>
<td style="text-align: left;">Resolution should be 720p or 1080p</td>
<td style="text-align: left;"><p>Low resolution makes it hard to resolve detail at long distance.High resolution uses too much processing power.</p>
<p>Low resolution sensors usually have bigger pixel sizes, which provides better low light imaging.</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;">F2.3, EF3.3</td>
<td style="text-align: left;"><p>Wider FOV (but not too wide) is desired.</p>
<p>Minimum of 60 <span class="math inline">$\degree$</span> HFOV.</p></td>
<td style="text-align: left;"><p>Larger field of view allows the robot to see objects coming from the sides sooner.</p>
<p>Very high FOV lenses (fisheye) distort image, which is undesired for object detection.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;">O4.1</td>
<td style="text-align: left;">Waterproof and/or rugged casing is desired</td>
<td style="text-align: left;"><p>Pre-made waterproofing and rugged cases would allow for more flexible mounting positions.</p>
<p>Removes the need to design custom waterproof casing which can be complex for cameras <span class="citation" data-cites="Camera">(“Compare Intel Realsense Depth Cameras (Tech Specs and Review),” n.d.)</span></p></td>
</tr>
</tbody>
</table>
<p><span id="tab:camera_req" label="tab:camera_req">[tab:camera_req]</span></p>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_camera" data-reference-type="ref" data-reference="trade_camera">4.1.5</a></strong></p>
<p>It is important to note that our client has already provided us with a Intel Realsense camera. The Intel Realsense over has the second best sensor characteristics mainly due to the inclusion of global shutter. The depth data can also be used for localization. Due to its high performance and ability to be used for localization, the <strong>Intel Realsense</strong> is the best option.</p>
<p>A con of the Intel Realsense is the poor horizontal FOV of 70 degrees especially since the Leopard Imaging has a 92 degree horizontal FOV lens with 1% distortion. The low horizontal FOV means PropBot needs to rely more on LiDAR and other sensors to detect objects coming on its sides.</p>
<h2 id="robot-control">Robot Control</h2>
<p>Figure <a href="#fig:robot_control_diagram" data-reference-type="ref" data-reference="fig:robot_control_diagram">[fig:robot_control_diagram]</a> shows all the hardware elements that are involved in the robot control subsystem. This section will elaborate on all these hardware elements.</p>
<p>Robot control involves receiving motion information from a source (RC or autonomy computer), and converting the information into a motion intention (PWM signals, CAN commands, RS-232 messages, etc.) that will be sent to the motor drivers. All of this must occur while considering inputs from the close-range sensor network and the E-stop (which is again a hardware zero speed or brake command assertion mechanism, not a power-off switch). All the information is ingested by the vehicle interface (one or more control devices) and then sent out to the various peripheral devices. The interface acts more like a command relay system, with a bit of extra functionality.</p>
<figure>
<img src="Images/Robot_control_diagram.png" alt="" /><figcaption>Simplified Robot Control System Diagram</figcaption>
</figure>
<p><span id="fig:robot_control_diagram" label="fig:robot_control_diagram">[fig:robot_control_diagram]</span></p>
<h3 id="vehicle-interface">Vehicle Interface</h3>
<p><strong>Final Choice: <code>Arduino Mega</code></strong></p>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to section <a href="#trade_vehicleinterface" data-reference-type="ref" data-reference="trade_vehicleinterface">4.2.3</a></strong></p>
<p>The need for either drivers with integrated processors or a separate device for vehicle interfacing is motivated by the ability to have the autonomy side be hardware agnostic. Although the RoboteQ has integrated control electronics and can be daisy-chained to create a connected system, writing custom code for the RoboteQ drivers eliminates firmware portability. To ensure hardware decoupling and firmware portability and scalability, the decision was made to add in a separate controller: the "Vehicle Interface". The simplest option is an Arduino device due to its affordability, availability, and ease of use. Further, switching between various Arduino platforms requires little to no changes.</p>
<p><strong>Bi-directional interfaces</strong></p>
<p>Table <a href="#tab:vi_comms" data-reference-type="ref" data-reference="tab:vi_comms">[tab:vi_comms]</a> is an overview of what the vehicle interface communicates with and how</p>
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
<p><span id="tab:vi_comms" label="tab:vi_comms">[tab:vi_comms]</span></p>
<p><strong>Vehicle Interface and Motor Driver Communication</strong></p>
<p>The current motor drivers operate purely via PWM commands. The newly selected motor drivers - RoboteQ SBL1360A (see section <a href="#ssec:motor_drivers" data-reference-type="ref" data-reference="ssec:motor_drivers">2.4.2</a>) - use true serial (inverter twisted pairs, [-10V, +10V]), whereas the Arduino utilizes Transistor-Transistor Logic (TTL) serial, which is [0V, +3.3V/+5V]. To facilitate communication across the differing voltage levels, either resistors and level-shifters can be used on the driver side to convert to TTL, or a fully integrated RS-232 to TTL converter can be purchased. However, RS-232 would be mostly ideal for communicating with one device, such as a single motor driver. But, communicating over RS-232 to a single driver and then having that driver relay the message over CAN introduces latency. Instead, the vehicle interface should act as the master and the drivers as the slaves. Further, it is possible that more than one device will make up the vehicle interface as the number of input ports come to limit the integration of additional peripheral devices for improved emergency response, and driving capabilities. Therefore it is important to use a communication protocol that supports multiple master devices, such as CAN.</p>
<p><em>RS-232 vs. CAN</em></p>
<p>RS-232 can be accomplished via two wires and can be extended to complex multi-wire protocols. However, the main drawback of RS-232 is that the transmitter and receiver configurations are single-ended. This causes the system to be very susceptible to noise, especially at higher baud rates (up to 19.2Kbps <span class="citation" data-cites="rs232">(“How Rs232 Works,” n.d.)</span>)</p>
<p>CAN is a complex protocol, however it allows for multiple masters along with multiple connected communication nodes at a higher baud rate (up to 1Mbps for CANopen <span class="citation" data-cites="canopen">(“CANOPEN: An Application Layer Protocol for Industrial Automation,” n.d.)</span>) with more noise efficiency. Luckily, there is a lot of support on both the Arduino side and the RoboteQ side for CAN protocols (CANopen, RoboCAN, etc). In terms of hardware support, CAN adapter boards for the Arduino Mega are available so nothing custom has to be created. For these reasons, the vehicle interface will communicate with the motor drivers via CAN.</p>
<h3 id="ssec:motor_drivers">Motor Drivers</h3>
<p><strong>Final Choice: <code>RoboteQ SBL1360A</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>Currently, the system utilizes 24V/15A motor driver that is untraceable and has no datasheet online. We are assuming those motor drivers are BLDC (Brushless Direct Current) based on the similar motor drivers we find online  <span class="citation" data-cites="Current_motor_driver">(“24V 250W Brushless Motor Controller Electric Bicycle Speed Control for E-Bike and Scooter” 2019)</span>.</p>
<p>Given that the complexity of motor control will affect our approach to the rest of the self-driving system, it is necessary to move to the motor drivers that have established support and possess extensive functionality: tachometer, encoder integration, commutation sensor feedback, support for multiple communication protocols, daisy-chaining support, etc. . Although implementing four such optimal motor drivers may cost over 1000 CAD, we believe it would significantly decrease the time to achieve safe non-autonomous driving capabilities and allow for more focus on the self-driving platform.</p>
<table>
<caption>Required features of motor driver<span label="tab:motioncontroller"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">O2.1</td>
<td style="text-align: left;">Accurate speed control</td>
<td style="text-align: left;">As this robot is in initial stages, the speed is limited to 10km/h to ensure the safety of robot and other road users.This speed will allow for the robot user to achieve a small stopping distance during manual control, and easily hit the onboard E-stop if needed.</td>
</tr>
<tr class="even">
<td style="text-align: left;">F2.1</td>
<td style="text-align: left;">Robot shall perform complex maneuvers (e.g. turn, decelerate, stop)</td>
<td style="text-align: left;">The robot must be able to perform the required maneuvers in order to appropriately navigate and avoid obstacles.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">F5.3</td>
<td style="text-align: left;">Robot shall facilitate longitudinal motor set control via remote communication</td>
<td style="text-align: left;">The robot must be able to take commands from a remote controller. A user must be able to have control over the motion, so the longitudinal motor sets must be able to move independently.</td>
</tr>
</tbody>
</table>
<p>Given these requirements, we are now looking for either standalone motor drivers or a system of motor drivers that can be daisy-chained together to facilitate complete control of the robot. Further, cheaper motor drivers could be integrated into the system for the non-motion motors to improve braking by either de-energizing or energizing the braking system. The requirements of the motor drivers are listed in Table <a href="#tab:motioncontroller" data-reference-type="ref" data-reference="tab:motioncontroller">[tab:motioncontroller]</a>.</p>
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
<img src="Images/power_off.jpg" alt="" /><figcaption>Existing power-off switch</figcaption>
</figure>
<p><span id="fig:po_switch" label="fig:po_switch">[fig:po_switch]</span></p>
<p><span id="tab:po" label="tab:po">[tab:po]</span></p>
<table>
<caption>Required features of power-off switch</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">F4.1</td>
<td style="text-align: left;">The fallback ready user shall be able to kill power to the system via power-off switch.</td>
<td style="text-align: left;">In an extreme case, the switch can be flipped to cut power to the entire system.</td>
</tr>
</tbody>
</table>
<h3 id="e-stop">E-stop</h3>
<figure>
<img src="Images/e_stop.JPG" id="fig:e-stop" alt="" /><figcaption>Selected E-stop button<span label="fig:e-stop"></span></figcaption>
</figure>
<p>To halt speed commands to the motor drivers, an emergency stop button will be used. The vehicle interface will be interrupted and shall put the system into "coast" in which no speed commands are sent. Provided the legacy motor drivers are swapped for ones that are fully functional, a "brake" command could be integrated (braking via inverting the wheel motor electromotive force (EMF)) and would replace "coast" in the E-stop context.</p>
<p>Additionally, a remote halt option is available via a switch on the remote controller. Again, this will not cut power to the motors, but will put the wheel motors into either "coast" ("brake" desired).</p>
<p><span id="tab:Estop" label="tab:Estop">[tab:Estop]</span></p>
<table>
<caption>Required features of e-stop</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">F4.2</td>
<td style="text-align: left;">The fallback ready user shall be able halt motion commands to the robot via e-stop.</td>
<td style="text-align: left;">In the event of an emergency, the button can be pressed to stop sending motion commands to the system.</td>
</tr>
</tbody>
</table>
<h3 id="close-range-sensors">Close-Range Sensors</h3>
<p><strong>Final choice: <code>6 x MB1202 MaxSonar, 2 x MB7040</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>The main purpose of the close range sensors is to provide a final fallback collision avoidance mechanism for the robot. The requirements for the close-range sensor are described in Table <a href="#tab:crsensor" data-reference-type="ref" data-reference="tab:crsensor">[tab:crsensor]</a>. The minimum requirements are fairly low due to the large variety of sensors with different characteristics.</p>
<table>
<caption>Required features of close range sensor<span label="tab:crsensor"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">F2.1, NF2.1</td>
<td style="text-align: left;"><p>Detects long distance.</p>
<p>Minimum <span class="math inline">2</span> meters.</p></td>
<td style="text-align: left;">Longer range gives the robot more distance to react and stop.</td>
</tr>
<tr class="even">
<td style="text-align: left;">F2.1, F2.3</td>
<td style="text-align: left;"><p>Detects Wide Arc.</p>
<p>Minimum <span class="math inline">$30 \degree$</span>.</p></td>
<td style="text-align: left;">A wider arc reduces the blind spots of the robot.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">NF2.1</td>
<td style="text-align: left;"><p>Good Resolution/Accuracy.</p>
<p>At most <span class="math inline">10</span> cm.</p></td>
<td style="text-align: left;">Should be accurate enough to be useful. But the main goal is not distance estimation.</td>
</tr>
<tr class="even">
<td style="text-align: left;">O4.1</td>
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
<p>Figure <a href="#fig:US_sensor" data-reference-type="ref" data-reference="fig:US_sensor">[fig:US_sensor]</a> shows the optimal sensor mounting for full coverage around the vehicle. It is important to note that the beam width and range values here are fairly conservative as the datasheet values for detection of very small objects (1 inch diameter dowel). Larger objects such as humans or vehicles can be detected at greater distances.</p>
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
<td style="text-align: center;">MB1202</td>
<td style="text-align: center;">4.0m</td>
<td style="text-align: center;">1.8m</td>
<td style="text-align: center;">I2C</td>
</tr>
<tr class="even">
<td style="text-align: center;">MB7040</td>
<td style="text-align: center;">7.5m</td>
<td style="text-align: center;">0.6m</td>
<td style="text-align: center;">I2C</td>
</tr>
</tbody>
</table>
<figure>
<img src="Images/UltrasonicSensorDiagram.png" alt="" /><figcaption>Ultrasonic sensor mounting and coverage</figcaption>
</figure>
<p><span id="fig:US_sensor" label="fig:US_sensor">[fig:US_sensor]</span></p>
<h3 id="manual-control">Manual Control</h3>
<p><strong>Final Choice: <code>FS-T6</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>The selection criteria for the remote controller is described in Table <a href="#tab:manualcontroller" data-reference-type="ref" data-reference="tab:manualcontroller">[tab:manualcontroller]</a>.</p>
<table>
<caption>Required features of manual controller<span label="tab:manualcontroller"></span></caption>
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
<td style="text-align: left;">F5.1, F5.4</td>
<td style="text-align: left;">The E-stop button on the PropBot is remotely linked</td>
<td style="text-align: left;">Users do not need to get to the PropBot and press the E-stop button in emergency cases.</td>
<td style="text-align: left;">The manual control device shall have some programmable buttons or switches.</td>
</tr>
<tr class="even">
<td style="text-align: left;">F5.3</td>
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
<img src="Images/RC.png" id="fig:rc" alt="" /><figcaption>FS-T6 transmitter<span label="fig:rc"></span></figcaption>
</figure>
<h1 id="software-architecture">Software Architecture</h1>
<h2 id="overview-1">Overview</h2>
<p>Our proposed software architecture heavily relies on our decision to use Robot Operating System (ROS) as our software framework.</p>
<p>The benefits of ROS are highlighted as follows  <span class="citation" data-cites="fernandes_2012">(Fernandes 2012)</span>:</p>
<ul>
<li><p>Allows for modular software design</p></li>
<li><p>Allows for easy integration of existing open-source packages.</p></li>
<li><p>Allows for collaboration with the international community</p></li>
<li><p>Allows software to be executed in a distributed system, thus balancing the computational requirements at different processing elements and PCs. This is especially relevant to the processing power limited by the Jetson TX1 in C1.4.</p></li>
</ul>
<p>The alternative to this would integrating an existing message passing layer into a custom software stack. This would add considerable complexity and take more time to implement.</p>
<p>The proposed software architecture for our ROS packages is shown in Figure <a href="#fig:propbot_sw" data-reference-type="ref" data-reference="fig:propbot_sw">[fig:propbot_sw]</a>. This figure highlights all of the custom Propbot packages that are added to carry out localization, motion planning, mission command, and robot control functions. It is important to note that unlike Figure <a href="#fig:high-level-sw" data-reference-type="ref" data-reference="fig:high-level-sw">1</a>, this figure does not include any software related to dynamic object detection. The integration of this feature is not completed, and was chosen to be completed in the future because it is difficult to integrate into a simulation environment. However, a brief overview of our standalone dynamic obstacle detection prototype is provided in Section <a href="#sec:object_detection" data-reference-type="ref" data-reference="sec:object_detection">3.4.3</a>.</p>
<p>The packages were split up in this manner to modularize our software. This allows for future developers to easily switch out specific algorithms and libraries within the "Propbot" packages to improve the capabilities of the autonomy system. The software is modular and complies with the general ROS architecture (Figure <a href="#fig:ros_arch" data-reference-type="ref" data-reference="fig:ros_arch">[fig:ros_arch]</a> in Appendix <a href="#ros_additional" data-reference-type="ref" data-reference="ros_additional">6</a> in mind, so that the open source ROS SLAM, navigation, and control packages can be used.</p>
<p>The general functionality of the packages running on each computer (Mission Command and Vehicle Autonomy) are in the diagram are described below and their specific implementation details are described in the proceeding sections:</p>
<p>Mission Command Computer:</p>
<ul>
<li><p><strong>Propbot GUI:</strong> This package has the GUI that a user can use to create a mission and monitor the robot’s mission progress. This GUI will allow a user to set waypoints on a map, and send them to . In addition, it reads in "Robot Pose" (the robot’s position and orientation) from <em>Propbot SLAM</em> and displays it.</p></li>
</ul>
<p>Vehicle Autonomy Computer:</p>
<ul>
<li><p><strong>Propbot Mission:</strong> This package takes in a mission and sends goals to <em>Propbot Navigation</em>. Using the "GPS to Robot Map Transform" from , it converts GPS coordinates specified in the mission to locations on the "Robot Map". It sends these as "Goal Waypoints" on the robot map to <em>Propbot Navigation</em> consecutively as each waypoint is reached. This package also has the ability to interface with <em>Propbot GUI</em> package to upload, start, and stop missions.</p></li>
<li><p><strong>Propbot SLAM:</strong> This package houses the robot’s SLAM algorithm. The SLAM algorithm uses sensor data, specifically GPS, IMU, lidar, and the depth data from the RGB-D camera, to generate a map of the robot’s surroundings. This map identifies the robot’s location in the world, as well as the objects the robot sees around it. We refer to this as the "Robot Map" in the figure. The SLAM package outputs this map to <em>Propbot Navigation</em> to be used for motion planning. In addition, it outputs a transform between GPS coordinates to positions on the robot map to <em>Propbot Mission</em>.</p></li>
<li><p><strong>Propbot Navigation:</strong> This package takes in a goal waypoint on the robot map and plans a feasible route for the robot. It plans a route that is free of collisions with obstacles, and it continuously updates this route plan as it received new information from <em>Propbot SLAM</em>. It then converts this route to velocity (speed and direction) commands and sends them to <em>Propbot Control</em>.</p></li>
<li><p><strong>Propbot Control:</strong> This package takes in velocity commands and translates them to left and right wheel speeds to be sent to the robot.</p></li>
<li><p><strong>Propbot State Estimation:</strong> This package accepts robot pose estimates from the SLAM algorithm as well as data from both situational awareness and positional sensors to compute the nonlinear state estimations for the robot moving in 3D space.</p></li>
<li><p><strong>Propbot Object Detection:</strong> This package detects and tracks dynamic obstacles by computing their bounding boxes with the <em>You Only Look Once (YOLO)</em> and then projecting these bounding boxes into 3D space using laser scan data and an implementation based on a pinhole camera model.</p></li>
</ul>
<p>In addition to the packages above, we have software for the vehicle interface as mentioned in Section and Section (described in Section) and software used to for simulation of the robot (described in Section). Our <em>Propbot</em> repository is split into <code>setup</code>, <code>vehicle_autonomy</code>, <code>mission_command</code>, <code>simulation</code>, <code>vehicle_interface</code>, directories to compartmentalize the software used on different processors.</p>
<figure>
<img src="Images/SW_packages.png" alt="" /><figcaption>Propbot ROS package software architecture</figcaption>
</figure>
<p><span id="fig:propbot_sw" label="fig:propbot_sw">[fig:propbot_sw]</span></p>
<h2 id="software-decisions">Software Decisions</h2>
<p>For all decided software (except drivers), descriptions of the software package and the reasons for choosing it will be provided in the proceeding sections. Some components have still not been decided upon as they depend on hardware components or do not depend on the design of the rest of the system. Please refer to Appendix <a href="#future_work" data-reference-type="ref" data-reference="future_work">7</a> for more information on the undecided components.</p>
<h2 id="localization">Localization</h2>
<h3 id="slam-package">SLAM Package</h3>
<p><strong>Final Choice: <code>Google Cartographer</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>In order for PropBot to be useful to researchers, it needs to be able to record high accuracy location data. We have defined this accuracy to be 0.5m as the wireless technologies tested by the Radio Science Lab are sensitive to obstruction from the environment. This allows for the measurements made by the research payload to have accurate data about where measurements were taken. Table <a href="#tab:localization" data-reference-type="ref" data-reference="tab:localization">[tab:localization]</a> outlines the required features of the localization software module and Figure <a href="#fig:propbot_slam" data-reference-type="ref" data-reference="fig:propbot_slam">[fig:propbot_slam]</a> shows an overview of our final choice.</p>
<figure>
<img src="Images/SLAM.png" alt="" /><figcaption>Overview of SLAM with Google Cartographer</figcaption>
</figure>
<p><span id="fig:propbot_slam" label="fig:propbot_slam">[fig:propbot_slam]</span></p>
<table>
<caption>Required features of localization<span label="tab:localization"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">F3.1, NF3.1, O6.5</td>
<td style="text-align: left;">Position estimate based multiple input sensors, rather than just GPS.</td>
<td style="text-align: left;">According to the related tags, position data must be accurate to 0.5m (NF3.1) even in an interference zone (O6.5) where a GPS signal is not present. This means additional sensors such as wheel encoders, LiDAR, camera, and IMU should be inputs to the position estimate when GPS is not present or if GPS position is not accurate to 0.5m on its own.</td>
</tr>
<tr class="even">
<td style="text-align: left;">F3.1, NF3.2, C1.3</td>
<td style="text-align: left;">Position estimate can be generated at least 1Hz.</td>
<td style="text-align: left;">Position estimate loop needs to be able to run at least 1Hz to ensure NF4.2 is satisfied. The localization module needs to be quick enough and able to handle the various sensor inputs on the Jetson TX1 (C1.3).</td>
</tr>
</tbody>
</table>
<h3 id="state-estimation-package">State Estimation Package</h3>
<p><strong>Final Choice: <code>robot_localization</code></strong></p>
<p><strong>Design</strong></p>
<p>The <code>propbot_state_estimation</code> package utilizes components from the ROS <code>robot_localization</code> package to fuse a number of input sensor data and compute the nonlinear state estimations for robots moving in 3D space. Currently <code>robot_localization</code> is the only ROS package to provide an implementation of the Extended Kalman Filter(EKF). An overview of <code>propbot_state_estimation</code> package is provided in Figure <a href="#fig:propbot_state_estimation" data-reference-type="ref" data-reference="fig:propbot_state_estimation">[fig:propbot_state_estimation]</a>. The package’s components are further described below:</p>
<ul>
<li><p><strong>EKF Localization (Odom):</strong> This state estimator node accepts a variety of continuous pose-related data and outputs a continuous robot state estimate that is locally accurate but is prone to drift over time. While this estimate cannot be used to determine the absolute state of the robot for global path planning, it is useful to the robot controller which uses this frequently updated pose information, to adjust the kinematic trajectory of the robot.</p></li>
<li><p><strong>EKF Localization (Map):</strong> This state estimator node accepts a variety of discrete pose-related data, as well as the state estimate produced by the Odom instance of this node to compute a continuous globally accurate robot state estimate.</p></li>
<li><p><strong>NavSat Transform:</strong> This node NavSat data transform node accepts GPS position data and a continuous robot state estimate from the map frame (output of the Map instance of the EKF localization node) to calculate a transform between the GPS data in the WSG84 frame and the robot state in the map frame in order to appropriately incorporate the GPS data into the robot state estimate.</p></li>
<li><p><strong>Visual Odometry:</strong> Visual odometry uses RGB and Depth data to build maps that estimate the robot’s local position and velocity in locally accurate frame (odom). Since the SLAM package Cartographer does not use RGB data to output the ’SLAM Odom Pose’ as show in Figure <a href="#fig:propbot_state_estimation" data-reference-type="ref" data-reference="fig:propbot_state_estimation">[fig:propbot_state_estimation]</a>, we use visual odometry to use RGB data to improve the robot’s state estimate in the odom frame. This estimate is fed into the Odom EKF filter for state estimation.</p>
<ul>
<li><p><strong>Final Choice:</strong> <code>rtab_map</code></p></li>
<li><p><em>Selection Criteria:</em> The selection of this package is based on compatibility with our chosen vision sensor which is the Realsense RGBD camera. This package provides an improvment to our state estimation methods, but there are no specific performance requirements that are pertinent to the project. The visual odometry package must provide state estimations in the odom frame, and shouln’t do full SLAM (involving loop closure, mapping) because this would expend an unnecessary amount processing power.</p></li>
<li><p><em>Selection Justification:</em> We specifically look at packages with existing ROS integrations that do purely localization (or have the option to do so) and support RGBD cameras. The available remaining options are <code>rpg_svo</code>, <code>dso_ros</code>, <code>ros_mono_vo</code>, and <code>viso2_ros</code>. Out of all of these packages, the only package that has thorough documentation, is maintained, and compatible with the newest version of ROS (melodic) is <code>rtab_map</code>. We choose <code>rtab_map</code> because it allows for easy integration, low risk due to regular maintenance, and has a dedicated pure localization node.</p></li>
</ul></li>
</ul>
<figure>
<img src="Images/position_esimation.png" alt="" /><figcaption>Overview of Propbot State Estimation Package</figcaption>
</figure>
<p><span id="fig:propbot_state_estimation" label="fig:propbot_state_estimation">[fig:propbot_state_estimation]</span></p>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_localization" data-reference-type="ref" data-reference="trade_localization">4.1.1</a>.</strong></p>
<p>Many of the SLAM libraries that were found online only made use of an RGB-D camera or a monocular camera. We eliminate these as options for SLAM as we would like to achieve the best position estimate by using all of the sensors on-board.</p>
<p>All of the explored packages satisfy our required features, but <strong>Google Cartographer</strong> is chosen due to its usage of the most different input sensors, highest accuracy, and continued support with ROS. Figure <a href="#fig:propbot_slam" data-reference-type="ref" data-reference="fig:propbot_slam">[fig:propbot_slam]</a> shows an overview of the Google Cartographer package. It takes in sensor data and outputs Robot Localization (Robot Pose) for <em>Propbot Mission</em> and a Robot Map for <em>Propbot Navigation</em>.</p>
<h2 id="motion-planning">Motion Planning</h2>
<h3 id="propbot-mission">Propbot Mission</h3>
<p><strong>Final Choice: <code>Custom Library: propbot_mission</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>This package must be able to execute a mission that is created by a user. The specific requirements for this package are listed in Table <a href="#tab:mission_req" data-reference-type="ref" data-reference="tab:mission_req">[tab:mission_req]</a>.</p>
<table>
<caption>Required features of Propbot Mission package</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">F1.1, NF1.3, F4.3</td>
<td style="text-align: left;">Package converts GPS coordinates of a mission to robot map waypoints and sends them to the navigation stack.</td>
<td style="text-align: left;">The user will set GPS waypoints using a GUI, so this package must be able to take in GPS waypoints and convert them to goals that the robot can interpret. .</td>
</tr>
<tr class="even">
<td style="text-align: left;">F1.3, NF1.3, F4.1</td>
<td style="text-align: left;">Package monitors mission progress (which waypoint the robot is travelling towards).</td>
<td style="text-align: left;">The user should be able to monitor the robot’s mission progress, so this package should be able to keep track of the robot’s progress. .</td>
</tr>
<tr class="odd">
<td style="text-align: left;">F1.3, F4.2, NF4.1</td>
<td style="text-align: left;">Package allows the mission to be started, paused, and stopped at any time.</td>
<td style="text-align: left;">For safety purposes, the robot should be able to stop its mission at any time if commanded. In addition, to improve the user experience and safety, the mission should also be able to "pause", such that it can be restarted after an interruption (related to the user or an external factor).</td>
</tr>
<tr class="even">
<td style="text-align: left;">F1.1, F2.5, NF1.5</td>
<td style="text-align: left;">Package should be able to receive a mission from <em>Propbot GUI</em>.</td>
<td style="text-align: left;">The package must be able to interface with the GUI, so a user can create a mission.</td>
</tr>
</tbody>
</table>
<p><span id="tab:mission_req" label="tab:mission_req">[tab:mission_req]</span></p>
<p><em>Selection Justification</em></p>
<p>The only publicly available open-source package that had the GPS waypoint capability mentioned in Table <a href="#tab:mission_req" data-reference-type="ref" data-reference="tab:mission_req">[tab:mission_req]</a> is the package <code>waypoint_nav</code> <span class="citation" data-cites="charron_2018">(Charron 2018)</span>. This package is able to accept a text file full of GPS coordinates and synchronously send them to the robot’s navigation stack. This package sends a waypoint, waits for it to be reached, and then sends the next one. This is a blocking process, and the only way to stop the mission is to kill all the processes on the robot. So, this package does not allow for missions to be started, stopped, and paused at any time. In addition, this code had poor styling, was not modular, was difficult to read, and did not allow for expansion of features.</p>
<p>This is why we have implemented our own <code>propbot_mission</code> library to satisfy the requirements for this package. The design is described below.</p>
<p><strong>Design</strong></p>
<p>The propbot library architecture and functionality is shown in Figure <a href="#fig:propbot_mission_sw" data-reference-type="ref" data-reference="fig:propbot_mission_sw">[fig:propbot_mission_sw]</a>. The classes present in this library are <em>Waypoint, Mission, and MissionHandler</em>. These classes were made with future developers at RSL in mind, as they have generic interfaces between each other that still allow for further improvement or added functionality in the future. The propbot mission library uses the Simple Action Client library by ROS to communicate with <em>Propbot Navigation</em>. It uses asynchronous communication to submit and cancel goals, and receive goal statuses. We chose to use asynchronous communication because of the reasons mentioned in the following Safety Feature.</p>
<p><span> The class that handles mission execution communicates with <em>Propot Navigation</em>, thus allowing for the the mission to be started and stopped at any given time. The use of this type of communication allows for a safe, clean, and predictable end to a robot’s mission. </span></p>
<p>If synchronous communication was used, killing all of the robot processes would be the only way to end the mission, and the exit behaviour would not be predictable. The exact functionality of the classes are further described below:</p>
<ul>
<li><p><strong>Waypoint:</strong> This is a container class that holds different waypoint types and handles the conversion between them. This class is constructed with a GPS coordinate, and it stores this information. This class uses the "GPS to Robot Map Transform" to convert its GPS coordinate to a waypoint on the Robot Map coordinate. This is used within the Mission Handler class. This satisfies the requirement in Table <a href="#tab:mission_req" data-reference-type="ref" data-reference="tab:mission_req">[tab:mission_req]</a> of being able to take in GPS waypoints and convert them into waypoints on the robot map. Since the <code>Waypoint</code> class is a container class, it can be easily expanded upon in the future to include other types of coordinates.</p></li>
<li><p><strong>Mission:</strong> This is a container class that holds a vector of Waypoint objects and has an accessor to this vector. This structure was created to provide a standard data type for missions. Its contents and functionalities can easily be expanded upon in the future without affecting existing functions. This standard data type can easily be integrated with <code>Mapviz</code> (Section <a href="#sec:mapviz_gui" data-reference-type="ref" data-reference="sec:mapviz_gui">3.6.1</a>), our <em>Propbot GUI</em>, thus satisfying the requirement in Table <a href="#tab:mission_req" data-reference-type="ref" data-reference="tab:mission_req">[tab:mission_req]</a> of being able to receive a mission from the GUI.</p></li>
<li><p><strong>Mission Handler:</strong> This class performs the majority of the mission execution function. It holds an instance of the <code>SimpleActionClient</code>, and is configured to communicate with the Propbot Navigation (as seen in Figure <a href="#fig:propbot_mission_sw" data-reference-type="ref" data-reference="fig:propbot_mission_sw">[fig:propbot_mission_sw]</a> with different asynchronous arrows). This <code>SimpleActionClient</code> is used to submit goals, cancel goals, and receive goal status from <em>Propbot Navigation</em>. <code>SimpleActionClient</code> is an asynchronous library, so goals can be submitted or cancelled at any time. However, to receive goal status notification, the class has <code>WaypointCallback</code> and this sends the next waypoint goal upon success, or ends the mission with a failure flag set. This class has a <code>Start()</code> function that starts the ‘SimpleActionClient‘ and sends the first waypoint. The <code>Pause()</code> function cancels all goals, but does not end the mission and retains the current waypoint index of the mission so it can be later resumed. The <code>Stop()</code> function cancels all goals and sets a mission finished flag to true. This satisifes the start/stop/pause requirements mentioned in Table <a href="#tab:mission_req" data-reference-type="ref" data-reference="tab:mission_req">[tab:mission_req]</a>. This class also outputs "Mission Progress" in the form of the current waypoint number, whether the mission has ended, and whether the mission has failed, thus also fulfilling the mission progress requirement.</p></li>
</ul>
<figure>
<img src="Images/propbot_mission_struct.png" alt="" /><figcaption>Propbot mission package software architecture</figcaption>
</figure>
<p><span id="fig:propbot_mission_sw" label="fig:propbot_mission_sw">[fig:propbot_mission_sw]</span></p>
<h3 id="propbot-navigation">Propbot Navigation</h3>
<p>The ROS <code>move_base</code> package provides a framework for robot navigation stack by linking various plugins to move a robot from its current position to a desired goal position. An overview of the <code>move_base</code> package is provided in Figure <a href="#fig:propbot_nav" data-reference-type="ref" data-reference="fig:propbot_nav">[fig:propbot_nav]</a>. The package’s components are further described below:</p>
<ul>
<li><p><strong>Global Costmap:</strong> This node accepts an occupancy grid produced by the SLAM algorithm and "inflates" the cells of the grids that are marked "occupied" as to increase the perceived size of the obstacles. The "inflation radius" is adjusted to account for the size of the robot and the robot to obstacle distance requirement. The resulting occupancy grid is referred to as the Global Costmap. This is implemented using the standard ROS <code>2d_costmap</code> package.</p></li>
<li><p><strong>Local Costmap:</strong> This node accepts depth sensor data such as point clouds or laser scans produced by a RGB-Depth camera and Lidar to detect the obstacles that are within close range of the robot. The detected obstacles are then "inflated" with a "inflation radius" and the resulting occupancy grid is referred to as the Local Costmap. This is implemented using the standard ROS <code>2d_costmap</code> package.</p></li>
<li><p><strong>Global Planner:</strong> This node takes in a 2D costmap as an input and outputs a path between the robot’s current position and its goal position based on the given obstacle information and robot turn radius.</p>
<ul>
<li><p><strong>Final Choice:</strong> <code>A* algorithm with global_planner</code></p></li>
<li><p><em>Selection Criteria:</em> The global planner must generate a route to each waypoint that does not collide with any obstacle’s in the robot’s costmap. This is the only required feature of the global planner and it satisfies F1.1, F1.2, and F1.3, which state that the robot shall drive through user-generated waypoints, not collide with obstacles, and will stop at predefined points of interest.</p></li>
<li><p><em>Selection Justification:</em> Only algorithms that are integrated in the ROS environment were considered for this trade study to ensure time and complexity of the project was not drastically increased. The algorithms available are <code>A*</code> and <code>Djikstra</code> in the ROS <code>global_planner</code> package, and the simple euclidean distance measurement method in the ROS ‘carrot_planner‘ package. The ‘carrot_planner‘ package is not a reasonable option because it plans a path that is the shortest vector between the robot’s position and the goal waypoint, and does not plan around obstacles as required. <code>Djikstra</code> is a graph search algorithm that finds the shortest path between nodes. In general, <code>A*</code> is known to be better than <code>Djikstra</code>, as <code>A*</code> is the same as <code>Djikstra</code>, but with an additional heuristic to search closest paths in distance first, thus resulting in faster search times <span class="citation" data-cites="a_star">(n.d.)</span>. This is suitable for our application as quick planning and re-planning will be required as the robot maps out its environment.</p></li>
</ul></li>
<li><p><strong>Local Planner:</strong> This node takes in a 2D costmap and the plan produced by the global planner as inputs and generates velocity commands. These velocity commands allow the robot to follow the planned route as close as possible while taking into the given obstacle information and kinematics of the robot.</p>
<ul>
<li><p><strong>Final Choice:</strong> <code>teb_local_planner</code></p></li>
<li><p><em>Selection Criteria:</em> The local planner must provide velocity commands that are feasible for our differential drive robot and send velocity commands that traverse the global plan without encountering any obstacles. This is related to F1.2 and NF2.1, which state that the robot must avoid obstacles and stay 1m away from all obstacles at all times.</p></li>
<li><p>We look local planners that are already integrated in the ROS ecosytem to to ensure time and complexity of the project was not drastically increased. We also only look at local planners that are suitable for differential drive robots. There are 5 available packages that meet these conditions: <code>asr_ftc_local_planner</code>, <code>teb_local_planner</code>, <code>dwa_local_planner</code>, <code>eband_local_planer</code>, and <code>adaptive_local_planner</code>. We can immediately eliminate <code>asr_ftc_local_planner</code> and <code>eband_local_planer</code> because they do not do any obstacle avoidance. We can also eliminate <code>adaptive_local_planner</code> because it is a package that is not maintained or documented, thus it is unreliable for long-term use, and a high risk option for implementation. The remaining options are <code>teb_local_planner</code> and <code>dwa_local_planner</code>. <code>teb_local_planner</code> refers to a "Time Elastic Band" planner, and it models the local path as an elastic band that optimizes for reaching the goal in the shortest amount of time while avoiding obstacles <span class="citation" data-cites="teb">(“Teb_local_planner,” n.d.)</span>. The <code>dwa_local_planner</code> package implements a "dynamic window" of trajectories to evaluate and scores the trajectories based on distance to obstacles and proximity to the global path <span class="citation" data-cites="dwa">(“Dwa_local_planner,” n.d.)</span>. Both of these packages meet the bare requirements of creating suitable velocity commands of differential drive robots and avoiding obstacles. However, <code>teb_local_planner</code> is known to have better compute performance <span class="citation" data-cites="sanchez_2018">(S´anchez 2018)</span>, along with faster replanning and smoother trajectories <span class="citation" data-cites="cybulski_wegierska_granosik_2019">(Cybulski, Wegierska, and Granosik 2019)</span>. In addition, it has a feature that allows for integration of dynamic obstacle avoidance (a feature that no other local planner compared above has), which will be useful for future tight integration of the <code>propbot_perception</code> outputs of dynamic obstacle locations and local planning. Since performance is important as we are constrained by the TX1 processing power (C1.3), and dynamic obstacle avoidance will be important for Propbot’s operation in dense campus environments, we choose <code>teb_local_planner</code> as our local planner.</p></li>
</ul></li>
<li><p><strong>Recovery Behaviours Plugins:</strong> A list of recovery behaviours plugins which will be run if the navigation stack fails to generate a valid plan to the goal position. Currently our navigation stack uses the default plugins <code>conservative_reset</code> and <code>aggressive_reset</code> which will first force the robot to clear all obstacles in its map that are more than 3m away, and then perform an in-place rotation. If the robot still fails to generate a plan, the map is cleared.</p></li>
</ul>
<figure>
<img src="Images/propbot_navgiation.png" alt="" /><figcaption>Propbot Navigation package software architecture</figcaption>
</figure>
<p><span id="fig:propbot_nav" label="fig:propbot_nav">[fig:propbot_nav]</span></p>
<h3 id="sec:object_detection">Propbot Perception</h3>
<p><strong>Final Choice: <code>YOLOv3 (Tiny)</code></strong></p>
<p>In order for the robot to effectively plan its route, it must intelligently identify obstacles in its path. Although the LiDAR will detect any obstacles the camera can, it is unable to distinguish between different types of obstacles. For example if there is a person on the side of a path, the LiDAR will detect the person like any other obstacle. Since the obstacle is not in the path of the robot’s motion no action is taken. However, this may result in a collision if the person suddenly moves into the robot’s path. In this scenario if the camera detects that the obstacle is a person then the robot can take the proper precautions to avoid them in case they move into the robot’s path.</p>
<p>To do the object detection and classification we choose to use YOLOv3. YOLOv3 is the latest iteration on the YOLO (You Only Look Once) algorithm. YOLOv3 stands out as having decently accurate predictions while taking less resources than competing algorithms like R-CNN or SSD <span class="citation" data-cites="yolov3">(Redmon and Farhadi 2018)</span>. Compared to the competing algorithms, YOLOv3 only loses a small amount of accuracy in exchange for around double the speed of these algorithms. For example YOLOv3 scores a COCO mAP of 31 while taking 29 ms while RetinaNet-50 only gains 1 point at 32 mAP while taking 73 ms on the same hardware. (mAP = Mean Average Precision, a metric used for evaluating object detection algorithms). This is very important due the project constraints of using the Jetson TX-1 which means we have fairly limited computing resources. We evaluated YOLOv3 on the Jetson TX-1 using a demo application and found that it could reach at least 20 FPS in "Tiny" mode. Tiny mode reduces the mAP of YOLO down to 28 mAP while reducing inference time by about 30%. In practical use we found that "Tiny" mode still produced similar results to the regular YOLO on our data, so using this mode is preferred to reduce the load on the Jetson TX-1.</p>
<p>Another advantage of YOLOv3 is the ease of software integration. Most machine learning algorithms use frameworks like TensorFlow or Caffe. YOLOv3 is built as a single, small C library where the only major dependencies are OpenCV and CUDA both of which come pre-installed on the Jetson TX-1. This reduces the number of large dependencies we need to manage, thus reducing the project’s overall complexity.</p>
<p><strong>Integration with Autonomy</strong></p>
<figure>
<img src="Images/YOLODiagram.png" alt="" /><figcaption>Propbot Object Detection System Overview</figcaption>
</figure>
<p><span id="fig:propbot_object_detection" label="fig:propbot_object_detection">[fig:propbot_object_detection]</span></p>
<p>A challenge with integrating YOLO into our autonomy stack is that YOLO was developed to work on 2D images or video. As a result YOLO only outputs bounding boxes in pixel coordinates on the image. For our purposes we would like the 3D coordinates of a detected object like a person in order to avoid them. To solve this issue we created a custom ROS node (publish_people) which converts the bounding boxes into 3D by fusing data from the LiDAR and YOLO together.</p>
<figure>
<img src="Images/YOLOProjection.png" alt="" /><figcaption>Projection of the bounding box from the image to 3D</figcaption>
</figure>
<p><span id="fig:yolo_projection" label="fig:yolo_projection">[fig:yolo_projection]</span></p>
<p>In order to find out the location of the detected object in 3D the robot must know its direction and its distance from it. The 2D bounding box provides the direction, the robot knows the direction its camera is pointing as well as the direction corresponding to each pixel using projection. Thus by projecting the corners of the bounding box it can figure out the direction of the detected object. This can then be used to find the corresponding depth values of the object from the LiDAR scan. These two pieces of information are enough to determine the location of the object in 3D space.</p>
<p>Since the robot knows the locations of dynamic obstacles around it and can track them over time, it can make simple predictions on where they will move next based on their speed. This information is used in the route planning to avoid moving into the path of these obstacles such as cars or pedestrians.</p>
<figure>
<img src="Images/YOLODetection.png" alt="" /><figcaption>A person is detected on camera, they are then marked in 3D by a green cylinder</figcaption>
</figure>
<p><span id="fig:yolo_detection" label="fig:yolo_detection">[fig:yolo_detection]</span></p>
<h2 id="robot-control-1">Robot Control</h2>
<h3 id="propbot-control">Propbot Control</h3>
<p>Final Choice: <code>diff_drive_controller</code></p>
<p><em>Selection Criteria</em></p>
<p>PropBot is a six-wheeled differential drive system that has 4 motor-drive wheels. The controller for the system needs to take in a trajectory (velocity vector) and translate it to the required left and right wheel outputs.</p>
<p><em>Selection Justification</em></p>
<p>There are only two differential drive ROS packages (<code>differential_drive</code> and <code>diff_drive_controller</code>) with similar features, and both meet the selection criteria. However, only <code>diff_drive_controller</code> is currently maintained by the ROS community, is used by many other mobile robot projects, and is real-time suitable. Forums do suggest that <code>diff_drive_controller</code> is more difficult than <code>differential_drive_controller</code>. But since <code>diff_drive_controller</code> is real-time suitable and has more support available online, it is the best choice for our uses.</p>
<h3 id="vehicle-interface-firmware-stack">Vehicle Interface Firmware Stack</h3>
<p>Final Choice: <code>Custom firmware stack</code></p>
<p><em>Selection Criteria</em></p>
<p>The stack must be scalable to allow for more than four motors as the intention to add drivers to the middle wheels has been expressed, and portable to allow for various platforms to be used mostly interchangeably (e.g. Arduino platforms, ARM devices). In short, the stack must, to an extent, be hardware agnostic</p>
<p><em>Selection Justification</em></p>
<p>Although legacy code existed for the system, it would have to be rewritten for the integration of the RC interface. And, there are non-standard Arduino libraries that can be useful for motor control. However, the use of these Arduino-specific libraries locks the functionality to Arduino platforms.</p>
<p>Further, the firmware must be dynamic to allow for the addition of interfaces with multiple devices: motor drivers, peripheral sensors, autonomy computer, e-stop, remote controller.</p>
<p><em>Layered Vehicle Interface Firmware Stack</em></p>
<p>The figure shown in figure <a href="#fig:fw_stack" data-reference-type="ref" data-reference="fig:fw_stack">[fig:fw_stack]</a> illustrates the layers of abstraction that exist within the firmware.</p>
<figure>
<img src="Images/fw_stack.JPG" alt="" /><figcaption>Layer structure of the vehicle interface firmware</figcaption>
</figure>
<p><span id="fig:fw_stack" label="fig:fw_stack">[fig:fw_stack]</span></p>
<p>The layered vehicle interface firmware stack illustrated in <a href="#fig:fw_stack" data-reference-type="ref" data-reference="fig:fw_stack">[fig:fw_stack]</a> is further explained below:</p>
<ul>
<li><p><strong>I/O</strong> At the top level, there is the I/O layer. This layer establishes the interface specifications of all peripheral devices: remote controller, autonomy computer, motor drivers, and e-stop. This can be expanded to included the ultrasonic sensor network or other peripheral devices in the future.</p></li>
<li><p><strong>Wheel Models</strong> Next is the wheel models. In this layer, custom data structures for wheel motion commands are defined along with several default wheel modes. Further, pins and registers associated with the wheel motors are pulled from the I/O and mapped to the wheel "indices". This ensures that the model layer is agnostic to the pin and register values. This layer is completely reusable and portable across architectures.</p></li>
<li><p><strong>Motion Commands</strong> The motion command layer deals with the translation of the generalized motor commands to motor driver commands. The setup allows easy integration of new motor drivers, as the interface for the device only needs to be defined and then the commands can be appropriately translated. To increase separation from the hardware, custom wrappers for interrupt enabling/disabling and pin mode setting will be integrated into the I/O which the command layer will pull from. This will render the command layer fully hardware agnostic.</p></li>
<li><p><strong>Configuration</strong> The configuration layer is the most intertwined with hardware. It would have to be modified when porting to a different architecture, but can remain relatively the same for porting across platforms of the same architecture (in this case, Arduino platforms). The interfaces are initialized and peripherals are configured (GPIO, timers, interrupts, etc.) so the layer is hardware dependent.</p></li>
</ul>
<p><em>Logarithmically Scaled Speed Commands</em></p>
<p>The manual controller, shown in figure <a href="#fig:rc" data-reference-type="ref" data-reference="fig:rc">7</a> communicates over RC pulses. Wheel speed values are determined by the left or right joystick position with respect to the calibrated maximum and minimum. Initially, the RC value was mapped linearly to a duty cycle or speed value. However, a user will most likely not drive the robot at maximal speed. Further, increasing the resolution of lower speed commands allows for higher maneuverability at medium to low speeds. To achieve this, the mapping between the RC command values and the speed values is logarithmically scaled with user-selectable parameters. The user can change the maximum duty value and logarithmic scale factor to change the mapping. The figure below shows an example of how the mapping works with the user parameters.</p>
<figure>
<img src="Images/cmd_log_scaling.JPG" alt="" /><figcaption>Configurable logarithmic mapping of speed commands</figcaption>
</figure>
<p><span id="fig:cmd_log_scaling" label="fig:cmd_log_scaling">[fig:cmd_log_scaling]</span></p>
<p>The RC outputs are logarithmically mapped such that the majority of the joystick movement range is centred around fairly low speeds. This ensures that it is difficult for the user to accidentally increase the speed of the robot.</p>
<p><em>Front Ultrasonic Sensor Logic</em></p>
<p>Assembling an ultrasonic sensor at the front of the robot can help the robot detect the obstacle ahead. In the vehicle interface firmware stack, the ultrasonic sensor keeps running, measuring the distance to the obstacle ahead, and sending the distance to the vehicle interface via I2C (Inter-integrated Circuit) protocol. If the distance to the obstacle is less than or equal to twenty-five centimeters, the vehicle interface sends ’all-brake’ command to the wheels, which means shutting down the car immediately. The reason for setting twenty-five centimeters as the threshold value is because such as distance is the minimum distance that the ultrasonic sensor can detect <span class="citation" data-cites="us_distance">(“MB1202 Datasheet,” n.d.)</span>.</p>
<h3 id="vehicle-interface-to-autonomy-computer-communications">Vehicle Interface to Autonomy Computer Communications</h3>
<p><strong>Final choice: <code>rosserial</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>We are using Arduino UNO as the vehicle interface, the package for building this communication channel shall be compatible with Arduino boards. Also, we are running <em>Linux</em> operating system in the autonomy computer, the package shall be able to operate in <em>Linux</em> system as well.</p>
<p><em>Selection Justification</em></p>
<p>There is only one ROS package that satisfies the criteria above, which is the <code>rosserial</code>. This ROS package is not only compatible with ROS Melodic in <em>Linux</em> system, but also supports Arduino boards including Arduino UNO <span class="citation" data-cites="rosserial">(“Rosserial Package Summary,” n.d.)</span>.</p>
<p>Further, the <code>rosserial</code> package limits the number of ROS topics’ publishers and subscribers at twenty-five <span class="citation" data-cites="rosserial">(“Rosserial Package Summary,” n.d.)</span>, which is much more than what we need in this communication channel. In this communication channel, we only need three publishers and three subscribers. Figure <a href="#fig:autonomy_interface" data-reference-type="ref" data-reference="fig:autonomy_interface">[fig:autonomy_interface]</a> illustrates the architecture of this channel.</p>
<figure>
<img src="Autonomy_to_vehicle_interface.png" alt="" /><figcaption>Communication channel’s architecture</figcaption>
</figure>
<p><span id="fig:autonomy_interface" label="fig:autonomy_interface">[fig:autonomy_interface]</span></p>
<p>With respect to the autonomy computer, the vehicle interface is a listener or ROS topics’ subscriber. The user sends the left wheels’ speed, right wheels’ speed, and wheels’ direction in the three subscribers’ ROS topics respectively. With respect to the wheels, the vehicle interface is a talker or ROS topics’ publisher. After receiving messages from the subscriber’s topics, the vehicle interface publishes those messages to the wheels directly.</p>
<h2 id="sec:mission_command">Mission Command</h2>
<h3 id="sec:mapviz_gui">Graphical User Interface (GUI)</h3>
<p><strong>Final choice: <code>Mapviz</code></strong></p>
<p>The GUI is pictured in Figure <a href="#fig:mapviz" data-reference-type="ref" data-reference="fig:mapviz">8</a>.</p>
<figure>
<img src="mission_gui_labeled.png" id="fig:mapviz" alt="" /><figcaption>MapViz Mission Command GUI<span label="fig:mapviz"></span></figcaption>
</figure>
<p><em>Selection Criteria</em></p>
<p>The selection criteria for the Propbot GUI are shown in Table <a href="#tab:GUI" data-reference-type="ref" data-reference="tab:GUI">[tab:GUI]</a>.</p>
<table>
<caption>Required features of GUI<span label="tab:GUI"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">F4.2</td>
<td style="text-align: left;">GUI shows all configurable features on a single screen</td>
<td style="text-align: left;">GUI should be intuitive and require little to no configuration in order to improve the efficiency of the data collection process .</td>
</tr>
<tr class="even">
<td style="text-align: left;">F4.2, F4.3</td>
<td style="text-align: left;">GUI displays location and route progress of the robot</td>
<td style="text-align: left;">Robot location is parameter that affects the wireless propagation tests conducted by the RSL lab, and the visibility of the route progress improves ease of use and in turn efficiency of the collection process.</td>
</tr>
<tr class="odd">
<td style="text-align: left;">N/A</td>
<td style="text-align: left;">GUI allows for the integration of custom plugins</td>
<td style="text-align: left;">This is a long term project which is planned to be completed after several capstone terms, so future teams should have the ability to integrate new autonomy features and new tests for the RSL</td>
</tr>
<tr class="even">
<td style="text-align: left;">C1.3</td>
<td style="text-align: left;">GUI is device agnostic</td>
<td style="text-align: left;">This is a long term project which is planned to be completed after several capstone terms, so future teams should have the ability to replace the existing hardware such as the autonomy computer when more autonomy features are implemented and the current processing power is found to be limiting</td>
</tr>
</tbody>
</table>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_gui" data-reference-type="ref" data-reference="trade_gui">4.3.1</a></strong>.</p>
<p><strong>MapViz</strong> is a ROS 2D visualization tool which loads plugins dynamically at runtime. This allows the developer to choose which features are included in the GUI and for future capstone teams or RSL members to extend the functionality of the GUI without modifying the MapViz source code. The other GUI option that was explored had been created specifically for drone autopilots which mean that it includes features and configuration fields that are not applicable to a ground robot. Moreover, this option was not device agnostic whereas MapViz can communicate with any computer that has ROS installed.</p>
<p><strong>Design</strong></p>
<p>The design of the Propbot GUI package is shown in Figure <a href="#fig:mission_gui" data-reference-type="ref" data-reference="fig:mission_gui">[fig:mission_gui]</a>. The components are described below:</p>
<ul>
<li><p><strong>Plan Mission Plugin:</strong> This is a plugin we created to allow the user to set waypoints on the GUI and upload them to the robot.</p></li>
<li><p><strong>Tile Map Plugin:</strong> This is an existing plugin package which obtains map tiles from Bing Maps, WMTS Tile service, or Stamen Design and displays them on the GUI.</p></li>
<li><p><strong>Custom Plugin:</strong> This is a place holder for addition plugins which may be added by future teams.</p></li>
<li><p><strong>2D View:</strong> This is the main GUI display.</p></li>
</ul>
<figure>
<img src="Mission_command_centre.png" alt="" /><figcaption>Design overview of Propbot GUI</figcaption>
</figure>
<p><span id="fig:mission_gui" label="fig:mission_gui">[fig:mission_gui]</span></p>
<h3 id="mission-command-communication-protocol">Mission Command Communication Protocol</h3>
<p><strong>Final choice: <code>ROS Network</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>The selection criteria for the protocol are shown in Table <a href="#tab:mission_command_protocol" data-reference-type="ref" data-reference="tab:mission_command_protocol">[tab:mission_command_protocol]</a>.</p>
<table>
<caption>Required features of Mission Command Communication Protocol</caption>
<thead>
<tr class="header">
<th style="text-align: left;">Related Tag(s)</th>
<th style="text-align: left;">Required Feature</th>
<th style="text-align: left;">Justification</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;">F4.4</td>
<td style="text-align: left;">Protocol should allow the robot to communicate with the mission command centre over a local network</td>
<td style="text-align: left;">Short range communication is adequate for our project scope as the robot operator will be less than 5m away from the robot at all times.</td>
</tr>
</tbody>
</table>
<p><span id="tab:mission_command_protocol" label="tab:mission_command_protocol">[tab:mission_command_protocol]</span></p>
<p><em>Selection Justification</em></p>
<p>A pair of ROS enabled requires minimal Network setup to configure bi-directional connectivity with basic ROS Network protocols. This protocol requires configuration on both the master and the slave however, this is adequate for our scope as only one robot will be connected.</p>
<h2 id="simulation-software">Simulation Software</h2>
<p>In order to remove hardware factors from our software testing we will use simulation. Fortunately, ROS provides a standard set of high quality simulation/introspection tools. These include the Gazebo simulator and Rviz data visualizer which both integrate seamlessly into the ROS environment. The integration of these tools are handled by our own software packages: <em>Propbot Gazebo, Propbot Description</em>, and <em>Propbot Rviz</em>.</p>
<p>Figure <a href="#fig:simulation" data-reference-type="ref" data-reference="fig:simulation">9</a> shows a high level diagram of how the simulation is used.</p>
<figure>
<img src="Simulation.png" id="fig:simulation" alt="" /><figcaption>Overview of the Simulation Design<span label="fig:simulation"></span></figcaption>
</figure>
<p>In simulation mode, Gazebo provides the following: simulated world, simulated robot, simulated sensors. The simulated world is the sandbox world the robot is inside, it can be changed to be similar to the expected real world environment. Simulated worlds can range from a simple field to detailed 3D scans of museums or other real world locations. The simulated robot uses a 3D model of Propbot equipped with the majority of our sensor suite which inclues 3D lidar, RGB-Depth camera, GPS and IMU. This is part of our package.</p>
<h3 id="simulation-robot-model">Simulation Robot Model</h3>
<figure>
<img src="Images/cad_to_sim.png" alt="" /><figcaption>Propbot CAD model and the corresponding simulated model in Rviz</figcaption>
</figure>
<p><span id="fig:cad_to_sim" label="fig:cad_to_sim">[fig:cad_to_sim]</span></p>
<p>For both visual and validation purposes, the 3D model of Propbot was integrated into the simulations. This involved utilizing the existing SolidWorks CAD to generate essentially a parsable description of the robot’s structure, dynamics, and appearance.</p>
<p><strong>Robot Structure</strong></p>
<figure>
<img src="Images/mesh_description.png" alt="" /><figcaption>Example of a stereolithography (STL) mesh of a CAD model</figcaption>
</figure>
<p><span id="fig:stl_example" label="fig:stl_example">[fig:stl_example]</span></p>
<p>Figure <a href="#fig:stl_example" data-reference-type="ref" data-reference="fig:stl_example">[fig:stl_example]</a> shows an example of how a CAD model is converted into a mesh of triangular planes. The data size of a mesh is significantly less than that of a complete CAD as it only characterizes geometry. The lightweight nature of the meshes allow models to be integrated into simulations with ease. Then, colours, textures, and dynamics can be integrated as a layer on top of the geometry. So, to integrate the robot’s structure, the CAD was converted into a series of STL meshes. Then, the meshes were symbolically linked together to form the geometry of the entire robot.</p>
<p><strong>Robot Dynamics</strong></p>
<p>Although integrating a visual representation of the robot into the simulations is trivial, the description of a body’s dynamics is not as so. For this reason, the CAD was split into pieces so that their unique dynamics could be computed and the various joint types could be defined (e.g. rotation for wheels vs. fixed for different parts of the chassis). Using a SolidWorks plugin to export designs to a format compatible with ROS <span class="citation" data-cites="sw_urdf_exporter">(“SolidWorks to Urdf Exporter,” n.d.)</span>, the CAD was converted to links to meshes with hard-coded numerical values for the inertia and collision characteristics.</p>
<p>Unfortunately, shortcomings in the CAD, e.g. unconventional axes and lack of material integration, affected the performance of the simulated model. Nonetheless, we worked with the values we could extract from the exported model, and integrated them into a custom model. From there, the dynamics performance was improved by modifying and manually tuning orientations, origin placement, and scaling of the mass and moments of inertia. It is recommended that this be remedied in the future via improvements to the CAD to ensure that it appropriately reflect the robot’s mass and inertial characteristics.</p>
<p><em>Wheel Dynamics</em></p>
<p>The various parts of the robot’s chassis were integrated as a set of static joints, as it is one large piece. The wheels, however, need to be fixed except for on their axle. Further, the real robot has only four motors to drive six wheels, with the central wheels acting as passive stabilizers. To characterize the mass, inertia, and driving characteristics of the wheels and robot, both passive (free-wheeling, not driven) and actuated wheel model descriptions were created an utilized.</p>
<p>The actuated wheels were then linked to the controller so that motion commands from the autonomy stack could be sent, allowing the robot’s operation to be simulated.</p>
<p><em>Accounting for Friction</em></p>
<p>The affects of friction vary greatly depending on the load, driving surface, incline, weather conditions, etc. To account for some conditions, ballpark values were defined for the wheel models so that sliding was mitigated.</p>
<p><strong>Sensor Mounting</strong></p>
<figure>
<img src="Images/sensor_placement.png" alt="" /><figcaption>Placement orientation of the RGB-D camera and the Velodyne Puck in Rviz</figcaption>
</figure>
<p><span id="fig:sensor_placement_rviz" label="fig:sensor_placement_rviz">[fig:sensor_placement_rviz]</span></p>
<figure>
<img src="Images/sensor_placement_gazebo.png" alt="" /><figcaption>Gazebo Simulated Environment</figcaption>
</figure>
<p><span id="fig:sensor_placement_gazebo" label="fig:sensor_placement_gazebo">[fig:sensor_placement_gazebo]</span></p>
<p><span id="fig:sensor_placement" label="fig:sensor_placement">[fig:sensor_placement]</span></p>
<p>Not only can the robot’s geometry be modeled, but so can the sensors. Both the Velodyne Puck and the Realsense RGB-D camera were integrated into the simulated robot model. Figure <a href="#fig:sensor_placement" data-reference-type="ref" data-reference="fig:sensor_placement">[fig:sensor_placement]</a> shows the orientation specifications and placement of the sensors in both the Rviz and Gazebo simulation environments. The models used reflect the dimensions and mass of the real sensors.</p>
<h3 id="simulation-sensors">Simulation Sensors</h3>
<p>Each sensor is simulated with a Gazebo Sensor Plugins which enables the robot to read data from the simulated world and react accordingly. For example if a garbage can is in front of the robot in the simulated world, then the simulated LiDAR would show a cylindrical object. Moreover, each sensor plugin is selected and tuned to mimic the properties and specifications of our selected sensor models.</p>
<p>The simulated sensors provide data to our software which performs navigation and routing as if it was running on the real robot. Our software’s movement decisions are fed back into the simulator which controls the simulated robot’s movement. The simulated real world can be viewed through Gazebo’s GUI, which shows a bird’s eye view of the robot and the simulated world. The data from both the simulated sensors and calculations output from our software can be visualized by Rviz, this makes it easy to understand what the robot is seeing. The robot interaction betwen the robot and the simulated world is illustrated in figure <a href="#fig:pointcloud_visualization" data-reference-type="ref" data-reference="fig:pointcloud_visualization">[fig:pointcloud_visualization]</a>.</p>
<figure>
<img src="Images/propbot_rviz_pointcloud.png" alt="" /><figcaption>Point cloud visualization in Rviz: 3D Lidar (red), RGB-Depth camera (black)</figcaption>
</figure>
<p><span id="fig:pointcloud_rviz" label="fig:pointcloud_rviz">[fig:pointcloud_rviz]</span></p>
<figure>
<img src="Images/propbot_gazebo_pointcloud.png" alt="" /><figcaption>Gazebo Simulated Environment</figcaption>
</figure>
<p><span id="fig:pointcloud_gazebo" label="fig:pointcloud_gazebo">[fig:pointcloud_gazebo]</span></p>
<p><span id="fig:pointcloud_visualization" label="fig:pointcloud_visualization">[fig:pointcloud_visualization]</span></p>
<h3 id="simulation-environment">Simulation Environment</h3>
<p>The Gazebo simulation environment can be populated with obstacles from the Gazebo model database or custom obstacles we construct from 3-D mesh files. Our custom environment is created by downloading geographic data from OpenStreetMaps (OSM) and converting this data into a 3-D model using the OSM2World converter. The generated 3-D model is populated with building structures, roads, and trees just as they appear on the real map and can be added to the Gazebo "world" where additional dynamic and static obstacles are inserted to create a more realistic simulation.</p>
<figure>
<img src="Images/ponderosa_google_earth.png" alt="" /><figcaption>Google Earth</figcaption>
</figure>
<p><span id="fig:ponderosa_google" label="fig:ponderosa_google">[fig:ponderosa_google]</span></p>
<figure>
<img src="Images/ponderosa_gazebo.png" alt="" /><figcaption>Gazebo Simulated Environment</figcaption>
</figure>
<p><span id="fig:ponderosa_gazebo" label="fig:ponderosa_gazebo">[fig:ponderosa_gazebo]</span></p>
<h3 id="processing-power-constraints">Processing Power Constraints</h3>
<p>The robot contains a large number of different software components, many of which are very computationally intensive. One concerns with this is that our Jetson TX1 autonomy computer would not be able to handle the load of all of these software components. After implementing all of our features we tested the whole system on the Jetson TX1. To do the test we ran the simulation software on a separate computer connected via LAN to the Jetson TX1. The Jetson TX1 ran the autonomy software, just like in the actual robot. This is done since the simulation on its own is as intensive to run as the full autonomy software.</p>
<figure>
<img src="Images/HTOP-TX1.png" alt="" /><figcaption>Process Monitor on the Jetson TX1</figcaption>
</figure>
<p><span id="fig:htop_jetson" label="fig:htop_jetson">[fig:htop_jetson]</span></p>
<p>From the test found that the Jetson TX1’s CPU was pinned at 100% the entire time on all 4 cores. These are the top 5 components that took up the most processor time:</p>
<ol>
<li><p>Move Base for robot control (70% total on 2 cores)</p></li>
<li><p>Visual Odometry (65% total on 2 cores)</p></li>
<li><p>Darknet ROS/YOLO for the dynamic obstacle detection (60% on 1 core)</p></li>
<li><p>Google Cartographer (40% total on 2 cores)</p></li>
<li><p>Pointcloud to Laserscan conversion (36% on 2 core)</p></li>
</ol>
<p>In addition to this we saw that the simulation was not running around half speed and multiple software components were complaining about insufficient update rate. Despite this, the simulation was able to run slowly and the robot could move a bit. Therefore we can conclude that the Jetson TX1 is just barely insufficient to run the autonomy software. It is possible that optimizing the software a bit more would allow the TX1 to run it. However in a safety critical system it is better to over-provision to ensure reliable operation. Therefore our recommendation would be to upgrade to the Jetson TX2 which has much greater computational power.</p>
<h1 id="sec:trade_studies">Trade Studies</h1>
<p><strong>Final choices are in boldface.</strong></p>
<h2 id="localization-and-motion-planning-1">Localization and Motion Planning</h2>
<h3 id="trade_localization">SLAM Package</h3>
<p>The following table (Table <a href="#tab:comparelocal" data-reference-type="ref" data-reference="tab:comparelocal">[tab:comparelocal]</a>) compares different SLAM and position estimate libraries that are publicly available that have the required features mentioned above. These libraries were selected to optimize for position accuracy and usage of as many of our sensors as possible. In addition, to reduce cost and maintain the ability to share this project publicly, only open-source packages were looked into.</p>
<table>
<caption>Comparison of SLAM algorithms<span label="tab:comparelocal"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Software Library Name</th>
<th style="text-align: left;"><strong>Google Cartographer</strong>  <span class="citation" data-cites="cartographer">(“Cartographer,” n.d.)</span></th>
<th style="text-align: left;">RTAB Map  <span class="citation" data-cites="ros.org">(“Wiki,” n.d.)</span></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>GPS</p>
<p>IMU</p>
<p>3D LiDAR</p>
<p>RGB-D</p>
<p>Odometry (Wheel encoder data)</p></td>
<td style="text-align: left;"><p>GPS</p>
<p>3D LiDAR</p>
<p>RGB-D</p>
<p>Odometry</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">Configurable (<span class="math inline">≥</span>1Hz available)</td>
<td style="text-align: left;">Configurable (<span class="math inline">≥</span>1Hz available)</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Ros integration exists and is supported</td>
<td style="text-align: left;">Ros integration exists and is supported</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>Showed best accuracy when compared to GMapping and Hector SLAM  <span class="citation" data-cites="filipenko_2018">(Filipenko 2018)</span></p>
<p>Lots of online support and maintenance</p></td>
<td style="text-align: left;">Showed better accuracy when compared with Gmapping  <span class="citation" data-cites="silva">(Silva, Xavier, and Gonçalves, n.d.)</span></td>
</tr>
</tbody>
</table>
<h3 id="trade_gps">GPS</h3>
<p>Although there are better GPS chips out there (ex. Ublox NEO-M9), they do not come with breakout boards. Some other GPS chips (ex. Ublox LEA06) that do come with breakout boards have already reached their end of life, so it wouldn’t make sense to integrate them into a new system. This resulted to the limited number of options that are compared above.</p>
<table>
<caption>Comparison of GPS options<span label="tab:compareGPS"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Parameter</th>
<th style="text-align: left;"><strong>Ublox NEO-M8P-2</strong></th>
<th style="text-align: left;">Ublox SAM-M8Q</th>
<th style="text-align: left;">Ublox NEO-M8NL</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">GNSS</td>
<td style="text-align: left;">GNSS</td>
<td style="text-align: left;">GNSS</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">3</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Yes</td>
<td style="text-align: left;">Yes</td>
<td style="text-align: left;">Yes</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">Yes</td>
<td style="text-align: left;">No</td>
<td style="text-align: left;">No</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>Without RTK: 2.5m</p>
<p>With RTK: 2.5cm</p></td>
<td style="text-align: left;">2.5m</td>
<td style="text-align: left;">2.0m</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">3.3V</td>
<td style="text-align: left;">3.3V</td>
<td style="text-align: left;">3.3V</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>UART x 1</p>
<p>SPI x 1</p>
<p>I2C x 1</p>
<p>Micro B connector x 1</p></td>
<td style="text-align: left;"><p>UART x 1</p>
<p>I2C x 1</p></td>
<td style="text-align: left;"><p>USB X 1</p>
<p>UART x 1</p>
<p>SPI x 1</p>
<p>I2C x 1</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">USD 199.95</td>
<td style="text-align: left;">USD 39.95</td>
<td style="text-align: left;">USD 22.95</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">This is meant to be used as a differential GPS system with a “base” and a “rover” station. However, in this case it would be used as a standalone device.</td>
<td style="text-align: left;">Has a built-in patch antenna on the board.</td>
<td style="text-align: left;">-</td>
</tr>
</tbody>
</table>
<h3 id="trade_imu">IMU</h3>
<table>
<caption>Comparison of IMU options<span label="tab:compareIMU"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Parameter</th>
<th style="text-align: left;"><strong>MPU-9250</strong></th>
<th style="text-align: left;">LSM9DS1</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">2.4 - 3.6 V</td>
<td style="text-align: left;">3.3 V</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>I2C x 1</p>
<p>SPI x 1</p></td>
<td style="text-align: left;"><p>I2C x 1</p>
<p>SPI x 1</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>-3-axis digital output</p>
<p>-Programmable range of <span class="math inline">$\pm250, \pm500, \pm1000, and \pm \ang{2000}/sec$</span></p>
<p>-Integrated 16-bit ADCs</p></td>
<td style="text-align: left;"><p>-3-axis digital output</p>
<p>-Full scale of <span class="math inline">$\pm245,\pm500, and \pm\ang{2000}/sec$</span></p>
<p>-16-bit data output</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>-3-axis digital output</p>
<p>-Programmable range of <span class="math inline"> ± 2<em>g</em>,  ± 4<em>g</em>,  ± 8<em>g</em><em>a</em><em>n</em><em>d</em> ± 16<em>g</em></span></p>
<p>-Integrated 16-bit ADCs</p></td>
<td style="text-align: left;"><p>-3-axis digital output</p>
<p>-Full scale of <span class="math inline"> ± 2<em>g</em>,  ± 4<em>g</em>,  ± 8, <em>a</em><em>n</em><em>d</em> ± 16<em>g</em></span></p>
<p>-16-bit data output</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>-3-axis digital output</p>
<p>-Full scale measurement range is <span class="math inline"> ± 4800<em>μ</em><em>T</em></span></p>
<p>-14-bit ADC word length</p></td>
<td style="text-align: left;"><p>-3-axis digital output</p>
<p>-Full scale of <span class="math inline"> ± 4,  ± 8,  ± 12,  ± 16<em>g</em><em>a</em><em>u</em><em>s</em><em>s</em></span></p>
<p>-16-bit data output</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">Ros node driver is open-source</td>
<td style="text-align: left;">-</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">USD 14.95</td>
<td style="text-align: left;">USD 15.95</td>
</tr>
</tbody>
</table>
<h3 id="trade_LiDAR">LiDAR</h3>
<table>
<caption>Comparison of LiDAR options<span label="tab:LiDARcompare"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Parameter</th>
<th style="text-align: left;">Slamtec RPLiDAR</th>
<th style="text-align: left;">Ouster OSI-16</th>
<th style="text-align: left;"><strong>Velodyne Puck</strong></th>
<th style="text-align: left;">Livox Mid-100</th>
<th style="text-align: left;">SICK MRS1104C-111011</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">20</td>
<td style="text-align: left;">40</td>
<td style="text-align: left;">100</td>
<td style="text-align: left;">90</td>
<td style="text-align: left;">30</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">10000 or 16000</td>
<td style="text-align: left;">327680</td>
<td style="text-align: left;">600000</td>
<td style="text-align: left;">300000</td>
<td style="text-align: left;">55000 to 165000</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">3</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">360</td>
<td style="text-align: left;">360</td>
<td style="text-align: left;">360</td>
<td style="text-align: left;">98.4</td>
<td style="text-align: left;">275</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">0.36 or 0.225</td>
<td style="text-align: left;">0.703125</td>
<td style="text-align: left;">0.1 to 0.4</td>
<td style="text-align: left;">0.1</td>
<td style="text-align: left;">0.25</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">N/A</td>
<td style="text-align: left;">16.6 to -16.6</td>
<td style="text-align: left;">15 to -15</td>
<td style="text-align: left;">38.4</td>
<td style="text-align: left;">7.5</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">N/A</td>
<td style="text-align: left;">0.53</td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">0.1</td>
<td style="text-align: left;">1.875</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">IP5</td>
<td style="text-align: left;">IP68</td>
<td style="text-align: left;">IP67</td>
<td style="text-align: left;">IP67</td>
<td style="text-align: left;">IP67</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">3</td>
<td style="text-align: left;">20</td>
<td style="text-align: left;">8</td>
<td style="text-align: left;">30</td>
<td style="text-align: left;">13</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">Purchased</td>
<td style="text-align: left;">3500</td>
<td style="text-align: left;">4999</td>
<td style="text-align: left;">1499</td>
<td style="text-align: left;">3862.5</td>
</tr>
</tbody>
</table>
<table>
<caption>Summary of LiDAR Comparison<span label="tab:LiDARsummary"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;"></th>
<th style="text-align: left;">-A 2D scan of the environment is not sufficient for wave propagation analysis.</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">-No software or hardware methods to mitigate interference from fog/rain/dust.</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">-Velodyne Puck is widely used for mobile robot projects and thus has extensive support in many simulation software.</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>-Has unique scanning pattern which increases coverage but can make it difficult to use with most SLAM packages.</p>
<p>-Fog/rain/dust detection suppression using software algorithms which decreases sensor’s ability to detect surfaces with low reflectivity.</p>
<p>-Requires an array of at least 3 LiDARs mounted horizontally to cover a horizontal FOV &gt;270 degrees.</p></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">-Requires an array of at least 4 LiDARs placed vertically to cover a vertical FOV of &gt; 30.</td>
</tr>
</tbody>
</table>
<h3 id="trade_camera">Camera</h3>
<p>To narrow down the cameras in the comparison, we compare Nvidia’s officially recommended vendors as well as Jetson TX-1 user tested cameras. More options were considered but were overall inferior in specifications to the presented options so they were omitted from this table.</p>
<table>
<caption>Comparison of camera options<span label="tab:cameracompare"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Parameter</th>
<th style="text-align: left;"><strong>Intel Realsense D435 (RGB)</strong></th>
<th style="text-align: left;">Leopard Imaging Sony IMX185</th>
<th style="text-align: left;">D3 Engineering, Rugged Sony IMX390-953</th>
<th style="text-align: left;">FLIR Blackfly S GigE w/ Sony IMX430 Color</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">USB 3.0</td>
<td style="text-align: left;">CSI MIPI x2/x4</td>
<td style="text-align: left;">CSI MIPI/FPD</td>
<td style="text-align: left;">Ethernet</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">CAD 250</td>
<td style="text-align: left;"><p>USD 379 (x1)</p>
<p>USD 270 (x6)</p></td>
<td style="text-align: left;">USD 449</td>
<td style="text-align: left;">USD 545</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Metal, not waterproof</td>
<td style="text-align: left;">None (Bare PCB)</td>
<td style="text-align: left;">Metal, rugged, waterproof</td>
<td style="text-align: left;">Metal, not waterproof</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;"><p>2MP</p>
<p>1920 x 1080</p></td>
<td style="text-align: left;"><p>2MP</p>
<p>1952 x 1241</p></td>
<td style="text-align: left;"><p>2MP</p>
<p>1920 x 1200</p></td>
<td style="text-align: left;"><p>2MP</p>
<p>1616 x 1240</p></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">1080p</td>
<td style="text-align: left;">1080p</td>
<td style="text-align: left;">1080p</td>
<td style="text-align: left;">1080p</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">30 fps</td>
<td style="text-align: left;"><p>30 fps (MIPI x2)</p>
<p>60 fps (MIPI x4)</p></td>
<td style="text-align: left;">60 fps</td>
<td style="text-align: left;">60 fps</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Global</td>
<td style="text-align: left;">Rolling</td>
<td style="text-align: left;">Rolling</td>
<td style="text-align: left;">Global</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">3 micron</td>
<td style="text-align: left;">3.75 micron</td>
<td style="text-align: left;">3 micron</td>
<td style="text-align: left;">4.5 micron</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Integrated</td>
<td style="text-align: left;">CS or S Mount</td>
<td style="text-align: left;">S Mount</td>
<td style="text-align: left;">Lens Not Incl.</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">69.4 H x 42.5 V</td>
<td style="text-align: left;"><p>90 H x 50 V (CS)</p>
<p>92 H x 60 V (S)</p></td>
<td style="text-align: left;">76 H x 70 V</td>
<td style="text-align: left;">N/A</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">N/A</td>
<td style="text-align: left;"><p>f/2.2 (CS)</p>
<p>f/2.8 (S)</p></td>
<td style="text-align: left;">f/2.8</td>
<td style="text-align: left;">N/A</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">N/A</td>
<td style="text-align: left;"><p>-8% (CS)</p>
<p>-1% (S)</p></td>
<td style="text-align: left;">17% rectilinear</td>
<td style="text-align: left;">N/A</td>
</tr>
</tbody>
</table>
<h2 id="robot-control-2">Robot Control</h2>
<h3 id="trade_closerangesensor">Close-Range Sensors</h3>
<p>There is a large number of different sensor types and options. Most sensors have variants based on their performance, such as max range. For simplicity this table will list the highest performance variant of each sensor to evaluate them more based on best performance rather than performance relative to cost.</p>
<table>
<caption>Comparison of close range sensor options<span label="tab:CRsensorcompare"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Parameter</th>
<th style="text-align: left;">Sharp GP2</th>
<th style="text-align: left;">VL53L1X</th>
<th style="text-align: left;">TinyLiDAR</th>
<th style="text-align: left;">HC-SR04</th>
<th style="text-align: left;"><strong>MaxSonar</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Infrared</td>
<td style="text-align: left;">Laser</td>
<td style="text-align: left;">Laser</td>
<td style="text-align: left;">Ultrasonic</td>
<td style="text-align: left;">Ultrasonic</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">$18</td>
<td style="text-align: left;">$16</td>
<td style="text-align: left;">$33</td>
<td style="text-align: left;">$3</td>
<td style="text-align: left;">$100</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">5.5m</td>
<td style="text-align: left;">4m</td>
<td style="text-align: left;">2m</td>
<td style="text-align: left;">5m</td>
<td style="text-align: left;">10m</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">4cm</td>
<td style="text-align: left;">4cm</td>
<td style="text-align: left;">3%</td>
<td style="text-align: left;">0.3cm</td>
<td style="text-align: left;">1cm</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">60 Hz</td>
<td style="text-align: left;">50 Hz</td>
<td style="text-align: left;">60 Hz</td>
<td style="text-align: left;">20 Hz</td>
<td style="text-align: left;">10 Hz</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">Small</td>
<td style="text-align: left;">Point</td>
<td style="text-align: left;">Point</td>
<td style="text-align: left;">Small</td>
<td style="text-align: left;">Small</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Not waterproof</td>
<td style="text-align: left;">Bare PCB</td>
<td style="text-align: left;">Bare PCB</td>
<td style="text-align: left;">Bare PCB</td>
<td style="text-align: left;">Some Models Waterproof</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">Analog</td>
<td style="text-align: left;">I2C</td>
<td style="text-align: left;">I2C</td>
<td style="text-align: left;">GPIO Timer</td>
<td style="text-align: left;">Serial or I2C</td>
</tr>
</tbody>
</table>
<h3 id="trade_motor">Motor Drivers</h3>
<table>
<caption>Comparison of motion driver options<span label="tab:motordrivers"></span></caption>
<thead>
<tr class="header">
<th style="text-align: left;">Parameter</th>
<th style="text-align: left;">RoboteQ FBL2360</th>
<th style="text-align: left;"><strong>RoboteQ SBL1360A</strong></th>
<th style="text-align: left;">KEYA DC10/50DPW15BL</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">60V</td>
<td style="text-align: left;">60V</td>
<td style="text-align: left;">48V</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">2</td>
<td style="text-align: left;">1</td>
<td style="text-align: left;">1</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">60A</td>
<td style="text-align: left;">30A</td>
<td style="text-align: left;">15A</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">40A</td>
<td style="text-align: left;">20A</td>
<td style="text-align: left;">8A</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">2.5 mOhms</td>
<td style="text-align: left;">20 mOhms</td>
<td style="text-align: left;">-</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">3600 W</td>
<td style="text-align: left;">1200 W</td>
<td style="text-align: left;">384 W</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">1000 Hz</td>
<td style="text-align: left;">1000 Hz</td>
<td style="text-align: left;">-</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Yes</td>
<td style="text-align: left;">Yes</td>
<td style="text-align: left;">No</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">Yes</td>
<td style="text-align: left;">Yes</td>
<td style="text-align: left;">No</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Analog, RS232, USB, CANbus</td>
<td style="text-align: left;">Analog, RS232, USB, CANbus</td>
<td style="text-align: left;">Analog</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">452g</td>
<td style="text-align: left;">60g</td>
<td style="text-align: left;">300g</td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">140mm x 140mm x 25mm</td>
<td style="text-align: left;">70mm x 70mm x 27mm</td>
<td style="text-align: left;">122mm x 35mm x 72mm</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
<td style="text-align: left;"></td>
</tr>
<tr class="even">
<td style="text-align: left;"></td>
<td style="text-align: left;">USD 1390 (2 units)</td>
<td style="text-align: left;">USD 1100 (4 units)</td>
<td style="text-align: left;">USD 152 (4 units)</td>
</tr>
<tr class="odd">
<td style="text-align: left;"></td>
<td style="text-align: left;">Readily available</td>
<td style="text-align: left;">Readily available</td>
<td style="text-align: left;">Readily available</td>
</tr>
</tbody>
</table>
<h3 id="trade_vehicleinterface">Vehicle Interface</h3>
<table>
<caption>Comparison of vehicle interface options</caption>
<thead>
<tr class="header">
<th style="text-align: center;">Name</th>
<th style="text-align: center;"><strong>Arduino Uno</strong></th>
<th style="text-align: center;">Arduino Mega</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: center;"></td>
<td style="text-align: center;">14 (of which 6 provide PWM output)</td>
<td style="text-align: center;">54 (of which 15 provide PWM outputs)</td>
</tr>
<tr class="even">
<td style="text-align: center;"></td>
<td style="text-align: center;">1</td>
<td style="text-align: center;">4</td>
</tr>
<tr class="odd">
<td style="text-align: center;"></td>
<td style="text-align: center;">33.59 CAD</td>
<td style="text-align: center;">49.95 CAD</td>
</tr>
</tbody>
</table>
<p><span id="tab:vehicle_interface" label="tab:vehicle_interface">[tab:vehicle_interface]</span></p>
<p>Given that more than one serial channel is required (one for autonomy computer, one for CAN), the Uno would be insufficient. Further the abundance of GPIO and serial channels on the Mega allows for future growth.</p>
<h2 id="mission-command">Mission Command</h2>
<h3 id="trade_gui">GUI</h3>
<p>According to the research done, two options for the mission command centre GUI were found – QGroundControl and RViz. The following table demonstrates the comparison between these two options.</p>
<table>
<caption>Comparison of GUI options<span label="tab:GUIcompare"></span></caption>
<thead>
<tr class="header">
<th style="text-align: center;">Parameter</th>
<th style="text-align: center;"><strong>MapViz</strong></th>
<th style="text-align: center;">QGroundControl</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td style="text-align: center;"></td>
<td style="text-align: center;">3D graphical interface</td>
<td style="text-align: center;">Full flight control interface</td>
</tr>
<tr class="even">
<td style="text-align: center;"></td>
<td style="text-align: center;">A bit difficult to install</td>
<td style="text-align: center;">Easy and straight usage for beginners</td>
</tr>
<tr class="odd">
<td style="text-align: center;"></td>
<td style="text-align: center;">To be determined</td>
<td style="text-align: center;">Yes</td>
</tr>
</tbody>
</table>
<h1 id="current state">Current State</h1>
<p>The current robot electrical system is illustrate as below:</p>
<figure>
<img src="current_system_diagram.png" id="fig:current system diagram" alt="" /><figcaption>Current system diagram<span label="fig:current system diagram"></span></figcaption>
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
<h1 id="ros_additional">Additional Information about ROS</h1>
<figure>
<img src="Images/Overview-of-a-typical-system-running-the-navigation-stack-Figure-Source-ROS-WIKI.png" alt="" /><figcaption>Typical ROS package architecture for a robot. acml: SLAM package.</figcaption>
</figure>
<p><span id="fig:ros_arch" label="fig:ros_arch">[fig:ros_arch]</span></p>
<h1 id="future_work">Future Work</h1>
<h2 id="hardware-recommendation">Hardware Recommendation</h2>
<p>This section includes the recommendations for several hardware components which were out of scope this this project. The recommendations for a wheel encoder system and mission command centre telemetry link can be found in sections <a href="#sec:wheel_encoder_rec" data-reference-type="ref" data-reference="sec:wheel_encoder_rec">7.1.1</a> and <a href="#sec:telemetry_link_rec" data-reference-type="ref" data-reference="sec:telemetry_link_rec">7.1.2</a> respectively. The hardware components which are still undecided include the mechanical brake, autonomy hardware mounting system, wire harnesses, encoder mounting system.</p>
<h3 id="sec:wheel_encoder_rec">Wheel Encoders</h3>
<p><strong>Final choice: <code>RLS LM13</code></strong></p>
<figure>
<img src="Images/lm13.png" id="fig:encoder" alt="" /><figcaption>LM13 rotary encoder system: readhead and magnetic ring<span label="fig:encoder"></span></figcaption>
</figure>
<p><em>Selection Criteria</em></p>
<p>We need to use encoder to get the position and rotational speed of the motors to perform motion estimation and run localization algorithm as well. Initially, an optical encoder sensor along with a custom waterjet cut slotted disk was selected. However, after considering the performance of optical sensors given possible weather conditions (rain, dirt, mud, dust, low light, bright light, etc.) and the effects of the robot’s movement (vibrations and shock, jerk), it was concluded that non-optical encoding system would be necessary. Although a covered optical encoder could address most of the environmental concerns, optical encoders are very sensitive to physical vibrations.</p>
<p>Due to the mechanical constraints, this proved to be a difficult solution to determine as most off-the-shelf magnetic or capacitive encoders require a more with than what is possible given the system (measured to be less than 14mm). The ideal encoder must be resistant to vibrations, must provide adequate resolution (above 1000 points per rotation), and must be rated for the defined maximum speed of 10km/h.</p>
<p><em>Selection Justification</em></p>
<p><strong>For a detailed trade study, please refer to section <a href="#trade_encoder" data-reference-type="ref" data-reference="trade_encoder">7.2.1</a></strong> The best option so far would be to use the LM13IC10B (readhead) + MR100F085A160E00 (ring) rotary incremental magnetic encoder system, see Figure <a href="#fig:mag_incr_enc" data-reference-type="ref" data-reference="fig:mag_incr_enc">[fig:mag_incr_enc]</a> for functional information. The ring encoder features a compact sealed readhead and a magnetised ring. The actuator is a periodically magnetised ring with a pole length of 2 mm. Also, the readhead can ride at up to 0.4 mm from the ring’s surface. This system is ideal as a custom mounting system can be designed to fit the slim ring onto the wheel shafts. Further, the system has water-proof sealing to IP68 and is highly resistant to shock, vibrations and pressure.</p>
<p>The mounting system design is still in progress, and so the size of the magnetised ring may differ than the one selected (100mm OD). But the same readhead will be used.</p>
<figure>
<img src="Images/incremental_encoder.png" alt="" /><figcaption>How a magnetic ring incremental encoder functions</figcaption>
</figure>
<p><span id="fig:mag_incr_enc" label="fig:mag_incr_enc">[fig:mag_incr_enc]</span></p>
<h3 id="sec:telemetry_link_rec">Mission Command Centre Link</h3>
<p><strong>Final choice: <code>Cellular link</code></strong></p>
<p><em>Selection Criteria</em></p>
<p>To allow the robot to transmit telemetry and receive missions, even if it is several kilometers away from the mission command centre, a mission command link option needs to be chosen. This link connects the mission command centre and the PropBot over a wireless connection. The required features for this wireless link are described in Table <a href="#tab:radiolink" data-reference-type="ref" data-reference="tab:radiolink">[tab:radiolink]</a>.</p>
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
<p><strong>For a detailed trade study, please refer to Section <a href="#trade_telemetry_link" data-reference-type="ref" data-reference="trade_telemetry_link">7.2.2</a></strong></p>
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
<div id="refs" class="references" role="doc-bibliography">
<div id="ref-Current_motor_driver">
<p>“24V 250W Brushless Motor Controller Electric Bicycle Speed Control for E-Bike and Scooter.” 2019. <em>Amazon</em>. Amazon Foundation. <a href="https://www.amazon.ca/s?k=Brushless-Controller-Electric-Bicycle-Control">https://www.amazon.ca/s?k=Brushless-Controller-Electric-Bicycle-Control</a>.</p>
</div>
<div id="ref-US_report">
<p><em>A Framework for Automated Driving System Testable Cases and Scenarios</em>. n.d. <em>A Framework for Automated Driving System Testable Cases and Scenarios</em>. National Highway Traffic Safety Administration. <a href="www.nhtsa.gov/sites/nhtsa.dot.gov/files/documents/13882-automateddrivingsystems_092618_v1a_tag.pdf">www.nhtsa.gov/sites/nhtsa.dot.gov/files/documents/13882-automateddrivingsystems_092618_v1a_tag.pdf</a>.</p>
</div>
<div id="ref-becker_helmle_pink_2016">
<p>Becker, Jan, Michael Helmle, and Oliver Pink. 2016. “System Architecture and Safety Requirements for Automated Driving.” <em>Automated Driving</em>, 265–83. <a href="https://doi.org/10.1007/978-3-319-31895-0_11">https://doi.org/10.1007/978-3-319-31895-0_11</a>.</p>
</div>
<div id="ref-burgard_stachniss_bennewitz_arras">
<p>Burgard, Wolfram, Cyrill Stachniss, Maren Bennewitz, and Kai Arras. n.d. <a href="http://ais.informatik.uni-freiburg.de/teaching/ss11/robotics/slides/18-robot-motion-planning.pdf">http://ais.informatik.uni-freiburg.de/teaching/ss11/robotics/slides/18-robot-motion-planning.pdf</a>.</p>
</div>
<div id="ref-canopen">
<p>“CANOPEN: An Application Layer Protocol for Industrial Automation.” n.d. <a href="https://www.rtautomation.com/technologies/canopen/">https://www.rtautomation.com/technologies/canopen/</a>.</p>
</div>
<div id="ref-cartographer">
<p>“Cartographer.” n.d. <em>Cartographer</em>. <a href="https://google-cartographer.readthedocs.io/en/latest/">https://google-cartographer.readthedocs.io/en/latest/</a>.</p>
</div>
<div id="ref-charron_2018">
<p>Charron, Nick. 2018. “Waypoint_nav.” <em>GitHub</em>. <a href="https://github.com/nickcharron/waypoint_nav">https://github.com/nickcharron/waypoint_nav</a>.</p>
</div>
<div id="ref-Camera">
<p>“Compare Intel Realsense Depth Cameras (Tech Specs and Review).” n.d. <em>Intel® RealSense™ Depth and Tracking Cameras</em>. <a href="https://www.intelrealsense.com/compare-depth-cameras/">https://www.intelrealsense.com/compare-depth-cameras/</a>.</p>
</div>
<div id="ref-cybulski_wegierska_granosik_2019">
<p>Cybulski, B., A. Wegierska, and G. Granosik. 2019. “Accuracy Comparison of Navigation Local Planners on Ros-Based Mobile Robot.” <em>2019 12th International Workshop on Robot Motion and Control (RoMoCo)</em>. <a href="https://doi.org/10.1109/romoco.2019.8787346">https://doi.org/10.1109/romoco.2019.8787346</a>.</p>
</div>
<div id="ref-dwa">
<p>“Dwa_local_planner.” n.d. <em>Ros.org</em>. <a href="http://wiki.ros.org/dwa_local_planner">http://wiki.ros.org/dwa_local_planner</a>.</p>
</div>
<div id="ref-encoder_power">
<p>“Encoder Power Consumption.” n.d. <a href="https://www.rls.si/media/wysiwyg/data_sheets/LM13D02_05__EN_data_sheet_.pdf">https://www.rls.si/media/wysiwyg/data_sheets/LM13D02_05__EN_data_sheet_.pdf</a>.</p>
</div>
<div id="ref-fernandes_2012">
<p>Fernandes. 2012. <em>Intelligent Robotic Car for Autonomous Navigation: Platform and System Architecture</em>.</p>
</div>
<div id="ref-filipenko_2018">
<p>Filipenko. 2018. <em>Comparison of Various Slam Systems for Mobile Robot in an Indoor Environment</em>.</p>
</div>
<div id="ref-gobillot_lesire_doose_2014">
<p>Gobillot, Nicolas, Charles Lesire, and David Doose. 2014. “A Modeling Framework for Software Architecture Specification and Validation.” <em>Simulation, Modeling, and Programming for Autonomous Robots Lecture Notes in Computer Science</em>, 303–14. <a href="https://doi.org/10.1007/978-3-319-11900-7_26">https://doi.org/10.1007/978-3-319-11900-7_26</a>.</p>
</div>
<div id="ref-antenna_power">
<p>“GPS Antenna Power Consumption.” n.d. <a href="https://cdn.sparkfun.com/assets/d/f/f/0/7/2065600050-PS.pdf">https://cdn.sparkfun.com/assets/d/f/f/0/7/2065600050-PS.pdf</a>.</p>
</div>
<div id="ref-gps_power">
<p>“GPS Power Consumption.” n.d. <a href="https://cdn.sparkfun.com/assets/2/f/6/8/3/NEO-M8P_DataSheet__UBX-15016656_.pdf">https://cdn.sparkfun.com/assets/2/f/6/8/3/NEO-M8P_DataSheet__UBX-15016656_.pdf</a>.</p>
</div>
<div id="ref-rs232">
<p>“How Rs232 Works.” n.d. <a href="https://www.best-microcontroller-projects.com/how-rs232-works.html">https://www.best-microcontroller-projects.com/how-rs232-works.html</a>.</p>
</div>
<div id="ref-huang_dissanayake_2016">
<p>Huang, Shoudong, and Gamini Dissanayake. 2016. “Robot Localization: An Introduction.” <em>Wiley Online Library</em>. American Cancer Society. <a href="https://onlinelibrary.wiley.com/doi/full/10.1002/047134608X.W8318">https://onlinelibrary.wiley.com/doi/full/10.1002/047134608X.W8318</a>.</p>
</div>
<div id="ref-imu_power">
<p>“IMU Power Consumption.” n.d. <a href="https://cdn.sparkfun.com/assets/learn_tutorials/5/5/0/MPU9250REV1.0.pdf">https://cdn.sparkfun.com/assets/learn_tutorials/5/5/0/MPU9250REV1.0.pdf</a>.</p>
</div>
<div id="ref-IMU">
<p>“Inertial Measurement Unit.” 2019. <em>Wikipedia</em>. Wikimedia Foundation. <a href="https://en.wikipedia.org/wiki/Inertial_measurement_unit">https://en.wikipedia.org/wiki/Inertial_measurement_unit</a>.</p>
</div>
<div id="ref-lidar_power">
<p>“Lidar Power Consumption.” n.d. <a href="http://www.mapix.com/wp-content/uploads/2018/07/63-9229_Rev-H_Puck-_Datasheet_Web-1.pdf">http://www.mapix.com/wp-content/uploads/2018/07/63-9229_Rev-H_Puck-_Datasheet_Web-1.pdf</a>.</p>
</div>
<div id="ref-littlefield_krontiris_kimmel_dobson_shome_bekris_2014">
<p>Littlefield, Zakary, Athanasios Krontiris, Andrew Kimmel, Andrew Dobson, Rahul Shome, and Kostas E. Bekris. 2014. “An Extensible Software Architecture for Composing Motion and Task Planners.” <em>Simulation, Modeling, and Programming for Autonomous Robots Lecture Notes in Computer Science</em>, 327–39. <a href="https://doi.org/10.1007/978-3-319-11900-7_28">https://doi.org/10.1007/978-3-319-11900-7_28</a>.</p>
</div>
<div id="ref-martins_amaral_dias_almeida_almeida_silva_2013">
<p>Martins, Alfredo, Guilherrme Amaral, Andre Dias, Carlos Almeida, Jose Almeida, and Eduardo Silva. 2013. <em>TIGRE — an Autonomous Ground Robot for Outdoor Exploration</em>. <em>TIGRE — an Autonomous Ground Robot for Outdoor Exploration</em>. IEEE. <a href="https://ieeexplore.ieee.org/document/6623529">https://ieeexplore.ieee.org/document/6623529</a>.</p>
</div>
<div id="ref-us_distance">
<p>“MB1202 Datasheet.” n.d. <a href="https://www.maxbotix.com/documents/I2CXL-MaxSonar-EZ_Datasheet.pdf">https://www.maxbotix.com/documents/I2CXL-MaxSonar-EZ_Datasheet.pdf</a>.</p>
</div>
<div id="ref-driver_power">
<p>“Motor Driver Power Consumption.” n.d. <a href="https://www.amazon.com/DROK-DC-DC30-60V-Non-isolated-Synchronous-Transformer/dp/B018TGK57E%0A">https://www.amazon.com/DROK-DC-DC30-60V-Non-isolated-Synchronous-Transformer/dp/B018TGK57E
</a>.</p>
</div>
<div id="ref-tx1_power">
<p>“NVIDIA Jetson Tx1 Power Consumption.” n.d. <a href="https://devblogs.nvidia.com/nvidia-jetson-tx1-supercomputer-on-module-drives-next-wave-of-autonomous-machines/">https://devblogs.nvidia.com/nvidia-jetson-tx1-supercomputer-on-module-drives-next-wave-of-autonomous-machines/</a>.</p>
</div>
<div id="ref-GPS">
<p>Racelogic. 2018. “How Does Dgps (Differential Gps) Work?” <em>RACELOGIC Support Centre</em>. RACELOGIC. <a href="https://racelogic.support/01VBOX_Automotive/01General_Information/Knowledge_Base/How_Does_DGPS_(Differential_GPS)_Work?">https://racelogic.support/01VBOX_Automotive/01General_Information/Knowledge_Base/How_Does_DGPS_(Differential_GPS)_Work?</a></p>
</div>
<div id="ref-rc_receiver">
<p>“RC Receiver Power Consumption.” n.d. <a href="https://p11.secure.hostingprod.com/@site.hobbypartz.com/ssl/webfolder/hobbypartz/FlySkyT6Manual.pdf">https://p11.secure.hostingprod.com/@site.hobbypartz.com/ssl/webfolder/hobbypartz/FlySkyT6Manual.pdf</a>.</p>
</div>
<div id="ref-dgps_rtk">
<p>“Real-Time Kinematic and Differential Gps.” n.d. <a href="https://www.e-education.psu.edu/geog862/node/1828">https://www.e-education.psu.edu/geog862/node/1828</a>.</p>
</div>
<div id="ref-yolov3">
<p>Redmon, Joseph, and Ali Farhadi. 2018. “YOLOv3: An Incremental Improvement.” <em>arXiv</em>.</p>
</div>
<div id="ref-rf_equip_power">
<p>“RF Equipment Power Consumption.” n.d. <a href="https://docs.google.com/spreadsheets/d/1xM-NMH-D3dIKB2mW6McfNKuyJLcrWvKT/edit#gid=559707812%0A">https://docs.google.com/spreadsheets/d/1xM-NMH-D3dIKB2mW6McfNKuyJLcrWvKT/edit#gid=559707812
</a>.</p>
</div>
<div id="ref-camera_power">
<p>“RGB-d Camera Power Consumption.” n.d. <a href="https://www.mouser.com/pdfdocs/Intel_D400_Series_Datasheet.pdf">https://www.mouser.com/pdfdocs/Intel_D400_Series_Datasheet.pdf</a>.</p>
</div>
<div id="ref-RoboteQ1">
<p>“RoboteQ Sbl1360.” n.d. <em>Brushless DC Motor Controllers</em>. <a href="https://www.roboteq.com/index.php/roboteq-products-and-services/brushless-dc-motor-controllers/276/sbl1360-detail">https://www.roboteq.com/index.php/roboteq-products-and-services/brushless-dc-motor-controllers/276/sbl1360-detail</a>.</p>
</div>
<div id="ref-RoboteQ2">
<p>“RoboteQ Sbl1360a.” n.d. <em>Brushless DC Motor Controllers</em>. <a href="https://www.roboteq.com/index.php/roboteq-products-and-services/brushless-dc-motor-controllers/429/sbl1360-277-detail">https://www.roboteq.com/index.php/roboteq-products-and-services/brushless-dc-motor-controllers/429/sbl1360-277-detail</a>.</p>
</div>
<div id="ref-rosserial">
<p>“Rosserial Package Summary.” n.d. <a href="http://wiki.ros.org/rosserial">http://wiki.ros.org/rosserial</a>.</p>
</div>
<div id="ref-sanchez_2018">
<p>S´anchez, J F. 2018. “Implementation and Comparison in Local Planners for Ackermann Vehicles.” <em>POLITECNICO DI MILANO</em>. <a href="https://www.politesi.polimi.it/bitstream/10589/141744/3/Tesina_JordiFerrer.pdf">https://www.politesi.polimi.it/bitstream/10589/141744/3/Tesina_JordiFerrer.pdf</a>.</p>
</div>
<div id="ref-silva">
<p>Silva, Bruno M. F. da, Rodrigo S. Xavier, and Luiz M. G. Gonçalves. n.d. “Mapping and Navigation for Indoor Robots Under Ros: An Experimental Analysis.” <em>Preprints</em>. Preprints. <a href="https://www.preprints.org/manuscript/201907.0035/v1">https://www.preprints.org/manuscript/201907.0035/v1</a>.</p>
</div>
<div id="ref-sw_urdf_exporter">
<p>“SolidWorks to Urdf Exporter.” n.d. <em>Ros.org</em>. <a href="http://wiki.ros.org/sw_urdf_exporter">http://wiki.ros.org/sw_urdf_exporter</a>.</p>
</div>
<div id="ref-teb">
<p>“Teb_local_planner.” n.d. <em>Ros.org</em>. <a href="http://wiki.ros.org/teb_local_planner">http://wiki.ros.org/teb_local_planner</a>.</p>
</div>
<div id="ref-ttl">
<p>“Transistor–Transistor Logic.” n.d. <a href="https://simple.wikipedia.org/wiki/Transistor-transistor_logic">https://simple.wikipedia.org/wiki/Transistor-transistor_logic</a>.</p>
</div>
<div id="ref-us_power">
<p>“Ultrasonic Sensor Power Consumption.” n.d. <a href="https://www.maxbotix.com/documents/LV-MaxSonar-EZ_Datasheet.pdf">https://www.maxbotix.com/documents/LV-MaxSonar-EZ_Datasheet.pdf</a>.</p>
</div>
<div id="ref-arduino_power">
<p>“Vehicle Interface Power Consumption.” n.d. <a href="http://www.gammon.com.au/power">http://www.gammon.com.au/power</a>.</p>
</div>
<div id="ref-GPS_receiver">
<p>“VN-300 Dual Antenna Gnss/Ins.” n.d. <em>VN-300 Applications - VectorNav Technologies</em>. <a href="https://www.vectornav.com/products/vn-300/applications">https://www.vectornav.com/products/vn-300/applications</a>.</p>
</div>
<div id="ref-ros.org">
<p>“Wiki.” n.d. <em>Ros.org</em>. <a href="http://wiki.ros.org/rtabmap">http://wiki.ros.org/rtabmap</a>.</p>
</div>
<div id="ref-wgs_gps">
<p>“World Geodetic System (Wgs84).” n.d. <a href="https://gisgeography.com/wgs84-world-geodetic-system/">https://gisgeography.com/wgs84-world-geodetic-system/</a>.</p>
</div>
<div id="ref-a_star">
<p>n.d. <em>Introduction to A*</em>. <a href="http://theory.stanford.edu/~amitp/GameProgramming/AStarComparison.html">http://theory.stanford.edu/~amitp/GameProgramming/AStarComparison.html</a>.</p>
</div>
</div>
</body>
</html>
