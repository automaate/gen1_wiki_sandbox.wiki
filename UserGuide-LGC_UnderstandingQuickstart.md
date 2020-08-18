# ![Microchip Technology](images/mhgs.png) Understanding legato_quickstart

# Introduction

This tutorial gets you familiar with Legato omposer, the tool you use to design user interfaces. You’ll become familiar with the structure of a project in Legato and learn how to navigate between and use basic project components. In the tutorial, you’ll load an existing working application legato_quickstart and view it. When finished, you will generate the code and run it on your hardware.


## Tutorial Objectives

At the end of the tutorial, you’ll be able to:

* Launch Legato composer
* Identify the various areas of the user interface
* Generate application code
* Run application on hardware

# Open Project

MPLAB Harmony Graphics Suite is released with reference applications for productized development boards. These are a key enabler for customers. One such application is legato_quickstart which demonstrate rendering of a simple UI onto a display. 

You will start with the most basic reference application: legato_quickstart. The specific configuration we will use is for the 

We will use legato_quickstart for [SAM E70 Xplained Ultra Evaluation Kit](https://www.microchip.com/Developmenttools/ProductDetails/DM320113) using LCC software display controller to drive the [High-Performance 4.3\" WQVGA Display Module with maXTouch® Technology](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/AC320005-4).


## Open an exising legato_quickstart project

* Launch MPLAB X IDE from the Windows® Start Menu. Close any projects and files 
that are currently open.
* Select **File** > **Open Project** from the main IDE menu. Navigate to: 
*C:\<harmonyroot>\gfx\apps\legato_quickstart\firmware*. Select **legato_qs_e70_xu_tm4301b.X**. Select **Open Project**.
* Go to **Tools** > **Embedded**.
* You will see MPLAB Harmony 3 Configurator in the menu. If you don't see it in the menu, please [install MHC](https://microchipdeveloper.com/harmony3:mhc-overview#install).

![Microchip Technology](images/lcug_launch_mhc.png)


## Open Legato Composer

![Microchip Technology](images/lcug_launch_composer.png)

The Legato composer main window for the project will be displayed as shown in below image.

![Microchip Technology](images/lcug_quickstart_composer.png)


***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)