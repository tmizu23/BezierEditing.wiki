![BezierEditing](images/BezierEditing.png)

BezierEditing is QGIS plugin for editing features using Bezier curves.

# usage
![tools button](images/tools.png)

BezierEditing have 6 tools.
- Editing tool  
Create and Edit a Bezier curve by plotting anchor and moving handle.
- Freehand tool  
Create and Edit a Bezier curve by drawing line.
- Split tool  
Split a Bezier curve.
- Unsplit tool  
Unsplit two Bezier curves.
- Show_Anchor tool  
Toggle the display of the handles of the Bezier curve. 
- Undo tool  
Undo the editing of the Bezier curve.

## Layer and Project
- BezierEditing supports Point, Polyline, Polygon layer.
- The CRS of the layer is anything.
- The CRS of the project is unexpected latitude and longitude.
- Change snap setting by QGIS properties as needed.

## ![](images/beziericon.svg) Editing tool
Create and Edit a Bezier curve by plotting anchor and moving handle.
![](images/Bezier_editing_tool.png)

### Create a Bezier curve
0.  
Change the layer to edit mode for active Bezier Editing tool  

1. Plotting anchor  
Click on the map canvas to add an anchor.  
If you drag, you can also move the handle.  

2. Moving anchor  
If you drag the anchor, the position will change  

3. Moving handle  
If you drag the handle, the shape of the Bezier curve will change.  

4. Finish Bezier editing  
Right click and enter attributes.  

### Edit a Bezier curve
1. Start Bezier editing  
Right click on the feature.

2. Edit
Edit as you like.  
The editing method is explained below.  

3. Finish Bezier editing  
Right click and enter attributes.

### Editing method
- ![](images/anchor.svg) add anchor [click]
- ![](images/handle.svg) move anchor [drag]
- ![](images/anchor_add.svg) insert anchor to bezier line [alt + click]
- ![](images/anchor_del.svg) remove anchor from bezier line [shift + click]  
- ![](images/anchor.svg) force to add anchor not moving anchor [ctrl + click]
- ![](images/handle.svg) move handle [drag]
- ![](images/handle_add.svg) pull handle from anchor [alt + drag]
- ![](images/handle_del.svg) delete handle [shift + click]
- flip bezier line direction [right click on first anchor]

## ![](images/freehandicon.svg) Freehand tool
Create and Edit a Bezier curve by drawing line.
![](images/feehand_editing_tool.png)

### Drawing new line
1. Drawing  
Drag on the map canvas as you like.  
If you use the touch pen, you can draw well.  
In the case of point layer, click to add a point.

2. Finish Bezier editing  
Right click and enter attributes.

### Modify bezier line
1. Start Bezier editing  
Right click on the feature.

2. Modify  
Start drawing near the part you want to modify.

3. Finish Bezier editing  
Right click and enter attributes.

## ![](images/spliticon.svg) Split tool
Split the Bezier curve.

1. Start Bezier editing  
Right click on the feature.

2. Split  
Click the Bezier curve where you want to split.

## ![](images/unspliticon.svg) Unsplit tool
Unsplit the selected two Bezier curves.  
If the end points are separated, they will be connected by a straight line 

1. Selection  
Click the feature or Drag the area. The qgis selection tool also is valid.

2. Unsplit  
Right click

## ![](images/showhandleicon.svg) Show_Anchor tool
Toggle the display of the handles of the Bezier curve. 


## ![](images/undoicon.svg) Undo tool
Undo the editing of the Bezier curve.

## Notice
Features created with other tools can not be converted to Bezier curves. Also, features that have been edited by other tools can not be correctly converted to Bezier curves.