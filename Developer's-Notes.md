# Build instructions

A pyinstaller spec file is provided for generating an .exe for Windows. The one-folder option is used for speed. Generate and .exe using the command `pyinstaller MainWindow.spec`. The debug version (comes with the console for logging)  can be generated using the CompileDebug specfile.

The program should theoretically compile for Linux/Mac as well, I just never tried it.

# Internal database EER Diagram

* `metadata` table not filled out, but it's the metadata of the DICOM files like the manufacturer name, etc
* xyz coordinates are stored as ITK indices
* length measurements (in the display panel) are measured using physical coordinates, saved as millimeters

![aaa](https://user-images.githubusercontent.com/1752285/199509251-78c87992-29e1-4d3d-be75-3db8c8b4408a.png)



# Maintenance

## Adding functions to toolbar

* Add button to `gui.display.toolbar.py` with a `clicked.connect(lambda: function(model))`
* Create function in `gui.display.toolbar_connect.py` that refers to the desired functionality in `app.gui_data_handling.case_model.py`
* If the function also needs to interact with the centerline, check if `self.centerline_model` exists in `case_model.py` and add the function in `app.gui_data_handling.centerline_model.py`

## Creating new file readers

* Create a new folder under `app.file_reader`
* Create a new reader class, overloading `AbstractReader`
* TODO


# Running tests

Note that running any of the test will cause a vtkOutputWindow afterwards with several warnings. It will either crash by itself or finish showing the warnings. This is a known issue.

The currently available tests (find these under MRICenterline/testing) are as follows:

## `centerline_interpolation_test`

- Loads a previously annotated case from the database and tries to calculate the centerline
- Depending on the `TESTING` flag in the beginning of the file, the test tries to run a full cycle of possible angles from 0 to 180, or tries to change the height of the centerline image from 10 to 100.

## `point_consistency_test` 

- Creates a set of points on the images, moves the slices a few times, creates more points, with a 50msec delay per point/simulated mouse movement. The specifics are in the code itself.
- The points are then saved to the database and also copied to memory
- The saved points are loaded from the database.
- The loaded points (coordinates and slice indices) are compared to the points in the memory

## `sequence_viewer_case_flag`

In `sequence_viewer`, there would be cases when the next calculated slice index is not correct - e.g., when moving forward from slice 20, sometimes the slice would be calculated as slice 20 again instead of properly showing 21. This test checks if the next calculated slice index is the number after the previous one. If the slice number moves forward, this is labeled as 'case 2' and if not, it is labeled as 'case 1.' For this test to pass, all slice movements must be 'case 2.'

The current fix is to round off the value of the recalculated center before calculating the current slice index. 

## others

The rest of the tests in the folder are intended for comparing the the v3 and v4 releases of the software and are now obsolete.

# Advanced Configuration

Can only be configured before building

## Logging format and levels

see `app.config.log.py`

## Timestamp format

Currently set to `DD.MM.YY HH:MM:SS`. Timestamps are saved to the database as UTC and displayed according to local time

Change in `app.config.internal_config.py`

## Background color

Default: `(204 / 255, 204 / 255, 204 / 255)`

Change in `app.config.internal_config.py`

