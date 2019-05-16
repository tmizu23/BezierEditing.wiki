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
Show or Hide handles of the Bezier curve. 
- Undo tool  
Undo the editing of the Bezier curve.

## Layer and Project
- BezierEditing supports Point, Polyline, Polygon layer.
- The CRS of the layer is anything.
- The CRS of the project is unexpected latitude and longitude.

## ![](images/beziericon.svg) Editing tool
Create and Edit a Bezier curve by plotting anchor and moving handle.
![](images/Bezier_editing_tool.png)

### ![](images/anchor.svg) add anchor

### ![](images/anchor_add.svg) insert anchor to bezier line

### ![](images/anchor_del.svg) remove anchor from bezier line

### ![](images/handle.svg) move handle

### ![](images/handle_add.svg) pull handle from anchor

### ![](images/handle_del.svg) move handle to anchor

### finish bezier editing

### restart bezier editing

### flip bezier line direction

## ![](images/freehandicon.svg) Freehand tool
Create and Edit a Bezier curve by drawing line.
![](images/feehand_editing_tool.png)

### drawing new line

### modify bezier line

### restart bezier editing

## ![](images/spliticon.svg) Split tool
Split a Bezier curve.

## ![](images/unspliticon.svg) Unsplit tool
Unsplit two Bezier curves.

## ![](images/showhandleicon.svg) Show_Anchor tool
Show or Hide handles of the Bezier curve. 

## ![](images/undoicon.svg) Undo tool
Undo the editing of the Bezier curve.

## other notice
- snap setting
- layer type
- project crs
