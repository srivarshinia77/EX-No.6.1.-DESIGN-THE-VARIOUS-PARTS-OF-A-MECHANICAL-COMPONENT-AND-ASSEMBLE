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

Step 1  
Open autodesk fusion 360 and create new part design  
Select part design and convert design part into hybrid <br>

<img width="289" height="456" alt="Screenshot 2026-10-23 214519" src="https://github.com/user-attachments/assets/5b1efe23-d330-4f72-ace9-61c357f43d5d" /> <br>
Step 2  
Select top view and create sketch  
Draw a line according to the front view and use the dimensions provided in the drawing 
including 30.3mm,14.1mm,17.6mm  
Select circle and create circles of diameter 3mm and place it according to the dimensions 
Select circle and create holes at the specified position  
Add central circle of diameter 17mm  
Apply dimensions and geometric constraints and select finish sketch <br>

<img width="224" height="282" alt="Screenshot 2026-10-23 214530" src="https://github.com/user-attachments/assets/6cffdb8e-b1dd-4b95-80ab-61d86c34d7d0" /> <br>
Step 3  
Select top view and create sketch  
Create a circle at the centre  
Select utilities – add -ins – scripts – add-ins and spur gear script 
Run spur gear script to generate the gear profile  
Enter gear values  
Gear module : 1.125  
Gear thickness : 3 mm  
Root fillet radius : 0.1mm  
Centre hole diameter : 3 mm  
Generate the gear profile and position it at the required location 
Select finish sketch and extrude it to 3mm <br>

<img width="242" height="394" alt="Screenshot 2026-10-23 214541" src="https://github.com/user-attachments/assets/72b39edd-4ce0-4925-a577-a11854d51219" /> <br>
Step 4  
Select top view and create sketch  
Use line to draw arm attached to the gear profile profile Draw the 
arm extending from gear towards the opposite circular end 
Create a circle at free end of the arm and the distance between two hole centre is 31mm 
Create another 3mm diameter hole at opposite end  
Extrude it to 3mm and operation as new component  



<img width="144" height="84" alt="Screenshot 2026-10-23 214552" src="https://github.com/user-attachments/assets/20203266-a30f-4541-bfb1-3b35222e2572" /> <br>
Step 5  
To create a connecting link select top view and create sketch  
Draw a straight connecting member using a line  
Draw circles at both ends of connecting member  
The distance between two holes is 31mm  
Create a circle of diameter 7mm at the one end and 3mm circle at the other end 
Create a connecting portion between two circular ends  
Extrude it to 3mm <br>

<img width="242" height="394" alt="Screenshot 2026-10-23 214541" src="https://github.com/user-attachments/assets/1fecb466-06b5-4bf7-96d2-1fc9aa745f1a" /> <br>
Step 6 
Select top view and create sketch 
Use circle and draw the rounded base portion of the clamp 
Draw a circle of diameter 10mm at the first end create another circle of 3mm diameter at the second end 
Centre to centre distance is 22mm between two holes 
Use line tool and draw the extended inlined gripping portion and inclined angle is 157.65 degree Use line and arc to complete the outer boundary of the clamp and overall length of 34.39mm Extrude it to 3mm and operation new component
Step 7 
Open browse panel and identify individual component 
Use create components from bodies to separate components Place main gripper plate as base component 
Align the gear centre hole with the mounting hole 
Position the connecting link using corresponding circular holes
Step 8
Select revolute joint connecting the gear mechanism and use drive joint to rotate the gear Verify that the mechanism opens and closes without interference 
Step 9
Select design and drawing from design and place the isometric view 

## INPUT

<img width="1053" height="667" alt="Screenshot 2026-12-08 181157" src="https://github.com/user-attachments/assets/00c80191-cbba-4291-8c14-67bbea2f89de" />


## OUTPUT
<img width="1298" height="896" alt="Screenshot 2026-12-08 114846" src="https://github.com/user-attachments/assets/2400f3c0-c5b0-4cc4-9c1d-00a5e5f9fe25" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
