# Description

Smooth Weights is an advanced tool for smoothing mesh weights in Blender. It is designed to reduce the amount of tedious weight painting for character meshes and simplifying the general skinning workflow.
The tool comes with a set of options to customize the smoothing process to meet varying requirements:

**Surface vs. Volume Smoothing**
By default _Surface_ smoothing is active. This averages the weights for a vertex and the weights of the neighbouring vertices.
In _Volume_ mode the smoothing is performed based on the proximity of other vertices. These don't have to necessarily be connected. Only the distance its taken into account. This can help to smooth of the weights of across several discontinuous islands, such as overlapping geometry. Volume smoothing should be handled with care as it can easily introduce weights in areas which shouldn't be affected.

**Use Islands**
By default weights are smoothed across shell boundaries to maintain the integrity of the mesh when deformed. This means that the opposite vertex of a border point receives the same weight as it's border sibling. This greatly helps to keep mesh seams together during animation.

**Affect Selected**
Use this to constrain the smoothing to a certain area or to keep vertices from being smoothed. _Affect Selected_ is considered if _Use Selection_ is active.

**Locked Weights**
If a vertex group is locked the weights cannot be changed during the smoothing process. However, it is possible to ignore the locked status of the vertex group.

**Number Of Maximum Groups**
Blender has no direct way of limiting the number of vertex groups per vertex when painting weights. Even though there are ways, these are not directly accessible in primary tools. But depending on the production requirements it might be necessary to make sure that a maximum number of groups is not exceeded.
Smooth Weights directly allows to limit the number of groups while working and it's even possible to change the setting on the fly.

**Flooding**
To further speed up the smoothing of specific areas to acquire a homogeneous result it's possible to smooth all vertices at the same time using _Flood_ without having to resort to painting. Flooding is usually combined with _Affect Selected_.

**Selection**
Smooth Weights has a built-in, painting-style selection mode. This allows to directly create selections in pose without having to switch to edit mode. The selection colors are applied through vertex colors and don't show in special modes, like _Weight Paint_ mode.

**Maximum Control**
All smooth-related settings can be adjusted while using the tool.
In addition, almost all keymaps are customizable from the preferences.

# Overview Video

https://vimeo.com/857319525

# Tool Access

Smooth Weights can be found in:

**3D View Side Panel**
The _Tool_ tab contains a folder with the name _Smooth Weights_

**Object Menu**
The add-on adds new menu items to _3D View (Object Mode) > Object > Smooth Weights_.

**Weights Menu**
The add-on adds new menu items to _3D View (Weight Paint Mode) > Weights > Smooth Weights_.

The object needs to be in _Object_ or _Weight Paint_ mode in order for the tool to show.

# Requirements
The mesh needs to have at least two vertex groups for the panel and menu items to show. There is no need to smooth weights for only one vertex group.

# Known Issues
**Standard Brush Display**
When smoothing the mesh in Blender's _Weight Paint_ mode the standard brush will be displayed along with the Smooth Weights brush because the standard brush display cannot be disabled when another tool is active.

**Paint Position Precision**
When painting on a currently deformed mesh smoothing weights will affect the position of the vertices. The deformed position is stored at the beginning of the stroke and is used for the duration of the stroke. If the position of a vertex changes too much over the course of the stroke the precision of the brush will gradually be reduced. To again improve the precision end the stroke and start a new one. Ending a stroke will trigger re-evaluation of the deformed points.
This is a known limitation because Blender needs to evaluate the deformed mesh to get the current point position which reduces performance during the current brush stroke.

**Brush Undo**
Undoing a stroke while Smooth Weights is active can be slow depending on the number of affected vertices. It's recommended to only undo with smaller groups or vertices. If broader changes need to be undone it's usually best to cancel the tool which resets the mesh before the tool has been entered.

# Quick Start
**Paint**
1. Select the mesh in _Object_ or _Weight Paint_ mode. There is no need to explicitly enter _Weight Paint_ mode.
2. From the side panel in the 3D view choose the _Tool_ tab.
3. Open the folder _Smooth Weights_.
4. Press _Brush_.
5. All settings can either be adjusted from the side panel before entering the tool or via keymaps while the tool is active. The current settings are displayed via an in-view info in the lower left corner of the 3D view.
6. LMB paint over the mesh to smooth the weights.
7. Press _Enter_ to finish the tool or _Esc_/_RMB_ to cancel.
8. To undo the last stroke while the tool is active use the default key for undo, without any modifiers.

**Flood**
1. Select the mesh in _Object_ or _Weight Paint_ mode. There is no need to explicitly enter _Weight Paint_ mode.
2. From the side panel in the 3D view choose the _Tool_ tab.
3. Open the folder _Smooth Weights_.
4. Adjust the settings for flooding from the side panel.
5. Press _Flood_.
6. Adjust the flood properties from the redo panel.

# Keymaps

The default keymaps are:

**B: Brush size**
Hold B while dragging the cursor left/right to adjust the size.
Hold Shift for faster adjustment and Ctrl for slower.
Make sure to hover over the mesh.

**S: Brush strength**
Hold S while dragging the cursor left/right to adjust the strength.
Hold Shift for faster adjustment and Ctrl for slower.
Make sure to hover over the mesh.

**1/2/3/4: Brush Curve Falloff**
The numbers correspond in order to: None, Linear, Smooth, Narrow.

**Q: Use Selection**

**W: Toggle Select Mode**

**E: Toggle Deselect Mode**

**C: Clear Selection**

**A: Affect Selected**

**X: Ignore Backside**

**L: Ignore Lock**

**I: Use Islands**

**N: Normalize**

**O: Oversampling**
Hold O while pressing + or - to increase or decrease the oversampling value.

**V: Volume (off for surface smoothing)**

**R: Volume Range**
Hold R while dragging the cursor left/right to adjust the range.
Hold Shift for faster adjustment and Ctrl for slower.
Make sure to hover over the mesh.

**M: Limit Max Groups**

**G: Groups**
Hold G while pressing + or - to increase or decrease the number of vertex groups.

**F: Flood**

**Shift + RMB: Frame Change**
Change the current frame by dragging the mouse left or right.

All keymaps, except the frame change, are customizable from the add-on preferences.

# Properties

### Radius

The brush radius in generic Blender units.

### Strength

The strength of the smoothing effect. A value of 1 defines a full averaging with neighbouring weights.

### Curve

The brush falloff curve. The further away from the brush center a vertex is the less the smoothing effect will be. Vertices close to the brush center will be affected most.

### Use Selection

If enabled, _Affect Selected_ is evaluated to smooth either selected or unselected vertices. If disabled, all vertices will be affected, regardless their selection state.

### Affect Selected

Smoothes only the selected vertices. When off only unselected vertices are affected.

### Ignore Backside

If enabled, all faces viewed from the back will be ignored for painting.

### Ignore Lock

Smooth the weights of vertex groups even if these are locked.

### Use Islands

Extends the smoothing across an island boundary by trying to find an equivalent vertex on a neighbouring island boundary. This can help maintain mesh continuity during the deformation.

### Normalize

Normalize the averaged weights to a sum of 1.

### Oversampling

The number of iterations for the smoothing. If set to 1 only one smoothing pass is performed. The strength of each pass is divided by the oversampling value to avoid oversmoothing.

### Use Volume

Enables the _Volume_ mode where weights are smoothed based on the vertex distance. Since it's volume based the weights can also spread across islands and nearby surfaces. When off the weights are smoothed based on the connected neighbours in _Surface_ mode.

### Volume Range

The fraction of the brush size in which neighbouring vertices are considered for smoothing for each vertex in volume mode. This is equivalent to connected vertices in _Surface_ mode. The range factor acts as a multiplier for the _Radius_ value.

### Limit Groups

Enables limiting of the maximum number of vertex groups a vertex can be assigned to.

### Max Groups

The maximum number of vertex groups a vertex can be assigned to.