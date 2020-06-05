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

# TL;DR
In this tutorial it is shown:
1. How to establish a communication with your instrument (i.e. oscilloscope, signal generator, etc.)
1. Install Python with Anaconda distribution
1. Create a *new environment* in user defined location i.e. *H:\env\enhamer_env*
1. Download (clone) ENHAMER repo to user defined location i.e. *H:\X_SW\ENHAMER\_REL_PBL*


# ENHAMER Environment Preparation

Anaconda from continuum is highly recommended for this package. 
ENHAMER is purely python and has minimal dependencies.
+ Download and install Anaconda: https://www.anaconda.com

## Prepare New Environment

Procedure described below is tailored for Windows 10. Commands and some steps might differ for Mac and Linux users.
To track some necessary alterations please refer to i.e.: 
- [link](https://uoa-eresearch.github.io/eresearch-cookbook/recipe/2014/11/20/conda/)


## Start Anaconda Terminal (Powershell Prompt)
+ Run from Menu Start / Anaconda (Windows key and type: *Anaconda Powershell Prompt*) or
+ Run from Anaconda Navigator -> Environments -> base(root) -> click on green arrow with LMB -> Open Terminal
![Navigator Open terminal](https://github.com/enhamer/enhamer/wiki/Install/_img/Anaconda-open-terminal.PNG)

## Update Anaconda 
You can omit this step if you follow fresh anaconda install

```bash
conda update --all
```
+ After updating you can check your Python version:

```bash
python --version
```

## Create New Environment

```bash
conda create --prefix H:\env\enhamer_env
```

where: 
+ *H:\env\\* is your local path to the new environment. Use any available disk location or sub-folder
+ *enhamer_env* is a name for your environment

![Example New Environment Create](https://github.com/enhamer/enhamer/wiki/Install/_img/new_enhamer_env.PNG)


## Activate Environment

```bash
conda activate H:\env\enhamer_env
```
Please use the path to your environment from before.

## Change Working Directory

Create a destination folder for your ENHAMER files on your hard-drive in your destination of choice.

```bash
cd H:\X_SW\ENHAMER\_REL_PBL
```

This will be reflected as path change visible in command prompt (red marking)
![Dir Change](https://github.com/enhamer/enhamer/wiki/Install/_img/dir_change.PNG)

    
## Clone ENHAMER repo from github   

```bash
git clone https://github.com/enhamer/enhamer.git
 ```

If git clone does not work, simply download ENHAMER repo from GitHub to your destination folder of choice.

## Open Enhamer Folder
 
```bash
cd enhamer
```

## Install Required Libraries and Packages

```bash
pip install -r requirements.txt
```
Successful installation will be reflected in terminal with prompt similar to the one shown below
![Requirements installation success](https://github.com/enhamer/enhamer/wiki/Install/_img/install-success-requirements_2.PNG)


## Install Spyder IDE

+ Open Anaconda Navigator, change environment to *enhamer_env* 
![Navigator Env change](https://github.com/enhamer/enhamer/wiki/Install/_img/Anaconda-change-env.PNG)

+ Install Spyder IDE
![Install Spyder IDE](https://github.com/enhamer/enhamer/wiki/Install/_img/Anaconda-Spyder-install.PNG)





# Instrumentation Connection
Now you're ready to connect your instrumentation such as oscilloscope, signal generator, voltmeter, etc. to the PC.
Follow the instruction manual delivered with your device by its vendor.

ENHAMER uses [pyVisa](https://pyvisa.readthedocs.io/) for communication with instrumentation, this requires a VISA backend; for more details please refer to [pyVisa documentation](https://pyvisa.readthedocs.io/en/latest/introduction/getting.html).
VISA backend implementation can be sourced from different vendors such as National Instruments (NI) or Keysight.

+ Detailed guides for NI-Visa installation are described [here](https://pyvisa.readthedocs.io/en/1.8/getting_nivisa.html#getting-nivisa).

In the below guide and as testing backend for ENHAMER development the Keysight's implementation of VISA is used.

You can check for VISA backend installation with Windows command prompt (hit Windows key and type: cmd; Alternatively use *Anaconda Powershell Prompt*), then in prompt:
```bash
python -m visa info
```
This should result in similar output:
![VISA version check](https://github.com/enhamer/enhamer/wiki/Install/_img/check-visa-ver.PNG)

If no VISA installation is found in your system you can download and follow the instruction for [Keysight Connection Expert](https://www.keysight.com/en/pd-1985909/io-libraries-suite).


After successful installation and connection of the device you should be able to see it in the '*My Instruments*' list as shown in the example below
![Keysight Connection Expert](https://github.com/enhamer/enhamer/wiki/Install/_img/Keysight_connection.PNG):

You can check the communication with a device by launching **Interactive IO** and click on *Send&Read* button.
![IDN? chceck](https://github.com/enhamer/enhamer/wiki/Install/_img/Keysight_connection_IDN.PNG) 


When everything works fine, copy the VISA address of your device. You will need it to run the *Test Script* in the next step.

> In the above example with a USB connection it is:
> + USB0::0x2A8D::0x0396::CN59047589::0::INSTR
> 
> for instrumentation connected via LAN cable, VISA address will look similar to the one below:
> + TCPIP0::169.254.42.2::inst0::INSTR
>


# Run Test Script
Now you're ready to test ENHAMER on your machine.
Go to [**Quick Start**](https://github.com/enhamer/enhamer/wiki/Quick_Start) section.