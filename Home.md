Developed by the Technion Computational MRI lab, this program reads DICOM MRI images and presents a user-friendly interface for radiologists to measure lengths and generate centerlines.

***
# Usage

GUI: Download the latest release and run the .exe file. [Basic usage tutorial](https://github.com/TechnionComputationalMRILab/ImageUntangler/wiki/Basic-usage-(GUI))

CLI: Run the .exe file with at least one CLI argument except `-clean`. [Usage instructions can be found here](https://github.com/TechnionComputationalMRILab/ImageUntangler/wiki/CLI-usage)

[Configuration guide](https://github.com/TechnionComputationalMRILab/ImageUntangler/wiki/Configuration-guide)

# Features

## GUI

![image](https://user-images.githubusercontent.com/1752285/178527270-3ebccdfc-2392-423b-8a59-eddc8c0af612.png)

![image](https://user-images.githubusercontent.com/1752285/178527643-ed3b221e-484f-4c7b-ba72-58981a7c664c.png)


## CLI

TODO

# Development

**Build instructions**: 

A pyinstaller spec file is provided for generating an .exe for Windows. The one-folder option is used for speed. Generate and .exe using the command `pyinstaller MainWindow.spec`. The debug version (comes with the console for logging)  can be generated using the CompileDebug specfile.

# References
* [Dependencies](https://github.com/TechnionComputationalMRILab/ImageUntangler/wiki/Dependencies)
* [Developer's Notes](https://github.com/TechnionComputationalMRILab/ImageUntangler/wiki/Developer's-Notes)
