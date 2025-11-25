# Description

_Smooth Weights_ is an advanced tool for smoothing mesh weights in Blender. It is designed to reduce the amount of tedious weight painting for character meshes and simplifying the general skinning workflow.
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
_Smooth Weights_ directly allows to limit the number of groups while working, and it's even possible to change the setting on the fly.

**Flooding**  
To further speed up the smoothing of specific areas to acquire a homogeneous result it's possible to smooth all vertices at the same time using _Flood_ without having to resort to painting. Flooding is usually combined with _Affect Selected_.

**Selection**  
_Smooth Weights_ has a built-in, painting-style selection mode. This allows to directly create selections in pose without having to switch to Edit Mode. The selection colors are applied through vertex colors and don't show in special modes, like _Weight Paint_ Mode.

**Maximum Control**  
All smooth-related settings can be adjusted while using the tool.
In addition, almost all keymaps are customizable from the preferences.

**Topological Symmetry**  
When smoothing weights the values and vertex group assignments can be directly mirrored to the other side of the mesh. Symmetry is available if a _Symmetry Map_ has been set up in advance in the _Symmetry Map_ section of the _Mesh Properties_ panel.
Alternatively, weights can be mirrored afterward via the _Symmetry Map_ panel.

**Symmetry Map**  
_Smooth Weights_ features a secondary tool to process a mesh for symmetry. Position-based symmetry is supported as well as topological symmetry. It is able to handle all sorts of symmetrical meshes, even with multiple islands.
The result is the _Symmetry Map_ which can be used for anything mirror related. Currently, the map is only used by the _Smooth Weights_  brush and the _Mirror Weights_ operator also available in the _Symmetry Map_ panel.

---

## Overview Video

https://vimeo.com/857319525

---

## Tool Access

**Smooth Weights** can be found in:

**3D View Side Panel**  
The _Tool_ tab contains a folder with the name _Smooth Weights_

It's possible to customize the location of the tool from the add-on preferences. An alternative placement is a custom _Smooth Weights_ tab in the 3D View Side Panel.

**Object Menu**  
The add-on adds new menu items to _3D View (Object Mode) > Object > Smooth Weights_.

**Weights Menu**  
The add-on adds new menu items to _3D View (Weight Paint Mode) > Weights > Smooth Weights_.

The object needs to be in _Object_ or _Weight Paint_ mode in order for the tool to show.

**Symmetry Map** can be found in:

**Mesh Properties Panel**

---

## Requirements

The mesh needs to have at least two vertex groups for the panel and menu items to show. There is no need to smooth weights for only one vertex group.

---

## Known Issues

**Standard Brush Display**  
When smoothing the mesh in Blender's _Weight Paint_ mode the standard brush will be displayed along with the _Smooth Weights_ brush because the standard brush display cannot be disabled when another tool is active.

**Paint Position Precision**  
When painting on a currently deformed mesh smoothing weights will affect the position of the vertices. The deformed position is stored at the beginning of the stroke and is used for the duration of the stroke. If the position of a vertex changes too much over the course of the stroke the precision of the brush will gradually be reduced. To again improve the precision end the stroke and start a new one. Ending a stroke will trigger re-evaluation of the deformed points.  
This is a known limitation because Blender needs to evaluate the deformed mesh to get the current point position which reduces performance during the current brush stroke.

**Brush Undo**  
Undoing a stroke while Smooth Weights is active can be slow depending on the number of affected vertices. It's recommended to only undo with smaller groups or vertices. If broader changes need to be undone it's usually best to cancel the tool which resets the mesh before the tool has been entered.

---

## Quick Start

**Paint**

1. Select the mesh in _Object_ or _Weight Paint_ mode. There is no need to explicitly enter _Weight Paint_ mode.  
2. From the side panel in the 3D View choose the _Tool_ tab.  
3. Open the folder _Smooth Weights_.  
4. Press _Brush_.  
5. All settings can either be adjusted from the side panel before entering the tool or via keymaps while the tool is active. The current settings are displayed via an in-view info in the lower left corner of the 3D View.  
6. LMB paint over the mesh to smooth the weights.  
7. Press _Enter_ to finish the tool or _Esc_/_RMB_ to cancel.  
8. To undo the last stroke while the tool is active use the default key for undo, without any modifiers.  

**Flood**

1. Select the mesh in _Object_ or _Weight Paint_ mode. There is no need to explicitly enter _Weight Paint_ mode.  
2. From the side panel in the 3D View choose the _Tool_ tab.  
3. Open the folder _Smooth Weights_.  
4. Adjust the settings for flooding from the side panel.  
5. Press _Flood_.  
6. Adjust the flood properties from the redo panel.  

---

## Keymaps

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

**G: Groups**  
Hold G while pressing + or - to increase or decrease the number of vertex groups. Zero ignores any group limit.

**D: Vertex Group (Type)**  
Hold D while pressing + or - to define which vertex group type is affected: Deformation, Non-Deformation or All.

**J: Blend Border**

**T: Use Symmetry**

**F: Flood**

**Shift + RMB: Frame Change**  
Change the current frame by dragging the mouse left or right.

**Y: Pie menu**

All keymaps, except the frame change, are customizable from the add-on preferences.

---

## Properties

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

### Max Groups

The maximum number of vertex groups a vertex can be assigned to. If set to zero limiting of the maximum number of vertex groups is disabled.

### Vertex Groups

This option allows to define which type of vertex group is affected by the smoothing.  
* **All** Smooth all vertices regardless of the vertex group type - deforming or non-deforming.  
* **Deform** Only vertex groups which belong to deforming bones will be affected by the smoothing.  
* **Other** Only vertex groups which don't belong to deforming bones will be affected by the smoothing.

### Blend Border

Blend open vertex group borders with the surrounding vertices which are not affected by any vertex group. This property is available with Vertex Group Type 'Other'. When off, the border of a vertex group will not directly be affected.

### Use Symmetry

Enables symmetrical smoothing if a symmetry exists and is defined for the affected vertices. Active symmetry does not also mirror the brush circle.

---

## Symmetry Map

_Symmetry Map_ is a utility tool designed to make processing of any type of symmetrical meshes easier. It supports position-based symmetry as well as topological symmetry across multiple islands of the same mesh. The advantage is that the mapping only needs to be performed once and can then be reliably reused for various operations. It provides gains in accuracy, because once a vertex has been mapped it will never fail, as well as speed, because symmetrical points don't need to be found for every operation over and over.

### Operators

_Symmetry Map_ is found in the _Mesh Properties_ panel, which is divided into two sections:

#### Mapping

This section contains the operators for creating, editing and deleting the _Symmetry Map_. It also provides a status information about the current mapping at the top.

**Axis**  
Defines the axis of symmetry.

**Tolerance**  
The tolerance value for finding symmetrical points. Lower values mean stricter accuracy while higher values might cause false assignments. For topological symmetry this is used to find a base center edge while for partial symmetry it's used to find matching point positions. If set to 0 (default) an automatic, internal value is calculated based on edge-length. For topological symmetry it's best to leave the value at 0 while for partial symmetry a small tolerance should be set. When adding partial symmetry a selection of two vertices can be used to set the tolerance automatically if the property is left at 0.

**Verbose**  
This writes the mapping process results to the command output. Only used for debugging purposes.

**Create Map**  
Starts the automatic mapping process and evaluates the mesh. All verified islands will be mapped and the stored in the _Symmetry Map_ on the mesh. If the mesh is in _Object_ mode all islands will be mapped automatically. If the mesh is in _Edit_ mode the currently selected edge will be used as the user defined edge of symmetry to map the related island. Only one edge selection is supported.

**Add To Map**  
This allows to add islands to the _Symmetry Map_ which failed during the automatic mapping process. There are three types of mesh islands which can be mapped like following:  
- **Spanning Island** The island has topological symmetry but the center edge is too far off the center of the mesh. Select the edge to be used as the center edge and press _Add To Map_.  
- **Spanning Island - no center** An island might have topological symmetry but misses a center edge loop. In this case two matching edges to either side of the mesh need to be selected before running the operator.  
- **Island Pair** Two islands which are symmetrical to each other on both sides of the mesh. Select two matching edges, one from each island, and run the operator.

**Add Partial Symmetry**  
Partial symmetrical meshes usually lack topological symmetry; they are different, in parts, to either side of the mesh. Processing and mapping these islands is only possible by matching point positions. They also lack the ability to be completely mappable, due to the nature of asymmetry.  
The mapping process tries to find matching symmetrical vertices based on the position and a tolerance value. A lower tolerance value might miss a matching pair whereas a higher value finds too many matches, which results in a failed mapping. The usable approach is try various tolerance values and compare the results.

Partial mapping is also additive; this means that once vertices have been mapped they will be ignored in the next pass. This allows to perform several consecutive operations with different settings.

To further improve the workflow of partial mapping it's possible to guide the matching process with a semi-automatic tolerance value. This is done by selecting two matching vertices from both sides of the mesh, i.e. from the side view. The position can be slightly offset. This relative offset will then be used to set the tolerance value for the next operation only. This way it's possible to extend the map by mapping vertices with increasing tolerance values.

**Select Mapped**  
This puts the mesh into _Edit_ mode and selects all vertices which have been successfully mapped.

**Select Unmapped**  
This puts the mesh into _Edit_ mode and selects all vertices which have no assigned sibling on the other side of the mesh.

**Select Sibling**  
Takes the current vertex selection and additionally selects the related sibling vertices on the other side of the mesh.

**Delete Map**  
Removes the _Symmetry Map_ from the mesh.

#### Mirroring

This section contains the tools which take advantage of an existing _Symmetry Map_. Currently, the use is limited to the _Smooth Weights_ brush and the _Mirror Weights_ tool below. Since the _Symmetry Map_ is stored in a custom property of the mesh it can be easily accessed and used.

**Direction From**  
Defines in which direction the mirroring will be applied. The axis of the mirroring is set in the _Mapping_ section of the panel. _Positive_ means that the weights from the positive side of the mesh will be copied to the negative side and _Negative_ will copy to the positive side.

**Mirror Weights**  
Copies all vertex weights and vertex group assignments from one side of the mesh to the other. If the mesh is in _Object_ mode all weights will be copied. If the mesh is in _Edit_ mode only the current selection will be used. All side-related vertex group names will be swapped and various naming conventions are supported (left/right, lt/rt, lft/rgt, lf/rg, l/r; all in upper-/lower-case).

---

## Python Access

The _Symmetry Map_ can be retrieved from the mesh using the following Python code

<samp>import bpy</samp>

<samp>symMap = bpy.context.active_object.data['br_symmetry_map']</samp>

<samp>index = 5</samp>

<samp>sibling_index = symMap[index]</samp>

<samp>print(f"The sibling of vertex {index} is vertex {sibling_index}")</samp>

The map is an array of integers. The position of a value indicates the vertex index on one side and the value the sibling vertex on the other side. Unmapped vertices are marked with -1.

---

## Customizability

_Smooth Weights_ offers a wide range of customizable options, available in the add-on preferences. These include setting preferred keymaps for favourite properties, colors and an individual layout for the pie menu.

Since the level of customization can be quite high it's possible to save the current configuration in case a fresh installation of Blender is required. The current setup is saved as a file with the name _config.json_ in the folder of the add-on. Save the file to a backup location and copy it back once the new setup is installed and running.
