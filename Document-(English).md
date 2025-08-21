BezierEditing is QGIS plugin for editing features using Bezier curves.  
This tool approximates a Bezier curve by interpolating multiple points between anchors.

![BezierEditing](images/BezierEditing.png)


# usage
The following tools are available.  
![tools button](images/tools.png)


- Editing tool  
Create a Bezier curve by plotting anchor and moving handle.

- Freehand tool  
Create a Bezier curve by drawing line.

- Split tool  
Split a Bezier curve.

- Unsplit tool  
Unsplit thne Bezier curves.

- Show_Handle tool  
Toggle the display of the handles of the Bezier curve. 

- Undo tool  
Undo the editing of the Bezier curve.



## ![](images/beziericon.svg) Editing tool
![](images/editing.gif)

1. Change the layer to edit mode for active Bezier Editing tool  
2. Click on the map canvas to add an anchor. If you drag, you can also move the handle.  
3. If you drag the anchor, the position will change  
4. Display the handle by the Show_Handle tool, and if you drag the handle, the shape of the Bezier curve will change.  
5. In addition, you can edit with the following operations.   
    - ![](images/anchor.svg) add anchor [click]
       - & move handles [click + drag]
       - & move next handle only [click + drag with alt]
       - & move a handle and delete next handle for a straight line [click + drag with shift]
    - ![](images/handle.svg) move anchor [drag]
    - ![](images/anchor_add.svg) insert anchor to bezier line [alt + click]
    - ![](images/anchor_del.svg) remove anchor from bezier line [shift + click]  
    - ![](images/anchor.svg) force to add anchor not moving anchor [ctrl + click]
    - ![](images/handle.svg) move handle [drag]
       - move both handles [drag with alt]
    - ![](images/handle_add.svg) pull handle from anchor [alt + drag]
    - ![](images/handle_del.svg) delete handle [shift + click]
    - flip bezier line direction [right click on first anchor]
6. Right click and enter attributes.  
7. If you right click the feature again, you will be able to edit it with BezierEditing.
    - If features overlap, the selected one takes precedence.
8. You can also show "Smart Guide". Refer to the below.

## ![](images/freehandicon.svg) Freehand tool
![](images/freehand.gif)

1. With the layer in edit mode, select the freehand tool.
2. Drag to draw a line.
3. Retrace the line and the line will be modified.
4. If you want to redo the modify, press the undo button.
5. Right click to confirm your edits.
6. Right click on the feature again and you will be able to edit it in BezierEditing.
7. Freehand tools and editing tools can be switched between each other.

### Streaming Mode
You can switch to streaming mode, which allows drawing by simply moving the mouse.

1. While the **Freehand** tool is selected, press **[Ctrl + Right Click]** on the screen to display the menu  
2. Check **Streaming**  
3. Click to start → Move the mouse → Click to finish → Right-click to confirm

## ![](images/spliticon.svg) Split tool
![](images/split.gif)

1. With the layer in edit mode, select the split tool.
2. Right click on the feature to make it editable in BezierEditing.
3. Click and split where you want to split.

## ![](images/unspliticon.svg) Unsplit tool
![](images/unsplit.gif)

1. With the layer in edit mode, select the Unsplit tool.
2. Click or drag features to select two lines that you want to unsplit.
3. Right click to unsplit.

## ![](images/showhandleicon.svg) Show_Handle tool
When the button is pressed, the handle is displayed or hidden.

## ![](images/undoicon.svg) Undo tool
Press the button to return the Bezier curve editing operation once.


## Smart Guide
When adding an anchor, hold Ctrl and move the mouse to display the angle and distance from the anchor. The angle is the angle from the horizontal if the anchor is the second point, and the angle from the line between the two points if the anchor is the third point.

1. The menu of the Smart Guide can be displayed by [Ctrl + Right click] on Editing tool.
2. To enable snapping to angle or length, press "guide setting..." in the menu.
    - Set angle and length snap unit. Angle unit is degree and Length unit is project CRS unit.
    - If angle unit set to 45, snap to 45 degree interval.
    - If length unit set to 60, snap to 60 meter interval on UTM and 60 second on WGS84.
    - If set to 0, no snapping.
3. To reset the guide snapping for anchor, press "reset guide" in the menu.

## Change the number of interpolation points
Sets the number of points to interpolate between the anchors of a Bezier curve. The greater the number of points, the smoother the curve (collection of lines).

_**Bezier curves created with different values for the number of interpolation points will not be converted correctly, so be careful when changing values!**_

1. in the Edit tool, [Ctrl + Right click] to display the menu.
2. press "Other settings..."
3. Enter the number of interpolation points. The default is 10.

## Notice
- BezierEditing supports Point, Polyline, Polygon layer.
- Change snap setting by QGIS properties as needed.
- supported v1.3.0 ~~The CRS of the project is unexpected latitude and longitude.~~
- supported v1.2.1 ~~Features created with other tools can not be converted to Bezier curves.~~
- supported v1.2.1 ~~Features that have been edited by other tools can not be correctly converted to Bezier curves.~~
- supported v1.2.1 ~~A polygon can not be reconverted unless it is finalized with the first and last anchors snapped.~~