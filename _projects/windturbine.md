---
layout: project
title: "Wind Turbine Blade Design"
technologies: [Blade Element Momentum Theory, XFOIL, CAD, 3D Printing, LabVIEW, Wind Tunnel Testing]
---

## MAE 4272 - Wind Turbine Blade Design and Testing

*Cornell University, Fall 2026 | Team of 4: Zoe Matzkin, Rachel Ortiz, Toby Huynh, Nuo Xiang Yan*

### Overview

Our team was asked to design, 3D print, and wind tunnel test three 6 inch blades for a small fixed speed wind turbine. The goal was to get the most average power out of a realistic spread of wind speeds (a Weibull distribution centered near 5 m/s) while staying under hard limits on rotor speed (2000 rpm), brake torque (3.5 N·cm), axial depth (2 in), and the strength of the printed plastic (55 MPa).

### Design process

We built the design as a chain where each result set the next parameter. Weighting the wind distribution by the power in the wind gave a design wind speed of 5.35 m/s. The Wilson et al. optimum rotor correlation set the tip speed ratio, and we moved the operating point from 3.6 to 4.5 (1290 rpm) to keep torque under the brake limit at a cost of under 1% efficiency. We chose a NACA 4412 airfoil from XFOIL data, then used optimum rotor theory with wake rotation to set the chord and twist, giving a blade that tapers from 1.67 in to 0.68 in and twists from 31.9° to 0.3°. A blade element model predicted 3.55 W (Cp = 0.39), and a cantilever bending check gave a structural safety factor of about 14.

<figure>
  <img src="{{ "/assets/images/wind-turbine/blade_cad.png" | relative_url }}" alt="CAD model of the wind turbine blade" style="max-width:100%;">
  <figcaption>CAD model of the final blade: 6 in span, linear taper and twist from root to tip.</figcaption>
</figure>

### Testing and results

We tested the blades in Cornell's Big Blue wind tunnel at 3.7, 4.4, and 5.35 m/s. At each speed we stepped up a magnetic particle brake from zero, logged torque and rotor speed through LabVIEW until the rotor stalled, and converted the data to power coefficient curves. The best result was Cp = 0.057 (0.54 W) at about 2170 rpm, roughly 15% of the prediction, and the rotor stalled before it could be slowed to the 1290 rpm design speed. We traced this to a Reynolds number mismatch: the blade actually ran at Re ≈ 20,000 to 30,000, well below the Re = 50,000 airfoil data used in the design, so the outer sections stalled at low rotor speed. All structural and torque limits were met with large margins. A second iteration would use low Reynolds number airfoil data and design for a tip speed ratio near 7, about 2000 rpm.

<figure>
  <img src="{{ "/assets/images/wind-turbine/cp_expected_vs_measured.png" | relative_url }}" alt="Expected vs measured power coefficient vs rotor speed" style="max-width:100%;">
  <figcaption>Predicted (dashed) vs measured (solid) power coefficient. Measured performance peaked well above the 1290 rpm design speed, pointing to early stall at low Reynolds number.</figcaption>
</figure>

### My contribution

I led the design calculations that defined the blade before it went to CAD: the design wind speed from the Weibull analysis, the tip speed ratio and rotor speed selection using the Wilson correlation, the airfoil and design angle of attack, and the chord and twist distribution from optimum rotor theory. I also wrote the design process section of our report and helped interpret the test data. The biggest lesson I took away is that every downstream calculation inherits the assumptions of its inputs, so a correctly applied method can still fail if the data behind it does not match real operating conditions.

### Documents

[Full Lab Report (PDF)]({{ "/assets/MAE_4272_Lab_Report.pdf" | relative_url }})
