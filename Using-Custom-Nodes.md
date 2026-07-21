## Creating New Custom Nodes
N-WAVE supports adding custom nodes by adding custom nextflow code.
The panel can be found in the "Add node"-menu and looks like this:

<img width="891" height="796" alt="grafik" src="https://github.com/user-attachments/assets/6ea3542b-1f75-47af-ae3f-51148e869371" />

The panel features a customizable example node.
Edit the nextflow code to the left or paste your own, give the node a name and an icon, configure inputs, settings and outputs and save your node to create it.

### Inputs
Any input files that the node requires must be declared in the **File Inputs Section** with a handle for Nextflow, a Label for workflow visualization, a file type description and file format pattern.
You may also add or remove multiple input files, but beware that one input file must be present at all times.
Input files must be declared in the nextflow code or an error will be emitted.

### Settings
Settings are displayed upon double-clicking a node in the workflow and allow for parameters to be passed into the node. Any settings added on the right should also be declared in the nextflow code. Settings undeclared in the code are ignored.
Settings currently feature five types (Text, Integer, Float, Boolean, Selection) where Selection is a comma-seperated list of strings that is displayed as a drop down list in the settings panel fo a node. A default value may also be passed for any setting.

### Outputs
Outputs work similar to inputs, there always needs to be one present and its handle, name, file type and file pattern may be specified.
Multiple outputs can be declared and adressed seperately.

### Saving Nodes
To save a node, click the save button and the new node will appear in the list of available nodes.

<img width="293" height="102" alt="grafik" src="https://github.com/user-attachments/assets/2c64c581-0795-4034-ab55-640a0b97f92d" />

## Managing Existing Custom Nodes
To edit or remove a custom node, open the node list, locate the node in question and click the edit or delete button.
Editing will open the node config panel and allows you to re-design everything.
Any changes made to the node will be forwarded to already placed nodes.
Deleting a node deletes it from all workflows.