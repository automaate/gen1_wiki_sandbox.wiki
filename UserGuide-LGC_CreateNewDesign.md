# ![Microchip Technology](images/mhgs.png) Creating a New Design

Creating a new design in Legato composer is made simple by using the new project wizard that guides you step-by-step through the project creation process. The wizard prompts you to enter the settings needed and help to create the necessary files for you. You can start with the standard UI template or create a design from scratch.

When you have completed the steps, Legato composer automatically establishes the screen designer based upon the settings defined by the wizard.

To create a new project, select **File > New**. Select **Yes** when prompted to **Create New Design?**. Follow the instructions of the wizard.

The wizard creates a generate cache file (.zip) and a desgin file (.zip) file.

## Display Configuration

The wizard supports a **display configuration** setting. To set the display resolution enter a qualifed width and height in the **Width** and **Height** fields. Alternatively, the **Presets** selection can be used to automatically set width and height by selecting one of the predefined resolutions. For this tutorial we will use the **HVGA** Preset which automatically set the resolution to 480x320.

![Microchip Technology](images/lcug_wizard_display_resolution.png)

## Color Mode

The wizard supports a **Color Mode** setting. To set the color mode, select a color format from the available options.
For this tutorial we will select colormode RGB_565 which is 16bits per pixel. A size of a single frame buffer is displayed to provide an estimate of the amount of video memory required to support display rendering.

![Microchip Technology](images/lcug_wizard_display_colormode.png)

## Memory Profile

The wizard supports a **Memory Profile** setting. To set the memory profile, select a profile from the available options. This setting can be board specific. the Variable Heap is a Legato-managed pool used exclusively Legato Graphics Library.  It is separate from the heap specified in MPLABX and are not connected.
 
The table below lists the memory settings for each profile.

| Memory | Default | M0 | M4 | M7 | MZEF/MZDA (WQVGA) | MZDA WVGA | MPU |
| ------ | ------- | -- | -- | -- | ----------------- | --------- | --- | 
| Scratch Buffer Size (kb) | 16 | 20 | 16 | 16 | 16 |128 | 256 |
| Variable Heap (bytes) | 4096 | 512 | 4096 | 4096 | 4096 | 131072 | 262144 |

For this tutorial we will use the default memory profile.

![Microchip Technology](images/lcug_wizard_display_memory.png)

## Project Template

The wizard supports a **Project Template** setting. When selected, this setting automatically populates the screen designer window with a basic quickstart design UI. The image below is the basic quickstart design template.

For this tutorial we will use the basic quickstart template UI which is similar to the design used in legato_quickstart application.

![Microchip Technology](images/lcug_wizard_project_template.png)

Click **finish** to finalize your new project.


Click **File > Save** to finalize your new design addition.

![Microchip Technology](images/lcug_quickstart_save.png)

***

# Next Step

In Create New Design tutorial, you learned how to use the New Project Wizard to create a template based UI design. At this point, you’re ready to start making additions. Go to the next tutorial in this series: [How to add a widget](./UserGuide-LGC_AddWidget).

***

If you are new to MPLAB Harmony, you should probably start with these tutorials:

* [MPLAB® Harmony v3 software framework](https://microchipdeveloper.com/harmony3:start) 
* [MPLAB® Harmony v3 Configurator Overview](https://microchipdeveloper.com/harmony3:mhc-overview)
* [Create a New MPLAB® Harmony v3 Project](https://microchipdeveloper.com/harmony3:new-proj)

***

**Is this page helpful**? Send [feedback](https://github.com/Microchip-MPLAB-Harmony/gfx/issues)