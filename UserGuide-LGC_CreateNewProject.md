# ![Microchip Technology](images/mhgs.png) How to Create a New Project

When you create a new Legato project from scratch, you have the following options:

* New Project Wizard - basic UI boilerplate template
* New Project Wizard - without a UI template

1. Select **File->New**. 
2. Select **Yes** when prompted to **Create New Design?**. Follow the instructions of the wizard.

## Display Configuration

The wizard supports a **display configuration** input to set the display resolution. You can you one of the available **Presets** or enter **Width** and **Height** values individually. In this example, we use **HVGA** preset to set 480x320.

![Microchip Technology](images/lcug_newproject_display.png)

## Color Mode

The wizard supports a **Color Mode** setting. In this example, we use colormode **RGB_565** which is 16bits per pixel. The size of a single frame buffer is displayed to provide an estimate of the amount of video memory required to support display rendering.

![Microchip Technology](images/lcug_newproject_colormode.png)

## Memory Profile

The wizard supports a **Memory Profile** setting.  This setting can be board specific. The Variable Heap is a Legato-managed pool used exclusively used in the Legato Graphics Library.  It is separate from the heap specified in MPLABX and are not connected. 

The table below lists the memory settings for each profile.

| Memory | Default | M0 | M4 | M7 | MZEF/MZDA (WQVGA) | MZDA WVGA | MPU |
| ------ | ------- | -- | -- | -- | ----------------- | --------- | --- | 
| Scratch Buffer Size (kb) | 16 | 20 | 16 | 16 | 16 |128 | 256 |
| Variable Heap (bytes) | 4096 | 512 | 4096 | 4096 | 4096 | 131072 | 262144 |

In this example we use the default memory profile.

![Microchip Technology](images/lcug_newproject_memory.png)

## Project Template

The wizard supports a **Project Template** setting. When selected, this setting automatically populates the screen designer window with a basic quickstart design UI. The image below is the basic quickstart design template.

### Option 1: 

In this example, we use the basic UI boilerplate template which is similar to the design used in legato_quickstart application.

![Microchip Technology](images/lcug_wizard_project_template.png)

### Option 2:

In this example, we do not use the basic UI boilerplate template. The main screen designer view is empty.

![Microchip Technology](images/lcug_newproject_templage.png)

6. Click **Finish** to to finalize your new project.

7. Click **File->Save** to save your project.

![Microchip Technology](images/lcug_quickstart_saveproject.png)

***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)