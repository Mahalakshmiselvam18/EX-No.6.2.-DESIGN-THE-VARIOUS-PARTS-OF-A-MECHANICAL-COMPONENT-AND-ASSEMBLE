# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE:01-12-2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Sketch commands

Create Sketch: starts a sketch on the XY or Right plane.
Rectangle (2-Point / Center): draws the 47 × 64 mm seat and the 6 × 6 mm legs.
Line (L): draws the slanted back post.
Arc (Three-Point): forms the R3 rounded top of the post.
Offset (O): gives the post its 6 mm width.
Sketch Dimension (D): sets all sizes (47, 64, 6, 57.45, R3).
Trim (T): removes extra lines to close the profile.
Finish Sketch: exits the sketch.

Solid commands

Extrude (E): makes the seat (6 mm), legs (40 mm), back posts and rails.
Join / New Body: the extrude operations used to add material.
Mirror: copies the back post to the other side.
Rectangular Pattern: places the four legs.
Fillet (F): softens the seat edges.

Inspect and finish

Measure (I): checks height 104.22 mm and seat size.
Appearance (A): applies the wood material.

Drawing commands

File > New Drawing > From Design: opens the drawing sheet.
Base View / Projected View: inserts front, side and isometric views.
Dimension and Centerline: adds sizes and centre marks.
Export PDF: saves the final sheet.
## PROCEDURE:
### STEP-1: Set up the design

Open Fusion 360 and start a new design.
Set the units to mm and save the file as Ex 6.2.

STEP-2: Sketch the seat

Select Create Sketch and pick the XY (top) plane.
Draw a Rectangle of 47 mm × 64 mm starting at the origin.
Click Finish Sketch.

STEP-3: Extrude the seat

Press E and select the rectangle.
Enter 6 mm and press Enter.
Set the operation to New Body.

STEP-4: Sketch one leg

Create a sketch on the bottom face of the seat.
Draw a 6 × 6 mm square at one corner, flush with the outer edges.
Click Finish Sketch.

STEP-5: Extrude the legs

Press E and select the square.
Enter 40 mm, pointing downwards.
Set the operation to Join.

STEP-6: Pattern the legs

Select Create > Pattern > Rectangular Pattern.
Choose the leg feature and set 2 instances in each direction.
Enter 41 mm across the width (47 - 6) and 58 mm along the depth (64 - 6).

STEP-7: Sketch the backrest post

Create a sketch on the Right plane (side view).
Draw a slanted line from the rear edge of the seat, tilted back to a length of 57.45 mm.
Offset it by 6 mm to form the post width, and close the profile.
Add an R3 arc at the top end.
Click Finish Sketch.

STEP-8: Extrude the back posts

Press E and select the post profile.
Enter 6 mm and set the operation to Join.
Use a Mirror (or copy to the other side) so the second post sits 41 mm away across the width.

STEP-9: Add the cross rails

Create a sketch on the inner face of one back post.
Draw a 4 × 4 mm rail section at the first rail height.
Extrude it across to the other post with Join.
Create the second rail the same way, 20 mm above the first.

STEP-10: Check the model

Use the Measure tool to confirm the overall height of 104.22 mm and the seat size of 47 × 64 mm.
Rotate the model and compare it with the isometric view.

STEP-11: Add the finishing touches

Apply a Wood appearance from the Appearance library.
Add small fillets on the seat edges if you want a smoother look.

STEP-12: Create the drawing sheet

Go to File > New Drawing > From Design and choose ISO, A3, with a scale such as 2:1 or 1:1 so the chair fits.
Insert the Front, Side and Isometric views.
Add dimensions and centrelines, and fill in the title block (Ex 6.2).
Export as PDF.
### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:
<img width="1257" height="848" alt="edm 6 2" src="https://github.com/user-attachments/assets/cdfa4b93-09c8-420c-a211-be54dff3becf" />

## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
