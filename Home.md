<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" lang="" xml:lang="">
<head>
  <meta charset="utf-8" />
  <meta name="generator" content="pandoc" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes" />
  <title>Context and Background</title>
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
<h1 id="sec:context">Context and Background</h1>
<p>The following document outlines the requirements, constraints, and operational conditions of the PropBot project. This project is being developed for the UBC Radio Science Lab (RSL) <span class="citation" data-cites="RSL"></span>.</p>
<h2 id="background-ubc-radio-science-lab">Background: UBC Radio Science Lab</h2>
<p>The lab’s current research is focused on next-generation wireless and radar systems with the intention of helping to transform numerous industries and systems, including but not limited to marine transportation systems, road safety systems, urban systems, the natural resources sector, and the national defence sector. Further, the UBC RSL values exploring how new technologies, like autonomous systems, can radically change the communications sector.</p>
<p>The UBC RSL requires extensive wireless data collection to facilitate their research endeavours. This involves an arduous and time consuming process of wheeling collection equipment on a cart and recording location data manually. There are currently no commercially available automated solutions specifically for wireless propagation measurement data collection. To address this unmet need, the UBC RSL is developing a six-wheeled autonomous robot, aptly named PropBot for “Propagation Robot”.</p>
<h2 id="propbot-propagation-robot">PropBot: Propagation Robot</h2>
<p>The final goal of the PropBot initiative is to qualify the PropBot as a Level 3 autonomous vehicle, as defined by the standards set by the Society of Automotive Engineers (SAE) <span class="citation" data-cites="SAE"></span>. Given this broad scope, the initiative is projected to be completed via multiple sequential capstones along with the continuous efforts of the UBC RSL.</p>
<figure>
<img src="images/propbot_hardware.PNG" alt="" /><figcaption>PropBot’s current architecture</figcaption>
</figure>
<p><span id="fig:propbot_hardware" label="fig:propbot_hardware"></span></p>
<p>The final form of "PropBot" will be a fully teleoperable robot that is able to navigate through certain parts of campus autonomously, while recording highly accurate time-stamped location data to be used for research purposes. Achieving this will significantly reduce the time required for collecting propagation measurements. Further, this initiative serves as a basis for the UBC RSL to explore autonomous data collection capabilities. Specifically, PropBot’s real-world driving validation methods include the use of the Aurora Connected Vehicles Testbed <span class="citation" data-cites="aurora"></span>, a testing area funded by Transport Canada <span class="citation" data-cites="transport"></span>, the BC Ministry of Transportation and Infrastructure <span class="citation" data-cites="BC"></span> and the Canada Foundation for Innovation <span class="citation" data-cites="innovation"></span>. The site was established with the purposes of advancing the use of wireless technology for freight security and efficiency and establishing best practices for use of wireless technology in Canada’s Intelligent Transport Systems Architecture <span class="citation" data-cites="ITS"></span>.</p>
<h2 id="our-contribution">Our Contribution</h2>
<p>As the first capstone involved in the PropBot initiative, our contributions will focus on the <strong>development of an autonomy framework</strong>, which includes the custom packages for localization, motion planning, motion control, and mission command. Along with the framework, a corresponding <strong>autonomy sensor suite</strong> has been selected. Finally, to facilitate future hardware improvements, we have selected <strong>new electro-mechanical system components</strong> to be integrated in the future.</p>
</body>
</html>

<h1 id="sec:goals">Goals</h1>
<p>Traditional data collection for propagation measurements is a very lengthy and tedious process. Figure <a href="#fig:trad_collec" data-reference-type="ref" data-reference="fig:trad_collec">[fig:trad_collec]</a> is an example of a traditional collection session. Sessions differ greatly depending on the type of measurements, the number of points of interest (POI), the environment in which the measurements are being collected, and the proximity of the points of interest to each other. Often research campaigns involve collecting data for 9 hours a day.</p>
<figure>
<img src="images/traditional_collection.png" alt="" /><figcaption>Example of traditional propagation measurement data collection</figcaption>
</figure>
<p><span id="fig:trad_collec" label="fig:trad_collec"></span></p>
<p>However, the repeatability of the various types of collections can be harnessed to improve the current system. Specifically, <strong>the transportation to and from POIs</strong>, <strong>leveling and alignment</strong>, and <strong>environmental awareness</strong>.</p>
<h2 id="goals-of-the-propbot-initiative">Goals of the PropBot Initiative</h2>
<p>The goals of the PropBot initiative as a whole, to be achieved over multiple capstones and numerous contributions from members of the RSL, are that</p>
<ul>
<li><p>The PropBot shall help UBC RSL improve their efficiency of data collection.</p></li>
<li><p>The PropBot shall help UBC RSL decrease the human power that each research requires.</p></li>
</ul>
<p>characterized by</p>
<ul>
<li><p>A decrease in time required to transport equipment to/from POIs by 50%</p></li>
<li><p>The limiting of the humanpower required to transport equipment to/from POIs to a maximum two people</p></li>
<li><p>Improvements in environmental awareness by increasing position accuracy by 25% and providing a 3D scan of test locations</p></li>
</ul>
<h2 id="project-goals">Project Goals</h2>
<p>To optimize our contribution, the broad scope initiative was narrowed to focus on</p>
<ol>
<li><p>Evaluating the legacy electro-mechanical system and proposing new system components.</p></li>
<li><p>Evaluating the legacy sensor suite and selecting a new autonomy sensor suite.</p></li>
<li><p>Developing an autonomy package so a robot will safely follow a programmed route throughout campus</p></li>
<li><p>Integrating sensors for situational awareness and position estimation that improve the robot’s safety features.</p></li>
<li><p>Developing a vehicle interface firmware stack for interfacing with the drive system, the autonomy computer, and peripheral sensors.</p></li>
</ol>
</body>
</html>

**For more information about the project requirements, please refer to the "Requirements Specification" Document in Propbot/docs/Reports**