# General
Tool shelf is a small productivity add-on for Blender to collect all commonly used tools and scripts in one easy to access panel. This is most helpful for users coming from other DCC packages where such tool spaces are part of the workflow.

It also greatly reduces the need to create separate custom add-ons and operators for alls sorts of workflow helper scripts.

All contained commands and buttons can be organized in groups, edited, sorted and having their code viewed for inspection.

The complete configuration is saved as a json file and can easily be shared across other workstations or artists.

# Video (version 0.1.0)
https://vimeo.com/540812269


***


# Documentation

## Definitions

### Group
A group is a collapsible collection of tools.
The name of each group must be unique.

### Tool
A tool is either a single button executing a single command or script.
A tool can also contain one or more properties if it's necessary to specify how the tool is executed.

### Set
A set is a special case of tool which contains multiple buttons, where each button can have it's own command or script.
A set can also have one or more properties which are available for all buttons contained in the set.


## Add Groups and Tools

Tools can only be added when a group is selected in the **Group** dropdown menu.
Therefore it's necessary to have at least one existing group.

## Create a new group

1. Select **New Group**.
2. Enter a name for the group in the **Name** field.
3. To add the new group after an existing group, choose it from the **After Group** dropdown menu. If no group is selected here it will be added after the last group.
4. Press **Add Group**.

## Create a simple tool
1. Select the group the tool should be placed in from the **Group** dropdown menu.
2. To add the new tool after an existing tool, choose it from the **After Tool** dropdown menu. If no tool is selected here it will be added after the last tool.
3. Enter a name for the tool in the **Name** field. A tool name must be unique with the group it's been added to.
4. Enter the tool command in the **Command** field. If the command is using a bpy command the import of the bpy module will be added automatically. Alternatively you can have the content of the current text editor used as the source of the button command. See **[Script from Text Editor](https://github.com/IngoClemens/blender/wiki/Tool-Shelf/_edit#script-from-text-editor)** for more details.
5. Optionally add a tooltip for the button. If nothing is provided the name of the command will be used.
6. Optionally enter an icon for the button. This can either be a PNG file, located in the add-ons icons folder (i.e. _myIcon.png_), the name of a standard Blender icon in single quotes (i.e. _'MONKEY'_) or a unicode character (i.e. →). If only the icon should be displayed on the button and not the button label activate the **Icon Only** checkbox.
7. Press **Add Tool**.

## Script from Text Editor
For assigning commands or scripts to a button you can also use the currently open text editor document for convenience. If no command has been entered in the Command field when adding or editing a button the content of the text editor is being used. The following rules apply:
* If no text is selected the entire content of the text editor front document will be used as the command.
* If several lines are selected only the selection is used.
* If the command or script only contains one or two lines add a final line break at the end so that the selection includes two lines (in case of one line of code) or three lines (in case of two lines of code). When using selections it's always recommended to include a last empty line.
* For sets, which include more than one command or script, make sure that the individual lines of code are semicolon-separated.

## Include a tool property
1. Follow steps 1-6 from **Create a simple tool**.
2. Turn on the **Property** checkbox.
3. Add a name for the property in the **Name** field.
4. Enter a default value for the property in the **Value** field. The string entered defines the property type. Enter _True_ or _False_ for a checkbox, a floating point number (i.e. _1.0_) for a float field, an integer value for an integer field (i.e. _1_) or _string_ for a string field. You can also set a minimum and maximum value for the value by providing the values in a comma-separated manner, i.e. _1.0,0.0,10.0_.
5. To direct the command for the button to use the property use _PROP_ or _PROP1_ in the code where the property value should be placed.

## Enum properties
To include a dropdown list, or enum property, add the values of the list separated by colons, i.e. _body:head:arms:legs_. To set one specific entry as the default value add an asterisk before the name, i.e. _body:head:*arms:legs_. When querying the selection from the button command a string is returned, representing the 0-based index of the list item which is selected.

## Include multiple properties
To add a tool with more than one property enter the names for the properties in the property **Name** field separated by semicolons. The same goes for the values in the **Value** field. The number of semicolon-separated items have to be the same in the **Name** and **Value** fields. To access the properties from the button command use _PROP1_ for the first property, _PROP2_ for the second and so on.

## Property row
By default all properties are organized in a single layout column, making them appear stacked in the panel. To safe space or organize them visually it's possible to have two or more properties aligned in a row. When entering the property names in the **Name** field enclose the ones to be grouped in either round or corner brackets, i.e. _(X Axis;Y Axis;Z Axis)_ or _[X Axis;YAxis;Z Axis]_. The values in the **Value** field don't need to be grouped. When more than two properties are grouped their labels will not be shown to safe space.

## Create a tool set
1. Select the group the tool should be placed in from the **Group** dropdown menu.
2. Choose the tool the new tool should be added after from the **After Tool** dropdown menu.
3. Activate the **New Set** checkbox.
4. Enter a name for the set in the **Set Name** field.
5. Enter the number of buttons per row in the **Row Buttons** field. If there are more buttons than the defined number a new row will be added.
6. Enter the **Labels**, **Commands**, **Tooltips** and **Icons** in the respective fields in a semicolon-separated style. The number of items have to match across each of the fields. If the buttons only should contain icons or symbols, as defined by the **Icons** field and the optional check box **Icon Only**, the button **Labels** still need to be defined as this is mandatory for registering the buttons.
7. Optionally add one or more properties to the set.
8. Press **Add Tool**.

## Create an add-on toggle
1. Select the group the toggle should be placed in from the **Group** dropdown menu.
2. Choose the tool the new toggle should be added after from the **After Tool** dropdown menu.
3. Activate the **Add-on Toggle** checkbox.
4. Select the add-on from the **Add-on** dopdown menu. **Note**: Not all add-ons can be activated/deactivated outside of the preferences window. If a add-on is not listed it's likely that it's not compatible with the toggle script. For any non-default Blender add-ons please also check if toggling the add-on creates any errors in the console window.
5. Optionally edit the **Name** and **Tooltip** for the add-on.
6. Press **Add Tool**.


## Delete a Group
1. Select the group you want to delete from the **Group** dropdown menu.
2. Make sure the **Tool** dropdown menu shows _––– Select –––_.
3. Press **Delete**.


## Delete a Tool
1. Select the group the tool belongs to from the **Group** dropdown menu.
2. Select the tool you want to delete from the **Tool** dropdown menu.
3. Press **Delete**.


## Edit a Group
1. Select the group you want to edit from the **Group** dropdown menu.
2. Make sure the **Tool** dropdown menu shows _––– Select –––_.
3. Edit the name for the group in the **Name** field.
4. Press **Edit**.


## Edit a Tool
1. Select the group the tool belongs to from the **Group** dropdown menu.
2. Select the tool you want to delete from the **Tool** dropdown menu.
3. Edit the tool data as when adding a tool. To keep the current data contained in a field it's also possible to put in an asterisk (*) for better readability.
4. Press **Edit**.

**Note**: _When editing tools the **Add-on Toggle** and **New Set** checkboxes are being shown, to indicate if a tool belongs to either of them. This assignment is read-only, even though it's possible to toggle the state of the checkbox; changing the state doesn't affect the updated configuration._


## Reorder a Group
1. Select the group you want to reorder from the **Group** dropdown menu.
2. Make sure the **Tool** dropdown menu shows _––– Select –––_.
3. Press the **Move Up** or **Move Down** button to change the position of the group in the list. The new order is only being updated when applying the changes. But when opening the **Group** downdown list the changed position can be reviewed.
4. Press **Apply Order**.


## Reorder a Tool
1. Select the group the tool belongs to from the **Group** dropdown menu.
2. Select the tool you want to reorder from the **Tool** dropdown menu.
3. Press the **Move Up** or **Move Down** button to change the position of the tool in the list. The new order is only being updated when applying the changes. But when opening the **Tool** downdown list the changed position can be reviewed.
4. Press **Apply Order**.


## View a Tool Command
1. Make sure that you have a text editor open to view the command in.
2. Select the group the tool belongs to from the **Group** dropdown menu.
3. Select the tool you want to delete from the **Tool** dropdown menu.
4. Press **View Command**.


## Import a Group or Tool
1. Press the folder icon to the right of the **Import** field.
2. Select the JSON file of the configuration you want to import a group or tool from.
3. From the **Command** dropdown menu choose the group or tool. Tools are indented in the list for better recignition. If a group name is selected the entire group with all included tools is imported. If a tool name is selected only this tool will be imported.
4. From the **Group** dropdown menu choose the group the tool should be added to.
5. Press **Import**.


## Add a new language
Adding a new language for the interface only requires a few steps.
1. Create a new language file. There is a separate file for each language located in the subfolder **locales** of the add-on. The naming convention follows the ISO 639-1 language codes. Use the **strings_en.py** as a starting point for an automated translation and correct the result if needed.
2. To add the new language to the selector in the add-on preferences it's necessary to edit the file **language.py**. Add the new language to the variables _LANGUAGE_FILES_ and _LANGUAGE_ITEMS_, following the style of the existing items.
3. Restart Blender.