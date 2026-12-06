# Ex.No.-1.1-Design and Draft the given 2D Sketches in modelling software.

## AIM

To sketch the given drawing with dimensions using fusion 360 tool.

## REQUIREMENTS

  1. Autodesk fusion 360
  2. Windows 10
  3. 16 GB of RAM (integrated graphics recommend 2 GB or more)
  4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
  
## PROCEDURE

1. First, open the Fusion 360 application on the computer and create a new design by selecting the New Design option. Make sure that the workspace is set to the Design environment. Save the project with a suitable name so that the design can be accessed and modified later.

2. Click on the Create Sketch option available in the top toolbar. Select the Front (XZ) plane from the origin planes. This plane is used as the base reference for creating the 2D sketch of the required mechanical component. Once the plane is selected, the sketching environment will open.
<img width="657" height="627" alt="Screenshot 2026-11-16 015836" src="https://github.com/user-attachments/assets/b0cedcf2-ce5c-48d3-a4d7-d384ae7dada4" />


3. Start drawing the main centre portion of the component. Select the Center Diameter Circle tool from the Sketch toolbar and click on the origin point. Draw two concentric circles with different diameters. The outer circle represents the main centre hub, while the inner circle represents the central bore. Ensure that both circles share the same centre point to maintain proper alignment.
<img width="592" height="491" alt="Screenshot 2026-11-16 020302" src="https://github.com/user-attachments/assets/8ab2376d-4b67-465b-8c98-dd1feb5cec3c" />



4. Next, create the internal spline teeth inside the central bore. Select the Circle or Slot tool and draw a small circle or slot along the inner wall of the bore. Position it carefully so that it forms one of the internal spline features. Make sure that the feature is properly connected to the inner boundary of the central hub.

5. Use the Circular Pattern option available in the Sketch toolbar to duplicate the small circle or slot. Select the required sketch geometry and choose the origin as the pattern centre. Set the quantity to six instances and confirm the operation. This creates six equally spaced internal spline features around the central bore.
<img width="710" height="562" alt="Screenshot 2026-11-17 212157" src="https://github.com/user-attachments/assets/2a53c715-7f3a-43c2-aefe-e8e9ef7a3a7d" />


6. After creating the spline pattern, use the Trim tool to remove the unwanted portions of the overlapping sketch lines. Carefully trim the extra curves and edges to obtain a clean internal spline profile. Check that the internal teeth are evenly distributed and that the central bore has the required shape.
<img width="676" height="397" alt="image" src="https://github.com/user-attachments/assets/01fc1723-0a49-4a16-b22e-2c5037d4c45d" />


7. Now, create the first outer mounting arm or lobe. Select the Center Diameter Circle tool and draw two concentric circles above the main centre hub. The larger circle represents the outer boundary of the mounting arm, while the smaller circle represents the through-hole required for mounting purposes.
<img width="727" height="818" alt="image" src="https://github.com/user-attachments/assets/2a1e32e4-aaa1-4aad-a793-9fac081e12e4" />


8. Make sure that the top mounting arm is positioned vertically above the origin. Adjust the size and position of the circles according to the required dimensions. The inner circle should be completely enclosed within the outer circle to form the mounting hole.

9. Connect the top mounting arm to the main centre hub. Select the Line tool from the Sketch toolbar and draw two connecting lines between the outer boundary of the centre hub and the outer boundary of the top mounting circle. Position the lines tangentially to both circles to create smooth and proper connections.
<img width="272" height="475" alt="Screenshot 2026-11-16 015558" src="https://github.com/user-attachments/assets/aa94cc7a-e7fe-4077-abf1-ea996bb0053a" />



10. Once the connecting lines are completed, use the Trim command to remove the unwanted overlapping portions of the inner circular arcs. Carefully remove the extra lines and curves between the centre hub and the mounting arm. This creates a single connected outer profile.

11. After completing the first mounting arm, select the Sketch Circular Pattern option. Choose all the required geometry of the top mounting arm, including its connecting lines and outer circular boundary. Select the main origin point as the centre of rotation.

12. Enter 3 as the quantity in the Circular Pattern settings. This duplicates the selected mounting arm geometry into three equally spaced positions around the centre hub. Confirm the pattern to create three identical mounting lobes arranged symmetrically at equal angular intervals.

13. Now, create the side notches between the three mounting lobes. Select the Circle tool and draw three small circles along the outer edges of the component, positioning one circle in each gap between the lobes. These circles are used to form the semicircular cutouts on the outer boundary.

14. Use the Trim tool to remove the unnecessary portions of the small circles and the overlapping outer boundary lines. Carefully trim the unwanted sections to form smooth semicircular notches between the mounting arms. Check that all three notches are positioned properly and that the overall shape is symmetrical.

15. After completing all the sketching operations, inspect the entire 2D profile. Ensure that the central hub, internal spline teeth, three mounting lobes, mounting holes, connecting lines and side notches are properly formed. Remove any unwanted sketch geometry and check that there are no open profiles or unnecessary overlapping lines.

16. Apply the required dimensions and constraints wherever necessary. Use dimensional constraints to maintain the correct diameters, distances and positions of the circles and lines. Apply suitable geometric constraints such as concentric, coincident and tangent constraints to improve the accuracy of the sketch.
<img width="240" height="342" alt="スクリーンショット 2026-12-06 091331" src="https://github.com/user-attachments/assets/9dff6d4b-b8d4-4a62-9b8f-ceb48956d6db" />

17. Once the complete 2D sketch is ready, click on Finish Sketch at the top-right corner of the Fusion 360 workspace. This closes the sketching environment and takes you back to the 3D Design workspace.
<img width="480" height="263" alt="Screenshot 2026-11-16 223618" src="https://github.com/user-attachments/assets/430fbe62-47d7-4fad-b0f7-4f1f452d758e" />


18. Now, select the main closed profile of the sketch that needs to be converted into a three-dimensional component. Click on the Extrude option from the Create toolbar or press the shortcut key E to open the Extrude command.
<img width="665" height="711" alt="Screenshot 2026-11-16 020756" src="https://github.com/user-attachments/assets/cdc7d2cd-54f9-47d1-a99d-92869f3d800f" />

19. Enter the required extrusion distance to provide thickness to the component. Select the appropriate extrusion direction and operation settings. Make sure that the entire required profile is selected properly before confirming the operation.

20. Click on OK to complete the extrusion process. The 2D sketch is now converted into a three-dimensional mechanical component with the required thickness, central hub, internal spline arrangement, three mounting arms and side notches.

21. Finally, inspect the completed 3D model by rotating and viewing it from different directions. Use the ViewCube to examine the front, top, side and isometric views. Check whether all the features are properly created and whether the component has the intended shape.

22. If required, apply suitable appearance and visual settings to improve the presentation of the model. Save the completed design using the Save option in Fusion 360.
<img width="725" height="372" alt="image" src="https://github.com/user-attachments/assets/cff7a871-c882-47f3-9bfb-b09a45d3c09d" />


24. The completed sketch and 3D model can be viewed in the Fusion 360 workspace. Take the necessary screenshots of the sketch, finished model and final output for documentation and submission.
## SKETCHS
<img width="607" height="632" alt="Screenshot 2026-11-16 021251" src="https://github.com/user-attachments/assets/77cfacb1-d34c-42e6-9ac2-f67b75888fcf" />


## OUTPUT
<img width="1030" height="717" alt="Screenshot 2026-11-16 021442" src="https://github.com/user-attachments/assets/00ec5ebc-32cb-41a5-9c85-995b10022930" />




## RESULT
Thus the given sketch is drawn and drafted using fusion 360 tool.
