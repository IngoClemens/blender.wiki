# Usage

Keymaps are assigned automatically when loading the add-on and are available in the 3D View, Outliner, Graph Editor and Dopesheet.

- The Ctrl key is used as a general modifier to access the pickwalking.
- The Shift key expands the current selection.
- The Alt key tries to find the same object on the opposite side of the hierarchy based on a side identifier.

## Keymaps

- Ctrl + Up Arrow: Select parent
- Ctrl + Down Arrow: Select Child
- Ctrl + Right Arrow: Select Next Child Sibling
- Ctrl + Left Arrow: Select Previous Child Sibling

- Ctrl + Shift + Arrow Key: Keep the current selection and add the parent
                          or child.
- Ctrl + Alt + Left/Right Arrow: Select Opposite

## Side Identifiers
The default side identifiers recognised are:

*left/right, lft/rgt, lt/rt, lf/rg, l/r*

Identifiers can be used as a prefix (i.e. _left__), suffix (i.e. __left_) or embedded (i.e. _\_left\__).

Identifiers can also be written in just lowercase (i.e. _left_), only uppercase (i.e. _LEFT_) or capitalised (i.e. _Left_).