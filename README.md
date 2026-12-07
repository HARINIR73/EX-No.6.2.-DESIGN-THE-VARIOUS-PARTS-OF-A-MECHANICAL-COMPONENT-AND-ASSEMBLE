# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:23.11.26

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
STEP 1: Open Fusion 360 and start a new design
1. Open Fusion 360.
2. Select File → New Design to open a blank design.
3. Save the design with a clear name, such as Chair Model.
4. Look at the reference image and identify the chair’s main parts: the seat, four legs, two tall back supports, and two horizontal backrest rails.
5. Decide whether to model each part as a separate component. Separate components make the chair easier to organize and edit.
6. <img width="246" height="272" alt="Screenshot 2026-11-17 212902" src="https://github.com/user-attachments/assets/a20926f4-8f8f-4da4-a968-74c1053b28f8" />

   
STEP 2: Sketch the seat shape
1. Select Create Sketch.
2. Choose a horizontal plane, such as the XY plane, for the seat.
3. Select Rectangle and draw a rectangle for the seat.
4. Set the seat’s length and width using the measurements from your assignment.
5. Add dimensions with the Sketch Dimension tool so the rectangle has the correct size.
6. Check that the rectangle is centered or positioned where you want the chair to be built.
7. Select Finish Sketch when the seat outline is complete.
   
STEP 3: Give the seat its thickness
1. Select the closed rectangular seat profile.
2. Choose Create → Extrude.
3. Enter the thickness required by your assignment.
4. Check that the extrusion goes in the correct direction and forms a solid seat.
5. Click OK to finish the extrusion.
6. Rename the component Seat in the Browser.
7. <img width="437" height="522" alt="Screenshot 2026-11-17 215440" src="https://github.com/user-attachments/assets/3bd0e1f1-80b5-4c53-a4f8-a05a589fd077" />

   
STEP 4: Model the first leg
1. Select the underside of the seat and start a new sketch.
2. Draw a small rectangle near one corner of the seat. This rectangle represents the leg’s cross-section.
3. Dimension the rectangle using the leg width and depth from your assignment.
4. Finish the sketch and select the rectangle profile.
5. Choose Extrude and pull the leg downward from the seat.
6. Enter the required leg height.
7. Click OK and rename the leg component Front Left Leg.
   
STEP 5: Add the other three legs
1. Create a second leg near the opposite front corner of the seat.
2. Use the same cross-section and height as the first leg.
3. Create two more legs near the back corners of the seat.
4. Keep the legs lined up with the seat corners and make sure all four reach the same height.
5. If available, use Create → Pattern → Rectangular Pattern or Mirror to copy the first leg accurately.
6. Rename the legs Front Right Leg, Back Left Leg, and Back Right Leg.
7. Rotate the view underneath the chair to check that each leg is attached to the seat.
8. <img width="727" height="172" alt="image" src="https://github.com/user-attachments/assets/e7be0350-3d6e-4e65-a02d-4be74dfe1379" />

   
STEP 6: Sketch the left back support
1. Start a sketch on a vertical plane at the back-left side of the seat.
2. Draw the side profile of the left back support. In the image, it is a tall, narrow upright that rises from the back of the seat.
3. Dimension its height and thickness according to your assignment.
4. If the support leans backward, draw its profile at the required angle.
5. Finish the sketch and extrude it to give it the required width.
6. Position the support so its lower end meets the back-left area of the seat.
7. Rename the component Left Back Support.

   
STEP 7: Create the right back support
1. Make a copy or mirror of the left back support across the chair’s center plane.
2. Place the copy at the back-right side of the seat.
3. Check that both supports have the same height, thickness, and backward angle.
4. Make sure the supports are spaced apart enough to fit the two rails between them.
5. Rename the component Right Back Support.
6. <img width="450" height="471" alt="image" src="https://github.com/user-attachments/assets/f45b95e5-23cc-4c9f-84d1-0d4e0d806494" />

   
STEP 8: Create the upper backrest rail
1. Start a sketch for a horizontal rail between the two back supports.
2. Draw a long rectangular profile sized to fit between the supports.
3. Finish the sketch and extrude the rail to give it thickness.
4. Position the rail near the top of the supports, as shown in the image.
5. Align its left and right ends with the inside faces of the supports.
6. Rename the component Upper Backrest Rail.
   
STEP 9: Create the lower backrest rail
1. Create another horizontal rail with the same general width and thickness as the upper rail.
2. Place it lower down between the back supports.
3. Leave a visible gap between the upper and lower rails, like the opening in the reference image.
4. Check that both rails are level and that their ends meet the supports.
5. Rename this component Lower Backrest Rail.
   
STEP 10: Assemble and align the parts
1. Position the seat above the four legs so it rests evenly on them.
2. Align the back supports along the rear edge of the seat.
3. Place both backrest rails between the supports.
4. Use Rigid Joint or As-Built Joint to hold each part in position.
5. If you are modeling the chair as one solid body instead of separate components, use Combine or join the extrusions as needed.
6. Check each connection closely. Parts should meet without gaps or unwanted intersections.
   
STEP 11: Compare the model with the reference image
1. Use the view cube to look at the chair from the front, side, and an angled view.
2. Confirm that the seat is a flat rectangle supported by four legs.
3. Check that the rear supports extend upward from the back of the seat.
4. Make sure the two horizontal rails connect the supports, with an open space between them.
5. Adjust the parts if the proportions or positions do not resemble the image.
6. Save the design after making the final adjustments.
7. <img width="432" height="527" alt="image" src="https://github.com/user-attachments/assets/007d15e6-3d0d-45a6-bb00-4f605ffcb942" />

   
STEP 12: Final model check
Before finishing, check that:
- The seat has the required length, width, and thickness.
- All four legs are attached and reach the same height.
- The two back supports are aligned and evenly spaced.
- Both horizontal rails connect the back supports.
- The chair looks correct from the front, side, and angled views.
- The design is saved with a clear file name.
- 

## INPUT: 
<img width="633" height="671" alt="Screenshot 2026-12-07 184523" src="https://github.com/user-attachments/assets/78ff7f74-0343-462d-aff8-4b448038ec18" />


## OUTPUT:
<img width="1007" height="727" alt="image" src="https://github.com/user-attachments/assets/6985b6ca-a9bc-4e50-a8b0-0fefc85d1457" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
