# Description

Smooth Weights is an advanced tool for smoothing mesh weights in Blender. It is designed to reduce the amount of tedious weight painting for character meshes and simplifying the general skinning workflow.
The tool comes with a set of options to customize the smoothing process to meet varying requirements:

**Surface vs. Volume Smoothing**
By default _Surface_ smoothing is active. This averages the weights for a vertex and the weights of the neighbouring vertices.
In _Volume_ mode the smoothing is performed based on the proximity of other vertices. These don't have to necessarily be connected. Only the distance its taken into account. This can help to smooth of the weights of across several discontinuous islands, such as overlapping geometry. Volume smoothing should be handled with care as it can easily introduce weights in areas which shouldn't be affected.

**Use Islands**
By default weights are smoothed across shell boundaries to maintain the integrity of the mesh when deformed. This means that the opposite vertex of a border point receives the same weight as it's border sibling. This greatly helps to keep mesh seams together during animation.

**Affect Selected**
Use this to constrain the smoothing to a certain area or to keep vertices from being smoothed.

**Locked Weights**
If a vertex group is locked the weights cannot be changed during the smoothing process. However, it is possible to ignore the locked status of the vertex group.

**Number Of Maximum Groups**
Blender has no direct way of limiting the number of vertex groups per vertex when painting weights. Even though there are ways, these are not directly accessible in primary tools. But depending on the production requirements it might be necessary to make sure that a maximum number of groups is not exceeded.
Smooth Weights directly allows to limit the number of groups while working and it's even possible to change the setting on the fly.

**Flooding**
To further speed up the smoothing of specific areas to acquire a homogeneous result it's possible to smooth all vertices at the same time using _Flood_ without having to resort to painting. Flooding is usually combined with _Affect Selected_.

**Maximum Control**
All smooth-related settings can be adjusted while using the tool.
In addition, almost all keymaps are customizable from the preferences.

# Tool Access

Smooth Weights can be found in:

**3D View Side Panel**
The _Tool_ tab contains a folder with the name _Smooth Weights_

**Object Menu**
The add-on adds a new menu item to _3D View > Object > Smooth Weights_.

# Requirements
The mesh needs to have at least two vertex groups for the panel and menu item to show. There is no need to smooth weights for only one vertex group.

# Quick Start
1. Select the mesh in object mode.
2. From the side panel in the 3D view choose the _Tool_ tab.
3. Open the folder _Smooth Weights_.
4. Press _Brush_.
5. All settings can either be adjusted from the side panel before entering the tool or via keymaps while the tool is active.
6. LMB paint over the mesh to smooth the weights.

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

**A: Affect Selected**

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

All keymaps are customizable from the add-on preferences.