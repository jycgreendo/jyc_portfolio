---
layout: project
title: Automobile Air-Conditioning System
description: MAE 2210 (Thermodynamics) portfolio project; refrigerant conversion from R-134a to R-1234yf
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/aircon-car.jpg
imagealt: Visualization of airflow from air conditioner from car. 
---

## The Situation

An automobile air-conditioning system is to be redesigned to use R-1234yf instead of R-134a. The redesigned system must provide the same evaporator cooling capacity while operating at the same evaportator temperature. First, a complete R-134a baseline is specified. You will then use the supplied R-1234yf property tables to determine the operating conditions and the performance of the replacement system. 

## My Approach
### Part A: Determine the R-1234yf operating pressures

When calculating the following, I referred to the supplied R-1234yf property table. Specifically, I looked for the saturation pressures at the specified temperatures.

![Photo of R-1234yf pressure calculations]({{ "/assets/images/refrig/refrig-partA.png" | relative_url }}){: .inline-image-c}

The compressor pressure for R-134a is greater than the calculated compressor ratio, with values of 3.64 to 3.491 respectively.

### Part B: Determine the thermodynamic states

Given that the inital temperature of R-1234yf was 5°C as a saturated vapor, I referenced the supplied R-1234yf property table with that information in mind. 

![Photo of calculations for part B]({{ "/assets/images/refrig/refrig-partB.png" | relative_url }}){: .inline-image-c}

![Photo of table of calculated properties]({{ "/assets/images/refrig/refrig-partB-table.png" | relative_url }}){: .inline-image-c}

### Part C: Calculate R-1234yf system performance

![Photo of calculations for part B]({{ "/assets/images/refrig/refrig-partC.png" | relative_url }}){: .inline-image-c}

![Photo of table of calculated properties]({{ "/assets/images/refrig/refrig-partC-table.png" | relative_url }}){: .inline-image-c}

### Part D: Evaluate the conversion 

The mass flow rate of R-134a versus R-1234yf changed by a 33.17% increase.

The volumetric flow rate at the compressor inlet with R-134a versus R-1234yf changed by 12.38% increase.

If compressor speed and volumetric effciency remained unchanged, the compressor displament with R-1234yf must be 1.141 times greater than the compressor displament with R-134a in order to maintain the same cooling capacity.

![Photo of volumetric displacement calculations]({{ "/assets/images/refrig/refrig-partD3.png" | relative_url }}){: .inline-image-c}

The compressor power increased from $\dot{W}_{c,134a}$ = 1.79 kW to $\dot{W}_{c,yf}$ = 1.969 kW.

The cooling COP decreased from ${COP}_{134a}$ = 3.63 to ${COP}_{yf}$ = 3.301.

The condensor heat rejection requirement increased slightly from $\dot{Q}_{c,134a}$ = 8.29 kW to $\dot{Q}_{c,yf}$ = 8.469 kW. 

Both operating pressures change. The evaporator pressure changed from 3.626 bars to 3.73 bars, constituting a 2.87% increase. The condensor pressure changed from 12.189 bars to 13.02 bars, constituting a 6.82% increase.

Different refrigerants may have different densities and enthalpy changes that may require differing compressor and expansion valves that can handle those changes. While it depends on the situation, given the minimal calculated percentage difference, especially between the pressures, the same system used for the R-134a refrigerant may also work for the R-1234yf refrigerant with minor tweaks.

