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

The Legato User Interface (UI) is explained in detail at [Exporing Legato Composer](), here we focus on the items that relate to quickly understanding legato_quickstart.

1. Main menu bar

contains menus that you can use to perform specific operational tasks. We will use **File**->**Generate** to generate the graphics source code based on the quickstart design.

2. Toolbar

contains icons that you can click to perform commonly used tasks. Similar to File->Generate, you can alternatively use the gear icon. We will use the gear icon to generate the graphics source code.

3. Edit Panes

contains screen tree, screens, schemes, and tool box panes. schemes and toolbox items have an addition pane for setting attributes, these are object and schemed editors.  We will use these panes to inspect the legato_quickstart UI design.

4. Designer Work Pane 

contains one or more screens that you create and design in the designer. This design uses a panel widget, two images, a button and three label widgets. We will use the designer work pane to observe a UI what will utlimately be display on your hardware. 


### Legato Quickstart Screens

legato_quickstart contains one screen: **screen0**. It is marked visible. You are able to make this invisible while retaining it in your UI. For this design, it will remain visible.

![Microchip Technology](images/lcug_quickstart_screens.png)

### Legato Quickstart Schemes

Composer has a facility to create, edit and assign specifc color layout for objects. These are called schemes. Schemes are created using the **Schemes** pane and managed using **Schemes Editor** pane. legato_quickstart contains three schemes: red, green, white, and blue. These schemes are used to set the color for its objects. We will create a new scheme in the next tutorial. Select a scheme to activitate the Scheme editor view.

![Microchip Technology](images/lcug_quickstart_schemes.png)

### Legato Quickstart Screen Tree

Composer has a screen tree pane to list the subtending components of its screens. legato_quickstart has one screen with one layer: **layer0**. Layer0 has one panel widget, two images, a button and three label widgets. A screen can have nmore than one layer, but this simple design only contains a single layer. 

![Microchip Technology](images/lcug_quickstart_tree.png)

Clicking on a widget in the tree, will activate the object in the **Object Editor** and in the **Designer**. In the Screen Tree, the object can be repositioned. In the Designer the object can be moved, in the Object Editor, the object properties can be viewed and modified. For this tutorial, we will just inspect that position and settings if Layer0 subtending objects. In the next turtorial you will add additional widgets, reposition, and set properties.

![Microchip Technology](images/lcug_quickstart_objectedit.png)

### Legato Quickstart Designer Pane

Composer contains a gallery of predefined containers and widgets. legato_quickstart has selected to use PanelWidget, LabelWidget, ImageWidget, and ButtonWidget. The widgets were organized in the designer view by use of drag and drop. Each widget is automatically added the the screen tree. For this tutorial we will observe the existing design. In the next tutorial will will drag and drop additional widgets onto the design. 

![Microchip Technology](images/lcug_quickstart_designer.png)

# Generate Legato Project

After you have inspected and understand legato_quickstart save the project by selecting **File**->**Save**. Generate the project by either selecting **File->Generate** or the gear icon ![Microchip Technology](images/lcug_quickstart_generateIcon.png).  

![Microchip Technology](images/lcug_quickstart_save.png)
![Microchip Technology](images/lcug_quickstart_generate.png)

# Generate and Run Harmony Project

Generate the application’s code for the first time. Select the **Generate Code** button of MHC’s window:

![Microchip Technology](images/QSG%2060%20Seconds%20Generate%20Code.png)

Save the project’s configuration. Enter for **File name:** `sam_e70`.

![Microchip Technology](images/cnga_save_database.PNG)

Select `USER_ALL` as the Merge Strategy : 

![Microchip Technology](images/QSG%2060%20Seconds%20Generate%20Project%20USER_ALL.png)

Click Generate: 

![Microchip Technology](images/QSG%2060%20Seconds%20Click%20Generate.png)

Now the project’s initial software has been configured.

**NOTE**: Here is a brief explanation of the different merge strategies that are available:
* **ALL**: The user will be prompted with a merge window for all generated files. This includes files that have no user modifications but are changed because of changes in MHC configuration or component updates. (This choice is always the safest.)
* **USER_ALL**: The user will always be prompted with a merge window for all generated files that contain user modifications.
* **USER_RECENT**: The user will be prompted with a merge window for all generated files that contain recent user modifications.
* **OVERWRITE**: All generated file content will be replaced by the contents of this generate operation. All user changes will be overwritten.

13. **Project Properties dialog.**  Right mouse click on the project’s name and bring up the Project Properties dialog

![Microchip Technology](images/QSG%2060%20Seconds%20Modify%20Project%20Properties.png)

* Under **Hardware Tool**, select `EDBG`. 
* Under **Compiler Toolchain**, select XC32 compiler `V2.40`. 
* Click OK.

![Microchip Technology](images/QSG%2060%20Seconds%20Project%20Properties%20Mod2.png)

14. Select **Run Main Project**. This button will build, program, and run the application.

![Microchip Technology](images/QSG%2060%20Seconds%20Run%20Main%20Project.png)

15. The following image should appear on the display:

![Microchip Technology](images/lcug_legatu_quickstart.png)



***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)