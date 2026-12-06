---
layout: project
title: Torque Wrench Design
description: MAE 3270 Last HW — design of a non-ratcheting 3/8-inch drive horizontally indicating torque wrench rated at 600 in-lbf
technologies: Materials Selection, Fracture Mechanics, Fatigue, Stress Analysis, Finite Element Analysis
---

<!-- DRAFT prepared by Friday, 2026-12-05. Hand-calculation results are verified against the
assignment instruction sheet (LastHW_F26.pdf). FEM results are from the ANSYS runs of
2026-12-05 (refined mesh). Images go in the repo's assets/images/ and are referenced as
/portfolio-Junny55/assets/images/<file> (the live site's baseurl is /portfolio-Junny55;
the old /fa25-portfolio-Junny55 prefix is stale and 404s).
Submit the published page URL (https://cornell-mae-ug.github.io/portfolio-Junny55/projects/2026-Torque-Wrench-Design/)
to Canvas assignment 1021746 by Wed Dec 9, 2026, 11:59 PM (extended from Dec 7, Zehnder Ed Dec 5). -->

# Torque Wrench Design

This project is part of MAE 3270 (Materials Science and Engineering) at Cornell University.
The assignment is to design a non-ratcheting, 3/8-inch drive horizontally indicating torque wrench
rated for 600 in-lbf, bringing together materials selection, fracture, fatigue, stress analysis,
and finite element analysis, with CAD and ANSYS FEM alongside hand calculations.

## 5.1 The Baseline Design

### 5.1.1 Results

The baseline design uses M42 steel with a rectangular handle: length L = 16 in (drive to load
point), width b = 0.5 in, height h = 0.45 in. The load is applied as a lateral force
F = T / L = 37.5 lbf at the load point, giving a maximum moment M = 600 in-lbf at the drive.

Hand-calculation model: the handle is a rectangular cantilever beam. Maximum normal stress
σ = 6T / (b·h²). Load-point deflection δ = T·L² / (3·E·I), with I = b·h³/12.
Crack growth: K = 1.12·σ·√(π·a), assumed crack depth a = 0.04 in.
Safety factors: Xo = su / σ, XK = KIC / K, XS = sfatigue / σ.

| Quantity | Hand calculation | Requirement |
|---|---|---|
| Maximum normal stress | 35.56 ksi | — |
| Load-point deflection | 0.421 in | ≥ 1.0 in — **fails** |
| Strength safety factor Xo | 10.4 | ≥ 2 — passes |
| Crack-growth safety factor XK | 1.06 | ≥ 2 — **fails** |
| Fatigue safety factor XS | 4.22 | ≥ 1.5 — passes |
| Weight / material cost | 1.04 lb / $6.26 | — |

Material properties (from the assignment file): M42 steel, E = 32e6 psi, ν = 0.29,
su = 370e3 psi, KIC = 15e3 psi√in, sfatigue = 150e3 psi (10^5 cycles, R = −1),
ρ = 0.29 lb/in³, cost $6/lb, recyclable yes, fresh-water resistance acceptable,
machinability average.

FEM results for the baseline design:

| Quantity | FEM result (refined mesh, Element Size 0.25 in) |
|---|---|
| Maximum normal stress | 86,527 psi (86.5 ksi) |
| Load-point deflection | 0.46047 in |

### 5.1.2 Questions

**1. How do the FEM and hand calculated maximum normal stresses compare? If they differ
significantly, why?**

The FEM maximum stress (86.5 ksi on the refined mesh) is 143% higher than the hand calculation (35.56 ksi). The gap is a stress concentration, not a beam-theory error: the hand model gives the nominal bending stress σ = 6T/(b·h²) for a uniform rectangular beam, while the FEM maximum sits at the sharp re-entrant corner where the square drive meets the handle. The stress concentration factor there is Kt ≈ 2.43. Because the corner is a singularity, the peak value is mesh-sensitive: it rose from 79.6 ksi on the default mesh to 86.5 ksi on the refined mesh (+8.7%), so it would keep rising with further refinement. The hand model also idealizes the boundary condition, fixing the beam at the drive center plane, while the FEM fixes only the clamp-band faces, which adds local flexibility at the junction.

**2. How do the FEM and hand calculated displacements compare? If they differ, why?**

The FEM deflection (0.460 in on the refined mesh) is 9.4% higher than the hand calculation (0.421 in). The relative difference is much smaller than for the peak stress, because deflection is governed by the overall bending stiffness of the handle, while the peak stress is local to the corner. The hand model is an ideal Euler-Bernoulli cantilever fixed at the drive center plane; the FEM adds shear deformation (ignored in the hand model), the flexibility of the drive and junction region, which is fixed only on the clamp-band faces, and three-dimensional effects. Unlike the peak stress, the deflection is converged: it moved only from 0.456 in on the default mesh to 0.460 in on the refined mesh (+1.0%), so the ~9% gap is a real modeling difference rather than a mesh artifact.

## 5.2 My Design

The baseline fails two requirements (deflection and crack growth), so the design was improved
by changing material and dimensions. The governing constraint is crack growth: M42 steel has a
low fracture toughness (KIC = 15 ksi√in), so meeting XK = 2 would force the stress below
18.9 ksi, which would require a handle about 34 inches long to reach 1 inch of deflection.
A high-toughness steel solves this. The improved design uses AISI 4340 (quenched and tempered).

### 5.2.1 Results

**1. CAD model**

![Improved design CAD with key dimensions](/portfolio-Junny55/assets/images/cad-improved-dimensions.png)

Improved design: L = 22 in, b = 0.40 in, h = 0.45 in, rectangular handle, built in Autodesk Fusion.

**2. Material used and its relevant mechanical properties**

AISI 4340 steel, quenched and tempered. Values confirmed from Ansys Granta EduPack 2026 R1,
Level 3 database (MaterialUniverse), record "Low alloy steel, AISI 4340, quenched & tempered"
(UNS G43400), read 2026-12-05.

| Property | Value | Source |
|---|---|---|
| Young's modulus E | 29.8e6 psi (range 29–30.5e6) | Granta, 23 °C point value |
| Yield strength sy | 228 ksi (range 217–240) | Granta, 23 °C point value |
| Ultimate strength su | 273 ksi (range 260–287) | Granta, 23 °C point value |
| Fracture toughness KIC | 71.9–82.8 ksi√in | Granta (lower bound 71.9 used) |
| Fatigue strength (10^5 cycles, R = −1) | approx. 105–130 ksi | Granta S–N band, graph reading (lower bound 105 used) |
| Density ρ | 0.283 lb/in³ (range 0.282–0.284) | Granta |
| Cost | $0.76/lb (range $0.63–0.889, estimated) | Granta |
| Machining speed | 31 sfm | Granta (no "Machinability" attribute in this record) |
| Corrosion resistance | Acceptable in fresh water | Granta |
| Recyclable | Yes (recycle fraction 40%) | Granta |

Hand-calculation results for the improved design (L = 22 in, b = 0.40 in, h = 0.45 in):

| Quantity | Value | Requirement |
|---|---|---|
| Maximum normal stress | 44.4 ksi | — |
| Load-point deflection | 1.07 in | ≥ 1.0 in — passes |
| Strength safety factor Xo | 6.14 | ≥ 2 — passes |
| Crack-growth safety factor XK | 4.07 | ≥ 2 — passes |
| Fatigue safety factor XS | 2.36 | ≥ 1.5 — passes |

**3. Loads and boundary conditions for the FEM model**

![Loads and boundary conditions](/portfolio-Junny55/assets/images/loads-bc-diagram.png)

The drive is clamped on the four faces of the upper 0.4 in clamp band (0.60 in² total). The torque T = 600 in-lbf is applied as a distributed surface force on the load face, 16 in from the drive center for the baseline and 22 in for the improved design (F = T/L = 37.5 lbf baseline, 27.27 lbf improved). The load is a surface force, not a point load.

**4. Contour plot of maximum normal stress from FEM**

![Maximum normal stress contour, improved design (refined mesh)](/portfolio-Junny55/assets/images/fem-improved-vonmises-refined.png)

**5. FEM results summary**

| Quantity | FEM result (refined mesh, Element Size 0.25 in) |
|---|---|
| Maximum normal stress | 86,276 psi (86.3 ksi) |
| Load-point deflection | 1.1232 in |

The improved design shows the same pattern: the FEM maximum stress (86.3 ksi) is 94% above the hand calculation (44.4 ksi), with the peak again at the drive–handle corner (Kt ≈ 1.94), rising from 75.4 ksi on the default mesh to 86.3 ksi refined (+14.4%), so it is not a converged value. Even the corner peak is well below the 4340 yield strength (228 ksi). The deflection (1.1232 in) is 5.0% above the hand calculation (1.07 in) and is converged (1.1171 in default, 1.1232 in refined, +0.55%). The FEM deflection confirms the design passes the ≥ 1.0 in requirement. The FEM used ν = 0.29 for 4340, assumed from standard steel values, since Granta lists no Poisson's ratio for this record.

**6. Weight, cost, and environmental summary**

Hand-calculated for the improved design (L = 22 in, b = 0.40 in, h = 0.45 in):
weight 1.12 lb, material cost $0.85. Recyclable: yes (recycle fraction 40% in current supply).
Machining speed: 31 sfm (Granta; this record has no "Machinability" attribute).
Corrosion resistance: acceptable in fresh water (Granta); salt water is limited use, so the design
considers freshwater durability rather than stress-corrosion cracking, since a hand tool is not
under sustained load.

### 5.2.2 Reflection

**1. What other environmental, economic, safety or aesthetic factors would you consider in a
design that you were going to manufacture and sell?**

Beyond the material itself, I would consider the full product life cycle: packaging and
shipping weight, energy used in machining and heat treatment, and end-of-life disassembly and
recycling. On the economic side, tooling cost, batch size, and warranty and replacement rates
matter as much as material cost per pound. For safety, I would add a clear rated-torque
marking, a slip-resistant grip, and a design that fails gracefully rather than fracturing
suddenly. Aesthetically, a clean, readable scale and a comfortable grip shape affect whether
people actually use the tool correctly.

**2. What additional information, knowledge and skills would you need to acquire to fully
design, cost and manufacture such a torque wrench?**

I would need manufacturing knowledge: tolerances and surface finish for the drive and
indicator mechanism, heat-treatment schedules for the chosen steel, and quality-control methods
for calibration. I would also need cost modeling (tooling, labor, overhead, and supplier
quotes), standards for torque tools (such as ASME B107.300), and testing protocols for fatigue
and calibration drift. CAD and FEM skills alone are not enough; I would need to learn design
for manufacturing and basic supply-chain costing.

**3. Beyond Google searching and AI queries, and if your job depended on it, how would you go
about acquiring the requisite knowledge and skills and where might you find needed information?**

I would go to primary sources: material datasheets and the Granta database for properties,
ASME and ISO standards for torque-tool requirements, and textbooks such as Dowling for fatigue
and fracture and Shigley for mechanical design. I would talk to machinists and metrology
technicians about what is actually manufacturable and how calibration is verified, and I would
run prototypes through real fatigue and overload tests instead of trusting simulation alone.
Short courses or vendor training on ANSYS and Fusion would fill the tool gaps.

**4. As you consider the above questions, why do you think that lifelong learning is essential
for engineers? How do you envision yourself approaching continuous learning throughout your
career?**

Engineering knowledge has a short half-life: materials, tools, standards, and manufacturing
methods keep changing, and a design that is correct today can become outdated or unsafe if the
engineer stops learning. I plan to keep learning through project work, reading standards and
papers, and learning from the technicians and users who handle the product every day, treating
each project as a chance to add one solid skill, whether it is a new analysis method, a
manufacturing process, or a testing standard.
