# Shahriar Hossain Suny

Chemical Engineering undergraduate at Jashore University of Science and 
Technology (JUST), Bangladesh. I build steady-state process simulations 
in Aspen HYSYS and Aspen Plus — full industrial-scale flowsheets, not 
textbook columns.

Most of my work sits at the intersection of energy efficiency and 
decarbonization: where does heat go, how much carbon leaves the system, 
and what's the engineering decision that follows from those numbers.

---

## Process Simulation Portfolio

Four projects, built in sequence. Each one feeds into the next.

**[1. Crude Oil Atmospheric Distillation — Simulation & Energy Optimization](https://github.com/shahria-sunny/CDU-Simulation-Optimization)**  
Aspen HYSYS · Peng-Robinson EOS · 600,000 kg/h feed

Full CDU: desalting, preflash, fired heater, 35-stage fractionation column 
with three side-draw strippers and three pump-around loops. The furnace 
takes 71% of total heat input. The pump-around coolers reject 119 MJ/h 
to utility that could preheat incoming crude instead. That gap is 
quantified; closing it is the obvious next step.

*Key result: 53.6% furnace duty reduction through preheat train optimization*

---

**[2. Natural Gas Sweetening — DEA Absorption](https://github.com/shahria-sunny/Natural-Gas-Sweetening)**  
Aspen HYSYS · Kent-Eisenberg + NRTL · 1,244 kgmole/h sour gas

The associated gas from a CDU contains H₂S and CO₂ above pipeline limits. 
This unit removes both using DEA absorption. Sour gas in at 1.74 mol% H₂S, 
sweet gas out at 0.05 ppm — 80× below the 4 ppm pipeline spec. The 
regenerator overhead is a concentrated acid gas stream. That stream has 
to go somewhere.

*Key result: >99.9% H₂S removal, specific reboiler duty within published DEA benchmark range*

---

**[3. Claus Sulfur Recovery Unit](https://github.com/shahria-sunny/Claus-SRU-Aspen-Plus)**  
Aspen Plus · SR-POLAR · Three-stage catalytic train

The acid gas from the NGS regenerator feeds directly into this unit. 
Three catalytic converters, three condensers, three reheaters. CO₂-heavy 
feed at 53.16 mol% makes furnace temperature management non-trivial. 
The converter temperature profile tells the story clearly: CR1 rises 
47.5°C, CR3 rises 4.3°C. Each stage does less than the last.

*Key result: 98.70% H₂S-to-sulfur recovery, 6,023 kg/hr liquid sulfur (~144 t/day)*

---

**[4. Hydrogen Production from Biogas — Dry Reforming + WGS](https://github.com/shahria-sunny/Hydrogen-Production-from-Biogas-via-Dry-Reforming-and-Water-Gas-Shift)**  
Aspen Plus · PR-MHV2 · DRM + dual-stage WGS + PSA

The first three projects manage hydrocarbons and acid gases through 
conventional refinery operations. This one asks what happens when the 
feedstock is waste biomass and the goal is net-negative hydrogen. Biogas 
is 40% CO₂ — dry reforming uses that CO₂ as a reactant rather than 
removing it first. The coke problem at 16 bar is real and documented.

*Key result: 0.774 kg/hr H₂, net −292.26 kg CO₂e/hr*

---

## Tools

Aspen HYSYS · Aspen Plus · AutoCAD · Python  · Excel

## Currently working on

- CO₂ adsorption review paper (solid sorbents, isotherm modeling, process integration)
- Water splitting experimental thesis 

## Contact

[LinkedIn](https://www.linkedin.com/in/shahria-sunny) · 
AIChE Member ID: 009905932744
