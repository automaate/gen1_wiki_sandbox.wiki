# ![Microchip Technology](images/mhgs.png) QuickStart on SAME54 Xplained Pro Evaluation Kit with Curiosity Pro Board

This guide describes the basic steps to create a graphics-enabled application.

#### Who should use this guide.

This guide is intended for developers who are building applications on a custom SAME54 board similar to or the same as the [SAM E54 Xplained Ultra Evaluation Kit](https://www.microchip.com/developmenttools/ProductDetails/PartNO/ATSAME54-XPRO) and the [ maxTouch Curiosity Pro (AC320007)](https://www.microchip.com/Developmenttools/ProductDetails/AC320007) display.

#### What you will build

You will build a simple application that displays an image, textm, and touch button. It starts with the creation of a new MPLAB® project and finishes with a graphics application equivalent to legato_quickstart.

### What you will see

The demonstration will render the following image on the display:
    
![Microchip Technology](images/same54_qs_ui.png)

# Contents

The following bullets detail the steps necessary to create a solution for your board.

* Get Materials
* Create a new project
* Configure Software with MHC 
* Create UI Design with Legato Composer
* Save Project
* Generate, Build, and Run

## Get Materials

Before you begin this quick start, make sure you have what you will need. The Microchip development documentation and hardware provides a basic foundation that we will use as a reference for your SAM E54 design.


|Documentation|Description|
|----|----|
|[SAM E54 Xplained Ultra User's Guide](http://ww1.microchip.com/downloads/en/devicedoc/70005321a.pdf) | User Guide with Schematics|
|[maXTouch Curiosity Pro Users Guide](http://ww1.microchip.com/downloads/en/DeviceDoc/maXTouch_Curiosity_Pro_Users_Guide_DS70005414B.pdf)|User Guide with Schematics|


|Hardware|Description|
|----|----|
| [SAM E54 Xplained Ultra Evaluation Kit](https://www.microchip.com/DevelopmentTools/ProductDetails/PartNO/DM320113)| Development Board |
| [maxTouch Curiosity Pro (AC320007](https://www.microchip.com/Developmenttools/ProductDetails/AC320007) | maXTouch® Curiosity Pro |
| Standard USB A to micro-B cable| PC debugging connector |

> **_NOTE:_** The SAM E54 Xplained Ultra Evaluation Kit includes an on-board Embedded Debugger (EDBG), which requires no additional hardware to get started. For programming/debugging, the EDBG connects to the host PC through the USB micro-B connector on the SAM E54 Xplained Ultra Evaluation Kit.

|Software|Description|Install|
|----|----|----|
| [MPLAB® X Integrated Development Environment ](https://www.microchip.com/mplab/mplab-x-ide)| v5.15 or later| [Install MPLAB IDE](https://microchipdeveloper.com/install:mplabx) |
| [MPLAB® XC32/32++ C Compiler](https://www.microchip.com/mplab/compilers) | v2.20 or later | [Install Compiler](https://microchipdeveloper.com/install:xc32)|
| [MPLAB® Harmony 3 ](https://github.com/Microchip-MPLAB-Harmony/mhc/wiki)| v3.5 or later | [Install Harmony v3](https://microchipdeveloper.com/harmony3:mhc-overview#install)|

> **_NOTE:_** This project has been verified to work with the following versions of software tools:
MPLAB X IDE v5.20, MPLAB XC32 Compiler v2.20, MPLAB Harmony v3.6.0

> **_NOTE:_** Because we regularly update our tools, occasionally you may discover an issue while using the newer versions. If you suspect that to be the case, we recommend that you use the same versions that the project was tested with.

### Hardware Setup

Configure the hardware as follows: 

* Attach the **24-bit pass through card** to the **GFX Connector** on the **SAM E54 Curiosity Ultra board**. 
* Connect the **ribbon cable** from the **maXTouch Curiosity Pro Display** to the **ribbon connector** on the **24-bit pass through card**. Make sure that the **S1 switch** on the **24-bit pass through card** is set to **2**. 
* On the backside of the maXTouch Curiosity Pro display, set the **IM[2:0]** switches to **011** for 8-bit MCU mode. 
* Connect a **USB cable** from the host computer to the **DEBUG USB port** on the **SAM E54 Curiosity Ultra** board. This USB connection is used for power, code download and debugging. 
* Optionally, connect **5.5V power supply** to the **SAM E54 Curiosity Ultra board**.  

The final hardware setup should be: 

<img src="images/legato_qs_e54_cult_cpro_parallel_conf1.png"  />


## Create a new project

1. Launch the **New Project** wizard. Select **File > New Project** from the main IDE menu.

2. In the **Categories** pane of the **New Project** dialog, select **Microchip Embedded**. In the **Projects** pane, select **32-bit MPLAB Harmony 3 Project**, then click **Next**.

![Microchip Technology](images/project_creation_setup.png)

> **_NOTE:_** If **32-Bit MPLAB Harmony 3 Project** selection is not displayed, [Download MPLAB Harmony Framework](https://microchipdeveloper.com/harmony3:mhc-overview#download).

3. In the **Framework Path** field, browse to the folder you downloaded the framework. If you haven't done this, or want to download it to a different folder, click the **Launch Framework Downloader** button, then click **Next**.

> **_NOTE:_**  For more information on the framework downloader, see the, [Download MPLAB Harmony Framework](https://microchipdeveloper.com/harmony3:mhc-overview#download) section of the "MPLAB® Harmony Configurator Overview" page.

![Microchip Technology](images/project_path_setup.png)

4. In the **Project Settings** window, apply the following settings:

    * Set **Location** field. This field idicates the path to the root folder of the new project. All project files will be placed inside this folder. The project location can be any valid path, for example: **C:\microchip\harmony\v3**.
    * Set **Folder** field: This field indicates the name of the MPLABX .X folder. Enter **same54** to create a **same54.X** folder.
    * Set **Name** field: Enter the project’s logical name as **my_board**. This is the name that will be shown from within the MPLAB X IDE.
    * Click **Next** to proceed to Configuration Settings.

> **_NOTE:_**  This must be a valid directory name for your operating system. The Path box is read-only. It will update as you make changes to the other entries.

![Microchip Technology](images/sam54_newprj3.png)

5. Follow the steps below to set the project’s **Configuration Settings**.

    * Set **Name** field: Enter the configuration name as **same54**.
    * Set **Target Device** field: Select **ATSAME54P20A** as the target device.
    * Click **Finish** to launch the MHC.

> **_NOTE:_** You can select the Device Family or enter a partial device name to filter the list in Target Device in order to make it easier to locate the desired device.

![Microchip Technology](images/sam54_newprj4.png)

* When **Finish** is clicked, the following message may be displayed while the configuration database setup dialog is loaded.

![Microchip Technology](images/cnga_launching_configurator.png)

6. **Configuration Database Setup.**
* Click **Launch**.

![Microchip Technology](images/same54_config_db_setup.png)

7. The MHC plugin’s main window for the project will be displayed. This is the initial project graph.

![Microchip Technology](images/same54_initial_project_view.png)

8. Before proceeding, set up the compiler toolchain. Click on the **Projects** tab on the top left pane. Right click on the project name **my_board** and go to **Properties**.

![Microchip Technology](images/project_view.png)

Make sure that XC32 (v2.20) is selected as the Compiler Toolchain for XC32. Click on **Apply** and then click on **OK**.

![Microchip Technology](images/same54_xc32_setup.png)

### Verify Clock Settings

1. Launch **Clock Diagram** by going to **MHC** tab in MPLABX IDE and then select **Tools > Clock Configuration**.

![Microchip Technology](images/clock_configuration_open.png)

A new tab, **Clock Diagram**, is opened in the project’s main window. Click on the **Clock Easy View** tab.

2. Verify that the **Main Clock** is set to 120MHz.

![Microchip Technology](images/same54_clock_configuration_setup.png)

3. Verify that **GCLK1** is set to 120MHz.

![Microchip Technology](images/same54_clock_configuration_setup2.png)

## Configure Software with MHC

* Configure pins 
    * Connect to external graphics communication
* Create a UI design
* Save Project
* Generate, Build, and Run

### Load Software Components

1. Because this is a Harmony based application, you will need to use the **Harmony Core Service** Component.

Under the bottom left tab, **Available Components**, expand **Harmony**.
Double click or drag and drop **Core** to add the **Harmony Core Service** to the project graph. When prompted to activate **FreeRTOS**, click **No**.

![Microchip Technology](images/pic32_mzef_mebii_coreselect.png)

![Microchip Technology](images/pic32_mzef_mebii_nortos.png)

2. You will also need the **Time System Service**. Two timers will be used for maXTouch and display interface.

> **_NOTE:_** Harmony components lists Current Consumers and Available Consumers when a right click occurs on the circle icons.

* On the **Harmony Core Service** component, right click the Core Service icon on Harmony Core Service component, select **Available Consumers**, then select **TIME**.

![Microchip Technology](images/pic32_mzef_mebii_timeselect.png)

* On the **Time System Service** component, right click the **TMR** icon, select **CORE_TIMER(core_timer)**.

![Microchip Technology](images/same54_time_tc4.png)

* Under the bottom left tab, **Available Components**, expand **Peripherals/TC**. Double click or drag and drop **TC0** to add the **TC0** peripheral to the project graph.

Because this is a GFX enabled application, you will need to select a graphics library. For this tutorial, we will use **Legato**.

3. Under the bottom left tab, **Available Components**, expand **Graphics>Middleware**. Double click or drag and drop **Legato** to add the Legato graphics library to the project graph.

4. On the Legato component, right click the **LE Display Driver**, select **Satisfiers**, and select **LE External Controller**.

![Microchip Technology](images/same54_extcontrselect.png)

5. On the **Confirm Component Auto-Activation** dialog, click **Yes** to activate the **GFX Core LE** component.

![Microchip Technology](images/same54_gfx_core_le_activate.png)

6. On the **LE External Controller** component, right click **Parallel Display Interface**, select **Satisfiers**, and select **LE Parallel (Port Group)**.

![Microchip Technology](images/same54_portgroup_select.png)

7. On the **LE Parallel (Port Group)** component, right click

![Microchip Technology](images/same54_parallel_port_select.png)

8. On the **LE External Controller** component, right click **Graphics Display**, select **Satisfiers**, and select **maXTouch Curiosity Pro**.

![Microchip Technology](images/same54_mxt_curiosity_pro_select.png)

9. On the **maXTouch Curiosity Pro** component, right click **Touch Pane**l diamond icon, select **Consumers**, and select **MaXTouch Controller (gfx_maxtouch_controller)**.

![Microchip Technology](images/same54_mxt_controller_select.png)

10. On the MaXTouch Controller component, right click **DRV_I2C** diamond icon, select **Satisfiers**, and select **I2C (drv_i2c)**.

![Microchip Technology](images/pic32_mzef_mebii_i2cselect.png)

11. On the **MaXTouch Controller** component, right click **Input System Service** circle icon, select **Available Satisfiers**, and select **Input System Service (sys_input)**.

![Microchip Technology](images/pic32_mzef_mebii_sysinselect.png)

12. On the **I2C Driver** component, right click Input **I2C** diamond icon, select **Satisfiers**, and select **SERCOM4(sercom4)**.

![Microchip Technology](images/same54_sercom4_select.png)

13. Under the bottom left tab, **Available Components**, expand **Peripherals>CCL**. Double click or drag and drop **CCL** to add the **CCL** component to the project graph.

![Microchip Technology](images/same54_cclselect.png)

On completion, your **Project Graph** window should look similar to the following image:

![Microchip Technology](images/same54_boosted_project_graph.PNG)

## Configure Software Components

### NVMCTRL

Click on **NVMCTRL** component to view the Configuration Options. Use the default options.

![Microchip Technology](images/same54_nvmctrl_settings.png)

Click on **EVSYS** component to view the Configuration Options. Ensure **EVSYS MODULE SETTINGS** and **EVSYS User SETTINGS** options are set as follows:

![Microchip Technology](images/same54_evsys_settings1.png)

![Microchip Technology](images/same54_evsys_settings2.png)

Click on **System** component to view the Configuration Options. Ensure **DMA(DMAC)** options are set as follows:

![Microchip Technology](images/same54_dma_settings.png)

Click on **CCL** component to view the Configuration Options. Ensure **CCL** options are set as follows:

![Microchip Technology](images/same54_ccl_options.png)

Click on **LE External Controller** component to view the **Configuration Options**. Set he options to change **Base Driver** to **ILI9488**. Ensure **LE External Controller** options are set as follows:

![Microchip Technology](images/same54_ili9488_options.png)

Click on **TC0** component to view the Configuration Options. Ensure **TC0** options are set as follows:

![Microchip Technology](images/same54_tc0_options.png)

Click on **LE Parallel** component to view the Configuration Options. Ensure **LE Parallel** options are set as follows:

![Microchip Technology](images/same54_leparallel_options.png)

Click on **TC1** component to view the Configuration Options. Ensure **TC1** options are set as follows:

![Microchip Technology](images/same54_tc0_options.png)

Click on **SERCOM4** component to view the Configuration Options. Ensure **SERCOM4** options are set as follows:

![Microchip Technology](images/same54_sercom4_options.png)

## Configure Software/Hardware Pins

If you are using the SAME54 Xplained Pro Evaluation Kit, please reference the Curiosity SAME54 Xplained Pro Evaluation Kit schematic obtained from the [SAM E70 Xplained Ultra User's Guide](http://ww1.microchip.com/downloads/en/DeviceDoc/SAME70_Xplained_Ultra_Evaluation_User's%20Guide_DS70005389B.pdf).

> **_NOTE:_** If you are using a schematic for your custom board, map the required graphics pins to your board.

> **_NOTE:_** the drivers require specific names for its pins. If you do not have the correct pin names a compiler output will display an error along with the expected name.

The pin mapping table below is made available for convenience.

 A compilation error could occur if a pin name is undefined. For example:
![Microchip Technology](images/deep-dive_undefined_pin.png). 

1. Open the Pin Configuration tabs by clicking **MHC > Tools > Pin Configuration**.

![Microchip Technology](images/open_pin_configuration.png)

2. Use the images below to establish your Pin Settings.

![Microchip Technology](images/same54_pin_settings1.png)
![Microchip Technology](images/same54_pin_settings2.png)
![Microchip Technology](images/same54_pin_settings3.png)

##  Create UI Design with Legato Composer

Launch **Legato Graphics Composer** from the **MHC->Tools->Legato Graphics Composer** Menu:

![Microchip Technology](images/same54_launch_le_composer.png)

On the **Welcome Dialog**, select **Create a new project using the new project wizard**. Follow the step-by-step guided menus. 

Set display resolution to **Width**: **320** and **Height**: **480**. 

Click **Start with a basic quickstart project template** to automatically create a UI design. You may have to reposition the widget to match the layout.

![Microchip Technology](images/same54_load_existing_project.png)

> **_NOTE:_** For more information on how to create a new design, see tutorial: [Create a New Design](How-to-Create-a-New-Design):

## Save Legato Composer Project

1. When done, generate Legato composer project files. Click **File -> Generate Code** as shown below.

![Microchip Technology](images/same54_composer_generate_code.png)

2. Save the Legago composer UI configuration. Click **File -> Save**.

![Microchip Technology](images/same54_composer_save.png)

## Save MHC Project

1. When done, before generating code, click **Save MHC State** as shown below.

![Microchip Technology](images/save_mhc_state.png)

2. Save the configuration in its default location when prompted.

## Generate, Build, and Run

1. Generate the code as shown below.

![Microchip Technology](images/generate_code_step1.png)

2. Click on the Generate button in the Generate Project window, keeping the default settings as shown below. If prompted for saving the configuration, click Save.

3. As the code is generated, MHC displays the progress as shown below.

![Microchip Technology](images/generate_code_step3.png)

4. Examine the generated code.

MHC will include all the MPLAB Harmony library files and generate the code based on the MHC selections. The generated code would add files and folders to your Harmony project

5. Navigate to the Projects tab to view the project tree structure.

## Build, program and observe outputs

Power up the board by connecting the power adapter to power connector or a powered USB cable to the DEBUG USB port on the board. 

1. Connect the Type-A male to mini-B USB cable to micro-B DEBUG USB port to power and debug the SAME54 board.

2. Go to **File > Project Properties** and make sure that the EDBG is selected as the debugger under the **Hardware Tools** and XC32 (v2.20) is selected as the **Compiler Toolchain** for XC32.

3. Clean and build your application by clicking on the **Clean and Build** button as shown below.

![Microchip Technology](images/clean_and_build_icon.png)

4. Program your application to the device, by clicking on the **Make and Program** button as shown below.

![Microchip Technology](images/make_and_program.png)

The application should build and program successfully.

The demonstration will display the following UI:

![Microchip Technology](images/same54_qs_ui.png)

## Troubleshooting

If you do not see an image on the  display, review the tutorials steps. Take time to inspect the component Configuration Options and Pin Settings.

## Review

In this tutorial, you used MPLAB® Harmony Configurator (MHC) to create a new MPLABX project and configure it for the SAME54 with Curiosity Pro Board. You used MHC to add and connect components. You used Pin Configurator to set up the pins for display and maxTouch controller. You also used Legato composer to create a simple UI design.

## Summary

In this guide you learn the fundamental steps to create a graphics solution for your SAM E54 board using MPLAB Harmony V3 Framework. You learned how to access documentation and reference development boards, how to create a new project, how to use MHC to load and configure software, and how use Legato composer to create a UI design.

***

**Is this page helpful**? Send [feedback](issues).