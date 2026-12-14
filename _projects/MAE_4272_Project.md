---
layout: project
title: Small-Scale Wind Turbine Performance Project
description: MAE 4272 Final Project
technologies: [Fusion 360, LabView, 3D printing, Excel]
image: /assets/images/wind-turbine.jpeg
---

## Project Overview

For MAE 4272, I worked in a team of 4 to design and experimentally evaluate a small-scale wind turbine, focusing on improving power extraction under a prescribed wind speed distribution. The design was subject to geometric, material, manufacturing, and rotational speed constraints to ensure compatibility with the existing wind tunnel and turbine assembly.

## Design Process

![Airfoil Comparison]({{ "/assets/images/MAE_4272_Airfoil.png" | relative_url }}){: style="width: 600px"}
_Figure 1. Comparison between NACA 6412 and NACA 4412 airfoil_

Our team selected an existing tapered and twisted turbine blade with a NACA 4412 airfoil as the baseline design. We chose this blade because out of the ones we experimented with in this class, this blade had the most optimal geometry for performance. To investigate the effect of airfoil camber on aerodynamic performance, we developed a modified blade incorporating a NACA 6412 airfoil, increasing the maximum camber by 50% while retaining the original, span, twist, and taper distributions. We used aerodynamic principles, Weibull probability analysis, and tip-speed ratio calculations to guide our design decisions.

## Experimental Testing and Results

We evaluated our wind turbine blade in the Big Blue wind tunnel at Cornell's Upson Hall. We tested it with five wind speeds, ranging from 3 to 6 m/s. By varying the applied braking torque, we generated power curves and identified peak-power operating conditions. Our blade design reached a maximum power of 1.08 W at 6 m/s and demonstrated a 5.3% increase in measured peak power compared with the baseline at similar wind speeds. Our analysis identified wind speed variation as a significant experimental limitation, motivating more controlled comparative test in future design iterations.

![6412 Power Curves]({{ "/assets/images/MAE-4272-PowerCurves-1.png" | relative_url }}){: style="width: 600px"}
_Figure 2. Power curves of NACA 6412 for all the chosen wind speeds_

![NACA 4412 vs 6412 Power Curve]({{ "/assets/images/MAE-4272-PowerCurves-2.png" | relative_url }}){: style="width: 600px"}
_Figure 3. Power curves comparing NACA 4412 at 4.6 m/s and NACA 6412 at 4.78 m/s._

## My Contribution

I was primarily responsible for the CAD design of the wind turbine blade, ensuring that geometric constraints are met. I also helped set up the experiment with my team and collect the data. I also contributed to the interpretation of the results.
