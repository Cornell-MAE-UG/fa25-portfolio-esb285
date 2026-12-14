---
layout: project
title: Wind-Turbine Blade Design
description: Theoretical Aerodynamic Implementation and Experimental Testing
technologies: [Python, Fusion360, ANSYS]
image: /assets/images/actual_images_used/testing.jpg
imagealt: Wind-turbine rotor during wind-tunnel testing
imagecaption: Wind-turbine rotor in the MAE 4272 wind tunnel
---

## Project Overview &amp; Design Process

Our team was tasked with designing a three-blade wind-turbine rotor that maximized energy extraction under a range of wind conditions while satisfying constraints on blade dimensions, rotational speed, torque, and structural strength. We selected the NACA 2410 airfoil because of its broad aerodynamic efficiency peak, which offered more consistent performance across changing operating conditions. Using MATLAB and an ideal-rotor model, we developed a tapered and twisted blade geometry designed to maintain an approximately 6° angle of attack along the span. The chord decreased from 41.5 mm at the root to 8.3 mm at the tip, while the blade twist decreased from 39° to 2.1°. We then used CAD modeling, MATLAB structural calculations, and ANSYS simulations to evaluate the blade geometry, stresses, and torque before manufacturing the blades.

## Testing &amp; Results

We tested the manufactured blades in the MAE 4272 wind tunnel at several wind speeds, ranging from approximately 3.5 to 5.5 m/s. By gradually increasing the magnetic-particle brake voltage, we measured rotational speed, wind speed, and brake torque using LabVIEW until the rotor stalled. We analyzed the collected data to calculate shaft power, tip-speed ratio, and power coefficient, allowing us to compare experimental performance against our theoretical predictions. The blades successfully survived all test conditions, and ANSYS predicted a maximum von Mises stress of 5.16 MPa, corresponding to a safety factor of 10.7. However, experimental power was lower than expected: at 4.66 m/s, the maximum measured power was 0.79 W compared with the predicted 3.4 W. The testing highlighted limitations in our aerodynamic model, particularly the assumptions surrounding Reynolds number and airflow induction. A future iteration would incorporate these effects and adjust the blade twist to encourage more gradual stalling.

## Contributions

We all worked together to define the design objectives we wanted to target. I contributed to creating the CAD file as well as testing and analyzing the data afterward.

<hr>

## Images

![Figure 1. Blade geometry showing the tapered planform and spanwise twist]({{ "/assets/images/actual_images_used/twist+chord.png" | relative_url }}){: .center-image style="width: 350px"}

![Figure 2. Experimental shaft power and power coefficient plotted against tip-speed ratio for the different wind speeds]({{ "/assets/images/actual_images_used/graph1.png" | relative_url }}){: .center-image style="width: 350px"}

![Figure 3. Experimental shaft power and power coefficient plotted against rotational speed for the different wind speeds]({{ "/assets/images/actual_images_used/graph2.png" | relative_url }}){: .center-image style="width: 350px"}

![Figure 4. ANSYS structural simulation and the manufactured rotor during wind-tunnel testing]({{ "/assets/images/actual_images_used/ansys11.JPG" | relative_url }}){: .center-image style="width: 350px"}
