---
layout: project
title: "Wind Turbine Blade Design"
technologies: [CAD, 3D Printing, XFOIL, LabVIEW, Wind Tunnel Testing]
---

## MAE 4272 - Wind Turbine Blade Design and Testing

*Group 183: Zoe Matzkin, Rachel Ortiz, Toby Huynh, Nuo Xiang Yan*

### Overview

Our team designed, 3D printed, and wind tunnel tested a set of three 6 inch blades for a small fixed speed wind turbine. The goal was to maximize average power over a Weibull wind distribution (k = 5, c = 5 m/s) while staying under a 2000 rpm rotor speed limit, a 3.5 N·cm brake torque limit, a 2 inch axial depth limit, and the 55 MPa flexural strength of the printed material.

### Design process

The design followed a single chain where each result set the next parameter. Multiplying the Weibull probability by the cubic power in the wind showed that the most energy arrives at 5.35 m/s, which became our design wind speed. The Wilson et al. maximum Cp correlation, with a conservative lift to drag ratio of 25, gave an optimum tip speed ratio of 3.6. Because a blade element check predicted torque above the brake limit in higher winds, we kept that blade shape but chose to operate it at a tip speed ratio of 4.5 (1290 rpm), which cost less than 1% of Cp.

We used a NACA 4412 airfoil for its high lift at low angles of attack, with a design angle of attack of 10° and a design lift coefficient of 1.32 from XFOIL data at Re = 50,000. Chord and twist came from optimum rotor theory with wake rotation, linearized between 0.5R and 0.9R where most power is produced. The final blade tapers from a 1.67 in root chord to a 0.68 in tip chord and twists from 31.9° to 0.3°. A blade element model predicted 3.55 W (Cp = 0.39) at the design point, and a cantilever bending analysis at 8 m/s gave a peak stress of 3.75 MPa, a safety factor of about 14.

### Testing and results

We tested the blades in the Big Blue wind tunnel at 3.7, 4.4, and 5.35 m/s, stepping up a magnetic particle brake from zero and logging torque and rotor speed through LabVIEW until the rotor stalled. The best result was a Cp of 0.057 (0.54 W) at about 2170 rpm, roughly 15% of the predicted power. The rotor stalled before it could be slowed to the 1290 rpm design speed, every sweep peaked at a tip speed ratio of about 6.5 to 7.4, and peak Cp rose with wind speed. The structural and brake limits were met with large margins, with peak torque at only 7% of the brake limit and no damage to the blades.

### What went wrong and what we learned

The main cause was a Reynolds number mismatch. The blade actually operated at about Re = 20,000 to 30,000, below the Re = 50,000 airfoil data used in the design, so the sections separated and stalled earlier than expected. The 10° design angle only left 2.5° of margin to stall even at the higher Reynolds number. At 1290 rpm the outer blade sat at an estimated 12° to 15° angle of attack, beyond stall, while at 2170 rpm it dropped to 6° to 7°. That explains why performance peaked at high rotor speed and improved with wind speed. Since the blade element and Wilson predictions both used the same airfoil data, their agreement was never an independent check.

A second iteration would start from airfoil data at the Reynolds number the blade will really see, either increasing chord to raise Re or choosing an airfoil built for low Re, and would design for a tip speed ratio near 7 (about 2000 rpm) with a design angle of attack well away from stall. The biggest lesson I took from this project is that every downstream calculation inherits the assumptions of its inputs, so a design method applied correctly can still fail if the data behind it does not match the real operating conditions.

### Documents

[Lab Report (PDF)]({{ "/assets/MAE_4272_Lab_Report.pdf" | relative_url }})
