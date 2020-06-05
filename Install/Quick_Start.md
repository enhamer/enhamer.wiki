<!---
#**============================================================================
#**
#**                Energy Harvesting Measurement Rig (ENHAMER)
#**                  THIS REPOSITORY IS PART OF THE ENHAMER
#**
#** TITLE:           ENHAMER (WIKI)
#**
#** AUTHOR:          Marcin J. Kraśny
#**
#**					 Advanced Biological Imaging Laboratory
#**                  School of Physics
#**                  College of Science and Engineering
#**                  National University of Ireland, Galway
#**
#** SOURCE URL       https://github.com/enhamer/enhamer
#** COPYRIGHT        © 2015-2020 M.J.Kraśny
#** LICENSE          MIT
#** CREDITS          NEMESIS - Novel Energy Materials, Engineering Science 
#**                  and Integrated Systems
#**                  Department of Mechanical Engineering
#**					 University of Bath, UK
#**
#**============================================================================
#**============================================================================
-->

# Quick Start
After successful configuration of VISA backend and ENHAMER installation described in previous section
[**Installation Guide**](https://github.com/enhamer/enhamer/wiki/Installation) you can run a basic script to test your configuration.

# Spyder IDE Project
Launch Spyder IDE. For easier use I'd recommend working with ENHAMER scripts organised as a *Project*.

+ Open *Project* menu from Menu bar -> *New Project*

![Spyder IDE- New Project](https://github.com/enhamer/enhamer/wiki/Install/_img/Spyder-newProject.PNG)

+ Select *Location* as an *Existing directory* for the path where ENHAMER repo was previously cloned (downloaded) i.e. *H:\X_SW\ENHAMER\_REL_PBL*

![Spyder IDE- New Project](https://github.com/enhamer/enhamer/wiki/Install/_img/Spyder-newProject_path.PNG)

# Edit Instrument VISA Address
In Project View (left side panel) navigate to *Instrumentation -> TestQuickStart* sub-folder

+ Open file:
```
TestInstrument.py
```

+ Change **VISA_ADDRESS** to the one copied previously from **Keysight Connection Expert** 
i.e. *USB0::0x2A8D::0x0396::CN59047589::0::INSTR*

![Spyder edit TestInstrument](https://github.com/enhamer/enhamer/wiki/Install/_img/Spyder-edit_TestInstr.PNG)


# Run Test Script
+ Open **TestQuickStart_Main.py** file from *ExpRoutines -> TestQuickStart* sub-folder.

+ Run the script; ideally section by section use: *Shift+Return* shortcut or *Run current cell and move to the next one* icon from menu bar.

If this goes smoothly with no errors, you should see the console output similar to shown below.

> Note, the identity of your device should be a name, make and model of your instrument and this should be identical to the value you received previously from [Keysight **Interactive IO**](https://github.com/enhamer/enhamer/wiki/Installation#instrumentation-connection).

![Spyder Test communication](https://github.com/enhamer/enhamer/wiki/Install/_img/Spyder-edit_Test-IDN.PNG)




# Quick Troubleshooting
Path defined in **'save_path'** is used to store logs and (with experiment routine) experiment results. Feel free to place any available to user location here.
+ Create sub-folder *logs* within the **'save_path'** path if you get an error from *logger*: *No such file or directory*

<!---
# Test First Routine
Now you're ready to test first experimental routine
Go to *Basic Routine* section.
-->