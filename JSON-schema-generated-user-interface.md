Rasmus Fogh 20230514

# JSON-schema generated user interface

With the latest PRs for mxcubecore (#755) and mxcubeqt (#442) we now have a system for code-generated interfaces that can be plugged in to both a Qt and a Web user interface. It is implemented for Qt5, and with some help it should be possible to implement a (prototype?) web interface on the same basis.

The system is used to generate parameter queries from mxcubecore (for now from the GΦL workflow). It includes a wide range of widgets; multiple nested layout fields; support for custom update functions triggered when values are edited, that can reset values of other fields or change widget colouring; field value validation; and colouring and disabling of action for invalid widgets. There are several examples of pulldown menu contents being modified depending on the values of other fields. Hidden widgets are used fairy widely, to hold values that do not need to be displayed, but that may be required for the update functions. The system is based on a signal being sent, with the JSON schemas as parameters; the GUI system picks this up, puts up the UI, and returns the values.

I have done my best to follow the correct practice of using JSON schemas to specify user interfaces – but possibly with mixed success. The documentation I could find was neither as clear nor as comprehensive as is the case for Qt (where it is already hard to find what you need), and the capabilities of the current system go rather beyond what you see in web examples. The main documentation used has been https://rjsf-team.github.io/react-jsonschema-form/, https://github.com/jsonform/jsonform/wiki, https://www.npmjs.com/package/react-jsonschema-form-layout, https://ui-schema.bemit.codes/, https://react-jsonschema-form.readthedocs.io/en/v1.8.1/form-customization/. Ultimately I had to invent a certain amount, which may then be inconsistent with web libraries and best practices. Hopefully someone more familiar with JSON-schema and web practice would be able to find a more correct way of handling some of the problems. One advantage is that since this system is purely internal to MXCuBE-Qt so far it can (and will) be changed to conform to the needs of the web implementation. 

The only really detailed documentation available is the Qt implementation, which serves as a worked example. The attached files show screenshots of the generated interfaces (with some examples of e.g. widget colouring), and the JSON schemas that generate them. The current implementation is found in the following files. The files in mxcubecore serve for both Qt and web interfaces, whereas the files on the Qt side would need to be reimplemented/replaced for a Web interface.

    • mxcubecore/HardwareObjects/GphlWorkflow.py
This is the client, essentially. The calls to the user interface happen entirely within then two functions query_pre_strategy_params and query_collection_strategy. GphlWorkflow.py also contains (at module level) a number of functions ‘update_xyz’ that are imported from the GUI side and are called when a UI field is modified.
    • mxcubecore/utils/ui_communication.py
This describes the AbstractValuesMap class, that serves as the interface between the mxcubecore and UI worlds. An instance of this class is returned from the UI as a source for the new values, and is also passed as the sole parameter to the update functions.
    • mxcubeqt/widgets/gphl_json_dialog.py
This contains the function that is triggered by receiving the signal (‘gphlJsonParametersNeeded’), sets up the UI window with Continue button etc., and calls the function that creates the contained UI widgets.
    • mxcubeqt/widgets/jsonparamsgui.py
This contains all the widgets, and the UI creation function (create_widgets) that transforms the input schemas to a UI. The top level widget, that implements the AbstractValuesMap. is the LayoutWidget class. Widgets include Layout widgets (VerticalBox, HorizontalBox, and ColumnGridWqidget for gridded layouts), standard widgets for primitive types, and SelectionTable. A multi-select version of selectionTable is still TBD.

## Attached Examples

### PreCharacterisation

Called from query_pre_strategy_params

### Characterisation
Called from query_collection_strategy

### PreAcquisition

Called from query_pre_strategy_params

Note that row 8 is selected (automatically).

### Acquisition

Called from query_collection_strategy

### PreAcquisition_2

Called from query_pre_strategy_params

Values have been edited, most recently ‘Peak energy (in orange). The resolution is set to an illegal value, hence the red colour coding and the blanking of the Continue button.

### Acquisition_2

Called from query_collection_strategy

This being a MAD experiment, two additional wavelengths are shown in the UI.
The dose and dose budget fields are coloured yellow as a warning because after increasing the default transmission value, the dose value is higher than the dose budget. Note that the Continue button is still active. This is done through update functions.

### PreDiffractometerCalibration

Called from query_pre_strategy_params

Note that cell parameters are editable in this version (and have been edited in the snapshot, most recent edit showing in orange).
![PreCharacterisation](https://github.com/mxcube/mxcubecore/assets/9820176/2163c3b7-85f4-497f-9013-85d723181406)
![Characterisation](https://github.com/mxcube/mxcubecore/assets/9820176/11309867-7f0f-4385-8f79-a4c2be047652)
![PreAcquisition](https://github.com/mxcube/mxcubecore/assets/9820176/9abdc37a-57f9-49da-b7cf-a791d38651cf)
![Acquisition](https://github.com/mxcube/mxcubecore/assets/9820176/365d6d8e-f99e-479a-bddf-2af0a3b15845)
![PreAcquisition_2](https://github.com/mxcube/mxcubecore/assets/9820176/2f74af1f-508d-4c3e-a7e2-d507c554cce2)
![Acquisition_2](https://github.com/mxcube/mxcubecore/assets/9820176/050c1771-9dc8-4ffb-8c94-a9c149596c8d)
![PreDiffractometerCalibration](https://github.com/mxcube/mxcubecore/assets/9820176/0b4f44fa-d857-4b41-997b-e0dc0d3daf68)
