# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
1.Create the given gear sketch, create a NEW SKETCH and change the DOCUMENT SETTINGS from PART DESIGN to HYBRID DESIGN.
<img width="383" height="218" alt="Screenshot 2026-11-29 113954" src="https://github.com/user-attachments/assets/046e4d1c-6f95-4ed9-be6c-46657592f856" />
<img width="330" height="142" alt="Screenshot 2026-11-29 114009" src="https://github.com/user-attachments/assets/351d29dd-e5c8-44cc-a167-3a52b591eb75" />

2.Create a sketch on the TOP PLANE. Create a LINE vertical to a distance of 22mm from the origin using MIDPOINT LINE. Create another LINE at the end of that line INCLINED to a distance of 20mm.
<img width="762" height="1371" alt="image" src="https://github.com/user-attachments/assets/536f390e-79fc-4eb9-98c0-b81aa7803ded" />

3.Create a LINE at the end of that line horizontal to a distance of 30.30mm. Create another line at the end of that line inclined to a distance of 18.85mm.

4.Create a LINE at the end of that line vertical to a distance of 15.98mm. Create another line inclined to that point to a distance of 18.85mm. Create another line horizontal to a distance of 30.39mm, and create a line inclined to a distance of 20mm.

5.Use SKETCH DIMENSION to ensure that the distance between the point at the origin and the point on the inclined line will be 17.60mm, and that the distance between the 30.39mm line and the 15.98mm line will be 14.10mm.
<img width="1330" height="904" alt="image" src="https://github.com/user-attachments/assets/f871d0e8-5c3f-4413-8ad5-fcaabbaec008" />

6.Once the sketch is finished, it forms the given sketch. Create a CIRCLE at the top of the sketch with a diameter of 3mm, and create another circle at the same top position with a diameter of 3mm.

7.Use SKETCH DIMENSION to fix the position of the two circles by ensuring that the distance between each circle and the two lines is 4mm and 2.75mm.

8.Create a circle at the middle of the sketch with a diameter of 3mm, and create another circle at the same position. Use SKETCH DIMENSION to ensure that the distance between them is 10.30mm.

9.Create two circles at the end of the sketch with a diameter of 3mm. Use SKETCH DIMENSIONS to ensure that the distance between each circle and the line is 5mm and 4mm.

10.Create a CIRCLE with a diameter of 17mm, and use SKETCH DIMENSION to set the distance between the circle and the line to 13mm.

11.EXTRUDE the created sketch and change it to a NEW COMPONENT, extruding it to a distance of 3mm. Save it as a Base plate.

12.Create another component on the TOP PLANE. Using the UTILITIES, which contains ADD-INS, use SCRIPTS AND ADD-INS in the ADD-INS. Use spurgear from the ADD-INS.
<img width="1599" height="599" alt="image" src="https://github.com/user-attachments/assets/f838b751-a429-497a-95a0-53767f9bfab6" />
<img width="1600" height="622" alt="image" src="https://github.com/user-attachments/assets/bd29c47b-6333-4b7a-8483-1f011129aea5" />
<img width="312" height="626" alt="Screenshot 2026-11-30 205137" src="https://github.com/user-attachments/assets/8c8f4f71-b7d1-4bd5-a831-bcc77157792d" />

13.Specify the Gear module as 1.125mm, the Gear thickness as 3mm, the Root fillet radius as 0.1mm, and the Hole diameter as 3mm.

14.Create a SLOT at the center of the gear to a distance of 31mm and a height of 8mm. Create an inner circle with a diameter of 3mm.
<img width="1385" height="1406" alt="image" src="https://github.com/user-attachments/assets/ea11d585-73e9-4d78-81eb-6d3606c2e2b6" />

15.EXTRUDE, change the component to a NEW COMPONENT, and extrude it to a distance of 3mm. Save it as a Gear module.

16.Create a component on the TOP PLANE. Create two CIRCLES with diameters of 7mm and 3mm at the origin. Use LINE to create a line to a distance of 31mm, and create the same two circles with the same diameters.

17.Create a line joining the two outer circles, and use the MIRROR option to mirror it. Use SKETCH DIMENSIONS to make the distance between the center line and the mirrored lines 1.5mm. Use the TRIM option to trim the unwanted lines.
<img width="1184" height="1600" alt="image" src="https://github.com/user-attachments/assets/66364c5f-6a89-40aa-9f52-c7794ca40f65" />

18.EXTRUDE, change it to a NEW COMPONENT, and extrude it to a distance of 3mm. Save it as a CONNECTION ROD.

19.Create another component on the TOP PLANE. Create a CENTER-POINT SLOT to a distance of 22mm and a height of 10mm. Create inner circles at both inner points with a diameter of 3mm.

20.Use the LINE option to create a line perpendicular to the inner point of the slot, and extend the line to make it look like the given sketch. Use SKETCH DIMENSIONS to ensure that the distance between the point and the created point will be 34.39mm, and the angle will be 157.67 degrees.

21.EXTRUDE, make it a NEW COMPONENT, and extrude it to a distance of 3mm.

22.Once the sketch is finished, it's time to assemble the parts. First, use the COPY AND PASTE option to make a copy of the gear module, the connection rod, and the sharper teeth component.

23.Assemble these components in the Base plate using the JOINT option in the ASSEMBLE box. First, assemble the gear module with the base plate. Then assemble the connection rod with the gear module, and then assemble the sharper teeth component with the base plate and the connection rod. Change these components from RIGID to 
<img width="1581" height="1600" alt="image" src="https://github.com/user-attachments/assets/be633a09-6d8b-484a-a8e8-7b109cf2c6e0" />

24.REVOLVE so that they produce motion.
Once the sketch is finished, create a drawing mode, sketch the drawing, and make it a shaded sketch.



## OUTPUT:
<img width="1917" height="950" alt="Screenshot 2026-11-30 205622" src="https://github.com/user-attachments/assets/f8eb3fc8-a062-4dde-a3fa-1914d5b6b894" />
<img width="1917" height="952" alt="Screenshot 2026-11-30 205938" src="https://github.com/user-attachments/assets/dc427c1c-e80a-4761-ac8d-81aafb3d28a6" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
