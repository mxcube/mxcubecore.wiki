Rasmus Fogh 20230514
Updated 20230730

# JSON-schema generated user interface

After the PRs for mxcubecore (#755) and mxcubeqt (#442) we have a system for code-generated interfaces that can be plugged in to both a Qt and a Web user interface. It is implemented for Qt5, and with some help it should be possible to implement a (prototype?) web interface on the same basis. After discussion with @marcusoscarsson the PR is now refactored to do parameter updating on the server side only, sending values back and forth as necessary through signals. The newest version is through PRs #777 (mxcubecore) and #446 (mxcubeqt). PR #446 is thoroughly linted and type annotated - as of 20230731 there is an outstanding request for feedback on the annotation style (which uses in-line type annotations rather than Google doc strings), that should ideally be addressed before merging. The changes in these two PRs should affect only GPhL code, and since the GPhL implementation in the develop branch has been non-functional until now, merging will actually make the code more usable rather than less. 

The system is used to generate parameter queries from mxcubecore (for now from the GΦL workflow). It includes a wide range of widgets; multiple nested layout fields; support for custom update functions triggered when values are edited, that can reset values of other fields or change widget colouring; field value validation; and colouring and disabling of action for invalid widgets. There are several examples of pulldown menu contents being modified depending on the values of other fields. The system is started with a PARAMETERS_NEEDED on signals being sent from the mxcubecore side with the JSON schemas as parameters. The UI side responds by sending a PARAMETER_RETURN_SIGNAL with the complete dictionary of parameter values. There is also a control parameter, that determines whether the response matches a Continue of Cancel click (closing the UI popup), or whether it is a request for a UI update. In the latter case the update is sent from the mxcubecore side with a PARAMETER_UPDATE_SIGNAL. 

I have done my best to follow the correct practice of using JSON schemas to specify user interfaces – but possibly with mixed success. The documentation I could find was neither as clear nor as comprehensive as is the case for Qt (where it is already hard to find what you need), and the capabilities of the proposed system go rather beyond what you see in web examples. The main documentation used has been https://rjsf-team.github.io/react-jsonschema-form/, https://github.com/jsonform/jsonform/wiki, https://www.npmjs.com/package/react-jsonschema-form-layout, https://ui-schema.bemit.codes/, https://react-jsonschema-form.readthedocs.io/en/v1.8.1/form-customization/. Ultimately I had to invent a certain amount, which may then be inconsistent with web libraries and best practices. Hopefully someone more familiar with JSON-schema and web practice would be able to find a more correct way of handling some of the problems. One advantage is that since this system is purely internal to MXCuBE-Qt so far it can (and will) be changed to conform to the needs of the web implementation. 

The only really detailed documentation available is the Qt implementation, which serves as a worked example. The attached files show screenshots of the generated interfaces (with some examples of e.g. widget colouring), and the JSON schemas that generate them. There are also a couple of examples of the return from an update request. The current implementation is found in the following files. The files in mxcubecore serve for both Qt and web interfaces, whereas the files on the Qt side would need to be reimplemented/replaced for a Web interface.

    • mxcubecore/HardwareObjects/GphlWorkflow.py

This is the client, essentially. The calls to the user interface happen entirely within then two functions query_pre_strategy_params and query_collection_strategy. GphlWorkflow.py also contains a number of methods ‘update_xyz’ that take care of UI update requests. Signals from the UI side are received and dispatched by the receive_pre_strategy_data and receive_pre_collection_data methods, connected to signals.

    • mxcubeqt/widgets/gphl_json_dialog.py

This contains the function that is triggered by receiving the signal (‘gphlJsonParametersNeeded’), sets up the UI window with Continue button etc., and calls the function that creates the contained UI widgets.

    • mxcubeqt/widgets/jsonparamsgui.py

This contains all the widgets, and the UI creation function (create_widgets) that transforms the input schemas to a UI. The top level widget is the LayoutWidget class. Widgets include Layout widgets (VerticalBox, HorizontalBox, and ColumnGridWqidget for gridded layouts), standard widgets for primitive types, and SelectionTable.

## Attached Examples

The JSON schemas that give rise so the images shown here can be found in the mxcubecore repository, github develop branch, in mxcubecore/doc/json_schema_gui.



### PreCharacterisation

Called from query_pre_strategy_params
![PreCharacterisation](https://github.com/mxcube/mxcubecore/assets/9820176/a582ab0e-52a2-4f01-8b55-47aeff57d6ec)



### Characterisation

Called from query_collection_strategy

![Characterisation](https://github.com/mxcube/mxcubecore/assets/9820176/fb5f3f6f-0754-436b-8b32-406629790fb3)



### PreAcquisition

Called from query_pre_strategy_params

Note that row 8 is selected automatically (row number shown in bold). Manually selected rows are also shown with a blue border. This could be improved.

![PreAcquisition](https://github.com/mxcube/mxcubecore/assets/9820176/f32f34e0-0c96-4df7-b3c1-eadcbe1f626d)



### Acquisition

Called from query_collection_strategy

![Acquisition](https://github.com/mxcube/mxcubecore/assets/9820176/a8fcf429-93b0-4a93-b7ff-99bc54cb3057)



### PreAcquisition_2

Called from query_pre_strategy_params

Values have been edited, most recently ‘Peak energy (in orange). The resolution is set to an illegal value, hence the red colour coding and the blanking of the Continue button. Note that in this image row 7 is selected. The update information generated by selecting this row can be found in  UpdatedIndexingSolution.json (in mxcubecore/doc/json_schema_gui)

![PreAcquisition2](https://github.com/mxcube/mxcubecore/assets/9820176/48db8856-7612-4ebd-8b20-ed881beb04b5)



### Acquisition_2

Called from query_collection_strategy

This being a MAD experiment, two additional wavelengths are shown in the UI.
The dose and dose budget fields are coloured yellow as a warning because after increasing the default transmission value, the dose value is higher than the dose budget. Note that the Continue button is still active. This is done through update functions. The update information generated by changing the transmission can be found in  UpdatedTransmission.json (in mxcubecore/doc/json_schema_gui)

![Acquisition2](https://github.com/mxcube/mxcubecore/assets/9820176/ce53fcf5-4699-40fc-8cd6-774989fa0233)



### PreDiffractometerCalibration

Called from query_pre_strategy_params

Note that cell parameters are editable in PreDiffractometerCalibration (unlike in the very similar PreCharacterisation popup) (and have been edited in the snapshot, most recent edit showing in orange).

![PreDiffractometerCalibration](https://github.com/mxcube/mxcubecore/assets/9820176/d126bbb1-7d90-4676-ad47-d1f63cc0fda2)



