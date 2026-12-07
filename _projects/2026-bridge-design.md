---
layout: project
title: Pedestrian Bridge Design
description: ENGRD 2020 Portfolio Problem
technologies:
- Autodesk Fusion
featured: true  # change to true to always show this project on your home page
image: /assets/images/frontcover.png

---
![Photo of Initial Sketches]({{ "/assets/images/secret.png" | relative_url }}){: .inline-image-l} 



For ENGRD 2020 (Statics and Mechanics of Materials), we were asked to develop a suitable truss design for a lightweight pedestrial bridge going over a narrow gorge. The key design considerations were as follows: truss configuration, material choice, cross-sectional geometry, member geometry, and design requirements that would meet the loading condition of 30KN distributed between two sides of a bridge. This load had to be transferred symmetrically to the two trusses.

![Initial truss sketch]({{ "/assets/images/I0.JPG" | relative_url }})

I began by laying out our key design considerations from the problem and sketching out an initial truss configuration.

![Design Considerations]({{ "/assets/images/I1.png" | relative_url }})

After researching common bridge materials online, I decided on using structural steel. This steel has a high yield stress and modulus of elasticity, while also having a relatively low density as compared to other materials. These specifications work well with the requirements of the problem to save weight but be able to support the load. 

![Material Selection]({{ "/assets/images/I3.png" | relative_url }})

I began with an initial sketch of my bridge. It must be symmetrical about its middle, have one fixed and one roller joint at each end, and also be 12m in bridge span. It will be subjected to a max load of 30kN

![Material Selection]({{ "/assets/images/I4.png" | relative_url }})

After sketching out my truss members, I came up with the following design. Each bridge members length would be 3 meters, allowing for equivalent lengths and widths throughout my bridge. This will also simplify our calculations with angles of 45 throughout my bridge. I also decided to make each member 3m in length so I would require less members in total, meaning less weight. I then drew out a preliminary Free Body Diagram so I could begin the calculations for my bridge

![Material Selection]({{ "/assets/images/I5.png" | relative_url }})

Below are my truss calculations using method of joints to identify the force in each member, the sense, and also the critical compression and tension load. I used symmetry to solve for the left hand calculations and mirrored it across to get the remaining members. 

![Material Selection]({{ "/assets/images/I6.png" | relative_url }})
![Material Selection]({{ "/assets/images/I7.png" | relative_url }})

I decided on a circular cross section for my trusses due to I being = to pi/4 r^4. This MoI will allow for the lowest area used with minimal weight, which directly affects the buckling formula as I is in the numerator. . 

![Material Selection]({{ "/assets/images/I8.png" | relative_url }})


Now that I've solved for the experienced loads in each member, I can apply these calculations to the tension and compression stresses experienced in my bridge design. I began with a compressive analysis. If a member experiences a compressive load that pushes it into buckling, this load would be a failure point for my truss. I applied this with the critical load formula and solved for Pmax = 78.4 kN. This applies a factor of safety of 50, so I can more than overengineer this bridge for any amount of weight it may be subjected to. The Pmax of 15kN from the truss analysis is much less than the 78.4 kN, so buckling is not a concern and failure point. 

![Material Selection]({{ "/assets/images/I9.png" | relative_url }})

Next was a tensile stress analysis, which was a simple application of the Factor of Safety formulas and stress = P/A. The maximum tensile stress experienced is significantly less than the limit of yield stress in the problem, so tensile loading is also not a concern. 

Unit Load Method: The next step was a check of the maximum deflection of this bridge underload and if it is within the limits of 25mm vertical deflection allowed. I applied the unit load method for this, calculating with a test load of 1 and summing all of the changes in vertical position. I also applied the method of joints again, with symmetry and FBDs to solve. 


![Material Selection]({{ "/assets/images/I10.png" | relative_url }})

The max deflection experienced is multiple orders of magnitude smaller than the limit of 25mm, so my bridge is safe against deflection also. 


![Material Selection]({{ "/assets/images/test.png" | relative_url }})

The final requirement for the problem was finding the self-weight of the truss members in my design verification. My bridge setup has 13 members on each side, so 26 total. I calculated the minimum radii to be 25.98 mm earlier and the density of my material chosen is 7860 kg/m^3. Applying the proper formulas, I found the weight per member to be 50kg, and the weight of my entire bridge is 1300kg. 


![Material Selection]({{ "/assets/images/I11.png" | relative_url }})

Future Optimizations
- Weight Optimization :** Because our current design is stiffness- and buckling-governed with an effective factor of safety far exceeding the minimum requirement of 2, switching from solid rods to hollow cylindrical tubes would maintain the moment of inertia against buckling while greatly reducing mass. 
-Zero Force members can be downsized to furthe rminimize material usage
