---
layout: project
title: Ithaca Bridge Construction
description: Statics Portfolio Project
technologies:
featured: true   # change to true to always show this project on your home page
image: /assets/images/bridge/brooklyn bridge.jpg
imagealt: Photograph of Brooklyn Bridge during sunset
---

The goal is to construct a pedestrian bridge over a narrow gorge. The goal of this project was to minimize material use while ensuring pedestrian safety.

![Image of truss bridge types]({{ "/assets/images/bridge/truss bridge types.jpg" | relative_url }}){: .inline-image-c}

For simplicity, I chose the Pratt truss because it is commonly used as a steel bridge and because it is symmetrical. 

We are told that the bridge must be able to support a uniformly distributed pedestrian load equivalent to a 30kN total vertical load.

![General FBD]({{ "/assets/images/bridge/General FBD.png" | relative_url }}){: .inline-image-c}

To represent the distributed load, there exists a downward force on each bottom joint such that the summation results in the 30kN vertical load. 
Additionally, since the Pratt truss is symmetrical, solving one side of the symmetry proves sufficient to finding the values and load type of the other side. The flipped members equals to their respective members.

![symmetrical FBD]({{ "/assets/images/bridge/symmetry.png" | relative_url }}){: .inline-image-c}

The image below contains each force member's calculations.


![calcs for joints A,B]({{ "/assets/images/bridge/calculations1.png" | relative_url }}){: .inline-image-c}

![calcs for joints G,C,F]({{ "/assets/images/bridge/calculations2.png" | relative_url }}){: .inline-image-c}

![Members Table]({{ "/assets/images/bridge/Table of members.png" | relative_url }}){: .inline-image-c}

In red is the max tension magnitude for member DC, and in blue is the max compression magnitude for member FE.

Given that the minimum factor of safety was 2, I used that as the baseline to understand what the max allowable stress was.

![stresses]({{ "/assets/images/bridge/Stress calculations.png" | relative_url }}){: .inline-image-c}

Once I found the minimum area for both tension and compression, it came down to comparing the two to find the largest of the two. The minimum area for the compression value was larger, so it was the governor for my calculations. 

I then calculated for P critical to check that the FOS still applied even despite bending. Given that the FOS was greater than 2, it was good.

Another design requirement was that the bridge could not deflect more than 25 mm. By doing unit force analysis, I solved for the minimum cross sectional area.

![Cross sectional calculations]({{ "/assets/images/bridge/cross-seciton.png" | relative_url }}){: .inline-image-c}

Given that the minimum area was less than the calculated area for compression indicates that it is still better to use the compression minimum area for my future calculations. 

## Weight Considerations

![total weight]({{ "/assets/images/bridge/Stress weight-calc.png" | relative_url }}){: .inline-image-c}

Because Pratt trusses typically are built out of steel, it makes sense to use the density of steel to calculate the total weight of all the members that would make up the total bridge. This includes not only the front, but also the back of the bridge as well as the members that make up the width of it. 

## Recommendations

Because of how small the area of the beams are, it would make more sense to create large beams so that there is extra security of the bridge not collapsing.
