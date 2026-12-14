# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
 
## PROCEDURE

### Step 1: Set Up Reference Axes and Base Grid
* First, draw the main vertical and horizontal centre lines so that they intersect at the origin `(0, 0)`.
* Offset the vertical centre line 50 mm to both the left and right sides to create two parallel lines at $X = -50\text{ mm}$ and $X = +50\text{ mm}$.
* Similarly, offset the horizontal centre line 60 mm upwards and downwards to create lines at $Y = +60\text{ mm}$ and $Y = -60\text{ mm}$.
* Mark the six outer hole centres at the following coordinates:
  * **Top-left:** `(-50, 60)`
  * **Top-right:** `(50, 60)`
  * **Middle-left:** `(-70, 0)` (20 mm further left from $X = -50$)
  * **Middle-right:** `(70, 0)` (20 mm further right from $X = +50$)
  * **Bottom-left:** `(-50, -60)`
  * **Bottom-right:** `(50, -60)`
* Finally, check that all six hole centres are correctly positioned according to the given dimensions.
![image](https://user-images.githubusercontent.com/113594316/198232594-2187c1c1-4e85-437f-99f7-263bb1a3e968.png)

### Step 2: Draw Central Geometry
* From the centre origin `(0, 0)`, draw the innermost circle with a radius of 16 mm (`R16`).
* Draw three more concentric reference circles with radii of 21 mm (`R21`), 32 mm (`R32`), and 40 mm (`R40`).
* Draw two vertical parallel lines through the centre, keeping them 3 mm away from the centre line on both sides ($X = +3\text{ mm}$ and $X = -3\text{ mm}$). This creates a total gap width of 6 mm.
* Construct six radial slots or spokes within the circular region between `R21` and `R32`.
* Make sure all circles and the central web pattern are properly aligned with the origin.

![image](https://user-images.githubusercontent.com/113594316/198232771-48e6582d-4410-430a-a9d4-70e400255580.png)

### Step 3: Construct Outer Circular Features
* Draw circles with a radius of 15 mm (`R15`) at all six outer hole centres.
* At the top-left, top-right, bottom-left, and bottom-right positions, draw outer arcs with a radius of 21 mm (`R21`).
* At the middle-left and middle-right positions, draw concentric outer circles with a radius of 20 mm (`R20`).
* Check that all six circles are properly aligned with their respective centre points.
![image](https://user-images.githubusercontent.com/113594316/198232845-1608e574-732c-44b2-9921-39e920b70e2e.png)

### Step 4: Connect Tangent Lines and Fillets
* Draw straight tangent lines connecting the top-left and middle-left outer arcs.
* Similarly, connect the bottom-left and middle-left arcs using straight tangent lines.
* Repeat the same process on the right side by connecting the top-right and middle-right arcs, followed by the bottom-right and middle-right arcs.
* Create internal fillets with a radius of 20 mm (`R20`) between the top-left and top-right outer arcs, ensuring they connect smoothly with the central `R40` boundary.
* Repeat the same fillet construction at the bottom by connecting the bottom-left and bottom-right outer arcs.
* Finally, check that all tangent lines and fillets are smoothly connected without any gaps or overlaps.

![image](https://user-images.githubusercontent.com/113594316/198232907-8275f39c-9031-4cf4-b0c4-8eb568e477ab.png)

### Step 5: Final Cleanup & Dimensioning
* Trim all overlapping construction geometry to leave a clean outer boundary and inner features.
* Apply centerlines, dimensions, hatch/shading, and radius annotations matching the technical drawing.

 ![image](https://user-images.githubusercontent.com/113594316/198232997-7172a35b-79a2-45e4-88a3-5e741b4d90ce.png)
 
 ![image](https://user-images.githubusercontent.com/113594316/198233011-28615257-fc2b-4c81-852a-49722c948e07.png)
 
 ## SKETCH
 ![image](https://user-images.githubusercontent.com/113594316/198233336-dd9f5c19-481b-486a-928a-99c32a732f89.png)

 ## OUTPUT
 
 <img width="1051" height="744" alt="image" src="https://github.com/user-attachments/assets/b9e51d0e-99ee-4637-b585-2d2f9778b5ae" />

 ## RESULT
 Thus the given sketch is drawn and drafted using fusion 360 tool.
