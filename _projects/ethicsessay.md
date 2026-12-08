---
layout: project
title: "Ethical Analysis of the Boeing 737 MAX"
technologies: [N/A]
---

## MAE 4300 - Ethical Analysis of the Boeing 737 MAX and MCAS

### Background

In the span of five months, two Boeing 737 MAX 8 aircraft crashed shortly after takeoff. Lion Air Flight 610 went into the Java Sea on October 29, 2018, killing all 189 people aboard. Ethiopian Airlines Flight 302 crashed near Addis Ababa on March 10, 2019, killing all 157 aboard. Both crashes trace back to a piece of software onboard the aircraft called the Maneuvering Characteristics Augmentation System (MCAS).

Airbus launched the A320neo, boasting a more efficient gas turbine engine for its aircraft. Boeing responded with the 737 MAX, with larger engines that had to be mounted farther forward and higher on the wing to clear the ground. This placement inherently created a nose up pitching moment for the aircraft. Instead of changing the airframe, Boeing used MCAS as the solution to this problem. When the measured angle of attack crossed a threshold, MCAS automatically commanded a nose down stabilizer trim so that the aircraft would feel like the traditional 737s that the pilots were used to. The reasoning behind this is that if the two planes felt the same, airlines could transition pilots into the 737 MAX without expensive full flight simulator training.

The final design of MCAS had fatal shortcomings. The entire system relied on a single AOA sensor with no cross check, would act on its own even after pilot manual input, and was left out of the flight crew manual. In both crashes, a faulty sensor triggered MCAS while the crew fought numerous misleading alerts in the flight deck. All of this passed certification under the FAA’s Organization Designation Authorization program, where Boeing employees made compliance findings on the FAA’s behalf.

### Ethical issues, scope, and evidence

This disaster raises three distinct ethical issues at each layer of the MCAS development process: a conflict of interest in who certified the airplane, a design that traded safety for cost, and the withholding of safety-critical information from the people flying it. Evidence comes mainly from the NTSB's 2019 safety recommendation report.

Conflict of interest in certification was one of the primary factors that enabled this case to become so devastating. The same people approving MCAS for the FAA were being paid by Boeing, essentially allowing the company to regulate itself. When MCAS’s authority grew, the change was approved internally under schedule pressure rather than independently studied by the FAA. Boeing ended up evaluating its own designs with many assumptions regarding pilot behavior that was unrealistic and unverified.

Another ethical concern was how Boeing traded safety for cost in design. Using new software to solve the aerodynamic issue of the pitching moment was clearly an attempt to cut corners and save costs in training. This is especially highlighted through trying to register the 737 MAX as having the same rating as the old 737 even with distinct differences in flying characteristics. Having reliance on a single AOA sensor and a system that overrode the pilot input clearly showed the gaps in MCAS and how the validation process was completely fundamentally flawed.

Boeing kept MCAS out of pilot manuals to avoid simulator training. Under the contract made with Southwest, it would have cost a million dollars per aircraft since Boeing was confident that MCAS would make the aircraft feel the same. Profit was prioritized over the pilot’s right to know about a system that could take control of the aircraft.

### Assumptions and definitions

Not every fact about this case is known, thus some assumptions need to be made. The FAA’s assumptions about pilot reaction times were most likely carried from older industry standards that favored manufacturers. Boeing’s test pilots were likely far more familiar with MCAS than the airline pilots, creating bias in the certification process.

Many key terms in the case meant different things depending on whose perspective it was. To Boeing, regulation is a minimum requirement to meet as cheaply as possible, while to the victims’ families it is a shield that protects the public from corporate negligence. Boeing defines safety as meeting certification standards and statistical failure predictions, while the families see it as eliminating every preventable risk. Adequate training to Boeing meant the minimum needed to keep the same type rating, but to the families it meant pilots being informed of every system on the aircraft.

### Ethical analysis

To analyze each issue, I looked at it through the lens of the Code of Ethics of the American Society of Mechanical Engineers (ASME), which lays out fundamental canons that engineers are expected to follow. The canons that apply directly to this case are as follows: Canon 1 says engineers must hold paramount the safety, health, and welfare of the public. Canon 2 says engineers should only work within their area of competence. Canon 4 says engineers should act as faithful agents of their employer while avoiding conflicts of interest. Canon 7 says engineers must only make objective and truthful public statements.

In certification, Boeing’s authorized representatives were caught between loyalty to their employer and the impartiality they owed the FAA, which goes directly against Canon 4’s rule on conflicts of interest. Once MCAS’s authority grew, the safety assessment the FAA had seen no longer matched the system that would actually fly. Under Canon 1, the representatives should have initiated direct FAA review instead of internal approval.

Loyalty to the business pushed engineers toward the cheapest fix, a software patch that kept the same type rating, at the expense of public safety, which violates Canon 1. Canon 2 also applies, since the design relied on assumptions about pilot reactions that were never validated. Knowing the gaps in the software should have prompted engineers to push for redesign or at least have sufficient redundancy so that lives are not at risk.

Boeing’s leadership put profits and their contract with Southwest ahead of Canons 1 and 7. Leaving MCAS out the manual meant that they did not know the system existed and claiming that minimal training was needed while hiding this software is far from truthful. Commercial penalties should never justify withholding critical information, so Boeing should have disclosed MCAS to pilots and airlines even if it meant they would fall behind in profits.

### Constraints and solutions

In reality, the engineers alone do not have the freedom to act on every ethical issue that arises. Competition with Airbus and the Southwest contract put heavy pressure in regards to schedule and cost. Refusing to certify or pushing back could potentially cost someone their job, making it hard for people to speak out when they need to. These constraints suggest why those at an individual level struggled to act, but does not excuse the outcome, where as a whole it was a failure at both the technical and managerial levels.

Preventing catastrophes such as this require change at every level. Individually, engineers need ethics training on handling conflicts between employer loyalty and public safety, along with clear documentation of design changes. Organizationally, Boeing needed an independent safety board with the power to stop certification, a rule that any change to a flight critical system goes back to the regulator, strong whistleblower protections, and contracts that never tie profit to less training. From a systematic level, the FAA needed to be its own independent regulating body that is completely separate from Boeing.

### Conclusion

The 737 MAX disasters were not caused by one bad engineer or one bad line of code, but by a chain of decisions that each seemed defensible in a system that rewarded speed and cost savings. Boeing’s representatives should have escalated MCAS to the FAA, its engineers should have refused a single point of failure, and its leadership should have told pilots MCAS existed.

As an engineer, the biggest lesson I take from this case is that meeting the requirement is not the same as being safe. Any system I design should be judged by what it does when its inputs are wrong, assumptions about people should be tested rather than inherited, and the people taking on the risk deserve to know everything I know.

### Documents

[Essay (PDF)]({{ "/assets/MAE_4300_Essay.pdf" | relative_url }})
