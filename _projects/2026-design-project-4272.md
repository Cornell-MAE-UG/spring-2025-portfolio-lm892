---
layout: project
title: Wind Turbine Blade
description: 4272 Final Design Project
technologies: [Fusion360, MATLAB]
image: /assets/images/blade-testing.jpg
---
# Project Overview
This was the final project for MAE 4272: Fluids and Heat Transfer Laboratory. The goal of the project was to design and test a small-scale wind turbine that produced the most power while remaining below 2000 rpm. The blades were 3D printed using grey resin. Multiple geometric constraints were provided due to the geometry of the hub and wind tunnel. For example, the blades could not be longer than 6 in and the hub connection design was provided. 

# Design Process
Our design started by selecting an airfoil. We chose the HAM STD HS1-708 because this is Alexa's favorite airfoil. Additionally, it has a high lift to drag ratio and is actually physically implemented. This blade is frequently used on propellers. Next, we chose the angle of attack to be 6 degrees because this is the angle of attack with the best lift to drag ratio. Additionally, this is far enough from stall for small perturbations to not cause stall. We set the twist of the blade such that the angle of attack would be 6 degrees along the entire blade. We decided not to use a taper because larger surface area causes higher lift, and thus a larger torque. Taper is usually implemented for structural reasons on large wind turbines. Because this is a small-scale turbine, we decided we wouldn't need a taper. After we had this preliminary design we tested it using a MATLAB script. This script calculated the lift and drag along the blade and integrated it to find the total lift and drag. This allowed us to calculate the maximum stress in the blade, confirming that our blade design was viable. We then created it in Fusion360 for printing. 

# Testing Summary
To test our blade we placed it in a wind tunnel attached to a torque break. Starting from free spin we gradually increased the torque provided by the torque break and recorded the rotation rate. This allowed us to calculate the power. We did this for 3 wind speeds: 1.8 m/s, 3.8 m/s, and 4.8 m/s. From this we obtained our power curves. 

# My Contribution
My role was primarily working the MATLAB script to calculate maximum torque and stress. I also managed the spreadsheet that calculated twist of the blade. The whole team worked together to determine the design characteristics of the blade. 

# Figures
![Power Curve]({{ "assets/images/power-curve.png" | relative_url }}){: class="image"}  \
Power Curve for our blade. Blade 7 is a different blade geometry provided by the lab. We wanted to outperform this blade, which we did.  \ 
![Lift and Drag]({{ "assets/images/lift-and-drag.png" | relative_url }}){: class="image"}  \
Lift and drag coefficients as a function of angle of attack from airfoiltools.com. These plots are how we determined the optimal angle of attack for our blade. Additionally, this shows the lift and drag coefficients we used for our MATLAB script.   \
![View 1]({{ "assets/images/blade-view-1.png" | relative_url }}){: class="image"}  \
View of blade CAD  \
![View 2]({{ "assets/images/blade-view-2.png" | relative_url }}){: class="image"}  \
View of blade CAD  \
<img src="{{ 'assets/images/blade-testing.jpg' | relative_url }}" 
     alt="Blade Testing"
     style="width: 100%; max-width: 500px; height: auto;">  \
Testing setup
